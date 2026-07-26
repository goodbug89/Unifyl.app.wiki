# Dual-Pane Navigation

Unifyl Basic's dual-pane interface is designed for efficient file management. This page covers everything about navigating within and between panels, managing tabs, using bookmarks, saving workspaces, and activating preview and thumbnail modes.

![Unifyl Dual Pane Interface](images/hero-dual-pane.png)

---

## Table of Contents

- [Panel Basics](#panel-basics)
  - [Active and Inactive Panels](#active-and-inactive-panels)
  - [Switching Panels](#switching-panels)
  - [Panel Split Ratio](#panel-split-ratio)
- [Directory Navigation](#directory-navigation)
  - [Entering and Exiting Directories](#entering-and-exiting-directories)
  - [Navigation History](#navigation-history)
  - [Go to Folder](#go-to-folder)
  - [The Path Bar](#the-path-bar)
  - [Home and Special Locations](#home-and-special-locations)
- [Tab Management](#tab-management)
  - [Opening and Closing Tabs](#opening-and-closing-tabs)
  - [Switching Between Tabs](#switching-between-tabs)
  - [Tab State Independence](#tab-state-independence)
- [Bookmarks](#bookmarks)
  - [Accessing Bookmarks](#accessing-bookmarks)
  - [Adding Bookmarks](#adding-bookmarks)
  - [Managing Bookmarks](#managing-bookmarks)
- [Workspace Saving and Restoring](#workspace-saving-and-restoring)
  - [Automatic Session Restore](#automatic-session-restore)
  - [What Is Saved](#what-is-saved)
- [Preview Mode](#preview-mode)
  - [Enabling Preview](#enabling-preview)
  - [Supported Preview Types](#supported-preview-types)
  - [Quick Look Integration](#quick-look-integration)
- [Thumbnail Grid Mode](#thumbnail-grid-mode)
  - [Enabling Thumbnail Grid](#enabling-thumbnail-grid)
  - [Grid Behavior](#grid-behavior)
- [Folder Tree Sidebar](#folder-tree-sidebar)
- [Sort Order](#sort-order)
- [List Density](#list-density)
  - [Sorting by Column](#sorting-by-column)
  - [Sort Options](#sort-options)
  - [Per-Tab Sort Persistence](#per-tab-sort-persistence)
- [Hidden Files](#hidden-files)
- [Column Configuration](#column-configuration)

---

## Panel Basics

### Active and Inactive Panels

Unifyl displays two independent file panels side by side. At any time, exactly one panel is **active** (has keyboard focus):

- **Active panel**: Receives keyboard input, shows a highlighted cursor, and serves as the **source** for file operations.
- **Inactive panel**: Displays its content but does not respond to keyboard input. It serves as the **destination** for copy/move operations.

The active panel is visually distinguished by a more prominent border or title bar highlight. The inactive panel appears slightly dimmed.

### Switching Panels

| Method | Description |
|--------|-------------|
| `Tab` | Toggle focus between left and right panels |
| **Click** | Click anywhere inside the other panel to make it active |

When you switch panels, the cursor position in each panel is preserved. You can switch freely without losing your place.

### Panel Split Ratio

The divider between the left and right panels can be dragged to adjust the split ratio:

- **Drag the divider** left or right to give more space to one panel.
- The split ratio is saved automatically and restored on next launch.
- The default ratio is 50/50 (equal width).

> **Tip:** If you frequently work with one panel as a reference and the other as a working area, adjust the ratio to give the working panel more space (e.g., 60/40).

---

## Directory Navigation

### Entering and Exiting Directories

| Action | Shortcut | Description |
|--------|----------|-------------|
| Enter directory | `Return` or double-click | Enter the directory under the cursor |
| Go up (parent) | `Backspace` or `Cmd+Up` | Navigate to the parent directory |
| Go up via `..` | `Return` on the `..` entry | The `..` entry at the top of every file list navigates up |

When entering a directory:
- The file list updates to show the contents of the new directory.
- The path bar updates to reflect the new location.
- The cursor moves to the first item (or to a previously remembered position, if navigating back).

When navigating up:
- The cursor is placed on the directory you just exited, so you can easily re-enter it or continue navigating.

### Navigation History

Every panel maintains a **navigation history** (like a web browser):

| Action | Shortcut | Description |
|--------|----------|-------------|
| Go back | `Cmd+[` | Return to the previously visited directory |
| Go forward | `Cmd+]` | Go forward (after going back) |

The history is per-tab and per-panel. Each tab has its own independent navigation history. History is cleared when a tab is closed.

### Go to Folder

Press `Cmd+Shift+G` to open the **Go to Folder** dialog:

1. A text field appears where you can type or paste an absolute path.
2. Path auto-completion is supported -- press `Tab` to complete directory names.
3. Press `Return` to navigate to the specified path.
4. Press `Escape` to cancel.

Supported path formats:
- Absolute paths: `/Users/you/Documents/Projects`
- Home-relative paths: `~/Documents` (the `~` is expanded to your home directory)
- Paths with spaces: No quoting needed in the Go to Folder dialog

### The Path Bar

The path bar sits below the tab bar and shows the current directory as a **breadcrumb trail**:

```
/  >  Users  >  you  >  Documents  >  Projects
```

- **Click any segment** to navigate directly to that directory.
- **Click the folder icon** at the left to open the path as a text field for editing.
- The path bar updates in real-time as you navigate.

### Home and Special Locations

| Shortcut | Destination |
|----------|-------------|
| `Cmd+Shift+H` | Home directory (`~/`) |
| `Cmd+Shift+G` | Go to Folder dialog (type any path) |
| `Cmd+B` | Open Bookmarks panel |

---

## Tab Management

Each panel supports **multiple tabs**, allowing you to keep several directories open simultaneously within a single panel.

### Opening and Closing Tabs

| Action | Shortcut | Description |
|--------|----------|-------------|
| New tab | `Cmd+T` | Open a new tab in the active panel (starts at the current directory) |
| Close tab | `Cmd+W` | Close the active tab in the active panel |
| Close other tabs | -- | Right-click a tab header for context menu options |

When you close the last remaining tab in a panel, a new tab is automatically created at the home directory.

### Switching Between Tabs

| Action | Shortcut | Description |
|--------|----------|-------------|
| Next tab | `Ctrl+Tab` or click tab header | Switch to the next tab |
| Previous tab | `Ctrl+Shift+Tab` | Switch to the previous tab |
| Specific tab | Click its header | Direct selection |

### Tab State Independence

Each tab maintains its own:

- **Current directory**: Tabs can be in completely different directories.
- **Navigation history**: Each tab has its own back/forward history.
- **Sort order and direction**: One tab can be sorted by name ascending, another by date descending.
- **Filter**: Active filters are per-tab.
- **Selection and cursor**: Each tab remembers its selected items and cursor position.
- **Scroll position**: When switching back to a tab, you return to where you left off.

This independence means you can use tabs as "workspaces within a workspace" -- for example, keeping a tab open for your Downloads folder while working in project directories in other tabs.

---

## Bookmarks

Bookmarks provide quick access to directories you visit frequently.

### Accessing Bookmarks

Press `Cmd+B` to open the **Bookmarks** panel, which shows your saved bookmarks as a list. Click any bookmark to navigate directly to that directory.

### Adding Bookmarks

To bookmark the current directory:

1. Navigate to the directory you want to bookmark.
2. Use the **Go** menu > **Add Bookmark**, or the corresponding command in the Command Palette (`Cmd+Shift+P`, then type "bookmark").

### Managing Bookmarks

In the Bookmarks panel:

- **Click** a bookmark to navigate to it.
- **Right-click** a bookmark for options (remove, rename, reorder).
- Bookmarks are stored persistently and shared across all panels and tabs.

> **Tip:** Bookmark your most-used project directories, network shares, and cloud mount points for instant access. You can also access bookmarks from the **Go** menu in the menu bar.

---

## Workspace Saving and Restoring

### Automatic Session Restore

Unifyl automatically saves your workspace state when you quit and restores it on next launch. There is no manual "save" step required.

### What Is Saved

The following state is persisted across sessions:

| State | Saved? | Details |
|-------|--------|---------|
| Panel split ratio | Yes | The relative width of left vs. right panel |
| Active panel (left/right) | Yes | Which panel has keyboard focus |
| Tabs per panel | Yes | All open tabs in both panels |
| Active tab per panel | Yes | Which tab is active in each panel |
| Current directory per tab | Yes | The directory each tab is viewing |
| Sort order per tab | Yes | The sort column and ascending/descending direction |
| Show hidden files | Yes | Whether hidden files are visible |
| Font size | Yes | The panel font size setting |

| State | Not Saved | Why |
|-------|-----------|-----|
| Selection | Not saved | Selections are transient and cleared on directory reload |
| Cursor position | Not saved | Cursor is placed at the first item on reload |
| Filter text | Not saved | Filters are cleared on restart |
| Navigation history | Not saved | History is session-scoped |

You can also manually save and restore named layouts via **Navigation** > **Save Layout** and **Restore Layout** commands.

---

## Preview Mode

### Enabling Preview

Press `Ctrl+Q` to toggle the **Preview Panel** on the right side of the active panel:

![Unifyl Preview Mode](images/hero-preview.png)

When preview mode is active:
- A preview pane appears to the right of the file list.
- As you move the cursor to different files, the preview updates in real-time.
- The file list narrows to accommodate the preview panel.

Press `Ctrl+Q` again to close the preview panel and restore the full file list width.

### Supported Preview Types

| File Type | Preview Capability |
|-----------|--------------------|
| **Images** (PNG, JPEG, GIF, HEIC, WebP, SVG, TIFF) | Full image preview with scaling |
| **Text files** (TXT, MD, JSON, XML, YAML, Swift, Python, etc.) | Syntax-highlighted text preview |
| **PDFs** | Page-by-page PDF rendering |
| **Videos** (MP4, MOV, AVI) | Video thumbnail / player |
| **Audio** (MP3, FLAC, AAC, WAV) | Audio waveform / metadata |
| **Archives** (ZIP, 7z, TAR) | Contents listing |
| **Directories** | Item count and total size |
| **Unknown types** | File icon, size, and metadata |

### Quick Look Integration

Press `F3` (or `Space` on the cursor item in some configurations) to open the macOS **Quick Look** preview for the cursor item. This uses the system's Quick Look framework, which supports all file types that macOS can preview natively.

Quick Look opens as a floating overlay. Press `F3` or `Escape` to dismiss it.

---

## Thumbnail Grid Mode

### Enabling Thumbnail Grid

Press `Ctrl+G` to toggle **Thumbnail Grid Mode** in the active panel:

- The file list transforms into a visual grid of thumbnails.
- Particularly useful for directories containing images, screenshots, or design assets.
- Each thumbnail shows the file icon or image preview with the filename below.

Press `Ctrl+G` again to return to the standard list view.

### Grid Behavior

In thumbnail grid mode:

- **Navigation** works the same as in list view -- arrow keys, Return to enter, Backspace to go up.
- **Selection** works the same -- Insert, Space, Cmd+A.
- **Arrow keys** navigate in a 2D grid pattern (up/down/left/right move between rows and columns).
- **Sort order** affects the arrangement of thumbnails (e.g., sort by date to see the newest images first).
- **File operations** work identically -- F5, F6, F8 etc. apply to selected/cursor items.

> **Tip:** Thumbnail grid mode is excellent for quickly browsing through image directories. Combine it with the filter (`Cmd+F`) to show only specific file types (e.g., type "png" to see only PNG files).

---

## Folder Tree Sidebar

Press `Ctrl+T` to toggle the **Folder Tree** sidebar on the left side of the active panel:

- A hierarchical tree view of the directory structure appears.
- Click any folder in the tree to navigate the file list to that directory.
- Expand/collapse directories using disclosure triangles.
- The tree highlights the currently active directory.

This is useful for quickly jumping between different levels of a deep directory hierarchy without repeatedly pressing Backspace and Return.

---

## Sort Order

### Sorting by Column

Click any column header in the file list to sort by that column:

| Column | Sorts By |
|--------|----------|
| **Name** | Alphabetical order (locale-aware) |
| **Size** | File size in bytes |
| **Date Modified** | Last modification timestamp |
| **Kind** | File type/extension |

Click the same column header again to toggle between ascending and descending order. An arrow indicator in the column header shows the current sort direction.

### Sort Options

Additional sort options are available in the **View** menu:

| Shortcut | Sort Order |
|----------|------------|
| Via View menu | Sort by Name |
| Via View menu | Sort by Size |
| Via View menu | Sort by Date |
| Via View menu | Sort by Kind |

### Per-Tab Sort Persistence

Each tab remembers its own sort order independently. This means:

- Tab 1 can be sorted by Name ascending.
- Tab 2 (in the same panel) can be sorted by Date descending.
- Sort orders are saved when you quit and restored on next launch.

### How Folders Sort

Folders are pinned above files and **always sorted by name**, whatever column
you sorted by. Sorting by Size, Date or Kind reorders only the files. This is
Total Commander's default behaviour, restored deliberately in 1.6.0.

Only the Name column's direction applies to folders — Name descending reverses
them too. The `..` entry always comes first.

**The trade-off:** you cannot rank folders by their computed size. Turning on
folder sizes and clicking Size sorts the files by size and leaves the folders
alphabetical. Use [Folder Heatmap](Folder-Analysis) when the question is "which
folder is biggest".

---

## List Density

**View ▸ Compact List Density** — on by default since 1.6.0.

| | Compact | Comfortable |
|---|---|---|
| Row height at the default font | 19 px | 28 px |
| Icon size | 16 px | 20 px |
| macOS edge inset | none | standard |
| Files visible per screen | ~50% more | fewer, more airy |

Compact is what makes the panel match Total Commander's information density out
of the box. Comfortable is the original macOS-native spacing; the View menu and
the command palette switch between them, and the shortcut is rebindable in
Settings ▸ Key Bindings.

Pairs with the font size: `Cmd+−` steps the panel font down (range 9–24 pt) and
the row height follows it — one formula drives both the initial value and every
change, so two people at the same font size now see the same density.

> **The default panel font is 11 pt** as of 1.6.0, down from 13. If you ever
> adjusted the size yourself, your setting was kept.

---

## Hidden Files

Press `Cmd+Shift+.` to toggle the visibility of hidden files (files starting with `.`):

- When hidden files are **visible**: All files are shown, including dotfiles, `.DS_Store`, etc.
- When hidden files are **hidden**: Files starting with `.` are filtered out of the display.

The hidden files setting is global (applies to both panels, all tabs) and is saved across sessions.

> **Tip:** This shortcut matches the macOS Finder shortcut for showing/hiding hidden files, so the behavior is familiar.

---

## Column Configuration

The file list displays the following columns by default:

| Column | Description | Default Width |
|--------|-------------|---------------|
| **Icon** | File type icon (from macOS) | Fixed narrow |
| **Name** | Filename with extension | Flexible (takes remaining space) |
| **Extension** | File extension separately (optional) | 60px |
| **Size** | Human-readable file size | 80px |
| **Date Modified** | Last modification date and time | 140px |
| **Permissions** | POSIX permissions (e.g., rwxr-xr-x) | Optional, hidden by default |

Column widths are adjustable by dragging the column dividers. Your column width preferences are saved automatically.

In Smart Folder mode, an additional **Path** column appears showing the source directory of each file, since files in a Smart Folder can come from different directories.

---

## Navigation Shortcut Summary

| Shortcut | Action |
|----------|--------|
| `Tab` | Switch active panel |
| `Return` | Enter directory / open file |
| `Backspace` | Go to parent directory |
| `Cmd+Up` | Go to parent directory |
| `Cmd+[` | Navigate back |
| `Cmd+]` | Navigate forward |
| `Cmd+Shift+H` | Go to Home directory |
| `Cmd+Shift+G` | Go to Folder dialog |
| `Cmd+B` | Open Bookmarks |
| `Cmd+T` | New tab |
| `Cmd+W` | Close tab |
| `Ctrl+Tab` | Next tab |
| `Ctrl+Shift+Tab` | Previous tab |
| `Ctrl+Q` | Toggle Preview panel |
| `Ctrl+G` | Toggle Thumbnail Grid mode |
| `Ctrl+T` | Toggle Folder Tree sidebar |
| `Cmd+Shift+.` | Toggle hidden files |
| `Cmd+R` | Refresh current directory (was `F2` pre-1.1.0) |
| `Cmd+=` | Increase font size |
| `Cmd+-` | Decrease font size |
