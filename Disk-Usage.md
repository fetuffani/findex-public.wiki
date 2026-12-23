# Disk usage

findex already knows the size of every file and folder, so disk usage views open instantly with no
extra scan.

## In the desktop app

Open the **Disk usage** tab, or start with `findex-gui -disk-usage ~/` (also `--du ~/`). With
Options → General → **Show disk usage** on folders turned on, right-click a folder or drive in your file manager (Nemo,
Nautilus, Dolphin, Windows Explorer) and choose **Show disk usage**. If findex is already running it shows the tab there;
if the index is still being built it waits for the folder, and if the folder is not indexed it says so and shows the first folder.

![disk usage](images/disk-usage.png)

- **List**: the children of the current folder by size, with a share bar and item counts.
  Double-click a folder to go into it; **Up** goes back. The list works like the search results:
  double-click or Enter opens a file (a single folder is entered), Ctrl/Shift click and Shift+arrows select
  several rows, Home/End/PageUp/PageDown move, Ctrl+A selects all, and the right-click menu offers open,
  show in folder, cut/copy/paste, copy full path / name / parent, delete to the trash, rename, properties and
  the custom entries from Options → Context menu (Delete, Shift+Delete, F2 and Ctrl+C/X/V work too). After a
  delete or rename the sizes of the folders above are corrected immediately and the index reloads a moment
  later. The extension legend and treemap are recomputed on that reload.
- **By extension**: totals per file type in the current folder. Its colors are the colors in the treemap.
- **Treemap** (hide or show it with the toolbar button or View → Disk usage treemap; hidden, the list
  takes the whole view and the treemap is not computed; the choice is saved in `gui.toml` as `du_map`): each rectangle is a file, sized by bytes and shaded as a cushion so nested folders are
  visible. Hover to see the path and size, click to select the corresponding row, and double-click to zoom
  into that folder.
- **Choose what to analyze**: the drop-down next to Refresh lists every indexed root (each drive, each
  indexed folder); the path box takes any folder inside them: type or paste it and press Enter.
- **Refresh** reloads from the current index.
- The report selector switches between Overview, Compare scans, Growth, and Packages. For comparisons, enter a CSV path and run the report, or save the current snapshot to a new CSV file. Growth offers 1, 7, or 30 days. Packages reports local Linux ownership. Reports run on background workers.

## In the terminal

```sh
findex du            # home / first indexed root
findex du /var
findex du -junk      # reclaimable junk by category
findex du -list /srv # plain listing for scripts
```

| Key | Action |
|---|---|
| ↑ ↓ (`k` `j`) | move |
| Enter → (`l`) | open folder |
| Backspace ← (`h`) | parent folder |
| `t` | toggle list / treemap |
| `d` | move the selected item to the trash (asks `y` to confirm) |
| `q`, Esc | quit |

## Junk report

Junk is grouped into caches, temp files, thumbnails, logs, package caches, trash, development artifacts
(`target/`, `node_modules/`, …) and OS metadata. Each category shows its total size and number of files.
Search any category with `junk:<category>` to review it before deleting.


## Compare scans

Save a file-size snapshot and compare it with a later index:

```sh
findex du /srv -snapshot > before.csv
findex du /srv -compare before.csv > changes.csv
```

The comparison CSV includes each added, removed or resized file, its previous and current logical bytes, and the signed change. Blank sizes indicate an absent file. Rows are ordered by absolute change, largest first. Use the same indexed folder for both commands. The comparison also accepts a files-only CSV with Filename and Size columns, or an EFU export with directory attributes.


## Directory growth

The local indexer saves one daily directory-size record after a complete scan. Directories larger than
100 MiB are included in the history next to the database (`index.fdx.growth`, or the configured database name).
Run one of these reports:

```sh
findex du /srv -growth 1
findex du /srv -growth 7
findex du /srv -growth 30
```

The report uses the newest record at or before the requested date. The CSV lists changed directories and
the signed logical-byte change, largest increases first. Newly tracked directories have an unknown earlier
size and a blank change. Previously tracked directories that shrank below the threshold still appear.


## Folders you may not open (machine-wide service)

When findex runs through the machine-wide service, Disk usage shows the folders you may list. A folder you may
not list (for example another person's home under `/home`) is still shown by name with its total size, greyed and
marked "closed": it cannot be opened and the treemap draws it as one block. Nothing inside it, not even how many
files it holds, is shown, and reports (largest files, extensions, junk, duplicates, growth) leave it out, while the
total of the disk still counts it. `findex du PATH` on such a folder says it is closed. Administrators see
everything. Growth history is recorded in your own data folder.

## Linux packages

```sh
findex du /usr -packages > packages.csv
```

The report reads local dpkg, RPM or pacman ownership data and uses the current index's file sizes.
Package rows list the logical bytes and number of indexed files owned by each package within the
selected folder. Files in /usr, /opt or /etc with no recorded owner have separate Unowned rows.
A file shared between packages contributes to each owner's total.
