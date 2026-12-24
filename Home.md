<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/fetuffani/findex-public/images/logo-dark.png">
    <img src="https://raw.githubusercontent.com/wiki/fetuffani/findex-public/images/logo.png" alt="Findex" width="480">
  </picture>
</p>

**findex** finds files by name instantly, on Linux and Windows. It keeps a compact index of every file
name in memory and shows results on every keystroke, even with millions of files. It is inspired by
voidtools *Everything* and understands most of its search syntax.

| | |
|---|---|
| ⚡ Instant name search | SIMD substring scan over an in-memory index, results pre-sorted by name, path, size and date |
| 🔎 Rich syntax | `\|` OR, `!` NOT, wildcards, `regex:`, `size:>1gb`, `dm:thisweek`, `ext:pdf;docx`, `dupe:`, … |
| 🔄 Live | Changes on disk appear immediately (inotify / ReadDirectoryChangesW) |
| 📄 Content search | `content:"quarterly report"` over text, Office, OpenDocument, HTML, EPUB, RTF |
| 📊 Disk usage | Treemap, biggest folders, extension breakdown, system junk report |
| 🧰 Many front-ends | Desktop GUI, `findex` CLI, HTTP server with web UI |
| 🌐 Localized | English by default, Brazilian Portuguese included |

## Start here

1. [Installation](Installation)
2. [Getting started](Getting-Started)
3. [What findex can do](Features) — a tour by task
4. [Search syntax](Search-Syntax) — the reference you'll come back to

**A drive is missing from the search?** An encrypted one (LUKS, BitLocker) needs your permission once: see [Drives](Drives).

## User guide

- [Desktop app](Desktop-App) — window, keyboard shortcuts, filters, themes
- [Menus and shortcuts](Menus) — every menu entry
- [Options](Options) — every setting, page by page
- [Drives](Drives) — internal, USB and encrypted drives
- [Command line](Command-Line) — `findex` options, export formats, scripting with JSON
- [Disk usage](Disk-Usage) — treemap and `findex du`
- [Content search](Content-Search) — searching inside documents
- [HTTP server](HTTP-Server) — search from a browser or phone
- [ETP/FTP server](ETP-FTP-Server)
- [Configuration](Configuration) — `config.toml` reference
- [Daemon](Daemon) — `findexd`, instances, files on disk
- [Updating](Updating)
- [FAQ and troubleshooting](FAQ)

## The project

- [About findex](About): author, licence and credits
- [Licence](License): what you can and cannot do
- [Support findex](Donate): donations and other ways to help
- [Changelog](Changelog)
