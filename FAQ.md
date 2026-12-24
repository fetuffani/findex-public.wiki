# FAQ and troubleshooting

### A file I know exists doesn't show up

- Is it under one of the indexed `roots`? Run `findex status` to see them.
- Is it **junk**? Caches, temp files (anything under `/tmp`), thumbnails, logs, build folders and the trash are
  hidden by default. Try `junk:` + your search, or `findex -junk`.
- Is it excluded by `exclude_paths`, `exclude_globs` or `exclude_hidden`?
- Is it on a USB or encrypted drive? See [Drives](Drives).
- Was it created on a filesystem findex doesn't watch (a network share)? Run
  `findex reindex`.

### My USB or encrypted drive is not indexed

An encrypted drive (LUKS, BitLocker) needs your permission once: **Options → Indexes → Mounted drives → Index → Index and save names**.
**Force rebuild** does not add drives. Everything else is in [Drives](Drives).

### The status bar says "Built-in indexer"

`findexd` isn't running, so the app indexes by itself. That's a supported way to use findex: the index
is saved and reloads instantly, and the `findex` command line works while the app is open. Start
`findexd` if you want indexing to continue with the app closed.

### "Daemon not running" in the CLI (exit code 3)

Start `findexd`, or use `findex -root <dir> …` to search a folder without it.

### Searching is slow / uses CPU

Name search should take milliseconds. If it doesn't:
- `regex:` and `content:` are slower than plain text. Add a name filter (`ext:`, `parent:`) to narrow them.
- Right after start, the first rescan runs in the background. Check `findex status`.

### Content search doesn't find a document

Run `findex content-status`. Only Documents and Desktop are content-indexed by default, scanned PDFs
contain images rather than text, and encrypted files are skipped.

### Inotify watch limit (Linux)

When findex runs as root, for example as the machine-wide service, it watches whole filesystems with fanotify
(Linux 5.9 or newer) and this limit does not apply. The notes below are for the per-user daemon.

With very large trees, Linux may run out of inotify watches. Raise the limit:

```sh
echo fs.inotify.max_user_watches=1048576 | sudo tee /etc/sysctl.d/60-findex.conf
sudo sysctl --system
```

### Windows SmartScreen warning

Test builds are not code-signed yet. Choose *More info → Run anyway*.

### How do I reset everything?

Stop `findexd`, delete the data folder ([Daemon → Files on disk](Daemon#files-on-disk)) and start
again.

### How updates are verified

`findex update` (and Help → Check for Updates) downloads the release archive and checks it before
installing anything:

1. `SHA256SUMS` must carry a valid detached minisign (Ed25519) signature, `SHA256SUMS.minisig`, made with
   the release key that is built into the program. A missing or invalid signature aborts the update.
   This applies from version 0.3.0.
2. The archive's SHA-256 must match its line in `SHA256SUMS`.

If `findexd` is running (as a user process or a systemd user service) the updater stops it, swaps the
binaries, starts it again with the same arguments and waits for it to answer. If the new daemon does not
come up, the previous binaries are restored and the old daemon is started again. On Windows the old
programs are renamed to `*.old` (a running `.exe` cannot be overwritten) and deleted the next time findex
starts.

### How do I check a download myself?

`SHA256SUMS` lists the checksum of each file, and its signature proves that the list comes from the author. With
[minisign](https://jedisct1.github.io/minisign/), in the folder with the downloaded files:

```sh
minisign -V -P RWTt+5HqK8illtYEwHEI6aEog4PvUPZw8Scbbot6LLT9YFfC7vT1Sue+ -m SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
```

The first command must say *Signature and comment signature verified*, the second *OK*. This is not a Windows
code-signing certificate, so Windows still shows the SmartScreen warning.

### Is findex a replacement for Everything?

No, it is not intended to be one. It was made to bring that way of searching to Linux.
[Why findex exists](About#why-findex-exists) tells the story.

### Is it made with AI?

Yes, and it is maintained by someone who uses it every day. See [Made with AI](About#made-with-ai).

### Is there a macOS version?

Not yet. It is planned and may come soon.

### Is my data sent anywhere?

No. Your index and searches stay on your computer. findex only goes online to look for updates (it contacts
GitHub at startup, at most once a day, to see whether a new version exists; you can turn that off in
Options → General, and no file names are sent) or when you connect to a server you choose. The HTTP server only listens on localhost unless you
configure it otherwise.

## Where are the index and the logs?

The index database is `index.fdx` in the data folder: `%LOCALAPPDATA%\findex` on Windows,
`~/.local/state/findex` on Linux (or next to the program in portable mode). `findex status` prints its exact path.
If something goes wrong unexpectedly, details are appended to `crash.log` in the same folder; please attach it
when reporting a problem.

## Indexing on Windows is slow

Use **Tools → Run as Administrator** (or right-click findex → *Run as administrator*), at least for the first index. It can then read
NTFS drives directly from the Master File Table, the way Everything does, instead of opening every folder. Without
administrator rights it walks folders, which takes much longer on large drives. You can turn this off with
`ntfs_fast_scan = false`.

With **Options → Drives → NTFS drives → Enable USN journal** (also needs administrator rights), findex follows the
NTFS change journal, so files created, renamed or deleted while findex was not running show up within seconds of
starting it, without another scan.
