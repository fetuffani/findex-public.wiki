# Changelog

All notable changes to findex. *Unreleased* is on the main development branch and ships in the next build.

## Unreleased

## 0.4.1 - 2026-12-24

Published for Linux x86_64 only (`.tar.gz` and `.deb`); Windows stays on 0.3.1 until GitHub Actions builds it again.

### Added
- Machine-wide service (Linux): drives mounted by the desktop, such as `/run/media/you/DRIVE`, can be kept indexed on request (R261). New requests `Drives`, `TrackDrive`, `UntrackDrive` (protocol 7; protocols 4-6 still accepted). No password: the service checks that the path is exactly a mount point, local, readable by the person asking, not already indexed, within limits (`drives_per_person`, 32 in total), and others who cannot list the drive never see its names. Remembered by filesystem UUID in `drives.toml`; unlocked LUKS/BitLocker drives need the person's consent to save their names. `drives_on_request = false` turns it off.
- Rescans with the machine-wide service (R262): a rescan of everything asks for an administrator password (new polkit action `io.github.fetuffani.findex.rescan-all`); a drive you added can be rescanned without one, once a minute. The refusal text now says what to do.
- **Options → Indexes → Mounted drives** (R261): every drive you can read with its filesystem, size and state (indexed by the service, by findex itself, not indexed, offline, or cannot be indexed and why), with **Index**, **Stop** and **Rescan** buttons, and the switch **Index drives automatically when they are mounted** (on by default, USB drives included; a drive you stopped is not added again; encrypted drives always ask first). Without a service the list edits the built-in index's drive settings. All calls to the service run off the window's thread.

### Fixed
- Linux: a drive indexed by the findex service can be unmounted and ejected again. The change watcher kept a folder of the drive open all the time ("target is busy"); it now opens it only while it handles changes. A drive that is unmounted and mounted again is watched and compared again, however quick that was.
- A person who may not list a folder no longer sees it as an index root of the machine-wide service.
- The update dialog and `findex update` show the release notes as short plain text instead of raw Markdown (R259): the introduction, the downloads table and "Good to know" are left out, links keep only their text, and the text is cut on whole lines with "…". The dialog has a **Release notes** button that opens the full page.
- After the app updates the package, the window no longer falls back to its own indexer when the findex service restarts (R260): it keeps the results on screen, shows "Reconnecting to the findex service…" and waits for the service in the background (about 15 s, about 60 s around an update it started, also in the window it restarts), and only then indexes by itself. Starting while the service is starting (or right after an update) shows the window at once and connects in the background; without an installed service start-up is as before. The status bar's service requests no longer run on the window's thread, and a service that accepts the connection but never answers cannot stall the wait. The administrator mode ends and its results are cleared as soon as the connection is lost.

## 0.4.0 - 2026-12-23

Published for Linux x86_64 only (`.tar.gz` and `.deb`); Windows stays on 0.3.1 until GitHub Actions builds it again.

### Changed
- With the machine-wide service each person sees only the names they may list (R252): search results, counts, totals, sorting, selection, exports, duplicates, recent changes, content search, statistics and the live indexing counters are limited to folders you can enter and list (groups and ACLs included); the name of a folder you cannot enter still appears, with its total size and nothing counted inside. The service keeps one cached set of visible folders per account, so searches stay as fast; `chmod`, ownership and ACL changes are noticed through the folder watcher, and everything is re-checked at least every 30 seconds. Properties that need the service to read files as root are not available to ordinary users through it. Protocol 6.
- Linux, machine-wide service: **View → Show files of all users…** shows everybody's names for that window after an administrator password (polkit action `io.github.fetuffani.findex.see-all`, never remembered). A red bar shows the mode; it ends when turned off, when the window or connection closes, or after 15 minutes without a search, and the results are replaced at every change. It never applies to other windows, the command line or the HTTP and ETP/FTP servers, and the service logs who turned it on and off. Disk usage opens every folder in this mode, and nothing seen that way is kept in the person's growth history. Not offered on Windows yet.
- Windows: the findex service can only be installed from a folder that ordinary users cannot change (R255), as on Linux. The program and every folder above it must be owned and changeable only by SYSTEM, Administrators and TrustedInstaller (a drive root that lets users create folders does not matter); when this cannot be read the service is refused. The checkbox is disabled with an explanation, and the elevated installer checks again itself.

### Added
- Windows `.msi` installer (R256), **written but never built or run on Windows**: per machine into Program Files, Start menu
  shortcut, optional desktop shortcut and optional findex service, upgrade over older versions (older ones refused),
  uninstall that keeps settings and index; `findex-<version>-windows-x86_64.msi` and `-windows-arm64.msi` will be built
  by GitHub Actions and listed in `SHA256SUMS`. Copies installed from it update from the app: the new `.msi` is
  downloaded and verified, then installed after the UAC prompt by the installed `findexd --install-package`. The NSIS
  installer is retired; winget manifests use the `.msi`.
- `findexd --install-service` moves an existing Windows service to the program that runs it (for example one made earlier
  from a `.zip` folder), and `findexd --stop-service` stops it for the installer.

### Fixed
- Closing the window or quitting while findex is indexing no longer freezes it (R251): the window and tray icon disappear at once and every long job (folder scan, watcher set-up, content extraction and scheduling, disk-usage history, waiting for extractor processes) is cancelled through one shared token. The process ends within about a second in normal cases; `findexd` reacts to SIGTERM and to a service stop the same way. A cancelled scan never replaces a good saved index with a partial one (the saved index is left as it was; a cancelled first scan is saved as partial and resumed), saves stay atomic and a save in progress finishes, settings are always saved, a cancelled job is not reported as an error, and the next start gives complete results.

- A click on a menu entry was lost when a file changed on disk while the menu was open: the menu closed and nothing happened. The menu bar and the right-click menus no longer depend on the results list.

## 0.3.2 - 2026-12-23

Published for Linux x86_64 only (`.tar.gz` and `.deb`); Windows stays on 0.3.1 until GitHub Actions builds it again.

### Changed
- The findex entries in the Nemo menu use the one-colour icon, like the tray.

### Added
- Copies installed from the `.deb` or `.rpm` update from the app (R250): Help → Check for Updates, the startup offer and `findex update` download the package with `SHA256SUMS` and its signature, check them, ask for the administrator password (pkexec; sudo in a terminal) and install it with apt (dpkg as a fallback), dnf or zypper. The administrator part, `findexd --install-package DIR`, trusts nothing it is given: it must run as root from a root-owned folder, copies the three files into a root-only folder (no symbolic links, size limits) and verifies the signature with the keys built in, the checksum, the file name, the package's own name, architecture and version (strictly newer than the installed one) on the copies, with a cleaned environment and no way to change keys or URLs. Failures (password closed or refused, no pkexec, offline, verification, busy package system, package manager error, unsupported distribution) change nothing and offer the downloads page. After an install findex offers to restart itself and restarts `findexd`. A polkit policy gives the password window a clear message. Coming from 0.3.1 or older, install the new package by hand once.
- `findex-pkg` crate (signature and checksum checks, package metadata for `.deb` and `.rpm`, the administrator helper) and `scripts/test-package-update.sh` (end-to-end test in Debian, Ubuntu and Fedora containers with throwaway keys).

### Fixed
- Disk usage and `findex du` work with the machine-wide service again (R253). The service now prepares, for each person, a copy of the index with only the folders that person may list, checked with their own permissions (groups and ACLs included); a folder they may not list shows by name with its total size, closed, with no contents, no counts and no way in, and one grey block in the treemap. Reports leave closed folders out while the disk total includes them. Growth history of the service is kept in the person's own data folder. Protocol 5 (`ReducedIndex`); an older service gets a clear "update the service" message. Options → Indexes says when the saved options do not affect the machine-wide service.

## 0.3.1 - 2026-12-23

### Added
- Status bar feedback (R238): toggling Match case, Whole word, Match path, Diacritics or Regular expressions (shortcut or menu) says the new state ("Regular expressions: on"); changing the filter or sort order says so too ("Filter: Pictures", "Sort: Size, descending"). The message stays for several seconds and is not replaced by the search refresh.
- Options → General → Tray icon style (R240): Color, Automatic monochrome, White or Black. The monochrome glyph is the folder with the magnifier cut out of the app icon, one colour on a transparent background. On Linux, Automatic installs `findex-symbolic.svg` in the icon theme so the panel recolours it; on Windows it follows the taskbar's light/dark theme. Applied at once.
- While the very first index is being built the status bar says results may be incomplete (R241).

### Changed
- The "+" new-tab button sits right after the last search tab and stays visible at the right end when the tabs scroll (R239).
- The first filter is called "All files" instead of "Everything" (R245); saved filters keep working.
- Check for updates on startup is on by default and runs at most once every 24 hours; an "off" from 0.3.0 or older is not treated as a choice, so existing users get the new default, and turning it off again is respected (R243). It never runs for sessions started with `-root` or `--file-list`.
- Nemo: "Search with findex" and "Show disk usage" actions on a folder and on the empty area of a folder, with the folder option in Options → General (R227). Nautilus and Dolphin get "Show disk usage" too (R229).
- Windows: the folder commands are also offered on drives, and a drive root such as `C:\` is passed correctly (R228).
- `findex-gui -disk-usage FOLDER` opens the Disk usage tab at a folder or drive, in a running findex too, waiting for an index that is still being built and saying when the folder is not indexed (R229).

### Fixed
- Start menu, desktop, autostart and link entries name the icon file by its full path and findex rewrites entries made by older versions at startup; Windows shortcuts use the findex icon (R244).
- The findex service checkbox always shows the real state after a failure, a cancelled password prompt or success, and is disabled with an explanation when findex is not installed in an administrators-only folder (R242).
- Packaged installs never update themselves (R222): a `findex.managed` file next to the programs names the channel (deb, rpm, aur, homebrew, chocolatey, winget, msstore, snap). `findex update` and Help → Check for Updates still say when a newer version exists, but show how to update through that channel instead of downloading; unknown channel names get a generic text. The updater itself refuses to install (`UpdateError::Managed`).
- The updater trusts a list of release public keys (R236): a release is accepted when its signature verifies with any of them, so a backup key kept offline can take over without anyone updating by hand. An empty list never accepts a release. docs/CODE-SIGNING.md explains how to create, store and use the backup key.
- Pre-releases are offered only when you ask (R247): Help → Check for Updates offers the newest normal release first and mentions a newer pre-release; when only a pre-release is newer it asks whether to install it anyway. The check on startup and `findex update` stay on normal releases (the CLI prints one line when only a pre-release is newer; `findex update -prerelease` installs it).
- Prepared, not yet published: AUR, Homebrew cask, Chocolatey package, Windows installer (NSIS, per user by default) and winget manifests, built by `scripts/build-packages.sh` (R224, R232, R233); a signed apt repository tree (`scripts/build-apt-repo.sh`).
- `.deb` and `.rpm` packages (`findex-search`, amd64/x86_64 and arm64/aarch64) are built from the Linux archives by `scripts/build-linux-packages.sh`, listed in the signed `SHA256SUMS` and published with each release (R223). They are not signed with an OpenPGP key; install with `sudo apt install ./file.deb` or `sudo dnf install ./file.rpm` (see the Installation wiki page). The programs live in `/usr/lib/findex-search`, linked from `/usr/bin`, with menu entry, icon, man page and an optional systemd user unit. Their update message points to the downloads page.

## 0.3.0 - 2026-12-22

### Added
- An update whose signature cannot be verified is refused with a clear message and a button to the official page that explains what to do.
- Brand (R220): the new findex icon in the window, tray, Windows executable (icon and version information in `findex-gui.exe`) and, on Linux, in the icon theme (`~/.local/share/icons/hicolor/scalable/apps/findex.svg`, written whenever findex writes a desktop entry); the window uses the same app id as its desktop entry. Help → About is now a centred dialog with the logo (dark or light to match the theme), the version, platform, build, index mode, indexed objects, data folder and licence, a "Copy details" button for bug reports (the home folder is replaced by `~`), Check for Updates, Donate, Website and Release notes. Help → Donate lists GitHub Sponsors, Patreon, Stripe, PayPal and Bitcoin ("Coming soon" until each account exists) and the donation page; the automatic donation reminder stays off while no method is configured.
- Down arrow in the search box moves to the result list in every "Result list focus" mode (it keeps the focused row if there is one); Up still wraps to the last result only in "Wrap through the search box" (R218).
- The Disk usage list behaves like the result list: double-click and Enter open files (folders are entered), the same right-click menu (including the Options → Context menu entries and Properties), Ctrl/Shift click selection, Home/End/PageUp/PageDown and Shift+arrows, Ctrl+A, Delete / Shift+Delete, F2, Ctrl+C/X/V. After a delete or rename the list and folder totals update at once and the index snapshot reloads shortly after. Dragging files out of the list is not available (R219).
- Filter completion while typing (R217): a popup under the search box offers functions, macros and modifiers for the word being typed (`d` → `dm:`, `dc:`, `da:`, `doc:`...) and, after a function, its valid values (`dm:` → `today`, `lastweek`, `2025-02`...; `size:` → `tiny`, `>1mb`; `ext:`; `attrib:`; `sort:`; `type:`), each with a short description. Up/Down choose, Tab accepts (Enter too once you moved into the list), Esc closes, a click accepts; it never takes focus from the search box. Turn it off in Options → Search "Suggest search functions while typing". Search history suggestions show when the word is not a function.
- Windows: NTFS volumes with "Enable USN journal" are followed through their change journal instead of folder watching, and changes made while findex was closed are replayed at the next start (seconds, no rescan) when the saved journal position is still in range; otherwise that drive is scanned again. The position is saved beside the index (`<index>.usn`). Falls back to the folder watcher without administrator rights. "Include USN journal in recent changes" is honoured (R54).
- Search tabs have a × close button (active tab and on hover; hidden when only one tab is open) and a right-click Close Tab / Close Other Tabs menu. Disk usage can hide its treemap (toolbar button, View menu; saved as `du_map`), so only the list is computed and shown.
- ETP client: Connect to Server and the Remote server startup index accept `etp://host:port` (findex's ETP/FTP server, not Everything's), and a Link type (`\\\\server\\C`, `ftp://host`, `/mnt/server`) turns remote result paths into openable and copyable ones.
- Size, folder size and attributes are optional index columns (`index_size`, `index_folder_size`, `index_attributes`, on by default, Options → Indexes): a column that is off uses no memory, no index-file bytes and no delta space, and `size:` / `attrib:` report "not indexed". Older index files still load (R197).
- Linux: when findex runs as root (the machine service), changes are watched with fanotify filesystem marks instead of one inotify watch per folder (no watch limit, far less memory on huge trees); it falls back to inotify when not permitted.
- Small change batches publish a snapshot made of the shared base plus a small delta instead of rebuilding the whole index: one changed file now costs well under a millisecond at 1 million entries instead of a full rebuild, with identical search results and order (R17).
- The indexer drops its mutable tree while idle and rebuilds it from the published snapshot when changes arrive, cutting idle memory from about 153 to 102 bytes per entry at 4 million entries (R214).
- Small change batches no longer rebuild the writer tree: while the indexer is idle-dropped, the sparse writer loads only the folders a batch touches and publishes the delta, so the peak memory while changes arrive stays near the idle figure instead of +56 bytes per entry (R214).
- Options → Results: "Clear selection on search" (on by default; off keeps the selected items that are still in the new results and the focused row) and load priority for icons, thumbnails and extended file information; Options → Colors: the Inactive selected (highlighted) state and a font style (default, normal, bold, italic, bold italic) for every item state.
- Open independent search windows in one process with Ctrl+N, tray activation, second launches or a configurable global hotkey; assign several shortcuts per command in Options → Keyboard.
- Options → ETP/FTP server runs a read-only passive FTP listener with indexed QUERY searches, authenticated downloads and bounded command logging.
- Drives settings list local volumes, with separate NTFS and ReFS pages on Windows, individual inclusion, directory prefixes, monitoring and NTFS journal configuration.
- Options → Indexes supports per-user database filenames and optional compressed index files, with automatic format detection on load.
- Options → Folders configures monitoring, daily or hourly rescans, event buffer size and overflow recovery per folder, with global defaults.
- Machine-wide findex indexing service (systemd or Windows Service Control Manager), managed from Options → General or findexd service commands.
- Graceful daemon shutdown via IPC and `findex daemon-stop`; the updater saves the index before replacing binaries on Windows and Linux, with signal fallback for older daemons.
- HTTPS for the HTTP server (rustls): `tls_cert`/`tls_key` or `tls_self_signed`, `--tls-*` flags, Options → HTTP
  server fields; the desktop client connects to `https://` servers (`FINDEX_SERVER_CA` trusts a self-signed one).
- Updates verify a minisign signature of `SHA256SUMS` (key embedded in the build, set up by the maintainer) and restart a running `findexd` safely, rolling back if the new daemon does not start.
- Desktop menus show localized command hints on activation and grey out unavailable search, selection, undo, and transfer commands.
- Open multiple independent search tabs, restore them at startup, and use the optional Filters and Bookmarks sidebar.
- Options → Colors edits Highlighted, Current sort (and highlighted), Selected (highlighted) and Inactive selected
  colours with a palette picker, live samples and validation of hex input.
- Options → Apply is enabled only while a setting differs from the saved state.
- Search formulas (`size:>(10mb+512kb)`, `width:>$height:*3/2`) and per-file `$name:` substitution in text terms (`stem:$parent-name:`).
- Search Chinese names by pinyin with mixed, initials-only and full-syllable modifiers, including polyphonic characters.
- Linux folder integration adds Search with findex to Nautilus scripts and Dolphin service menus.
- HTTP server options support bounded request logging and custom static pages with a default page.
- `findex du -snapshot` exports file sizes to CSV, and `findex du -compare FILE` reports path and size changes.
- Local indexers record large-directory sizes daily. `findex du -growth 1|7|30` reports directory growth.
- `findex du -packages` reports Linux package ownership and files without an owner in system folders.
- The desktop Disk usage tab includes scan comparison, snapshot export, growth and Linux package reports.
- Options → Context menu supports Shift-only entries and replacement commands for built-in actions,
  including separate file and folder Open settings and Explore actions. Right-click selects the target result.
- **Copy to Folder…** and **Move to Folder…** can browse for a destination.
- File transfers show progress and can be stopped. Destination conflicts offer Keep Both or Skip,
  and Edit → Undo Copy or Move reverses completed transfers.
- View → Window Size → Auto-fit resizes for the current results. Hold Ctrl while scrolling over results to zoom the list.
- View → On Top keeps the window above others always or during searches you submit.
- Options → View controls alternate row colours, hover highlighting, and underlined search terms in results.
- Options → Results adds quoted paths, filename-only rename selection, Path-column double-click, close after open,
  and controls for the initial sort direction and keyboard focus.
- Options → Exclude edits excluded folders, file patterns, and hidden and system attribute filters.
- Options → Results can scroll the list while you drag past an edge.
- Options → Indexes can browse for the database folder and keep the current filename.
- **Options → Folders** edits indexed folders and starts a rescan of a selected folder or the whole index.
- Desktop searches over HTTP show server-side file properties in the visible result columns.
- Open EFU lists from the desktop with the findex file handler or run `findex-gui --file-list PATH`.
  The handler appears under Open With. Use Options → General to turn it off.
- Choose File list as the startup index to open an EFU or CSV list without scanning local drives.
  The desktop app follows changes to the selected list.
- Open or create EFU and CSV lists with Tools → File List Editor. Add, rename or remove listed paths while
  preserving the other CSV columns. The editor warns before discarding changes and detects edits on disk.
- Add the File Properties submenu with Kind, Perceived Type, Content Type, Rating, Category and Last Author.
  Choose other Windows properties by canonical name. The same fields work in searches and sort orders.
- Add a Full Path column and a distinct Type order based on Windows file associations or localized
  extension labels. Use `type-name:` to search those labels.
- Show and sort Width, Height, Date Taken, Camera Maker, Camera Model, Album Artist, MD5 and SHA-1.
  CRC-32 and SHA-256 also support sorting. Automatic hashing skips files larger than 1 GiB.
- View, filter and sort Windows version information on both platforms. File Version and Product Version
  sort numeric components in order. The new columns also include Product Name, Original Filename and
  Internal Name. Company, Copyright, Description and Comment now include version resources.
- Search and sort by document title, authors, company, copyright, description, page count, word count,
  subject and keywords. Embedded metadata is available even with background content indexing turned off.
- A Documents submenu under View → Columns, horizontal scrolling for wide result tables, and asynchronous
  reads of visible property cells. Changing columns preserves the search and selection.
- Show, filter and sort Windows and EFU attributes including archive, temporary, sparse, compressed, offline,
  not content indexed and encrypted. Exclude a flag with `attrib:-h`. Background content indexing skips
  offline files, file list entries and items marked as not content indexed.
- Date Recently Changed tracks when findex observed changes. Search with `rc:today` or `date-recently-changed:lastweek`.
- File List Filename and File List Full Path identify the source EFU even when several lists contain the same path.
  All three columns support sorting, CLI output, and HTTP searches.
- Sortable audio columns for bitrate, sample rate, channels, year, genre, track and comment. Search audio comments with `comment:`.
- Options → Context menu: hide right-click entries and add your own commands.
- Options → Colors: custom colours for the result list, per theme.
- Options → HTTP server: the desktop app runs the web server itself; Apply starts or stops it and shows its address.
- View → Columns: Extension, Type, Attributes, Date created, Date accessed, Files, Folders, Run Count, Date Run, Size on Disk, Dimensions, Length, Title, Artist, Album, CRC-32, SHA-256 and Owner columns.
- Search allocated file size with `size-on-disk:` and owner names with `owner:`.
- Sort by Size on Disk and Owner (click the column header; `sort=sizeondisk|owner` over HTTP).
- Thumbnail layouts: View → Layout → Extra Large / Large / Medium Thumbnails or Details (Ctrl+Shift+1/2/3/6).
- Search a findex server from the desktop app: Tools → Connect to Server…, or start connected (Options → General → Startup index, `--server`).
- Drives that are plugged in are indexed automatically and unplugged ones leave the index (Options → Indexes → Drives).
- Bulk rename: F2 on several results renames them with a pattern (`*` old name, `#` counter); Edit → Undo Rename.
- Scheduled full rescans: every day at a set time or every N hours (Options → Indexes).
- `soundex:` search modifier: find names with words that sound like the term.
- Windows: Tools → Run as Administrator restarts findex elevated (enables the fast NTFS index).
- Tools → Save Results as File List… writes the current results as an EFU file list.
- Windows: NTFS drives are indexed straight from the Master File Table when findex runs as administrator (much faster first index); otherwise folders are walked as before.
- File lists: index Everything-format `.efu` lists (e.g. offline backup disks) alongside your drives (Options → File lists).
- If the indexer service stops, the app reconnects or takes over indexing itself instead of failing with
  "the pipe is being closed (os error 232)". Unexpected errors are written to `crash.log` in the data folder.
- Search works during the first scan: partial results appear every few seconds.
- Closing the app during a scan is immediate and keeps what was scanned; the next start reloads it.
- Live indexing progress in the status bar: files and data indexed so far, refreshed twice a second.
- Optional creation and access dates in the index (`index_created`, `index_accessed`): `dc:`, `da:`
  and sorting by date created or accessed.
- Options → Indexes: index date created/accessed, database location (`index_file`), Force rebuild.
- Fast sort switches for size and date modified (Options → Indexes) to save memory on very large drives.
- Rename (F2) and permanent delete (Shift+Delete, with confirmation).
- Multi-selection: Ctrl/Shift+click, Shift+arrows, Select All (Ctrl+A), Invert Selection; open, copy,
  trash and delete act on every selected row.
- Preview pane (View → Preview, Alt+P): pictures, text, document text and folder contents.
- Advanced Search dialog that writes the equivalent query into the search box.
- Bookmarks (Ctrl+D, Organize with Ctrl+Shift+B) and custom filters (Search → Add to Filters,
  Organize with Ctrl+Shift+F).
- Search history with suggestions (off by default; Options → History).
- Edit → Advanced: copy results as CSV or as an EFU file list, open a terminal, Properties (Alt+Enter).
- PDF text in content search.
- Run history: files opened from findex are counted; search them with `runcount:` and `daterun:`.
- Cut, Copy and Paste of files (Ctrl+X/C/V) through the system clipboard; sort by extension and attributes.
- Copy to Folder / Move to Folder, tooltips, and portable mode (`findex.portable` next to the program).
- `findex://search?q=...` links, and a second launch reuses the running window (`--toggle` shows/hides it).
- Global hotkeys to show or toggle the window (Options → Keyboard).
- Start menu / desktop shortcuts and "Search with findex" on folders (Options → General); `-path FOLDER`.
- Options → Keyboard: change any menu shortcut.
- View → Zoom (Ctrl++, Ctrl+-, Ctrl+0), View → Window Size, and a result list font setting.
- Property search: image width/height/dimensions, EXIF date taken and camera, audio title/artist/album/
  genre/track/year/length/bitrate/sample rate/channels, file hashes (md5, sha1, sha256, crc32).
- Options: Home page (startup search, filter, sort and match toggles), size format, status bar contents,
  single-click open, search box behaviour, and Everything's syntax switches (literal AND/OR/NOT, round
  bracket grouping, environment variables, slash replacement).

### Changed
- findex is now freeware: free for everyone, including companies, but it may not be modified or sold. Earlier versions stay under MIT or Apache-2.0.
- Fetch large selections in the background for file actions and selection size totals.
- IPC protocol 3: the app, CLI and server must match the running findex service version; a mismatch says to restart or update it.
- Memory use cut by about a third (≈190 instead of ≈300 bytes per file) and the index file by about 40% on Windows.
- Disk usage is computed in the background: the window no longer freezes while a whole drive loads.
- Indexing runs at background CPU and disk priority on half the cores, so the system stays responsive.
- As in Everything, `( )` and the words AND/OR/NOT are ordinary text unless enabled in Options → Search,
  so `Copy (2)` finds "Copy (2).txt".
- Ctrl+C in the results now copies the files, as in Everything; Ctrl+Shift+C copies the full path.
- Reduced snapshot memory by sharing change times and storing depth and folded paths per folder. A four-million-entry
  synthetic index used 152.6 bytes per entry in RAM, down from 162.4, with the content-key table loaded.
- Release the previous search when its row readers have finished. Frequent index changes no longer
  leave obsolete snapshots cached after the desktop has replaced their results.

### Fixed
- The status bar counts every selected object once: selecting a folder together with files inside it no longer adds their size twice.
- A connection to the indexer cut inside a message header is reported as an error instead of a normal close.
- Folders added after a first run (or after an older or empty saved index) now show their files while the scan is still running, and a restart or Force update no longer leaves 0 results until the whole scan ends; a rescan of folders that are already indexed still keeps the old complete index visible until it finishes.
- Network and FUSE mounts below an indexed folder (nfs, cifs, 9p, fuse.*, desktop portals, gvfs) are skipped by default and can no longer stall the scan (`exclude_network_mounts`, Options → Exclude); a mount you add as a folder is still indexed. The scanner uses at least four reader threads.
- A folder written with a trailing slash ("/home/me/") is stored and shown without it, and its folder settings, volume matching and exclusions apply either way.
- The background scan runs at nice 10 instead of 19, so it no longer crawls on a busy desktop; the scan now logs its roots, skipped mounts and partial publishes.
- With `index_size = false` the Size column is blank for files (was "0 B"); CLI/CSV/EFU print an empty size and JSON `null`, status totals ignore unknown sizes.
- Every Options page scrolls vertically when taller than the dialog, so General and the others are no longer clipped at the default size or in small windows.
- Keep the visible result rows on screen while the index refreshes. If the results stay the same,
  the desktop keeps the selection and displayed search time. Automatic refresh reuses the submitted query.
- Disk usage: the analyzed folder can be changed (drop-down of indexed roots, editable path box); previously it always started at the first root.
- Content indexing under constant system load now still makes progress (at least one document every
  30 seconds) instead of waiting indefinitely.
- Status bar messages no longer leave the status bar stale after they expire.

## 0.2.1

### Fixed
- Linux: content indexing could stay paused forever. Everyday CPU pressure (5–15% on small machines)
  tripped the 5% auto-throttle; CPU pressure now pauses only above 50% (I/O keeps 5%).
- An end-to-end test now runs the shipped daemon with its built-in extractor and default throttle.

### Added
- View → Filters shows or hides the quick filter bar.

## 0.2.0

### Added
- **Single app**: `findex-gui` no longer needs `findexd`. Without a running daemon it indexes in-process,
  keeps the index on disk, and serves the CLI and HTTP server over the usual socket. `findexd` stays
  available for always-on/headless use.
- **System tray**: closing the window keeps findex running in the tray (Windows notification area, Linux
  StatusNotifierItem). `findex-gui -startup` starts hidden.
- **Menu bar** in the style of Everything: File, Edit, View, Search, Tools, Help, with shortcuts
  (Ctrl+I/B/U/M/R search toggles, F5, F1, Ctrl+P, Ctrl+W, Ctrl+Q) and a right-click menu on results.
- **Options dialog** (Ctrl+P): language (applies live), start at login, check for updates on startup,
  run in background, tray icon, search as you type, operator precedence, junk filter, size units,
  folders first, hide results for an empty search, alternate row colours.
- **Updates**: `findex update [-check] [-prerelease]` and Help → Check for Updates. Archives are verified
  against `SHA256SUMS`; replaced programs are kept as `*.old` and restored if anything fails.
- ARM64 builds for Linux and Windows.

### Changed
- Release archives no longer include `findex-extract`: every findex program can act as its own
  sandboxed extractor worker.
- The terminal disk-usage view is fully translated.
- Dependencies upgraded to their current major versions (SQLite bindings, file watcher, XML parser,
  encoding detection, Windows API bindings, …).

### Security
- `zip` 2.6 → 9.7 (Dependabot alerts: path cloaking, symlink DoS, AES HMAC bypass).

## 0.1.0

First test build: instant name search with the Everything query language, content search, disk usage
(GUI and terminal), CLI, HTTP server, English and Brazilian Portuguese.
