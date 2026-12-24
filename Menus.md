# Menus and shortcuts

Every menu entry and its default shortcut. Change shortcuts in **Options → Keyboard**.

## File

| Entry | Shortcut | |
|---|---|---|
| Open | Enter | Opens the selected items |
| Open Path | Ctrl+Enter | Shows the item in the file manager |
| New Window | Ctrl+N | |
| New Tab | Ctrl+T | A new search tab |
| Close Tab | Ctrl+W | The last tab closes the window |
| Next Tab, Previous Tab | Ctrl+Tab, Ctrl+Shift+Tab | |
| Close Window | | findex stays in the tray, unless you turned that off |
| Exit | Ctrl+Q | Quits findex |

## Edit

| Entry | Shortcut | |
|---|---|---|
| Undo Rename | | Reverses the last rename |
| Undo Copy or Move | | Reverses the last copy or move |
| Cut, Copy, Paste | Ctrl+X, Ctrl+C, Ctrl+V | Files, also to and from your file manager |
| Copy to Folder…, Move to Folder… | | |
| Copy Full Path | Ctrl+Shift+C | As text |
| Copy Name | | Only the names |
| Copy Path | | Only the folders |
| Move to Trash | Delete | Shift+Delete deletes permanently, after asking |
| Rename | F2 | One item or [many](Desktop-App#renaming-many-files-at-once) |
| Select All | Ctrl+A | |
| Invert Selection | | |
| Advanced → Copy as CSV | | The selected results with their columns |
| Advanced → Copy as EFU File List | | The format Everything uses |
| Advanced → Open Terminal Here | | |
| Advanced → Properties | Alt+Enter | |

## View

| Entry | Shortcut | |
|---|---|---|
| Sidebar | Alt+S | Filters and bookmarks at the side |
| Dark Theme | | |
| Filters | | The chips under the search box |
| Disk usage treemap | | In the Disk usage tab |
| Show files of all users… | | With the [findex service](Daemon#machine-wide-service-r166) on Linux: asks for the administrator password. **Stop showing files of all users** ends it |
| Status Bar | | |
| Columns | | Size, dates, owner and hashes, and the groups **Folder Contents**, **Run History**, **Images**, **Media**, documents, **Version Information** and **File Properties** (**Choose Properties…** adds others). [Columns](Desktop-App#columns) |
| Preview | Alt+P | A pane beside the results |
| Layout → Extra Large Thumbnails, Large Thumbnails, Medium Thumbnails, Details | Ctrl+Shift+1, 2, 3, 6 | |
| Zoom → Zoom In, Zoom Out, Reset Zoom | Ctrl++, Ctrl+-, Ctrl+0 | |
| Window Size → Small, Medium, Large, Auto-fit | | |
| Sort By | | Also a click on a column title. **Ascending** and **Descending** set the direction |
| Refresh | F5 | |
| On Top → Never, Always, While Searching | | Keeps the window above the others |
| Search, Disk usage | | Switches between the two views |

## Search

| Entry | Shortcut | |
|---|---|---|
| Advanced Search… | | A form that writes the search for you |
| Match Case | Ctrl+I | |
| Match Whole Word | Ctrl+B | |
| Match Path | Ctrl+U | Searches the folder names too |
| Match Diacritics | Ctrl+M | `é` is then different from `e` |
| Enable Regex | Ctrl+R | |
| Add to Filters… | | Makes a chip of the current search |
| Organize Filters… | Ctrl+Shift+F | |

## Bookmarks

| Entry | Shortcut | |
|---|---|---|
| Add to Bookmarks… | Ctrl+D | Saves the search with its filter and order |
| Organize Bookmarks… | Ctrl+Shift+B | |

## Tools

| Entry | Shortcut | |
|---|---|---|
| File List Editor… | | Creates and edits EFU lists |
| Save Results as File List… | | |
| Run as Administrator | | Windows: restarts findex with administrator rights, for a faster scan of NTFS drives |
| Connect to Server…, Disconnect from Server | | Searches [another computer](HTTP-Server#searching-a-server-from-the-desktop-app) |
| Options… | Ctrl+P | [Every option](Options) |

## Help

| Entry | Shortcut | |
|---|---|---|
| Search Syntax | F1 | |
| Regex Syntax | | |
| Command Line Options | | |
| findex Website | | |
| Check for Updates… | | |
| Donate | | |
| About | Ctrl+F1 | |

## Global shortcuts

**New window**, **Show window** and **Show or hide window** work from any program. They have no keys until you choose them in **Options → Keyboard**. On Wayland desktops, bind `findex-gui --toggle` in the
system's keyboard settings instead.
