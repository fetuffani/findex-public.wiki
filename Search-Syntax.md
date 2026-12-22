# Search syntax

findex follows the *Everything* search syntax. Searches match **file and folder names** by default, are
**case-insensitive** and ignore accents unless you ask otherwise. Invalid syntax never fails: anything
that can't be parsed is searched as plain text.

## Operators

| Syntax | Meaning | Example |
|---|---|---|
| `a b` | AND (both) | `invoice 2026` |
| `a \| b` | OR | `*.jpg \| *.png` |
| `!a` | NOT | `report !draft` |
| `< >` | grouping | `<jpg \| png> !thumb` |
| `"a b"` | exact phrase, including spaces | `"my file"` |
| `AND` `OR` `NOT` | word forms (only with *Allow literal operators*) | `photo OR video` |
| `( )` | grouping (only with *Allow round bracket parentheses*) | `(jpg \| png) !thumb` |

By default `|` binds tighter than space: `a b | c` means `a AND (b OR c)`, as in Everything.

As in Everything, round brackets and the words AND/OR/NOT are ordinary text unless you enable them in
Options → Search, so `Copy (2)` finds "Copy (2).txt". The same page can expand environment variables
(`%USERPROFILE%`, `$HOME`, `${HOME}`) and turn `/` into `\` before searching.

## Wildcards

| | |
|---|---|
| `*` | any characters (not `/` or `\` when matching paths) |
| `?` | one character |
| `**` | any characters including path separators |

With wildcards the **whole name** must match: `*.txt` matches `notes.txt`, `rep*` matches names starting with
`rep`. `*.ext` is optimized to an extension lookup.

## Completion while typing

The search box suggests functions, macros and modifiers for the word you are typing (`d` offers `dm:`, `dc:`,
`da:`, `doc:`...) and, right after a function, its values: `dm:` offers `today`, `lastweek`, `2025-02`...,
`size:` offers `tiny`, `>1mb`..., `ext:`, `attrib:`, `sort:` and `type:` offer their own. Up/Down choose, Tab
accepts (Enter too once you moved with Up/Down), Esc closes, a click accepts. Turn it off in Options → Search.

## Modifiers

Put before a term, e.g. `case:Readme`, or group them: `case:ww:Main`.

| Modifier | Effect |
|---|---|
| `case:` / `nocase:` | match case |
| `ww:` (`wholeword:`) | whole words only |
| `path:` / `nopath:` | match against the full path instead of the name |
| `file:` / `folder:` | only files / only folders |
| `diacritics:` | `é` no longer matches `e` |
| `regex:` | the term is a regular expression |
| `prefix:` (`startwith:`) | name starts with |
| `suffix:` (`endwith:`) | name ends with |
| `whole:` | entire name equals |
| `wildcards:` / `nowildcards:` | force wildcard interpretation on/off |
| `pinyin:`, `pinyin-jian:`, `pinyin-quan:` | find Chinese names using mixed pinyin, initials, or full syllables (e.g. `pinyin:chongqing`; `pinyin-jian:zg` finds 中国); leading/trailing `*` supported |
| `soundex:` | a word of the name sounds like the term (English Soundex): `soundex:smith` finds Smyth and Schmidt |

A term containing `/` or `\` automatically matches the path (`src/main`).

## Functions

`function:value`. Most accept comparisons and ranges (see [Values](#values)).

| Function | Matches | Example |
|---|---|---|
| `ext:` | extension(s), `;`-separated | `ext:jpg;png;heic` |
| `size:` | size (folders: total size of contents) | `size:>500mb` |
| `dm:` `datemodified:` | modified date | `dm:lastweek` |
| `dc:` `datecreated:` | created date | `dc:2025` |
| `rc:` `date-recently-changed:` | time findex detected a change | `rc:last2days` |
| `filelist-filename:` | name of the source EFU | `filelist-filename:backup.efu` |
| `filelist-full-path:` | path of the source EFU | `filelist-full-path:/archives/` |
| `name:` `stem:` | name / name without extension | `stem:report` |
| `fullpath:` `path:` | full path contains | `path:projects/web` |
| `parent:` `infolder:` | direct children of a folder | `parent:~/Downloads` |
| `nosubfolders:` | same as parent: | |
| `ancestor:` | anywhere below a folder | `ancestor:/srv ext:log` |
| `root:` | top-level entries | |
| `depth:` `parentcount:` | folder depth | `depth:<=2` |
| `len:` `namelength:` | name length | `len:>100` |
| `fullpathlength:` | full path length | `fullpathlength:>255` |
| `empty:` | empty folders / zero-byte files | `folder: empty:` |
| `childcount:` `childfilecount:` `childfoldercount:` | direct children | `childcount:>1000` |
| `descendantcount:` … | everything below | |
| `attrib:` `attr:` `attributes:` | [attribute letters](#attribute-letters) | `attrib:a-h` |
| `type:` | `file`, `folder` or a type label | `type:folder` |
| `type-name:` | display name of the type, even for a file list entry | `type-name:*pdf*` |
| `full-path:` | path including the filename | `full-path:archive/report` |
| `dupe:` | names that occur more than once | `dupe: ext:jpg` |
| `distinct:` / `unique:` | one per name / names that occur exactly once | |
| `junk:` | system junk, optionally by category | `junk:caches` |
| `content:` | text inside documents ([Content search](Content-Search)) | `content:"net revenue"` |

The initial scan establishes a baseline. `rc:` finds the most recent 65,536 changed entries still in the
index. A rescan detects files added or edited while findex was closed. Their date is when the change
was detected. Use `dm:` for the modification time stored by the filesystem.

Use `file: filelist-filename:` to show only files from lists or `!filelist-filename:` to exclude all list
entries. Both source filters accept wildcards.

### Attribute letters

Combine letters to require several attributes. Prefix a letter with `-` to exclude it. For example,
`attrib:a-h` selects entries marked for archiving that are not hidden.

| Letter | Attribute | Letter | Attribute |
|---|---|---|---|
| R | Read-only | A | Archive |
| H | Hidden | S | System |
| D | Directory | L | Reparse point or symbolic link |
| T | Temporary | P | Sparse |
| C | Compressed | O | Offline |
| I | Not content indexed | E | Encrypted |
| N | No other supported attributes | | |

The [attribute letters](https://www.voidtools.com/en-uk/support/everything/command_line_interface/) map
to [Windows file attributes](https://learn.microsoft.com/en-us/windows/win32/fileio/file-attribute-constants).
EFU lists carry these flags on any platform. On Unix, `P` means the file uses fewer allocated bytes
than its logical length, which can also occur on a compressed filesystem.

### Macros

| Macro | Extensions |
|---|---|
| `audio:` | mp3, flac, wav, ogg, m4a, opus, … |
| `video:` | mp4, mkv, avi, mov, webm, … |
| `pic:` / `image:` | jpg, png, gif, heic, webp, raw formats, … |
| `doc:` | pdf, docx, xlsx, pptx, odt, txt, md, html, … |
| `exe:` | exe, msi, bat, sh, appimage, … |
| `zip:` | zip, 7z, rar, tar, gz, xz, zst, iso, … |

### Controls

| | |
|---|---|
| `sort:size` / `sort:dm` / `sort:name` / `sort:path` / `sort:full-path` / `sort:type` / `sort:extension` / `sort:attributes` / `sort:dc` / `sort:da` / `sort:rc` / `sort:filelist-filename` / `sort:filelist-full-path` | result order (add `-descending` to reverse) |
| `sortdescending:` / `sortascending:` | direction |
| `count:50` | limit the number of results |

## Values

| Form | Example |
|---|---|
| comparison | `size:>1gb`, `size:<=10kb`, `len:=8`, `dm:!today` |
| range | `size:1mb..10mb`, `dm:2025-01..2025-06` |
| list | `ext:mp3;flac` |

**Sizes**: `b`, `kb`, `mb`, `gb`, `tb` (1 kb = 1024 bytes), or the names `empty` (0), `tiny` (≤ 10 KB),
`small` (≤ 100 KB), `medium` (≤ 1 MB), `large` (≤ 16 MB), `huge` (≤ 128 MB), `gigantic` (> 128 MB).

**Dates**: `2026`, `2026-03`, `2026-03-14`, `14/03/2026`, `today`, `yesterday`, `thisweek`, `lastweek`,
`thismonth`, `lastmonth`, `thisyear`, `lastyear`, `last3days`, `last2weeks`, `last6months`, month names
(`march`).

## Formulas and property substitution

### Formulas in numeric values

A numeric function value may be an arithmetic formula: `+`, `-`, `*`, `/` (integer division), `%` and
round brackets, with unary `-`. Operands are plain numbers or numbers with units, evaluated to an exact
number. Division by zero, overflow and malformed formulas produce a warning and match nothing.

| Example | Meaning |
|---|---|
| `size:>(10mb+512kb)` | larger than 10.5 MB |
| `size:>=1mb*5` | at least 5 MB (`*` binds tighter than `+`) |
| `width:>=1920/2` | at least 960 pixels wide |
| `size:<(5mb-1kb)` | subtraction needs round brackets: `1mb-5mb` is the range syntax |

Formulas work for sizes, counts (`len:`, `depth:`, `childcount:`, …) and numeric file properties (`width:`,
`height:`, `pagecount:`, `year:`, `length:` in seconds, …). Dates, hashes and `dimensions:` take no formulas.
Leave round brackets unquoted (they stay inside the term when it starts with such a function) or quote the whole
value. Spaces end the term, so use none inside a formula. Bit operators and shifts are not supported.

### Comparing properties of the same file: `$name:`

In a numeric value, `$name:` stands for the same file's own value of that property, so you can compare two
properties. The formula after the optional operator (`=`, `!=`, `<`, `<=`, `>`, `>=`; default `=`) may mix
`$name:` operands, constants and arithmetic:

- `width:>$height:` landscape images
- `width:>=$height:*3/2` images at least 1.5 times wider than tall
- `file:size:<$sizeondisk:` files smaller than the space they use (when the property is available)
- `file:dm:>$dc:` modified after they were created (dates compare as nanosecond numbers)

Supported `$name:` operands: `size`, `sizeondisk`, `len`/`namelength`, `fullpathlength`, `depth`/`parentcount`,
`childcount`, `childfilecount`, `childfoldercount`, `descendantcount`, `descendantfilecount`,
`descendantfoldercount`, `inode`, `dev`, `dm`/`datemodified`, `dc`/`datecreated`, `da`/`dateaccessed` (when
access times are indexed), `datechanged`, `datetaken`, `daterun`/`dr`, `runcount`, `width`, `height`,
`pagecount`, `wordcount`, `length`, `bitrate`, `track`, `year`, `audiosamplerate`, `audiochannels`. A file
without the property never matches. An unknown name is a warning. A value list (`;`) cannot hold `$name:`.
Property operands read the files, like any property function, so put cheap terms first.

### Substituting text: `$name:` in a name or path term

In an ordinary text term (also with `name:`, `stem:`, `path:`, `whole:`, `case:` …), `$name:` is replaced
for each file by that file's own value before matching. Matching is a substring match unless you add
`whole:`, `prefix:`, `suffix:` or leading/trailing `*`.

| Substitution | Value |
|---|---|
| `$name:` | file name with extension |
| `$stem:` | file name without extension |
| `$ext:`, `$extension:` | extension without the dot (no match for files without one) |
| `$path:`, `$parent-path:` | full path of the containing folder |
| `$parent-name:` | name of the containing folder |
| `$fullpath:` | full path of the file |
| `$size:` | size in bytes |

Examples: `file:whole:stem:$parent-name:` (stem equals the folder name), `stem:.$ext:` (stem ends with its own
extension, as in `a.txt.txt`), `path:$path:/readme` (the term is matched against the full path).
Only leading and trailing `*` are allowed around a substitution. `$` followed by anything else (`$HOME`,
`cash$foo:bar`) stays literal.

## Regular expressions

Turn on **Search → Enable Regex** (`Ctrl+R`) to treat the whole search as a regular expression, or prefix
a single term with `regex:`. Names are matched (full paths with *Match Path*), case-insensitively unless
*Match Case* is on. The syntax is that of the Rust [`regex`](https://docs.rs/regex/latest/regex/#syntax)
library:

| Pattern | Matches |
|---|---|
| `.` | any character |
| `*` `+` `?` | 0+, 1+, 0 or 1 of the previous item |
| `{n,m}` | between n and m repetitions |
| `^` `$` | start / end of the name |
| `[abc]` `[^abc]` `[a-z]` | character classes |
| `\d` `\w` `\s` | digit, word character, whitespace |
| `a\|b` | either alternative |
| `(…)` | group |

Examples: `^IMG_\d{4}\.jpg$`, `regex:^(readme|license)(\.md)?$`. Look-around and back-references are not
supported, which keeps every search linear-time.

## Special characters

To search for characters that have a meaning, quote them (`"a|b"`) or use entities:
`&sp:` space, `&vert:` `|`, `&excl:` `!`, `&lt:` `<`, `&gt:` `>`, `&quot:` `"`, `&#N:` / `&#xH:` any code point.

## Junk files

Caches, temp files, thumbnails, logs, package caches, trash, build artifacts and OS metadata
(`.DS_Store`, `Thumbs.db`) are classified as **junk** and hidden from normal results so they don't
drown what you are looking for. Search them explicitly with `junk:` or a category:
`junk:caches`, `junk:temp`, `junk:thumbnails`, `junk:logs`, `junk:packages`, `junk:trash`, `junk:dev`,
`junk:os-meta`, `junk:system`. The CLI shows them with `-junk`.

## File properties

These read the files themselves, so findex checks them **after** every other term of the search and only
for files of the right type. Combine them with a name, folder or extension for speed (`pic: width:>4000`).
Values are remembered until the file changes.

| Function | Files | Examples |
|---|---|---|
| `width:` `height:` | images | `width:>=3840`, `height:<100` |
| `dimensions:` | images | `dimensions:1920x1080`, `dimensions:>=1920x1080` |
| `date-taken:` `camera-maker:` `camera-model:` | photos (EXIF) | `date-taken:2024`, `camera-model:"eos r5"` |
| `owner:` | files and folders | `owner:ana` |
| `size-on-disk:` | allocated file bytes | `size-on-disk:>4mb` |
| `title:` | audio and documents | `title:"annual report"` |
| `authors:` or `author:` | documents | `authors:"Ana Lima"` |
| `company:` `copyright:` | documents and Windows files | `company:press copyright:2026` |
| `description:` | documents and Windows files | `description:forecast` |
| `subject:` | documents | `subject:budget` |
| `keywords:` or `tags:` | documents | `tags:finance` |
| `page-count:` or `pages:` | documents with a page or slide count | `pages:2..10` |
| `word-count:` or `words:` | documents and text files | `words:>500 sort:word-count-descending` |
| `artist:` `album:` `genre:` | audio | `artist:coltrane`, `album:` (has an album) |
| `comment:` | audio and Windows files | `comment:trial` |
| `file-version:` or `version:` | Windows files | `file-version:2.10*` |
| `product-name:` `product-version:` | Windows files | `product-name:orchard sort:product-version` |
| `original-filename:` `internal-name:` `file-description:` | Windows files | `original-filename:orchard.dll` |
| `length:` | audio | `length:>5:00`, `length:30..90` (seconds) |
| `bitrate:` (`audio-bitrate:`) | audio | `bitrate:>=320kbps` |
| `album-artist:` `track:` `year:` `audio-sample-rate:` `audio-channels:` | audio | `year:1959`, `audio-channels:2` |
| `md5:` `sha1:` `sha256:` `crc32:` | any file | `sha256:ba7816bf…` (a prefix is enough) |
| `runcount:` | files opened from findex | `runcount:>=5`, `runcount:0` (never opened) |
| `daterun:` (`dr:`) | files opened from findex | `daterun:today`, `dr:lastweek` |

Each property above can also be used as a sort key, for example `pic: sort:width-descending` or
`camera-maker:canon sort:date-taken`. Sorting by hash reads files up to 1 GiB. A hash filter such as
`sha256:ba7816bf` can still match a larger file. Combining the filter with a name or path saves work.

### Named file properties

Search with `kind:pictures`, `content-type:image/jpeg`, `rating:>=4`, `category:finance` or
`last-author:ana`. Rating uses a six-point scale from 0 to 5. A missing rating leaves the cell blank.
Use `property:System.Category=finance` for an explicit property name or `property:System.Category` to
find items with a value. You can also write `prop:`. Quote values that contain spaces.

Use `sort:System.Category` or `sort:rating-descending` to order results. Windows reads the available
fields through its property handlers. File type, some filesystem fields, and supported embedded document
and media fields are available on both platforms. The set of properties depends on the file and the
installed handlers. [Windows Property System](https://learn.microsoft.com/en-us/windows/win32/properties/windows-properties-system)

### Windows version information

Use `file-version: sort:file-version-descending` to list files with a version, newest number first. A version
is searchable as text, so `version:beta` also works. Sorting compares the numbers in sequence, placing
`2.3` before `2.10`. Use `file-description:` to limit description matches to Windows files.

On Windows and Linux, findex reads the embedded version information in EXE, DLL, SYS and other common
Windows image files without running them. It prefers the text in the resource and uses the four-part
numeric version if that text is missing. Files without version information show blank cells.

### Document properties

The reader supports DOCX, XLSX, PPTX, their macro-enabled counterparts, ODT, ODS, ODP, PDF and EPUB.
Which fields are present depends on the application that saved the file. For example, the page count
of a Word document comes from its saved statistics. A PDF supplies the number of pages. A presentation
can supply the number of slides.

Use a field with no value, such as `authors:`, to find documents that have that field. Text filters support
wildcards, case and diacritic options. For example, `authors:*silva company:press` finds names ending
in Silva at a company whose name contains press.

These properties work with background content indexing turned off. If a document has no saved word
count, findex counts whitespace-separated words in the extracted text. This also works for plain text
and other [supported files](Content-Search). Word counts may differ from a word processor. A missing
value, timeout or incomplete count leaves the column blank. Scanned PDFs without text do not undergo OCR.

## Not yet supported

Other Everything 1.5 functions (executable version, …) are
recognized: they match nothing and the status bar shows a warning.
