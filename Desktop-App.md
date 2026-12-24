# Desktop app

![findex search](images/search-dark.png)

## Searching

Type in the search box and the results update on every keystroke. A search that is still running is
dropped as soon as you type more. The status bar shows the number of results, how long the search took,
and the index state (*Indexing… 182,431 files · 41.7 GB* while a scan runs, updated twice a second; *N objects indexed*, or *Built-in indexer* when the app is indexing by itself because `findexd` isn't running).

When `findexd` isn't running, the app indexes by itself and keeps the index on disk: it is saved after each
scan, every few minutes and when you quit (even in the middle of a scan), and loaded at the next start, so the
previous results are searchable at once while the app checks for changes. During the very first scan, results
appear as folders are read. Indexing runs at low priority so the computer stays responsive.

The **filter bar** under the search box narrows results by type: All files, Audio, Compressed,
Documents, Executables, Folders, Pictures, Video. A filter combines with whatever you type.

## Search tabs and sidebar

Open a search tab with **File → New Tab**, Ctrl+T, or the **+** button. Click a tab to switch to it,
or use Ctrl+Tab and Ctrl+Shift+Tab to cycle through search tabs. The query is the tab title.
Each tab keeps its own query, filter, sort order, selection and scroll position.
Close a tab with the **×** on its title (shown on the active tab and on hover when more than one tab
is open), Ctrl+W, File → Close Tab, or a middle click. Right-click a tab for Close Tab / Close Other
Tabs. Closing the last tab with Ctrl+W closes the window. Disk usage remains a separate view.

The open search tabs and active tab are saved in `gui.toml` and restored at startup.
Options → Home startup overrides apply to the active search tab.

Enable **View → Sidebar** (Alt+S) to see your Filters and Bookmarks in a left pane.
Click a filter or bookmark to apply it to the active search tab. The sidebar visibility is remembered.

## Menu availability

Menu commands show a short description in the status bar when activated. Slint's menu bar
currently provides activation events only.

| Commands | Available when |
| --- | --- |
| Open, Open Path, Cut, Copy, Rename, Delete, Copy Paths, Advanced | Search has at least one selected result |
| Copy to Folder, Move to Folder | Search has a selection and no transfer is running |
| Paste | Search has a selection, file clipboard contents are available, and no transfer or clipboard copy is pending |
| Undo Rename | A completed rename is available to undo |
| Undo Copy or Move | A completed transfer is available to undo and no transfer is running |
| Select All, Invert Selection, Save List | Search has results |
| Close Tab | Search is active (closing the last tab closes the window) |
| Next/Previous Tab | Multiple search tabs exist, or Disk usage is active |
| Sidebar, Filters Bar, Columns, Layout, Preview, Zoom, Sort, Auto-fit, search options, Add Filter/Bookmark | Search is active |
| File List Editor | The editor is closed |
| Run as Administrator (Windows) | The app is not elevated |
| Disconnect from Server | Connected to a remote server |

Clipboard availability is sampled in the background and checked again when pasting.
Bookmark recall can switch from Disk usage to Search. Refresh works in both views.

## Columns

Choose the fields to display under **View → Columns**. Click a sortable header to order results.
Click it again to reverse the order. The app remembers the columns and the last sort between sessions.

- **Full Path** includes both the parent path and filename. Sorting uses each path component in turn.
  Use **Path** to keep files with the same parent together. **Type** shows the Windows file association
  when available, with a localized label based on the extension as a fallback.
- **Dates** contains Date Modified, Date Created, Date Accessed and Date Recently Changed.
  Enable creation and access dates under Options → Indexes. Folder Size includes all descendants.
  **Folder Contents → Files** and **Folders** count direct children.
- **Date Recently Changed** shows when findex detected a creation, edit or rename. The initial scan leaves
  it blank. Turn tracking on or off in Options → Indexes. Use `rc:today` to find changes observed today, including older files that you moved today.
- **File lists** contains **File List Filename** and **File List Full Path**. Both show the source EFU. They are blank for live disk entries.
- **Run History** contains **Run Count** and **Date Run**. They track how often and when you opened a result from findex.
- **Images** shows Dimensions, Width, Height and EXIF fields for Date Taken, Camera Maker and Camera Model.
- **Media** includes Length, Title, Artist, Album, Album Artist, Bitrate (kbps), Sample rate (Hz), Channels,
  Year, Genre, Track and Comment.
- **Documents** contains Authors, Company, Copyright, Description, Page Count, Word Count, Subject and
  Keywords. Enable **Media → Title** to show the titles of both documents and audio files. Try
  `authors: pages:>5` to find documents with a named author and more than five pages.
  See [document properties](Search-Syntax#document-properties) for supported formats and how counts work.
- **Version Information** shows File Version, Product Version, Product Name, Original Filename and Internal
  Name for [Windows files](Search-Syntax#windows-version-information). You can also toggle Company,
  Description, Copyright and Comment here. Each of those columns is shared with Documents or Media.
- **File Properties** shows Kind, Perceived Type, Content Type, Rating, Category and Last Author.
  Use **Choose Properties…** in that submenu to add up to 16 comma-separated property names, such as
  `System.FileName, System.Document.Template`. Click headers to sort and clear the list to remove the
  custom columns. See [file property searches](Search-Syntax#named-file-properties).
- **Size on Disk**, **Owner**, media and document properties, and hashes are read on demand. They can take a moment
  on slow or network drives. The **Hashes** submenu offers sortable CRC-32, MD5, SHA-1 and SHA-256
  columns for files up to 1 GiB. Narrow the search before sorting to reduce disk reads.

Scroll horizontally when you select more columns than fit. Names and paths appear first while the app
loads details for visible rows. You can change columns without losing your selection. When connected
to a findex server, the app loads those properties from the server and formats values such as sizes
and dates using your desktop settings.

The app updates the results as the index changes. Your current rows stay visible while the replacement
rows load. The selection stays in place when the cached results are unchanged, and the search time
shows how long the last submitted search took.

The Attributes column uses [attribute letters](Search-Syntax#attribute-letters). For example, RH means read-only and hidden.

![All columns](images/columns.png)

## Window size and zoom

Choose **View → Window Size → Auto-fit** to resize for the current results and available screen space.
**View → Zoom** changes the font size in Details. Hold **Ctrl** and scroll over the results to change
that zoom, or use **Ctrl+0** to reset it.

**View → On Top** remembers **Never**, **Always**, or **While Searching**. While Searching keeps
the window above others until the search you submitted finishes. Window stacking depends on the
desktop environment.

## Right-click menu

**Tools → Options → Context menu** sets each built-in entry to Always, With Shift, or Hidden. Hold Shift while
right-clicking a result to include Shift-only entries. Open can be configured separately for folders and files.
Explore opens a folder or reveals a file in the system file manager. Explore Path opens the parent folder.
Enter a replacement command beside an action
or clear the field to restore its default behavior. The replacement command receives the right-clicked result. Additional commands appear at the end of the menu,
one per line as `Name = command`:

```
Open in VS Code = code "%1"
Terminal here = gnome-terminal --working-directory "%p"
```

`%1` is the full path, `%p` its folder and `%n` the file name. Commands start directly, not through a shell.

![Custom command in the right-click menu](images/context-menu.png)

## Result appearance

**Tools → Options → View** controls alternate row colours, the background of the row under the pointer,
and search-term highlighting. With highlighting enabled, local searches and compatible HTTP servers
underline literal matches in filenames and paths. Slint handles display buffering.

## Colors

**Tools → Options → Colors** changes the result list colours of the current theme. Each item state has a
text and a background colour: Normal, Alternate row (background only), Highlighted (row under the pointer),
Current sort (cells of the sorted column), Current sort (highlighted), Selected, Selected (highlighted),
Inactive selected (the list has no keyboard focus) and Inactive selected (highlighted). Every state also has a
**Font** style: Default, Normal, Bold, Italic or Bold italic. A state without its own style inherits the one of the
state it derives from (Selected (highlighted) from Selected, Current sort from Normal, and so on); Default
everywhere keeps the regular font. Settings files from older versions keep working: the former
"bold selected rows" switch becomes the Selected state's Bold style. Click the swatch next
to a box to pick from a palette (Space or Enter opens it from the keyboard), or type `#rrggbb` / `#rgb`. A box
with an invalid colour gets a red border and is dropped on Apply; an empty box keeps the theme colour. The
samples update as you type. Dark and light themes keep their own colours, saved in `gui.toml`
(`colors_dark` / `colors_light`). Without customisation nothing changes: the sorted-column tint and the
inactive/highlighted selection colours only apply once set.

![Custom colours](images/colors.png)

## Sorting

Click a column header (Name, Path, Size, Date modified) to sort, and click again to reverse. Sorting is
instant because the index keeps every order pre-computed. Folders come first.

## Keyboard

| Key | Action |
|---|---|
| ↑ ↓ Page Up/Down | move the selection |
| Enter / double-click | open |
| Ctrl+Enter | show in folder |
| Ctrl+C | copy selected files |
| Ctrl+Shift+C | copy full paths as text |
| Delete | move to trash |
| F2 | rename |

**Tools → Options → Results** can wrap copied paths in double quotes, open the containing folder when you
double-click the Path column, and close the window after you open a result. F2 selects the filename
before the extension by default. Size and date columns initially sort largest or newest first.
**Result list focus** controls what arrow keys do at either end of the list. In every mode, Down in the search box moves to the result list (keeping the focused row); Up moves to the last result only in "Wrap through the search box". In every mode, Down in the search box moves to the result list (keeping the focused row); Up moves to the last result only in "Wrap through the search box".
Enable **Auto-scroll while dragging** to scroll when you drag past an edge of the results.
**Clear selection on search** is on by default. Turn it off to keep the selected items that are still in the
new results after you change the query, the sort order or the filter (up to 500 selected items; each tab and
window keeps its own selection): the focused item stays focused and scrolled into view, or the first kept item
takes its place; when none of the items is in the new results the selection is cleared. Items are matched by
index entry and verified by path, and only they are looked up, so it stays fast with millions of results.
Searching a findex-server over HTTP, or a daemon of another version, clears the selection instead.
**Load priority** (Low, Normal, High) sets how eagerly thumbnails and extended file information (the extra
columns) are loaded in the background: Low pauses between items to leave the CPU and disk to other programs,
High never waits. File icons are vector shapes drawn without loading, so their setting only takes effect once
an icon loader exists.
Large selections load their rows in the background for file operations and status-bar size totals.

## Disk usage tab

See [Disk usage](Disk-Usage).

![disk usage](images/disk-usage.png)

## Menus and shortcuts

| Menu | Highlights |
|---|---|
| File | Open (Enter), Open Path (Ctrl+Enter), New Tab (Ctrl+T), Close Tab (Ctrl+W), Next Tab (Ctrl+Tab), Previous Tab (Ctrl+Shift+Tab), Close Window, Exit (Ctrl+Q) |
| Edit | Copy Full Path / Name / Path, Move to Trash (Del), Rename (F2) |
| View | Dark Theme, Status Bar, Sort By, Refresh (F5), Search / Disk usage |
| Search | Match Case (Ctrl+I), Whole Word (Ctrl+B), Match Path (Ctrl+U), Diacritics (Ctrl+M), Regex (Ctrl+R), filters |
| Bookmarks | Add to Bookmarks… (Ctrl+D), Organize Bookmarks… (Ctrl+Shift+B), then your bookmarks |
| Tools | Options… (Ctrl+P) |
| Help | Search Syntax (F1), Regex Syntax, Command Line Options, Check for Updates…, Donate, About (Ctrl+F1) |

**Filter completion** (on by default, Options → Search → "Suggest search functions while typing") pops up search
functions and their values under the search box as you type, e.g. `pic: dm:` offers `today`, `lastweek`,
`2025-02`...; see [Search Syntax](Search-Syntax). It never takes focus from the search box.

**Search history** is off by default. Turn it on in Options → History; searches you commit to (Enter, opening
a result, or pausing for three seconds) are then suggested under the search box as you type. You can choose
how long to keep them, how to sort them, and clear them at any time.

**Selecting several results:** Ctrl+click toggles a row, Shift+click selects a range, Shift+arrow keys
(and Shift+Home/End) extend the selection, Ctrl+A or Edit → Select All selects everything, and Edit → Invert
Selection flips it. Open, copy, Delete and Shift+Delete then act on every selected row; the status bar shows
how many are selected.

**Advanced Search** (Search menu) is a form for people who don't know the syntax: words, an exact phrase,
any/none of some words, a folder, extensions, files or folders, size and date ranges and text inside
documents. It writes the equivalent query into the search box, so you can see and reuse it.

**Edit → Advanced** copies the selected results as CSV or as an EFU file list (the format Everything uses),
opens a terminal in the result's folder, or shows its Properties (Alt+Enter). Options → Results → Size format
chooses how sizes are shown: Auto, Bytes, KB, MB or GB.

**Filters** are the chips under the search box (and the list in the Search menu). Search → Add to Filters
saves the current search as a new filter; Search → Organize Filters (Ctrl+Shift+F) renames, edits, reorders
or deletes them. Filters live in `filters.toml` in the data folder.

**Options → Home** decides what findex starts with: each match toggle, the search text, the filter and the sort
can use the value from when you last quit or a fixed choice.

**View → Preview** (Alt+P) opens a pane beside the results showing the current row: pictures, the start of
text files, the text of PDF/Office/OpenDocument/EPUB/HTML documents (read by the same sandboxed extractor as
content search), or a folder's contents.

**View → Zoom** (Ctrl++, Ctrl+-, Ctrl+0) makes the result list larger or smaller; Options → Results sets its
font and size. **View → Window Size** switches between small, medium and large windows.

**Options → Keyboard** changes menu shortcuts: pick a command (type part of its name to filter), click the
box below the list, press the new keys and choose *Add*. Each binding has its own row. Select it and choose
*Remove* to delete it. A combination already used by another command is refused and the other command is named. *Restore Defaults* puts every shortcut back. The three **(Global)** entries,
*New window*, *Show window* and *Show or hide window*, work from any program, even while findex is hidden in the tray (on
Wayland desktops, bind `findex-gui --toggle` in the system keyboard settings instead).

![Keyboard options](images/options-keyboard.png)

findex counts every file you open from it (**run history**, on by default), so `runcount:>=5` finds your
most-used files and `daterun:today` the ones opened today. Options → History sets how long the history is kept
and has a *Clear now* button.

**Ctrl+C / Ctrl+X / Ctrl+V** in the results copy, cut and paste the selected files (also in the Edit and
right-click menus). They use the system clipboard, so you can paste them into your file manager or copy files
there and paste them into findex. A paste goes into the selected folder, or into the folder of the selected
file; a name that already exists gets " (2)". **Ctrl+Shift+C** copies the full path as text. **Edit → Copy to
Folder…** and **Move to Folder…** remember the last destination. Enter a path or click **Browse…**
to open the folder list. Click a folder to open it, use **Up** to go to its parent, or use **Locations**
to start from your home folder or another filesystem root. Choose **Copy** or **Move** to start the transfer.

When a destination name is occupied, choose **Keep Both**, **Skip**, or **Stop Transfer**. The
progress strip shows how many items have been processed and the bytes copied for the current item.
**Stop Transfer** leaves completed items in place.

**Edit → Undo Copy or Move** reverses the most recent transfer in this session. It sends copied
items to the trash and moves relocated items back. An edited destination or occupied original
path pauses undo and leaves those items in place.

Starting findex again while it runs brings the existing window forward (with `-s TEXT` or a link, it runs that
search there); `findex-gui --toggle` shows or hides it, handy for a desktop keyboard shortcut. Tick
*Options → General → Open a new window each time findex is started* to open another window in the same process.
**File → New Window** (Ctrl+N) opens a window with its own search tabs, sharing the index.

**Options → General** can also add findex to the Start menu / application menu, put a shortcut on the
desktop, and add **Search with findex** and **Show disk usage** to folders (Windows: right-click a folder, the
empty area of a folder, or a drive; Linux: *Open With*, Nautilus *Scripts*, the Dolphin folder context menu, and
Nemo actions on a folder and on the empty area of a folder). **Search with findex** opens findex searching inside
that folder, the same as `findex-gui -path FOLDER`; **Show disk usage** opens the Disk usage tab there, the same as
`findex-gui -disk-usage FOLDER`. The menu and desktop entries use the findex icon by its full path, and when findex
starts it rewrites entries made by an older version (old icon, moved program); it never creates an entry you did
not turn on and never touches files it did not write.

**findex service** (Options → General) needs findex installed in a folder only administrators can change, such as
`/opt/findex` on Linux or Program Files on Windows, next to `findexd`. In any other place the checkbox is disabled and says so: findex indexes by itself
without the service.

**Links:** with *Options → General → Open findex:// links* ticked, a link such as
`findex://search?q=report%20ext:pdf` (in a note, a wiki or a chat) opens findex with that search.

A **bookmark** saves the search together with its filter and sort; pick it from the Bookmarks menu to run it
again. Bookmarks live in `bookmarks.toml` next to `config.toml`.

**Rename** (F2) asks for the new name and never overwrites an existing file. **Shift+Delete** deletes
permanently after a confirmation; plain Delete moves to the trash.

Right-clicking a result opens the same file actions. The Search toggles and View choices are remembered.

![Search menu](images/search-menu.png)

## Options

**Tools → Options… (Ctrl+P)**:

**Apply** is greyed out until a setting differs from the saved state, and greys out again after Apply.

- **General**: language (or *System default*), start findex at login, check for updates on startup (on by default), run in
  background, show tray icon, and the [machine-wide findex service](Daemon#machine-wide-service-r166)
  (missing, stopped, or running). Changing the service requires administrator approval.
- **Search**: search as you type (when off, press Enter), operator precedence (`OR > AND` like Everything, or
  `AND > OR`), hide system junk, size units in powers of 1000.
- **Results**: folders before files, hide results when the search is empty, and file and keyboard actions.
- **View**: alternate row colours, row hover, and search-term highlighting.
- **Indexes**: use **Browse** next to **Database location** to choose the folder for the index file.
  **Multi-user database name** adds the account name to the filename so users can choose a shared
  folder for their separate indexes. **Compact database** compresses the saved index to save disk
  space. Both switches default to off. Apply saves these choices for the next indexer start.
  Switching compression preserves the saved index. **Force rebuild** rescans the active index now (with the
  machine-wide service it asks for an administrator password; see [Daemon](Daemon#machine-wide-service-r166)).
  **Mounted drives** lists every drive you can read with its filesystem, size and who indexes it: the service,
  findex itself, nobody, or "cannot be indexed" (network shares and user-space filesystems such as sshfs or
  gocryptfs, with the reason). **Index** asks the service to keep the drive indexed (no password; the service
  checks what you may read), **Stop** removes it, **Rescan** reads it again (once a minute). The switch **Index
  drives automatically when they are mounted** (on by default, USB drives included) adds every readable local
  drive by itself; a drive you stopped is never added again by itself, and an encrypted (LUKS, BitLocker) drive
  always asks first whether its names may be saved on the system disk. Without the service the same list edits
  the built-in index's drive settings (applied with OK, effective at the next start).
- **Folders**: select a configured root to edit its monitoring, rescan schedule, buffer size and overflow
  recovery. The monitoring and schedule controls can inherit global defaults. Apply saves the settings
  for the next indexer start. **Update selected folder** rescans that folder in the active index.
- **Exclude**: add, edit, or remove excluded folders. Enter one wildcard per line in the file pattern fields.
  Include patterns restrict files while findex keeps scanning folders. Disable the exclude list to keep its
  entries for later. Hidden and system attribute filters have separate controls. Restart the indexer to
  apply changes.

![Options](images/options-dialog.png)

## Running in the background (tray)

findex sits in the system tray (notification area). **Closing the last window keeps it running** there, so it
keeps the index current and reopens instantly: click the tray icon, or use its menu (*Show findex*,
*Search…*, *Quit*). This matches Everything's defaults (*Run in background* and *Show tray icon* on).

- Enable **Create new window from the tray icon** in Options → General to open another search window from the tray.
- Start minimized to the tray with `findex-gui -startup` (useful for autostart).
- On Linux the tray needs a StatusNotifierItem host: KDE, XFCE, Cinnamon, … have one; on GNOME install
  the *AppIndicator and KStatusNotifierItem Support* extension. Without a tray, closing the window quits.
- To make closing quit, untick **Options → General → Run in background**; *Show tray icon* hides the icon.
- **Start findex at login** adds it to your session's autostart (it starts hidden in the tray).

## Theme and language

The ☀/☾ button switches between dark and light themes, and the choice is remembered. The language follows
the system; to override it, start with `--lang pt-BR` or set `FINDEX_LANG`.

## Command-line options

| Option | |
|---|---|
| `-s <search>` | start with this search |
| `--du [path]` | open the Disk usage tab, optionally at a folder |
| `-disk-usage FOLDER` | open the Disk usage tab at a folder or drive; a running findex shows it there, and while the index is still being built the tab waits for the folder (a message says when it is not indexed) |
| `-root <dir>` | index only this folder in-process (repeatable) |
| `-instance <name>` | connect to a named daemon instance |
| `--server <url>` | search a [findex server](HTTP-Server#searching-a-server-from-the-desktop-app) instead of the local index |
| `--theme dark\|light` | theme for this run |
| `--lang <tag>` | interface language (`en-US`, `pt-BR`) |
| `-startup` | start hidden in the tray |

## Supporting findex

findex is free. Occasionally, and never while you are typing, a small non-blocking panel offers a link
to donate. *Maybe later* hides it for a while, *I already donated* stops it, and typing closes it.

## Renaming many files at once

Select several results and press **F2** (or Edit → Rename). Type a pattern for the new names: `*` is the old name and
`#` a number (`###` gives 001, 002, …). The extension is kept unless your pattern has one. `Trip-###` turns
`IMG_4012.jpg`, `IMG_4013.jpg` into `Trip-001.jpg`, `Trip-002.jpg`. Nothing is renamed if two files would end up with
the same name or a name is already taken. **Edit → Undo Rename** puts the last rename back.

![bulk rename](images/bulk-rename.png)

## Thumbnail layouts

**View → Layout** switches the results between **Details** (the list, Ctrl+Shift+6) and a grid of
**Medium**, **Large** or **Extra Large Thumbnails** (Ctrl+Shift+3, 2, 1). PNG and JPEG images show a
preview; other files and folders show their icon. Thumbnails are made in the background as tiles
scroll into view, so the window stays responsive. Clicking, double-clicking, the context menu and the
keyboard work as in the list: Left and Right move one tile, Up and Down one row. The layout is
remembered.

![Large thumbnails](images/thumbnails.png)

## Startup index

In **Options → General → Startup index**, choose **File list** and enter the path to an EFU or CSV
file. The next launch uses an in-memory index of that list and follows changes to it. If the file is
temporarily unavailable, the results stay empty until it becomes available. The regular database is
kept for when you switch back to **Local database**.

## File List Editor

Use your file manager’s **Open With** menu to open an EFU in findex. It opens a separate File list
index for that file. Use **Options → General → Offer findex for opening EFU file lists** to control the
per-user registration. To open a list from a terminal, run `findex-gui --file-list ./archive.efu`.
The setup uses [Windows Open With registration](https://learn.microsoft.com/en-us/windows/win32/shell/how-to-include-an-application-on-the-open-with-dialog-box)
and [Linux desktop entry MIME associations](https://specifications.freedesktop.org/mime-apps/latest/associations).


Open **Tools → File List Editor…** and enter a path ending in `.efu` or `.csv`. An existing
file must contain a `Filename` header. A new file starts with the standard EFU headers.

- Add a path by typing it in **Path in the list** and choosing **Add**.
- Select an entry, edit its path and choose **Update Entry**. The size, dates, attributes and any
  additional columns stay with that entry.
- Choose **Remove Entry** to remove the selected entry. These changes apply only to the list.
- Choose **Save** to write the list. Use **Options → File lists** to add it to your index.

The editor supports UTF-8 file lists up to 64 MiB and 500,000 entries. It leaves a file alone if it detects that another
application changed it while the editor was open.


### Drives

Options → Drives lists mounted local filesystems on Linux. On Windows, the
NTFS drives and ReFS drives pages list the corresponding volumes. Select a
volume to override database inclusion, restrict indexing to a relative
directory, or change monitoring. Remove excludes the selected volume from
the database even when automatic inclusion is enabled. The NTFS page also
sets journal creation, size and allocation delta, and recent-change import
preferences. The indexer applies the settings on its next start.
