# What findex can do

A tour by task. Every line links to the details. For each setting, see [Options](Options); for each menu entry, see [Menus and shortcuts](Menus).

## Find files

| I want to… | How |
|---|---|
| find a name | Type part of it; `report 2026` needs both words. [Search syntax](Search-Syntax) |
| limit by type | The chips under the search box, or `ext:pdf`, `pic:`, `video:`, `doc:` |
| limit by date or size | `dm:lastweek`, `dm:2025-02`, `size:>1gb` |
| photos from February 2025 | `pic: date-taken:2025-02` by the camera's date, or `pic: dm:2025-02` by the file's |
| search one folder | `parent:~/Downloads` (that folder only), `ancestor:~/Projects` (everything below it) |
| find text inside documents | `content:"quarterly report"`, after [choosing the folders](Content-Search) |
| find duplicates | `dupe:` for equal names. [Functions](Search-Syntax#functions) |
| find empty folders | `folder: empty:` |
| find by music, photo or document data | [File properties](Search-Syntax#file-properties): artist, camera, page count and more |
| search without learning the syntax | **Search → Advanced Search…** |
| let findex complete what I type | Suggestions appear while you type; arrow keys and Enter choose. **Down** goes to the results |
| use regular expressions | Ctrl+R, or `regex:` |
| see files that findex hides | `junk:` shows caches, temporary files, logs and the trash |

## Work with the results

| I want to… | How |
|---|---|
| open a file, or its folder | Enter; Ctrl+Enter |
| copy, move, paste files | Ctrl+C, Ctrl+X, Ctrl+V; **Edit → Copy to Folder…**, **Move to Folder…** |
| copy the path as text | Ctrl+Shift+C |
| rename many files at once | Select them and press F2. [Patterns](Desktop-App#renaming-many-files-at-once) |
| undo a rename, copy or move | **Edit → Undo Rename**, **Undo Copy or Move** |
| see a file without opening it | Alt+P opens the [preview](Desktop-App#menus-and-shortcuts) |
| see pictures as thumbnails | Ctrl+Shift+1, 2 or 3; Ctrl+Shift+6 goes back to the list |
| show more columns | **View → Columns**: owner, hashes, photo, music and document data |
| export the results | **Tools → Save Results as File List…**, **Edit → Advanced → Copy as CSV**, or `findex -csv` |
| add my own right-click commands | **Options → Context menu**. [Examples](Desktop-App#right-click-menu) |

## Keep searches at hand

| I want to… | How |
|---|---|
| several searches open | Ctrl+T for a tab, Ctrl+N for a window |
| save a search | Ctrl+D makes a bookmark; **Search → Add to Filters…** makes a chip |
| see earlier searches | **Options → History → Enable search history** (off by default) |
| find what I open most | `runcount:>=5`, or `daterun:today` |
| call findex from anywhere | A **(Global)** shortcut in **Options → Keyboard**, or `findex-gui --toggle` |

## See what fills the disk

| I want to… | How |
|---|---|
| a map of the space | The **Disk usage** tab. [Disk usage](Disk-Usage) |
| start from a folder in the file manager | **Options → General → "Search with findex" on folders** adds **Search with findex** and **Show disk usage** to its right-click menu |
| know what grew | **Disk usage → Growth**: 1, 7 or 30 days |
| compare two moments | **Disk usage → Compare scans** |
| find what can be cleaned | `findex du -junk` |
| see which package owns the space (Linux) | **Disk usage → Packages** |

## Choose what is indexed

| I want to… | How |
|---|---|
| index a USB or encrypted drive | [Drives](Drives). **Encrypted drives need your permission once** |
| index other folders | **Options → Folders** (the app's own index) or [config.toml](Configuration) (the service) |
| leave folders or files out | **Options → Exclude** |
| search files of a disk that is not connected | [File lists](Desktop-App#file-list-editor) (EFU, the format Everything uses) |
| read everything again | **Options → Indexes → Force rebuild** |

## Several people, several computers

| I want to… | How |
|---|---|
| index even when no window is open | The [findex service](Daemon#machine-wide-service-r166) |
| know who sees what | With the service, each person finds only what they may open. [Details](Daemon#machine-wide-service-r166) |
| see everybody's files as an administrator (Linux) | **View → Show files of all users…** asks for the password; a red bar shows it is on |
| search from a phone or browser | The [HTTP server](HTTP-Server) |
| search another computer from the app | **Tools → Connect to Server…** |
| use the terminal or scripts | [`findex`](Command-Line), with JSON and CSV |

## Keep it up to date

**Help → Check for Updates…** downloads the new version, checks its signature and installs it, also for the `.deb` package. [Updating](Updating)
