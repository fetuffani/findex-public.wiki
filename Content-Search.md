# Content search

`content:` searches **inside** documents:

```
content:invoice                     a word
content:"net revenue"               a phrase
content:revenue doc: dm:thisyear    combined with name/date filters
content:"lorem" ext:docx
```

Name filters in the same search are applied first, so `content:` only looks at documents that already
match the rest.

## What is indexed

| Format | Extensions |
|---|---|
| Plain text (any encoding, detected automatically) | txt, md, csv, log, source code, … |
| Word / Excel / PowerPoint (Office Open XML) | docx, xlsx, pptx (+ macro-enabled variants) |
| OpenDocument | odt, ods, odp |
| Web | html, htm, xhtml |
| E-books | epub |
| Rich text | rtf |
| PDF | pdf (text-based; scanned images have no text, up to 256 MB) |

Encrypted or corrupt files are skipped and retried later with back-off.

By default only **Documents** and **Desktop** are content-indexed. Change this with `[content] roots` in
[Configuration](Configuration).

## Staying out of your way

- Extraction runs in separate worker processes (findex relaunches itself in a hidden worker mode) at the **lowest CPU and I/O priority** (idle
  scheduling on Linux, background mode on Windows), so a malformed file can never crash the daemon.
- Reading is limited to 20 MB/s by default (`read_limit_mb_s`).
- On Linux, indexing pauses automatically when the system is under memory, CPU or I/O pressure (PSI).
- Files over 256 MB, or with more than 16 MB of text, are skipped (`max_file_mb`, `max_text_mb`).
- Each file has a 30 s timeout.
- A file that changes while it's being read is re-queued instead of being indexed half-way.

Check progress with `findex content-status`.

## Storage

Text is stored compressed in a SQLite FTS5 database (`content.sqlite` in the data folder) with a word
index and a trigram index, so both whole words and substrings can be found.

## Turning it off

```toml
[content]
enabled = false
```

or start the daemon with `findexd --no-content`.
