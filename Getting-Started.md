# Getting started

## 1. Start findex

Open **findex-gui**. That's all you need; it indexes by itself. (Optionally run `findexd` to keep
indexing when the app is closed.)

```sh
findex-gui      # or: findexd, for background indexing without a window
```

On first run it scans your home folder on Linux, or the fixed drives on Windows. Search works as soon
as the first scan finishes, which takes a few seconds for a typical home folder. After that the index is saved to disk and reloads at startup
in a fraction of a second, and changes on disk are picked up live.

Check it:

```sh
findex status
```

## 2. Search

Open **findex-gui** and type. Every keystroke updates the results.

```
report                 names containing "report"
report 2026            … and "2026" (space = AND)
*.mp3 | *.flac         either extension
size:>1gb              files bigger than 1 GB
dm:today               modified today
ext:pdf parent:~/Downloads
```

See the complete [search syntax](Search-Syntax).

## 3. Act on results

Double-click or press **Enter** to open, **Ctrl+Enter** to show in the folder, **Ctrl+C** to copy the
path, **Delete** to move to the trash. More in [Desktop app](Desktop-App).

## 4. From the terminal

```sh
findex -n 20 -sort size-descending ext:iso
findex -json "dm:thisweek" | jq '.results[].full_path'
findex du ~/Downloads
```

## 5. Choose what gets indexed

USB and encrypted drives: see [Drives](Drives). Folders: **Options → Folders** and **Options → Exclude**. For the findex service or without a window:

Create `config.toml` (see [Configuration](Configuration)) and run `findex reindex`.

Next: [what findex can do](Features).
