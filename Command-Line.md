# Command line: `findex`

```
findex [options] <search>
findex status | reindex | content-status | daemon-stop
findex du [path] [-junk] [-list]
findex update [-check] [-prerelease]
```

Options follow Everything's `es.exe` where possible. Everything after the options is the search, written
in the same [syntax](Search-Syntax) as in the GUI (quote it for the shell when needed).

## Search options

| Option | |
|---|---|
| `-r`, `-regex` | the search is a regular expression |
| `-i`, `-case` | match case |
| `-w`, `-ww`, `-whole-word` | whole words |
| `-p`, `-match-path` | match full paths |
| `-a`, `-diacritics` | match accents exactly |
| `-junk` | include junk files |
| `-n <N>`, `-max-results <N>` | at most N results |
| `-o <N>`, `-offset <N>` | skip the first N |
| `-sort <key>[-ascending\|-descending]` | `name`, `path`, `size`, `dm` — e.g. `-sort size-descending` |
| `-sort-ascending`, `-sort-descending` | direction |
| `/ad`, `/a-d` | folders only / files only |
| `-highlight` | highlight matches (terminal) |
| `-instance <name>` | talk to a named daemon instance |
| `-root <dir>` | no daemon: index this folder in-process (repeatable) |

## Columns

By default only the full path is printed. Add columns with `-name`, `-path`, `-full-path`, `-ext`, `-size`,
`-dm` (date modified), `-dc` (date created), `-rc` (when the index observed a change), `-attributes`,
`-file-list-filename` or `-file-list-full-path`.

```sh
findex -rc -name -sort rc-descending rc:today
findex -file-list-filename -full-path "file: filelist-filename:*.efu"
findex -root ./reports -name "authors:ana pages:>5 sort:word-count-descending"
findex -root ./apps -name "product-name:orchard sort:file-version-descending"
findex -root ./photos -full-path "pic: sort:date-taken-descending"
findex -root ./reports -name "category:forecast sort:System.Category"
```

With `-root`, the CLI can read [document metadata](Search-Syntax#document-properties) and
[Windows versions](Search-Syntax#windows-version-information) in its own worker process. This works without a daemon or a background content index.

## Output formats

| Option | Format |
|---|---|
| (default) | one path per line |
| `-0` | NUL-separated, for `xargs -0` |
| `-csv`, `-tsv` | with a header row |
| `-efu` | Everything file list |
| `-txt` | plain text |
| `-m3u` | playlist |
| `-json` | one JSON document |
| `-jsonl` | one JSON object per line |

### JSON

```sh
findex -json -n 2 -size ext:iso
```

```json
{
  "v": 1,
  "query": "ext:iso",
  "total": 7,
  "returned": 2,
  "elapsed_ms": 0.4,
  "results": [
    { "name": "ubuntu-26.04-desktop.iso", "path": "/home/me/Downloads",
      "full_path": "/home/me/Downloads/ubuntu-26.04-desktop.iso", "is_dir": false, "size": 6140000000, "...": "..." }
  ]
}
```

Names that are not valid UTF-8 also get a `path_b64` field with the raw bytes. With `-json`, errors are
printed to stderr as JSON too.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | success, at least one result |
| 1 | no results |
| 2 | invalid arguments |
| 3 | daemon unavailable |

## Subcommands

| | |
|---|---|
| `findex status` | index size, entries, indexing state, memory |
| `findex reindex` | rescan everything |
| `findex content-status` | content indexing progress |
| `findex daemon-stop [-instance NAME]` | request a graceful daemon shutdown |
| `findex du [path]` | interactive disk usage ([Disk usage](Disk-Usage)) |
| `findex du [path] -snapshot` | CSV of file paths and sizes |
| `findex du [path] -compare FILE` | CSV of added, removed and resized files |
| `findex du [path] -growth 1\|7\|30` | daily directory size growth report |
| `findex du [path] -packages` | Linux package ownership and unowned system files |
| `findex du -junk` | junk report by category |
| `findex du -list` | non-interactive listing |
| `findex update` | download and install the newest release ([details](#updating)) |
| `findex update -check` | only report whether an update exists |
| `findex update -prerelease` | include test builds |

## Updating

`findex update` looks for a newer release on the
[public releases page](https://github.com/fetuffani/findex-public/releases), downloads the archive for your
system and architecture, **verifies it against `SHA256SUMS`** (a mismatch aborts without touching
anything), then replaces the findex programs in place. The previous versions are kept as `*.old` until
the next update, and if anything fails halfway, every program is restored. Restart `findexd` and any
open findex windows afterwards. Your configuration and index are never touched.
See [Updating](Updating) for the desktop app and troubleshooting.

## Recipes

```sh
# Ten biggest files modified this month
findex -n 10 -sort size-descending -size "file: dm:thismonth"

# Delete all .orig files under the current project (review first!)
findex -0 "ancestor:$PWD *.orig" | xargs -0 rm --

# Duplicate photos by name
findex -csv -name -size -path "dupe: pic:" > dupes.csv

# Pipe paths into another tool
findex -json ext:md | jq -r '.results[].full_path'
```
