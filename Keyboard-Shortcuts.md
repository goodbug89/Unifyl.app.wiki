# Keyboard Shortcuts

This is the reference of Unifyl's keyboard shortcuts, organized by category. All shortcuts listed here are the **default bindings**. Every command in the tables below can be remapped via **Settings** > **Keyboard Shortcuts**, except keys marked *not remappable*.

> **About 175 remappable commands in 15 categories.** Remapped shortcuts are saved in the app's preferences (UserDefaults); a key already used by another command, by macOS, or by one of the app's fixed keys is flagged when you record it.
>
> **Live sync:** remapping a shortcut in Settings updates both the command itself AND the indicator shown next to the menu item in the macOS menu bar — no quit-and-relaunch required. Clearing a binding (assigning no key) removes the indicator from the menu bar immediately.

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
| `Opt+Cmd+O` | Open in Opposite Panel | Show the active panel's current folder in the other panel |
| `F2` | Rename | Rename the cursor item inline (`Shift+Return` also works; not remappable) |
| `Cmd+Shift+R` | Multi-Rename | Open the Multi-Rename tool for batch renaming |
| `F5` | Copy | Copy selected/cursor items to the opposite panel's directory |
| `Cmd+D` | Copy to Opposite Panel | Alternative shortcut for copying to the opposite panel |
| `F6` | Move | Move selected/cursor items to the opposite panel's directory |
| `Cmd+Shift+D` | Move to Opposite Panel | Alternative shortcut for moving to the opposite panel |
| `F8` | Delete | Move selected/cursor items to the Trash (`Shift+F8` deletes permanently, after a confirmation by default; not remappable) |
| `Cmd+Delete` | Delete Selected | Alternative shortcut for deleting selected items |
| `Shift+F5` | Duplicate in Same Folder | Duplicate cursor item in the current folder |
| `Opt+F5` | Compress to ZIP | Open the Compress dialog (ZIP, TAR.GZ or TAR) |
| `Opt+F9` | Extract to Folder | Extract an archive to a named folder |
| `Shift+F4` | New Text File + Edit | Create a blank text file and open it in TextEdit |
| `Cmd+I` | Get Info | Show detailed file information (size, dates, permissions) in an info panel |
| `Ctrl+Cmd+R` | Reveal in Finder | Show the selection in Finder |
| `Ctrl+Opt+O` | Reveal in Opposite Panel | Point the other panel at the cursor item — into the folder itself when the cursor is on a folder, otherwise into its containing folder |
| `Opt+Cmd+I` | File Permissions | Edit POSIX file permissions (added in v1.2.0) |
| `Opt+Cmd+J` | File History | List files you recently opened, copied, moved, renamed or deleted (shortcut added in v1.2.0) |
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
| `Ctrl+X` / `Ctrl+V` | Cut / Paste Files (aliases) | Same as `Cmd+X` / `Cmd+V` (not remappable) |
| `Ctrl+C` | Copy Paths | Copy the selected items' paths as text (not remappable) |
| `Cmd+A` | Select All | Mark every item in the current folder (pressing it again does not deselect) |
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
| `Ctrl+Q` | Preview Panel | Toggle the file preview panel |
| `Ctrl+G` | Thumbnail Grid | Toggle thumbnail grid mode |
| `Ctrl+T` | Folder Tree | Toggle the folder tree sidebar |
| `Cmd+=` | Increase Font Size | Make the file list font larger (max 24pt) |
| `Cmd+-` | Decrease Font Size | Make the file list font smaller (min 9pt) |
| `Ctrl+Opt+N` | Sort by Name | Sort the file list by filename (added in v1.2.0) |
| `Ctrl+Opt+S` | Sort by Size | Sort the file list by file size (added in v1.2.0) |
| `Ctrl+Opt+D` | Sort by Date | Sort the file list by modification date (added in v1.2.0) |
| `Ctrl+Opt+K` | Sort by Kind | Sort the file list by kind (added in v1.2.0) |
| `Opt+Shift+Cmd+T` | Theme Editor | Open the theme customization editor (added in v1.2.0) |
| `Cmd+?` | Unifyl Help | Open the in-app help (added in v1.2.0; toolbar `?` button mirrors this; not remappable) |
| `Opt+Cmd+R` | Restart Unifyl | Save the workspace and relaunch the app (Direct edition only; listed under General in Settings) |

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
| *(toolbar / menu)* | Recent Folders | Toolbar dropdown (clock-arrow icon, added in v1.2.0) plus `Go > Recent Folders` menu — frecency-ranked list of visited folders (up to 40 are remembered; the toolbar shows 10, the menu 12) |
| `Cmd+Shift+Down` | Download from Remote | Pull selected files from a remote panel down to local (added in v1.2.0) |
| `Cmd+Shift+Up` | Upload to Remote | Push selected files from local up to a remote panel (added in v1.2.0) |
| `Tab` | Switch Panel Focus | Toggle keyboard focus between left and right panels |
| `Cmd+G` | Go to Path | Type a path to jump to (not remappable; `Cmd+Shift+G` opens the same dialog) |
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
| Letters / digits | Type-ahead: jump to the first name starting with what you type |
| `Ctrl+Tab` / `Ctrl+Shift+Tab` | Next / previous tab |
| `Cmd+1` … `Cmd+9` | Jump to tab 1–9 in the active panel |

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
| `Ctrl+S` | Add to Smart Folder Cart | Add cursor/selected items to the Smart Folder cart |
| `Ctrl+F7` | Advanced Search (alias) | Same as `Cmd+Shift+F` (not remappable) |
| *(unassigned)* | Find Large Files | Find the largest files in a directory tree |
| *(unassigned)* | Smart Folders | Open Smart Folders |

---

## Compare

File and directory comparison tools.

| Shortcut | Command | Description |
|----------|---------|-------------|
| `Opt+Cmd+C` | Compare Files | Compare two selected files side by side (text diff) |
| *(unassigned)* | Compare with Selected | Diff the cursor file against the one picked with Select for Compare |
| *(unassigned)* | Compare Directories | Compare the directories in left and right panels |
| *(unassigned)* | Compare Directories (Mark Newer) | In each panel, mark the files that exist only there or are newer than the same-named file on the other side |
| *(unassigned)* | Compare Directories (Mark Different by Content) | Mark, on both sides, same-named files whose contents differ, plus files unique to each side |
| *(unassigned)* | 3-Way Merge | Open the 3-way file merge tool |
| *(unassigned)* | Diff Heatmap | Visualize differences as a heatmap |
| *(unassigned)* | Folder Sync | Synchronize directories between panels |

---

## Tools

Specialized utilities for file analysis and transformation.

| Shortcut | Command | Description |
|----------|---------|-------------|
| *(unassigned)* | Checksum | Calculate CRC32, MD5, SHA-1, SHA-256 and SHA-512 checksums |
| *(unassigned)* | Media Info | View media file metadata (resolution, codec, duration) |
| *(unassigned)* | Media Converter | Convert media files between formats |
| *(unassigned)* | Audio Converter | Convert audio files between formats |
| *(unassigned)* | Audio Metadata Editor | Edit audio file tags and metadata |
| *(unassigned)* | PDF Tools | Merge multiple PDFs or split a PDF into pages |
| *(unassigned)* | Hex Editor | Open the hex editor for binary file inspection |
| *(unassigned)* | Log Viewer | Open the real-time log viewer (tail -f equivalent) |
| *(unassigned)* | EXIF Editor | View and edit EXIF, GPS, and other image metadata |
| *(unassigned)* | Incremental Backup | Run delta-based incremental backups |
| *(unassigned)* | App Uninstaller | Completely uninstall macOS applications with all associated files |
| *(unassigned)* | Folder Report Export | Export directory analysis as a report |
| *(unassigned)* | Subtitle Preview | Preview subtitle files synced to video |
| *(unassigned)* | Statistics… | Your monthly usage statistics, kept on this Mac |
| *(unassigned)* | Reclaim Space… | Find space you can free up |
| `Ctrl+P` | Convert to PDF | Convert the cursor file to PDF (Pro; not remappable) |

Media Info, Media Converter, Audio Converter, Audio Metadata Editor and Subtitle Preview are in the Direct edition only.

> **Tip:** Unassigned shortcuts can be assigned in **Settings** > **Keyboard Shortcuts**. The Command Palette (`Cmd+Shift+P`) also lists most tools by name.

---

## Developer

Developer-oriented tools and integrations. These are in the Direct edition only; the Mac App Store edition does not include them.

| Shortcut | Command | Description |
|----------|---------|-------------|
| `Opt+Cmd+G` | Git Panel | Open the Git integration panel (status, stage, commit, push/pull) |
| *(unassigned)* | Git History | View Git commit history for the current repository |
| *(unassigned)* | Docker Container Explorer | Browse files inside Docker containers |
| *(unassigned)* | Process Map | View which processes have files open |
| *(unassigned)* | Port Viewer | View open network ports and sockets |
| *(unassigned)* | SSH Tunnel Manager | Manage SSH tunnel profiles (port forwarding) |

---

## Automation

Command palette, terminal, macros, and plugin management.

| Shortcut | Command | Description |
|----------|---------|-------------|
| `Cmd+Shift+P` | Command Palette | Open the searchable command palette (access any command by name) |
| `Opt+Cmd+T` | Terminal Panel | Toggle the bottom terminal panel (Direct edition only) |
| `` ` `` (backtick) | Quick Terminal | Open a quick terminal overlay (Direct edition only) |
| `Ctrl+Return` | Insert File Name | Insert the cursor item's name into the terminal (not remappable) |
| `Opt+Cmd+P` | Manage Plugins | Open the plugin manager |
| *(unassigned)* | Macro Recorder | Open the macro recorder |
| *(unassigned)* | Scheduled Tasks | View and manage scheduled automation tasks (Direct edition only) |
| *(unassigned)* | Manage Automations | Configure automation rules (Direct edition only) |
| *(unassigned)* | Reload All Plugins | Force-reload all installed plugins |

---

## Selection and Tags

macOS tag assignment. Tag shortcuts act on the cursor item only (not on marked items), and a colour replaces the item's existing tags. (Select All and Invert Selection are in the [Edit](#edit) table.)

| Shortcut | Command | Description |
|----------|---------|-------------|
| `Ctrl+1` | Tag: Red | Apply the Red macOS tag to the cursor item |
| `Ctrl+2` | Tag: Orange | Apply the Orange macOS tag |
| `Ctrl+3` | Tag: Yellow | Apply the Yellow macOS tag |
| `Ctrl+4` | Tag: Green | Apply the Green macOS tag |
| `Ctrl+5` | Tag: Blue | Apply the Blue macOS tag |
| `Ctrl+6` | Tag: Purple | Apply the Purple macOS tag |
| `Ctrl+7` | Tag: Gray | Apply the Gray macOS tag |
| `Ctrl+0` | Clear Tags | Remove all macOS tags from the cursor item |

### Selection Keys (Not Remappable)

| Key | Action |
|-----|--------|
| `Insert` | Toggle selection on cursor item and advance cursor to next item |
| `Space` | Toggle selection on cursor item and advance cursor; a file also opens in Quick Look, a folder gets its size calculated |
| `Shift+Up` / `Shift+Down` | Toggle selection on the cursor item and move the cursor up / down |
| `Shift+Page Up` / `Shift+Page Down` / `Shift+Home` / `Shift+End` | Toggle selection on every row from the cursor to one page up / down, or to the first / last item |
| keypad `+` / keypad `-` | Select by Pattern / Unselect by Pattern |
| keypad `*` | Invert Selection |
| `Ctrl+A` | Select All (alias) |

---

## Function Keys

Classic file manager function key mappings (F1-F8).

| Shortcut | Command | Description |
|----------|---------|-------------|
| `F1` | Help | Open the in-app help |
| `F2` | Inline Rename | Edit the cursor row's filename in place (Total Commander standard). Shift+Arrow extends the selection within the field, ⌘A selects all, Esc cancels. **Refresh moved to `⌘R` in 1.1.0.** |
| `F3` | Quick Look | Open the cursor item in an independent viewer window that survives app switching (Preview-app style). PDF, Office and iWork documents, and several marked files at once, open in Quick Look instead. For inline Quick Look, use `Space`. |
| `F4` | Edit | Open the cursor item in TextEdit |
| `F5` | Copy | Copy selected/cursor items to the opposite panel (overwrite/skip/rename dialog on conflict) |
| `F6` | Move | Move selected/cursor items to the opposite panel |
| `F7` | New Folder | Create a new folder; cursor lands on the new folder so Return / F2 act on it |
| `F8` | Delete | Move selected/cursor items to the Trash (`⌘⌫` and Forward Delete `⌦` are equivalent) |

> **Note:** On MacBooks with a Touch Bar, or if your keyboard requires `Fn` to access function keys, you can configure macOS to use function keys as standard keys: **System Settings** > **Keyboard** > **Keyboard Shortcuts** > **Function Keys** > enable "Use F1, F2, etc. keys as standard function keys."

---

## Total Commander Compatibility (added in v1.0.3)

Shortcuts familiar to Total Commander users are bound by default. All are remappable except those marked *not remappable*.

| Shortcut | Command | Description |
|----------|---------|-------------|
| `Shift+F5` | Duplicate in Same Folder | Create a copy of the cursor item alongside itself |
| `Alt+F5` | Compress to ZIP | Open the Compress dialog for the selected/cursor items |
| `Shift+F9` | Pack (alt) | Alternative pack binding |
| `Alt+F9` | Extract to Folder | Extract the selected/cursor archive into a folder |
| `Shift+F4` | New Text File + Edit | Create an empty text file and open it in TextEdit |
| `Shift+F6` | Rename (alt) | Alternative rename binding |
| `Ctrl+U` | Swap Panels | Swap the contents of the left and right panels |
| `Opt+←` | Copy Path to Opposite Panel | Sends the active panel's path to the opposite panel |
| `Opt+→` | Copy Path to Opposite Panel (mirror) | Same action as `Opt+←` (not remappable) |
| `Alt+Shift+Enter` | Compute All Folder Sizes | Calculate size of every subfolder in view |
| `Ctrl+\` | Go to Volume Root | Jump the active panel to the root of its current volume |
| `Ctrl+B` | Branch View | Flatten subdirectories into a single list |
| `Ctrl+M` | Multi-Rename (alias) | Open Multi-Rename (same as Cmd+Shift+R; not remappable) |
| `Insert` | Toggle Select + Advance Cursor | Classic TC marking key (not remappable) |

> **Note:** `Opt+←` / `Opt+→` were originally bound to `Ctrl+←` / `Ctrl+→` (matching Total Commander literally). They were rebound in v1.0.4 because macOS reserves `Ctrl+←` / `Ctrl+→` for Mission Control workspace switching and the original binding conflicted. See [Changelog](Changelog) for details.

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
| *(unassigned)* | Folder Heatmap | Visualize folder sizes as a treemap/heatmap |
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

> **Note:** Some of these shortcuts (like `Cmd+C`, `Cmd+V`, `Cmd+Z`) are the defaults of Unifyl's own file commands and are repurposed within Unifyl for file operations (copy files, paste files, undo file operation) but also serve their standard functions in text input contexts (e.g., renaming a file, typing in the filter bar).

---

## Customizing Keyboard Shortcuts

Unifyl lets you customize the shortcut of every command in its catalogue via **Settings** > **Keyboard Shortcuts** (or press `Cmd+,` and select the Keyboard Shortcuts tab).

### The Shortcut Editor

The keyboard shortcuts settings panel shows:

1. **Search field**: Filter the commands by name.
2. **Category list**: All commands are organized into categories (File, Edit, Navigate, AI, Tools, View, General, Navigation, Search, Compare, Developer, Automation, Selection, Function Keys, Analysis).
3. **Command table**: Each row shows:
   - **Command**: The command's name.
   - **Shortcut**: The currently assigned key combination, or **None**.
   - **Record**: The button that captures a new shortcut.
   - **Reset to default**: A button that appears only on rows you have changed; changed rows are also tinted.

### Assigning a New Shortcut

1. Click **Record** on the command's row.
2. Press the desired key combination on your keyboard (`Esc` cancels).
3. The new shortcut is applied immediately.

A single letter or digit without a modifier is refused (those keys jump to a file by name), as is a key the app cannot bind.

### Conflict Detection

When you assign a shortcut, Unifyl checks for conflicts:

- **App conflict**: If another command already uses that shortcut, a **Shortcut Conflict** alert names that command. **Reassign** moves the shortcut (the other command is left without one); **Cancel** keeps things as they were.
- **System conflict**: If the shortcut is reserved by macOS (see the list above), a warning appears and the assignment is blocked.
- **Fixed keys**: Keys the file panel handles itself and that cannot be remapped (for example `Ctrl+C`, `Cmd+G`, `Insert`, `Cmd+1`…`Cmd+9`) are blocked the same way.

### Resetting Shortcuts

| Action | Scope |
|--------|-------|
| **Reset to default** | The button on a changed row restores that command's default shortcut |
| **Reset "*category*" to Defaults** | Resets all commands in the selected category, after a confirmation |
| **Reset All to Defaults** | Resets every shortcut to factory defaults, after a confirmation |

### Unassigning a Shortcut

To remove a shortcut from a command (leaving it with no key binding):

1. Click **Record** on the command's row.
2. Press `Delete` (Backspace) to clear the assignment.
3. The command remains available from its menu item or the Command Palette (`Cmd+Shift+P`), where it has one.

### Storage

Custom keyboard shortcuts are stored in macOS UserDefaults under the key `com.unifyl.customKeyBindings`. Only modified bindings are stored -- unmodified commands use the built-in defaults. This means:

- Resetting to defaults clears the stored customizations.
- Commands added in app updates arrive with their default shortcuts; your stored customizations stay as they are.

> **Tip:** If you are migrating from another file manager, use the shortcut editor to match your muscle memory. For example, you might remap `F5` to something else if you are accustomed to a different copy shortcut.
