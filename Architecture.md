# Architecture

The full design document is `ARCHITECTURE.md` in the source repository.
In short:

```
 findex-gui   findex (CLI)   findex-server
        \          |          /
         Backend (daemon over IPC, or embedded)
                   |
 findexd ── findex-service ── writer thread → immutable index snapshots
                   |                        ↘ content scheduler → findex-extract workers
        findex-fs (scan, watch, junk)   findex-content (SQLite FTS5)
                   |
        findex-query (parser, planner, parallel matchers)   findex-du (treemap)
                   |
        findex-core (columnar index, persistence)           findex-i18n (Fluent)
```

- **One writer, many readers**: the writer applies filesystem changes and publishes a new immutable
  index, and searches never take a lock.
- **Paged searches** retain the index version they queried until the rows and any in-flight file list
  export have finished using it. Replacing the displayed results frees the old search once its readers finish.
- **Columnar index**: names in two contiguous arenas (original and case-folded), parallel columns for size,
  date and flags, and pre-sorted orders, so sorting a result set costs nothing.
  Descendant counts, depth data and cached directory paths use space proportional to the number of
  folders. Change time can share another timestamp column when their values match.
- **Queries** are parsed tolerantly, rewritten (`*.ext` → extension lookup), ordered by cost and evaluated
  in parallel 64k-entry blocks.
- **Isolation**: document parsers run in separate low-priority processes.
