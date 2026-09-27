# Keyboard Shortcuts

This is the complete reference of all keyboard shortcuts in Unifyl, organized by category. All shortcuts listed here are the **default bindings** -- you can customize any of them via **Settings** > **Keyboard Shortcuts**.

> **120+ remappable commands across 9 menu categories** (File / Edit / View / Go / Search / Compare / Tools / Developer / Automation). Remapping saves to Keychain-backed preferences; conflict detection flags any collision with an existing binding in real time.
>
> **Live sync (v1.0.6+):** remapping a shortcut in Settings updates both the command itself AND the indicator shown next to the menu item in the macOS menu bar — no quit-and-relaunch required. Clearing a binding (assigning no key) removes the indicator from the menu bar immediately.

![Keyboard Shortcuts Settings](images/keyboard-shortcuts.png)

---

## Table of Contents

- [File Operations](#file-operations)
- [Edit](#edit)
- [View](#view)
- [Navigation](#navigation)
- [Search](#search)
- [Compare](#compare)
- [Tools](#tools)
- [Developer](#developer)
- [Automation](#automation)
- [Selection and Tags](#selection-and-tags)
- [Function Keys](#function-keys)
- [Analysis](#analysis)
- [macOS System Shortcuts](#macos-system-shortcuts)
- [Customizing Keyboard Shortcuts](#customizing-keyboard-shortcuts)

---

## File Operations

These shortcuts control file and tab management operations.

| Shortcut | Command | Description |
|----------|---------|-------------|
| `Cmd+T` | New Tab | Open a new tab in the active panel |
| `Cmd+W` | Close Tab | Close the active tab |
| `Cmd+Shift+N` | New Folder | Create a new folder in the current directory |
| `Cmd+O` | Open Selected | Open the selected/cursor item with the default application |
| `Opt+Cmd+O` | Open in Opposite Panel | Open the selected item's directory in the other panel |
| `Shift+Return` | Rename | Rename the cursor item inline |
| `Opt+Cmd+R` | Multi-Rename | Open the Multi-Rename tool for batch renaming |
| `F5` | Copy | Copy selected/cursor items to the opposite panel's directory |
| `Cmd+D` | Copy to Opposite Panel | Alternative shortcut for copying to the opposite panel |
| `F6` | Move | Move selected/cursor items to the opposite panel's directory |
| `Cmd+Shift+D` | Move to Opposite Panel | Alternative shortcut for moving to the opposite panel |
| `F8` | Delete | Move selected/cursor items to the Trash |
| `Cmd+Delete` | Delete Selected | Alternative shortcut for deleting selected items |
| `Shift+F5` | Duplicate in Same Folder | Duplicate cursor item in the current folder |
| `Opt+F5` | Compress | Open the Compress dialog (zip/7z/tar) |
| `Opt+F9` | Extract to Folder | Extract an archive to a named folder |
| `Shift+F4` | New Text File + Edit | Create a blank text file and open it for editing |
| `Cmd+I` | Get Info | Show detailed file information (size, dates, permissions). Opens an info panel; before v1.6.6 this ran Reveal in Finder instead |
| `Ctrl+Cmd+R` | Reveal in Finder | Show the selection in Finder (its own item since v1.6.6) |
| `Ctrl+Opt+O` | Reveal in Opposite Panel | Point the other panel at the cursor item — into the folder itself when the cursor is on a folder, otherwise into its containing folder |
| `Opt+Cmd+I` | File Permissions | Edit POSIX file permissions (added in v1.2.0) |
| `Opt+Cmd+J` | File History | Show file operation history (added in v1.2.0) |
| *(unassigned)* | Regex Rename | Open the Regex Rename tool |
| *(unassigned)* | Batch Change Extension | Change file extensions in batch |
| *(unassigned)* | Extract Here | Extract archive contents to the current directory |

---

## Edit

Clipboard and editing operations.

| Shortcut | Command | Description |
|----------|---------|-------------|
| `Cmd+Z` | Undo File Operation | Undo the last file operation (copy, move, delete) |
| `Cmd+C` | Copy Files | Copy selected files to the clipboard |
| `Cmd+X` | Cut Files | Cut selected files (for paste-move) |
| `Cmd+V` | Paste Files | Paste files from the clipboard into the current directory |
| `Cmd+A` | Select All | Select all items / deselect all if all are selected |
| `Cmd+Shift+A` | Invert Selection | Invert the current selection |
| `Ctrl+H` | Clipboard History | Show clipboard history panel |
| *(unassigned)* | Text Tools | Open the Text Tools utility |
| *(unassigned)* | File Split / Merge | Split large files or merge split parts |

---

## View

Control how files are displayed.

| Shortcut | Command | Description |
|----------|---------|-------------|
| `Cmd+Shift+.` | Toggle Hidden Files | Show or hide dotfiles and hidden system files |
| `Cmd+R` | Refresh | Reload the current directory from disk (was on `F2` pre-1.1.0; F2 is now inline rename per Total Commander standard) |
| `Ctrl+Q` | Preview Panel | Toggle the inline preview panel |
| `Ctrl+G` | Thumbnail Grid | Toggle thumbnail grid mode |
| `Ctrl+T` | Folder Tree | Toggle the folder tree sidebar |
| `Cmd+=` | Increase Font Size | Make the file list font larger (max 24pt) |
| `Cmd+-` | Decrease Font Size | Make the file list font smaller (min 9pt) |
| `Ctrl+Opt+N` | Sort by Name | Sort the file list by filename (added in v1.2.0) |
| `Ctrl+Opt+S` | Sort by Size | Sort the file list by file size (added in v1.2.0) |
| `Ctrl+Opt+D` | Sort by Date | Sort the file list by modification date (added in v1.2.0) |
| `Ctrl+Opt+K` | Sort by Kind | Sort the file list by file type/extension (added in v1.2.0) |
| `Opt+Shift+Cmd+T` | Theme Editor | Open the theme customization editor (added in v1.2.0) |
| `Cmd+?` | Help | Open the in-app help (added in v1.2.0; toolbar `?` button mirrors this) |

> **Note:** Sort by column can also be triggered by clicking the column header directly.

---

## Navigation

Move between directories, panels, and history.

| Shortcut | Command | Description |
|----------|---------|-------------|
| `Cmd+[` | Back | Go to the previous directory in history |
| `Cmd+]` | Forward | Go to the next directory in history |
| `Cmd+Up` | Up | Navigate to the parent directory |
| `Cmd+Shift+H` | Home | Jump to the home directory |
| `Cmd+Shift+G` | Go to Folder | Open the path input dialog |
| `Cmd+B` | Bookmarks | Open the bookmarks panel (rows are reorderable via drag or right-click in v1.2.0) |
| `Cmd+K` | Connect to Server… | Open the new-connection sheet (SFTP/FTP/WebDAV/S3/cloud) — added in v1.2.0; mirrors ForkLift / Cyberduck / Finder convention |
| *(toolbar / menu)* | Recent Folders | Toolbar dropdown (clock-arrow icon, added in v1.2.0) plus `Go > Recent Folders` menu — frecency-ranked list of last 40 visited directories |
| `Cmd+Shift+Down` | Download from Remote | Pull selected files from a remote panel down to local (added in v1.2.0) |
| `Cmd+Shift+Up` | Upload to Remote | Push selected files from local up to a remote panel (added in v1.2.0) |
| `Tab` | Switch Panel Focus | Toggle keyboard focus between left and right panels |
| `Cmd+Shift+S` | Smart Folder Cart | Open the Smart Folder cart panel |
| *(unassigned)* | Save Layout | Save the current panel/tab layout |
| *(unassigned)* | Restore Layout | Restore a previously saved layout |

### In-List Navigation (Not Remappable)

These are built-in navigation keys within the file list:

| Key | Action |
|-----|--------|
| `Up` / `Down` | Move cursor one item up/down |
| `Home` | Jump cursor to the first item |
| `End` | Jump cursor to the last item |
| `Page Up` | Move cursor one page up |
| `Page Down` | Move cursor one page down |
| `Return` | Enter directory / open file |
| `Backspace` | Go to parent directory |
| `Left` / `Right` | Collapse/expand in tree view, or no-op in list view |

---

## Search

Find files using various search methods.

| Shortcut | Command | Description |
|----------|---------|-------------|
| `Cmd+F` | Filter Current Directory | Open the real-time filter bar to filter visible files by name |
| `Cmd+Shift+F` | Advanced Search | Open the multi-criteria Advanced Search window |
| `Opt+Cmd+F` | Search File Contents | Search inside file contents (grep-like) |
| `Opt+Cmd+S` | AI Semantic Search | Search files using natural language and AI embeddings |
| `Cmd+Shift+U` | Find Duplicate Files | Find duplicate files by content hash |
| `Ctrl+S` | Smart Folders | Add cursor/selected items to the Smart Folder cart |
| *(unassigned)* | Find Large Files | Find the largest files in a directory tree |

---

## Compare

File and directory comparison tools.

| Shortcut | Command | Description |
|----------|---------|-------------|
| `Opt+Cmd+C` | Compare Files | Compare two selected files side by side (text diff) |
| *(unassigned)* | Compare Directories | Compare the directories in left and right panels |
| *(unassigned)* | 3-Way Merge | Open the 3-way file merge tool |
| *(unassigned)* | Diff Heatmap | Visualize differences as a heatmap |
| *(unassigned)* | Folder Sync | Synchronize directories between panels |

---

## Tools

Specialized utilities for file analysis and transformation.

| Shortcut | Command | Description |
|----------|---------|-------------|
| *(unassigned)* | Checksum Verification | Calculate CRC32, MD5, SHA-1/256/512, SHA3, Blake3 checksums |
| *(unassigned)* | Media Info | View media file metadata (resolution, codec, duration) |
| *(unassigned)* | Media Converter | Convert media files between formats |
| *(unassigned)* | Audio Converter | Convert audio files between formats |
| *(unassigned)* | Audio Metadata Editor | Edit audio file tags and metadata |
| *(unassigned)* | PDF Merge / Split | Merge multiple PDFs or split a PDF into pages |
| *(unassigned)* | Hex Editor | Open the inline hex editor for binary file inspection |
| *(unassigned)* | Log Viewer | Open the real-time log viewer (tail -f equivalent) |
| *(unassigned)* | EXIF / Metadata Editor | View and edit EXIF, GPS, and other image metadata |
| *(unassigned)* | Incremental Backup | Run delta-based incremental backups |
| *(unassigned)* | App Uninstaller | Completely uninstall macOS applications with all associated files |
| *(unassigned)* | Folder Report Export | Export directory analysis as a report |
| *(unassigned)* | Subtitle Preview | Preview subtitle files synced to video |

> **Tip:** Unassigned shortcuts can be assigned in **Settings** > **Keyboard Shortcuts**. The Command Palette (`Cmd+Shift+P`) also provides access to all tools by name.

---

## Developer

Developer-oriented tools and integrations.

| Shortcut | Command | Description |
|----------|---------|-------------|
| `Opt+Cmd+G` | Git Panel | Open the Git integration panel (status, stage, commit, push/pull) |
| *(unassigned)* | Git History | View Git commit history for the current repository |
| *(unassigned)* | Docker Explorer | Browse files inside Docker containers |
| *(unassigned)* | Process File Map | View which processes have files open |
| *(unassigned)* | Port / Socket Viewer | View open network ports and sockets |
| *(unassigned)* | SSH Tunnel Manager | Manage SSH tunnel profiles (port forwarding) |

---

## Automation

Command palette, terminal, macros, and plugin management.

| Shortcut | Command | Description |
|----------|---------|-------------|
| `Cmd+Shift+P` | Command Palette | Open the searchable command palette (access any command by name) |
| `Opt+Cmd+T` | Terminal Panel | Toggle the bottom terminal panel |
| `` ` `` (backtick) | Quick Terminal | Open a quick terminal overlay |
| `Opt+Cmd+P` | Manage Plugins | Open the plugin manager |
| *(unassigned)* | Macro Recorder | Start/stop recording a macro of file operations |
| *(unassigned)* | Scheduled Tasks | View and manage scheduled automation tasks |
| *(unassigned)* | Manage Automations | Configure automation rules |
| *(unassigned)* | Reload All Plugins | Force-reload all installed plugins |

---

## Selection and Tags

Selection manipulation and macOS tag assignment.

| Shortcut | Command | Description |
|----------|---------|-------------|
| `Cmd+A` | Select All | Select all items in the current directory (or deselect if all selected) |
| `Cmd+Shift+A` | Invert Selection | Toggle: selected items become unselected, and vice versa |
| `Ctrl+1` | Tag: Red | Apply the Red macOS tag to selected/cursor items |
| `Ctrl+2` | Tag: Orange | Apply the Orange macOS tag |
| `Ctrl+3` | Tag: Yellow | Apply the Yellow macOS tag |
| `Ctrl+4` | Tag: Green | Apply the Green macOS tag |
| `Ctrl+5` | Tag: Blue | Apply the Blue macOS tag |
| `Ctrl+6` | Tag: Purple | Apply the Purple macOS tag |
| `Ctrl+7` | Tag: Gray | Apply the Gray macOS tag |
| `Ctrl+0` | Clear Tags | Remove all macOS tags from selected/cursor items |

### Selection Keys (Not Remappable)

| Key | Action |
|-----|--------|
| `Insert` | Toggle selection on cursor item and advance cursor to next item |
| `Space` | Toggle selection on cursor item (cursor stays) |
| `Shift+Up` | Extend selection upward (select the item above) |
| `Shift+Down` | Extend selection downward (select the item below) |

---

## Function Keys

Classic file manager function key mappings (F1-F8).

| Shortcut | Command | Description |
|----------|---------|-------------|
| `F1` | Help | Open context-sensitive help |
| `F2` | Inline Rename | Edit the cursor row's filename in place (Total Commander standard). Shift+Arrow extends the selection within the field, ⌘A selects all, Esc cancels. **Refresh moved to `⌘R` in 1.1.0.** |
| `F3` | Viewer Window | Open the cursor item in an independent viewer window that survives app switching (Preview-app style). For inline Quick Look, use `Space`. |
| `F4` | Edit | Open the cursor item in the default text editor |
| `F5` | Copy | Copy selected/cursor items to the opposite panel (overwrite/skip/rename dialog on conflict) |
| `F6` | Move | Move selected/cursor items to the opposite panel |
| `F7` | New Folder | Create a new folder; cursor lands on the new folder so Enter / F2 / ⌘↓ act on it |
| `F8` | Delete | Move selected/cursor items to the Trash (`⌘⌫` is equivalent) |

> **Note:** On MacBooks with a Touch Bar, or if your keyboard requires `Fn` to access function keys, you can configure macOS to use function keys as standard keys: **System Settings** > **Keyboard** > **Keyboard Shortcuts** > **Function Keys** > enable "Use F1, F2, etc. keys as standard function keys."

---

## Total Commander Compatibility (added in v1.0.3)

Shortcuts familiar to Total Commander users are bound by default. All are remappable.

| Shortcut | Command | Description |
|----------|---------|-------------|
| `Shift+F5` | Duplicate in Same Folder | Create a copy of the cursor item alongside itself |
| `Alt+F5` | Pack Files | Create a new archive from the selected/cursor items |
| `Shift+F9` | Pack Files (alt) | Alternative pack binding |
| `Alt+F9` | Unpack Archive | Extract the cursor archive to a named folder |
| `Shift+F4` | New Text File + Edit | Create an empty text file and open it in the default editor |
| `Shift+F6` | Rename (alt) | Alternative rename binding |
| `Ctrl+U` | Swap Left / Right Panels | Swap the contents of the left and right panels |
| `Opt+←` | Copy Path to Opposite Panel (left → right) | Sends the active panel's path to the opposite panel |
| `Opt+→` | Copy Path to Opposite Panel (right → left) | Same, reversed direction |
| `Alt+Shift+Enter` | Compute All Folder Sizes | Calculate size of every subfolder in view |
| `Ctrl+\` | Go to Volume Root | Jump the active panel to the root of its current volume |
| `Ctrl+B` | Branch View | Flatten subdirectories into a single list |
| `Ctrl+M` | Multi-Rename (alias) | Open Multi-Rename (same as Opt+Cmd+R) |
| `Insert` | Toggle Select + Advance Cursor | Classic TC behavior — space without cursor stay |

> **Note:** `Opt+←` / `Opt+→` were originally bound to `Ctrl+←` / `Ctrl+→` (matching Total Commander literally). They were rebound in the v1.0.3 respin because macOS reserves `Ctrl+←` / `Ctrl+→` for Mission Control workspace switching and the original binding conflicted. See [Changelog](Changelog) for details.

### Added in v1.8.0

The Total Commander habits that 1.8.0 added. What each one does is on [Total Commander Habits](Total-Commander-Habits).

| Shortcut | Command | Description |
|----------|---------|-------------|
| `Ctrl+D` | Directory Hotlist | Bookmarks as a pop-up under the cursor row |
| `Opt+↓` | Folder History | The tab's back/forward stack as a list |
| `Opt+Cmd+L` | Linked Browsing | Step both panels into same-named folders together |
| `Opt+F1` / `Opt+F2` | Volumes for Left / Right Panel | Mounted volumes under that panel's cursor row |
| `Ctrl+Opt+→` | Open Cursor Folder in Opposite Panel | TC's Ctrl+→ |
| `Ctrl+Page Up` / `Ctrl+Page Down` | Up / Open Cursor Item (alt) | TC's Ctrl+PageUp / Ctrl+PageDown |
| `Shift+Cmd+T` | Reopen Closed Tab | Per panel |
| `Ctrl+F5` / `Ctrl+F6` | Copy As… / Move As… | F5/F6 with an editable target |
| `Shift+F10` | Show Context Menu | The right-click menu at the cursor row |
| `Ctrl+Cmd+A` | Deselect All | Clear the marks, keep the cursor |
| `Ctrl+Opt+/` | Restore Selection | Bring back the last cleared marks |
| `Ctrl+Opt+B` | Brief View | Icon and name only, in columns |
| `Ctrl+Opt+E` | Sort by Extension |  |
| `Ctrl+Opt+R` | Reverse Sort Order | Folders stay on top |
| `Ctrl+L` | Calculate Occupied Space | Size, on-disk size and counts of the marked items |
| `Opt+Return` | Get Info (alt) | TC's Alt+Enter |
| `Opt+Cmd+A` | Change Attributes… | Dates, Locked and Hidden |
| `Ctrl+Z` | Edit Comment… | The Finder comment |
| `Ctrl+Opt+C` | Select for Compare | Then Compare with “file” on the second one |

---

## Analysis

File system analysis and monitoring tools.

| Shortcut | Command | Description |
|----------|---------|-------------|
| *(unassigned)* | Folder Size Heatmap | Visualize folder sizes as a treemap/heatmap |
| *(unassigned)* | File X-Ray | Deep file analysis (structure, metadata, binary inspection) |
| *(unassigned)* | File Monitor | Real-time file system event monitoring (FSEvents) |

---

## macOS System Shortcuts

The following shortcuts are reserved by macOS and **cannot be reassigned** in Unifyl. Attempting to assign these in the shortcut customizer will trigger a conflict warning:

| Shortcut | System Function |
|----------|----------------|
| `Cmd+Q` | Quit application |
| `Cmd+H` | Hide application |
| `Opt+Cmd+H` | Hide other applications |
| `Cmd+M` | Minimize window |
| `Cmd+Z` | System Undo (in text fields) |
| `Cmd+Shift+Z` | System Redo (in text fields) |
| `Cmd+C` | System Copy |
| `Cmd+V` | System Paste |
| `Cmd+X` | System Cut |
| `Cmd+P` | Print |
| `Cmd+Shift+3` | Screenshot (full screen) |
| `Cmd+Shift+4` | Screenshot (region) |
| `Cmd+Shift+5` | Screenshot (options) |
| `Cmd+Space` | Spotlight search |
| `Cmd+Tab` | Application switcher |

> **Note:** Some of these shortcuts (like `Cmd+C`, `Cmd+V`, `Cmd+Z`) are repurposed within Unifyl for file operations (copy files, paste files, undo file operation) but also serve their standard functions in text input contexts (e.g., renaming a file, typing in the filter bar).

---

## Customizing Keyboard Shortcuts

Unifyl allows you to customize **all** keyboard shortcuts via **Settings** > **Keyboard Shortcuts** (or press `Cmd+,` and select the Keyboard Shortcuts tab).

### The Shortcut Editor

The keyboard shortcuts settings panel shows:

1. **Category list**: All commands are organized into categories (File, Edit, View, Navigation, Search, Compare, Tools, Developer, Automation, Selection, Function Keys, Analysis).
2. **Command table**: Each row shows:
   - **Command name**: The human-readable name of the action.
   - **Current shortcut**: The currently assigned key combination.
   - **Default shortcut**: The built-in default (shown when customized).
   - **Customized indicator**: A visual marker if the shortcut has been changed from the default.

### Assigning a New Shortcut

1. Click on the shortcut field for the command you want to change.
2. Press the desired key combination on your keyboard.
3. The new shortcut is applied immediately.

### Conflict Detection

When you assign a shortcut, Unifyl checks for conflicts:

- **App conflict**: If another command already uses that shortcut, a warning appears showing which command would lose its shortcut. You can choose to proceed (which unassigns the shortcut from the other command) or cancel.
- **System conflict**: If the shortcut is reserved by macOS (see the list above), a warning appears and the assignment is blocked.

### Resetting Shortcuts

| Action | Scope |
|--------|-------|
| **Reset single command** | Click the reset button next to a specific command to restore its default shortcut |
| **Reset category** | Reset all commands in a category (e.g., all File shortcuts) to their defaults |
| **Reset all** | Reset every shortcut in the application to factory defaults |

### Unassigning a Shortcut

To remove a shortcut from a command (leaving it with no key binding):

1. Click the shortcut field.
2. Press `Delete` or `Backspace` to clear the assignment.
3. The command remains accessible via the Command Palette (`Cmd+Shift+P`) and menu bar.

### Storage

Custom keyboard shortcuts are stored in macOS UserDefaults under the key `com.unifyl.customKeyBindings`. Only modified bindings are stored -- unmodified commands use the built-in defaults. This means:

- Resetting to defaults clears the stored customizations.
- New commands added in app updates automatically get their default shortcuts without conflicting with your existing customizations.

> **Tip:** If you are migrating from another file manager, use the shortcut editor to match your muscle memory. For example, you might remap `F5` to something else if you are accustomed to a different copy shortcut.
