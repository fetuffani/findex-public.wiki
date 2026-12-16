# Disk usage

findex already knows the size of every file and folder, so disk usage views open instantly with no
extra scan.

## In the desktop app

Open the **Disk usage** tab, or start with `findex-gui --du ~/`.

![disk usage](images/disk-usage.png)

- **List**: the children of the current folder by size, with a share bar and item counts.
  Double-click a folder to go into it; **Up** goes back.
- **By extension**: totals per file type in the current folder. Its colors are the colors in the treemap.
- **Treemap**: each rectangle is a file, sized by bytes and shaded as a cushion so nested folders are
  visible. Hover to see the path and size, click to select the corresponding row, and double-click to zoom
  into that folder.
- **Choose what to analyze**: the drop-down next to Refresh lists every indexed root (each drive, each
  indexed folder); the path box takes any folder inside them: type or paste it and press Enter.
- **Refresh** reloads from the current index.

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
