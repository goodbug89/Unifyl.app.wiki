# Total Commander Habits

Unifyl 1.8.0 added the things a long-time Total Commander user reaches for without thinking. Each one was checked against the behaviour a TC veteran would notice being wrong. Most commands below are also in the [Command Palette](Command-Palette), and every shortcut shown can be remapped in **Settings ▸ Keyboard Shortcuts**; the shortcuts shown are the defaults. The full shortcut list is on [Keyboard Shortcuts](Keyboard-Shortcuts).

---

## Getting around

| Command | Shortcut | What it does |
|---|---|---|
| Directory Hotlist | `Ctrl+D` | Your bookmarks as a pop-up under the cursor row, with **Add “folder” to Bookmarks** / **Remove “folder” from Bookmarks** at the bottom. `Cmd+B` still opens the full Bookmarks sheet for reordering and **Rename Bookmark…**. |
| Folder History | `Opt+↓` | The tab's back/forward stack as a list, newest first, the current entry ticked. Also on the clock button in the path bar. A jump keeps the forward entries. |
| Linked Browsing | `Opt+Cmd+L` | Entering or leaving a folder in one panel takes the same step in the other when a same-named folder exists there. A link badge in the path bar shows it is on. |
| Volumes for Left / Right Panel | `Opt+F1` / `Opt+F2` | TC's change-drive keys: the mounted volumes under that panel's cursor row, boot disk first, free space underneath. |
| Open Cursor Folder in Opposite Panel | `Ctrl+Opt+→` | TC's Ctrl+→. macOS keeps `Ctrl+→` for Mission Control, hence the extra Option. `..` means the parent; a file shows its folder. |
| Parent / open cursor item | `Ctrl+Page Up` / `Ctrl+Page Down` | TC's Ctrl+PageUp and Ctrl+PageDown, as remappable aliases. |
| Reopen Closed Tab | `Shift+Cmd+T` | Per panel, including tabs closed by **Close Other Tabs** and **Close Tabs to the Right**. |
| Sibling folders | — | Each chevron between path-bar crumbs lists the folders beside the next one. |

**Pinned tabs open folders in a new tab** (Settings ▸ General ▸ Layout, off by default) is TC's locked tab: the pinned folder stays put and what you enter opens beside it.

## Copying, moving and conflicts

| Command | Shortcut | What it does |
|---|---|---|
| Copy As… / Move As… | `Ctrl+F5` / `Ctrl+F6` | TC's F5/F6 dialog with an editable target: rename a single item on the way; a folder that does not exist yet is created. |
| Show Context Menu | `Shift+F10` | The row's right-click menu, anchored to the cursor row. It includes an **Open With** submenu listing every app that can open the selection. |

The conflict dialog shows the existing and incoming file side by side, with size and date and the newer one marked. It offers **Overwrite if Newer**, **Compare…** (both files in the diff viewer before you decide), and **Rename** with a name of your own. To stop being asked, set **Settings ▸ General ▸ Confirmations ▸ When a file already exists** to *Overwrite if newer, otherwise skip*, *Keep both (rename the incoming file)*, *Skip* or *Always overwrite*. That answer then covers copy, move, drag-and-drop and Copy As.

The **Compress** dialog has **Move to archive (originals go to the Trash after packing)**: the originals go to the Trash once the archive exists.

## Selection

| Command | Shortcut | What it does |
|---|---|---|
| Deselect All | `Ctrl+Cmd+A` | TC's Num-: clears the marks and leaves the cursor where it is. |
| Restore Selection | `Ctrl+Opt+/` | TC's Num /: brings back the marks that navigation, Deselect All, a move or a delete cleared. |
| Select Same Name | — | Marks every file sharing the cursor file's name without its extension: RAW + JPEG, video + subtitle. |
| Mirror Selection to Opposite Panel | — | Marks the same names on the other side. |
| Save Selection to File… / Load Selection from File… | — | One name per line; loading reports how many names were not in the folder. |

**Select / Unselect by Pattern** remembers the last ten masks.

## Views and sorting

| Command | Shortcut | What it does |
|---|---|---|
| Brief View | `Ctrl+Opt+B` | TC's Ctrl+F1: icon and name only, in columns that fill top to bottom and scroll sideways. F2 renames from here too. |
| Sort by Extension | `Ctrl+Opt+E` | The Extension column header sorts as well. |
| Reverse Sort Order | `Ctrl+Opt+R` | Flips the current sort. Folders stay on top. |
| Panels Above Each Other | — | TC's vertical arrangement (View menu). |
| Refresh Both Panels | — | View menu. |

The status bar counts the TC way: marked files of files, marked folders of folders, and marked size of total size, instead of a bare "4 selected".

The function-key bar shows its second layer: hold Shift, Option or Control and the keys relabel to what that chord does (Shift+F5 Duplicate, Opt+F1 Volumes, Ctrl+F5 Copy As).

**Typing in the file list filters it** (Settings ▸ General ▸ Layout, off by default) turns type-ahead into TC-style quick search: the first key opens the filter field with that character.

## Information and attributes

| Command | Shortcut | What it does |
|---|---|---|
| Calculate Occupied Space | `Ctrl+L` | TC's Ctrl+L: bytes, on-disk size, and file and folder counts for the marked items. |
| Get Info | `Opt+Return` | TC's Alt+Enter, alongside `Cmd+I`. |
| Change Attributes… | `Opt+Cmd+A` | Modification and creation dates, optionally into subfolders, plus the Locked and Hidden flags. |
| Edit Comment… | `Ctrl+Z` | TC's Ctrl+Z. Writes the Finder comment, visible in Finder's Get Info right away. Add a **Comment** column in Settings ▸ General ▸ File List Columns. |
| Copy Listing / Save Listing to File… | — | A tab-separated name, size and date listing of the marked items, or of the whole folder, for a spreadsheet. |

## Search and compare

| Command | Shortcut | What it does |
|---|---|---|
| Select for Compare, then Compare with "file" | `Ctrl+Opt+C` | A two-step diff between any two files, across folders, tabs or panels. |
| Compare Directories (Mark Different by Content) | — | Same-named files compared byte for byte; differing pairs, and files found on one side only, marked on both sides. Pro. |

Advanced Search adds **Marked items only**, TC's "search in selected directories only", and **Inside archives**, which matches entries of ZIP, 7z, RAR and tar archives. A hit opens the archive with the cursor on the entry.

---

See also: [Keyboard Shortcuts](Keyboard-Shortcuts) · [Selection](Selection) · [Changelog](Changelog)
