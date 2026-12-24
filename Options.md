# Options, page by page

**Tools → Options… (Ctrl+P)**. **OK** saves and closes, **Apply** saves and stays, **Cancel** drops the changes. *Default* is what a new installation uses. The app's settings
are kept in `gui.toml`, the index settings in [`config.toml`](Configuration).

**With the [findex service](Daemon#machine-wide-service-r166):** the pages **Indexes** (except **Mounted drives** and **Force rebuild**), **Drives**, **File lists**, **Folders** and
**Exclude** change the app's own index, not the service. The service follows `/etc/findex/config.toml`, which an administrator edits.

## General

| Option | Default | What it does |
|---|---|---|
| Language | System default | Language of findex |
| Start findex at login | off | Starts hidden in the tray when you log in |
| findex service | not installed | Installs or removes the service that indexes for the whole computer. Needs findex in a folder only administrators can change. [More](Daemon#machine-wide-service-r166) |
| Portable: keep settings and the index in a data folder next to findex | off | For a copy on a USB stick |
| Open findex:// links | off | A link such as `findex://search?q=report` opens findex with that search |
| Offer findex for opening EFU file lists | on | Adds findex to **Open With** for `.efu` files |
| Open a new window each time findex is started | off | Off: starting findex again shows the window that is already open |
| Create new window from the tray icon | off | A click on the tray icon opens another window |
| Startup index | Local database | What findex searches when it starts: this computer, a **Remote server** or a **File list** |
| Path to an EFU or CSV list | empty | The list to open, with **File list** |
| Link type | empty | With **Remote server**: how to turn the server's paths into paths you can open here, such as `\\server\C`, `ftp://host` or `/mnt/server` |
| Start menu / application menu entry | off | Adds findex to the menu |
| Desktop shortcut | off | Puts an icon on the desktop |
| "Search with findex" on folders | off | Adds **Search with findex** and **Show disk usage** to the right-click menu of folders in the file manager |
| Check for updates on startup | on | Looks for a normal release once a day. Pre-releases are only offered when you check yourself |
| Run in background (keep running in the tray when the window is closed) | on | Off: closing the window quits findex |
| Show tray icon | on | |
| Tray icon style | Color | **Color**, **Automatic monochrome** (follows the panel), **White** or **Black** |
| Open items with | Use system settings | **Single click** or **Double click** |
| Select search text on mouse click | on | A click in the search box selects what is there, ready to be replaced |
| Focus search box when the window is shown | off | |

## Home

What findex starts with. Each choice can be **Use last value** (default) or something fixed.

| Option | Choices |
|---|---|
| Match Case, Match Whole Word, Match Path, Match Diacritics, Enable Regex | last value, on or off |
| Search | last search, or a text of yours |
| Filter | last filter, or a fixed one |
| Sort | last order, or name, path, size or date modified |

## Search

| Option | Default | What it does |
|---|---|---|
| Search as you type | on | Off: press Enter to search |
| Operator precedence | OR > AND | How `a b \| c` is read: `a` and (`b` or `c`), as in Everything. **AND > OR** reads it as (`a` and `b`) or `c` |
| Allow literal operators (AND, OR, NOT) | off | The words work like space, `\|` and `!` |
| Suggest search functions while typing | on | The list under the search box |
| Allow round bracket parentheses for grouping | off | `( )` works like `< >` |
| Expand environment variables | off | `$HOME` or `%USERPROFILE%` in the search becomes the folder |
| Replace forward slashes with backslashes | off | For Windows paths typed with `/` |
| Hide system junk files (unless the search uses junk:) | on | Caches, temporary files, logs and the trash stay out. [More](Search-Syntax#junk-files) |
| Size units in powers of 1000 (kB) instead of 1024 (KiB) | off | |

## Results

| Option | Default | What it does |
|---|---|---|
| Show folders before files | on | |
| Hide results when the search is empty | off | Off: an empty search lists everything |
| Close window after opening an item | off | |
| Double-click the Path column to open the folder | off | |
| Auto-scroll while dragging | off | Scrolls when you drag past the edge of the list |
| Wrap copied paths in double quotes | off | Handy for the terminal |
| Keep the extension out of the rename selection | on | F2 selects only the name |
| Sort dates in descending order first | on | The first click on a date column shows the newest first |
| Sort sizes in descending order first | on | The first click on Size shows the largest first |
| Result list focus | Stop at ends | What the arrow keys do at the first and last result: stop, **Wrap within results** or **Wrap through the search box** |
| Clear selection on search | on | Off: selected items stay selected if they are in the new results |
| Load priority | Normal | How eagerly **Icons**, **Thumbnails** and **Extended file information** (the extra columns) are loaded. **Low** leaves the computer to other programs |
| Size format | Auto | Or always Bytes, KB, MB or GB |
| Result list font, Result list font size | empty, 0 | Empty and 0 mean the standard font |
| Show tooltips | on | |
| Show selected item in the status bar | on | |
| Show result count with selection count | off | |
| Show total size of the selection in the status bar | off | A folder and the files inside it are counted once |

## View

| Option | Default | What it does |
|---|---|---|
| Double buffer | on | Kept for compatibility; it changes nothing |
| Alternate row colour | off | |
| Show row under mouse | off | |
| Highlight search terms in results | on | |

## History

| Option | Default | What it does |
|---|---|---|
| Enable search history | off | Remembers your searches and suggests them |
| Keep history for (days) | 90 | |
| Always show search suggestions | off | Suggests earlier searches before you type anything |
| Sort search history by | Date of search | Or **Run count** or **Name** |
| Clear now | | Deletes the history at once; there is one button for each kind |
| Enable run history (counts opens for runcount: and daterun:) | on | Counts what you open from findex |
| Keep run history for (days) | 90 | |

## Keyboard

Find a command with **Show commands containing**, click **Click here, then press the new shortcut**, press the keys and choose **Add**. **Remove** deletes the selected shortcut and **Restore Defaults** resets all of them.
The **(Global)** commands work from any program. [Default shortcuts](Menus)

## Context menu

For each entry of the right-click menu: **Always**, **With Shift** (only while Shift is held) or **Hidden**, and a command of yours instead of the **Default action**. Your own entries go in the
box below. [Examples](Desktop-App#right-click-menu)

## Colors

**Text**, **Background** and font style of each kind of row, separately for the dark and light themes. Leave a box empty for the theme's colour. [More](Desktop-App#colors)

## Indexes

| Option | Default | What it does |
|---|---|---|
| Index size | on | Needed for `size:` and the Size column |
| Index folder size | on | The total of each folder |
| Index attributes | on | Needed for `attrib:` |
| Index date created | off | For `dc:`. Uses more memory |
| Index date accessed | off | For `da:`. Uses more memory |
| Index recent changes | on | For `rc:` |
| Fast sort (each uses 4 bytes per file): Size, Date modified | on | Sorts by these at once. Off saves memory and sorts more slowly |
| Full rescan | Never | **Every day at (HH:MM)** or **Every N hours**. Useful for places findex cannot watch |
| Database location (empty = default) | empty | Folder of the index file |
| Multi-user database name | off | Adds your account name to the file, for a shared folder |
| Compact database | off | Compresses the file |
| Force rebuild | | Reads everything that is already indexed again, now. The service asks for an administrator password. It does not add drives |
| Mounted drives | | The drives you can read, with **Index**, **Stop** and **Rescan**. [Drives](Drives) |
| Index drives automatically when they are mounted | on with the service | USB drives included. Encrypted drives always wait for your permission |

## Drives

**NTFS drives** and **ReFS drives** on Windows. These settings are for the app's own index; with the service, use **Mounted drives** in **Indexes**.

| Option | Default | What it does |
|---|---|---|
| Automatically include new fixed drives | on | |
| Automatically include removable drives | off | USB sticks and cards |
| Automatically remove offline drives | on | Unplugged drives leave the search until they are back |

Select a drive for its own settings: **Include in database**, **Include only (relative directory)** to index one folder of it, and **Monitor changes**. On NTFS also **Enable USN journal** (Windows' own list of changes,
which findex reads to catch up quickly), its **Maximum size (KB)** and **Allocation delta (KB)**, and **Include USN journal in recent changes**. **Remove** takes the drive out of the index.

## File lists

EFU lists to search beside your drives, one path per line. Their files stay searchable while the disk is not connected. [Creating a list](Desktop-App#file-list-editor)

## Folders

| Option | What it does |
|---|---|
| Folder path, Add, Remove | The folders to index. With none, findex chooses by itself: your drives, or your home folder |
| Update selected folder, Update all folders | Reads them again now |
| Try to monitor changes | Follow changes live, for the selected folder. **Use global setting**, **On** or **Off** |
| Full rescan | A schedule for that folder |
| Buffer size (KB, 0 = default) | For folders where very many files change at once |
| Rescan on full buffer | Reads the folder again when changes were lost |

## Exclude

| Option | Default | What it does |
|---|---|---|
| Exclude hidden files and folders | off | |
| Exclude system files and folders | off | |
| Skip network and FUSE mounts below the indexed folders | on | |
| Enable exclude list | on | Turns the lists below on or off without deleting them |
| Excluded folders | empty | Folders to leave out: **Add**, **Edit**, **Remove** |
| Include only files (one wildcard per line) | empty | Index only these, such as `*.pdf` |
| Exclude files (one wildcard per line) | empty | Leave these out, such as `*.tmp` |

## HTTP server

Search from a browser or phone. [HTTP server](HTTP-Server)

| Option | Default | What it does |
|---|---|---|
| Enable HTTP server | off | |
| Listen on (address:port) | `127.0.0.1:8088` | This computer only. `0.0.0.0:8088` accepts every network and needs a user name and password |
| User name, Password | empty | |
| Allow file download | off | |
| Certificate file, Key file | empty | PEM files for HTTPS |
| Use a self-signed certificate | off | HTTPS without a certificate of yours; browsers show a warning |
| Enable request log, Log file, Maximum log size (KB) | off, `http.log`, 4096 | |
| Serve pages from, Default page | empty, `index.html` | A folder with your own web pages |

## ETP/FTP server

| Option | Default | What it does |
|---|---|---|
| Enable ETP/FTP server | off | [ETP/FTP server](ETP-FTP-Server) |
| Allow file download over FTP | on | |

The address, user, password and log options work as for the HTTP server. **FTP sends passwords and files unencrypted.**
