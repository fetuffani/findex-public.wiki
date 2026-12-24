# Configuration

findex reads `config.toml` from:

| System | Path |
|---|---|
| Linux | `~/.config/findex/config.toml` |
| Windows | `%APPDATA%\findex\config.toml` |

Every key is optional, and a missing file means all defaults. After editing, restart `findexd` (or run
`findex reindex` if you only changed what gets indexed). `findexd --print-config` shows the effective
configuration.

A complete commented example is at the end of this page.

## Index

Edit the `roots` list in **Tools → Options → Folders**. Add an existing folder by path or select
a configured entry and click **Remove**. **Apply** saves the list for the next indexer start. An empty
list uses the automatic roots. **Update selected folder** and **Update all folders** rescan roots
in the active index. When using a separate daemon, run the matching daemon build for selected-folder updates.

Select a configured folder to override monitoring or the rescan schedule. **Use global setting**
inherits `watch` or the schedule from Options → Indexes. Select **Never** to disable scheduled rescans
for that folder. **Buffer size** limits the pending application watcher events in KB (0 uses the
default queue and native system buffer). **Rescan on full buffer** is enabled by default and rescans
only the affected folder when either buffer reports lost events.

Existing string roots continue to work. Optional settings are stored by matching the root path:

```toml
roots = ["/home/me", "/data"]
watch = true
rescan_every_hours = 12

[[folder_settings]]
path = "/data"
watch = false
rescan_daily_at = "03:00"
buffer_kb = 256
rescan_on_full_buffer = true
```

Omit both schedule keys to inherit the global schedule, or set `rescan_every_hours = 0` to disable it.

| Key | Default | |
|---|---|---|
| `roots` | local fixed volumes (home folder fallback) | folders to index |
| `exclude_paths` | `[]` | folders to skip entirely |
| `exclude_globs` | `[]` | glob patterns to skip, e.g. `"**/.git/objects/**"` |
| `exclude_hidden` | `false` | skip hidden files (dotfiles on Linux, hidden attribute on Windows) |
| `one_filesystem` | `false` | don't cross into other mounted filesystems |
| `exclude_network_mounts` | `true` | skip network and FUSE mounts (nfs, cifs, 9p, `fuse.*`, portals, gvfs) found below a root, like Everything's network drives; a mount you list as a root (or include as a volume) is still indexed. Trailing slashes in `roots` are ignored |
| `ntfs_fast_scan` | `true` | Windows: read NTFS drives straight from the Master File Table, which is much faster than walking folders. Needs findex to run as administrator; otherwise folders are walked |
| `auto_include_fixed` | `true` | With no `roots` set: index mounted local fixed volumes that appear later |
| `drives_on_request` | `true` | Machine-wide service (Linux): people may ask it to keep a mounted drive they can read indexed, without a password (R261) |
| `drives_per_person` | `8` | Most drives one person may keep indexed this way (32 in total) |
| `auto_include_removable` | `false` | With no `roots` set: also index removable drives (USB sticks; mounted media on Linux) |
| `auto_remove_offline` | `true` | Drop a drive or root from the index when it is disconnected; it is indexed again when it comes back |
| `volume_check_secs` | `10` | How often findex checks for drives that appeared or went offline |
| `watch` | `true` | pick up changes live |
| `save_interval_secs` | `300` | how often the index is saved to disk |
| `index_size` | `true` | keep file sizes for `size:` and the Size column/sort; off saves 8 bytes per entry, `size:` then reports "not indexed" and folders show no size |
| `index_folder_size` | `true` | keep folder sizes (the sum below each folder); needs `index_size` |
| `index_attributes` | `true` | keep attributes (hidden, system, read-only, archive...) for `attrib:` and the Attributes column; off saves 1 byte per entry. Folder/link/junk kinds are always kept |
| `index_created` | `false` | keep creation dates for `datecreated:` / `dc:` and sorting by date created (8 bytes per entry); without it `dc:` uses the change time |
| `index_recent_changes` | `true` | keep the latest change times for up to 65,536 entries. Turning this off discards stored times when the indexer restarts. |
| `index_accessed` | `false` | keep access dates for `dateaccessed:` / `da:` and sorting by date accessed (8 bytes per entry) |
| `index_file` | *(empty)* | where the index database is stored; empty = `index.fdx` in the data folder |
| `multi_user_database_name` | `false` | append the indexer account name to the database filename (e.g. `index-alice.fdx`) |
| `compact_database` | `false` | compress the index with gzip when saving; both formats are read automatically |
| `rescan_daily_at` | none | Full rescan every day at this local time, e.g. `"03:00"` (Options → Indexes → Full rescan). Useful with `watch = false` or for drives that change while findex is closed |
| `rescan_every_hours` | `0` | Full rescan every N hours (0 = never); `rescan_daily_at` wins if both are set |
| `file_lists` | `[]` | EFU file lists (Everything format) indexed alongside your drives; edits to a list are picked up within seconds |
| `fast_sort_size` | `true` | keep a pre-sorted size order (4 bytes per file); off = sort by size per search |
| `fast_sort_mtime` | `true` | keep a pre-sorted date-modified order (4 bytes per file); off = sort per search |
| `junk_rules_file` | built-in | your own [junk rules](#junk-rules) |

Virtual filesystems (`/proc`, `/sys`, `/dev`, tmpfs, overlay mounts, …) are always skipped.

```toml
roots = ["/home/me", "/data"]
exclude_paths = ["/home/me/.local/share/Steam"]
exclude_globs = ["**/node_modules/**"]
```

## `[content]`

See [Content search](Content-Search).

| Key | Default | |
|---|---|---|
| `enabled` | `true` | index document contents |
| `roots` | Documents and Desktop | folders whose documents are content-indexed |
| `max_file_mb` | `256` | skip bigger files |
| `max_text_mb` | `16` | maximum extracted text per file |
| `workers` | `0` (= cores ÷ 4, at least 1) | parallel extractor processes |
| `read_limit_mb_s` | `20` | disk read budget |
| `timeout_secs` | `30` | per-file extraction timeout |
| `lowest_priority` | `true` | idle CPU/I/O priority for extractors |
| `auto_throttle` | `true` | pause under system pressure (Linux PSI) |

## `[http]`

See [HTTP server](HTTP-Server).

| Key | Default | |
|---|---|---|
| `enabled` | `false` | |
| `bind` | `127.0.0.1:8088` | listen address |
| `username` | none | Basic-auth user |
| `password_hash` | none | argon2id hash (`findex-server --hash-password`) |
| `allow_download` | `false` | allow `/download` |
| `tls_cert` | none | PEM certificate chain; with `tls_key` the server serves HTTPS only |
| `tls_key` | none | PEM private key for `tls_cert` |
| `tls_self_signed` | `false` | generate a self-signed certificate (kept in the data folder) when no cert/key is set |

## Junk rules

Built-in rules classify caches, temp files, thumbnails, logs, package caches, trash, build artifacts
and OS metadata on each platform. To customize them, point `junk_rules_file` to a TOML file:

```toml
include_defaults = true        # start from the built-in rules
enable = ["dev"]               # switch categories on…
disable = ["logs"]             # …or off

[[rule]]
category = "caches"
pattern = "~/.mycache"         # path pattern: ~ and %ENV% allowed, ** crosses folders
kind = "path"

[[rule]]
category = "temp"
pattern = "*.swp"              # name pattern
kind = "name"
dir_only = false
```

`kind` defaults to `path` when the pattern contains a separator, otherwise `name`. Categories: `caches`,
`temp`, `os-meta`, `thumbnails`, `logs`, `packages`, `trash`, `dev`, `system`. When several rules match,
the most specific category wins, and everything inside a junk folder inherits its category.

## Environment variables

| Variable | |
|---|---|
| `FINDEX_CONFIG` | config file path |
| `FINDEX_DATA_DIR` | data folder (index, content database) |
| `FINDEX_SOCKET` | daemon socket / pipe name |
| `FINDEX_INSTANCE` | instance name |
| `FINDEX_LANG` | interface language (`en-US`, `pt-BR`) |
| `FINDEX_LOG` | log filter, e.g. `findexd=debug` |

The desktop app edits `index_size`, `index_folder_size`, `index_attributes`, `index_recent_changes`, `index_created`, `index_accessed`, `fast_sort_size`, `fast_sort_mtime`, `index_file`, `multi_user_database_name` and `compact_database` from **Tools → Options → Indexes**.
Saving there rewrites `config.toml` (comments in the file are not kept). Changes apply the next time the
indexer starts; **Force rebuild** rescans everything now.
The multi-user switch adds the account name before the extension, including for custom filenames.
The existing database stays in place and is used again when the switch is off. Each name has its own
index and a new name is scanned on first use. Compact database reduces disk usage at the cost of
longer loads and can be switched on or off without discarding the saved snapshot.

## File lists

A file list is an `.efu` file (the format Everything uses: CSV with `Filename,Size,Date Modified,Date Created,Attributes`).
Add its path under **Tools → Options → File lists** (or `file_lists` in `config.toml`) and its entries are searchable like
any other file, e.g. the contents of a backup disk that is not connected. Create one from any search with
**Tools → Save Results as File List…**, or `findex -efu "<query>" > backup.efu` on the command line.

## Desktop search sessions

The desktop app stores its interface preferences in `gui.toml`. The `search_tabs` array contains
the query, filter index, sort column, optional shell property sort key and ascending flag for
each open search tab. `active_search_tab` is the zero-based selected tab index. The `sidebar`
boolean controls visibility of the Filters and Bookmarks pane (default false).
Older files without a search session open one tab using the existing Options → Home settings.


The desktop shortcut overrides in `shortcuts.toml` accept arrays of key combinations under
`[shortcut]`, for example `new-window = ["Control n", "Control Alt n"]`. Legacy single-string
values still load, and an empty array removes the command’s shortcuts. The `global-new`,
`global-show` and `global-toggle` entries register system-wide hotkeys.

In `gui.toml`, `new_window_on_launch` and `new_window_from_tray` default to false.

## Complete example

```toml
# findex configuration. Every key is optional.
# Linux: ~/.config/findex/config.toml   Windows: %APPDATA%\findex\config.toml

# Folders/drives to index (default: home folder on Linux, fixed drives on Windows)
roots = ["/home/me", "/data"]
exclude_paths = ["/home/me/.local/share/Steam"]
exclude_globs = ["**/.git/objects/**"]
exclude_hidden = false
one_filesystem = false
exclude_network_mounts = true
watch = true
save_interval_secs = 300
# junk_rules_file = "/home/me/.config/findex/junk-rules.toml"

[content]
enabled = true
roots = []              # default: Documents and Desktop
max_file_mb = 256
max_text_mb = 16
workers = 0             # 0 = max(1, cores / 4)
read_limit_mb_s = 20
timeout_secs = 30
lowest_priority = true
auto_throttle = true    # pause on Linux PSI pressure

[http]
enabled = false
bind = "127.0.0.1:8088"
# username = "me"
# password_hash = "$argon2id$..."   # findex-server --hash-password
allow_download = false
```


### Volume settings

Each `[[volume_settings]]` table identifies a volume by its mount path. The
optional `include` flag overrides automatic inclusion, and `watch` overrides
the global watch default. The volume setting takes precedence at its root;
an explicit subfolder can override the inherited volume watch setting.
An explicitly configured folder can still be indexed when its containing volume
is excluded as a root.
An empty `include_only` indexes the whole volume. Otherwise it is a directory
prefix relative to the volume root.

```toml
[[volume_settings]]
path = "/media/backup"
filesystem = "ext4"
include = true
include_only = "photos"
watch = false
```

On Windows, NTFS entries also support `enable_usn_journal` (default false),
`usn_maximum_kb` (32768), `usn_allocation_delta_kb` (8192), and
`usn_recent_changes` (true). Journal creation and resizing require an already
elevated indexer. With `enable_usn_journal`, findex follows the volume's NTFS
change journal instead of watching folders: changes arrive from the journal
(`usn_recent_changes = false` keeps them out of Recently changed), and changes
made while findex was closed are replayed at the next start in seconds instead of
rescanning the drive. The journal position is saved beside the index in
`<index file>.usn`; if the journal was deleted, recreated or wrapped, or the
index was rewritten, that volume is scanned again (from the MFT when elevated).
Without administrator rights findex logs the reason and falls back to the
ordinary folder watcher. Settings take effect the next time the indexer starts.
