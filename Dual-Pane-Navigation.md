# Dual-Pane Navigation

Unifyl's dual-pane interface is designed for efficient file management. This page covers everything about navigating within and between panels, managing tabs, using bookmarks, saving workspaces, and activating preview and thumbnail modes.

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
  - [Sorting by Column](#sorting-by-column)
  - [Sort Options](#sort-options)
  - [Per-Tab Sort Persistence](#per-tab-sort-persistence)
  - [How Folders Sort](#how-folders-sort)
- [List Density](#list-density)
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
- Each panel keeps a minimum width, so neither can be collapsed completely.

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
- The cursor starts on the `..` entry at the top of the list.

When navigating up (or going Back to the parent):
- The cursor is placed on the directory you just exited, so you can easily re-enter it or continue navigating.

### Navigation History

Every panel maintains a **navigation history** (like a web browser):

| Action | Shortcut | Description |
|--------|----------|-------------|
| Go back | `Cmd+[` | Return to the previously visited directory |
| Go forward | `Cmd+]` | Go forward (after going back) |

The history is per-tab and per-panel. Each tab has its own independent navigation history. History is cleared when a tab is closed.

To jump several steps at once, press `Opt+Down` (**Go ▸ Folder History**) or click the clock icon at the right end of the path bar: both list this tab's history, newest first.

### Go to Folder

Press `Cmd+Shift+G` (**Go ▸ Go to Folder…**) to open the **Go to Path** dialog:

1. A text field appears, pre-filled with the active panel's current path. Type or paste a path.
2. Press `Return` (or click **Go**) to navigate to the specified path.
3. Click **Cancel** to close the dialog without navigating.

Supported path formats:
- Absolute paths: `/Users/you/Documents/Projects`
- Home-relative paths: `~/Documents` (the `~` is expanded to your home directory)
- Relative paths: `Downloads` is resolved against the active panel's current directory
- Paths with spaces: No quoting needed; a Terminal-style `My\ Folder` is also accepted
- A `file://` URL pasted from another app

If the path does not exist, or points to a file rather than a folder, an error message says which.

### The Path Bar

The path bar sits below the tab bar. The folder you are in is its **title** — in larger type, and never cut off however narrow the panel is. After it, the **full path** to that folder follows in small monospace type, ending in the folder itself:

```
Projects   /  ›  Users  ›  you  ›  Documents  ›  Projects
```

- **Click the title or any folder in the path** to go there.
- **Click the chevron** between two folders to list the folders next to the following one, then pick a sibling folder in one click.
- When the panel is narrow, the path gives way from its start (the `/` end); the title stays whole.
- **Double-click the path bar**, or click the pencil icon that appears at its right end while you hover, to edit the path as text. Press `Return` to go there or `Escape` to cancel. `~` is expanded; a path that is not an existing folder beeps and stays in edit mode.
- **Click the clock icon** at the right end (shown once the tab has history) to pick from this tab's folder history.
- Inside a Git repository, the current branch is shown at the right end.
- The active panel is marked by an accent-coloured rule along its leading edge.

### Home and Special Locations

| Shortcut | Destination |
|----------|-------------|
| `Cmd+Shift+H` | Home directory (`~/`) |
| `Cmd+Shift+G` | Go to Folder dialog (type any path) |
| `Cmd+B` | Open the Bookmarks window |

---

## Tab Management

Each panel supports **multiple tabs**, allowing you to keep several directories open simultaneously within a single panel.

### Opening and Closing Tabs

| Action | Shortcut | Description |
|--------|----------|-------------|
| New tab | `Cmd+T` | Open a new tab in the active panel (starts at the current directory) |
| Close tab | `Cmd+W` | Close the active tab in the active panel |
| Reopen closed tab | `Cmd+Shift+T` | Reopen the most recently closed tab |
| Close other tabs | -- | Right-click a tab header for context menu options |

Closing the last remaining tab in a panel closes the window, as `Cmd+W` does elsewhere in macOS.

The tab context menu also has **Rename Tab…**, **Pin Tab**, **Duplicate Tab**, **Move to Other Panel**, **Close Tabs to the Right**, **Reveal in Finder** and **Copy Folder Path**.

### Switching Between Tabs

| Action | Shortcut | Description |
|--------|----------|-------------|
| Next tab | `Ctrl+Tab` or click tab header | Switch to the next tab |
| Previous tab | `Ctrl+Shift+Tab` | Switch to the previous tab |
| Specific tab | Click its header, or `Cmd+1` … `Cmd+9` | Direct selection |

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

Press `Cmd+B` (**Go ▸ Bookmarks…**) to open the **Folder Bookmarks** window. Your own bookmarks are listed under **My Bookmarks**; an **Auto-detected** section lists folders Unifyl found on this Mac. Click any bookmark to navigate the active panel directly to that directory.

### Adding Bookmarks

To bookmark the current directory:

1. Navigate to the directory you want to bookmark.
2. Press `Cmd+B` and click **Add Current** in the Bookmarks window.

To keep an auto-detected folder, right-click it and choose **Promote to Bookmark**.

### Managing Bookmarks

In the Bookmarks window:

- **Click** a bookmark to navigate to it.
- **Drag** rows to reorder them.
- **Right-click** a bookmark for **Move Up**, **Move Down**, **Rename Bookmark…** and **Remove**.
- Bookmarks are stored persistently and shared across all panels and tabs.

> **Tip:** Bookmark your most-used project directories, network shares, and cloud mount points for instant access. The window is also on the **Go** menu (**Go ▸ Bookmarks…**).

---

## Workspace Saving and Restoring

### Automatic Session Restore

Unifyl automatically saves your workspace state and restores it on next launch. There is no manual "save" step required.

### What Is Saved

The following state is persisted across sessions:

| State | Saved? | Details |
|-------|--------|---------|
| Active panel (left/right) | Yes | Which panel has keyboard focus |
| Tabs per panel | Yes | All open tabs in both panels |
| Active tab per panel | Yes | Which tab is active in each panel |
| Current directory per tab | Yes | The directory each tab is viewing |
| Sort order per tab | Yes | The sort column and ascending/descending direction |
| Pinned tabs and tab names | Yes | Pins and names you gave tabs |
| Column widths | Yes | Stored per panel |
| Show hidden files | Yes | Whether hidden files are visible |
| Font size | Yes | The panel font size setting |

| State | Not Saved | Why |
|-------|-----------|-----|
| Selection | Not saved | Selections are transient and cleared on directory reload |
| Cursor position | Not saved | Cursor is placed at the first item on reload |
| Filter text | Not saved | Filters are cleared on restart |
| Navigation history | Not saved | History is session-scoped |

You can also manually save and restore named layouts via **View ▸ Save Layout…** and **View ▸ Restore Layout…** (Pro).

---

## Preview Mode

### Enabling Preview

Press `Ctrl+Q` (**View ▸ Preview Panel**) to turn the **inactive panel** into a preview of the file under the cursor in the active panel:

![Unifyl Preview Mode](images/hero-preview.png)

When preview mode is active:
- The inactive panel shows a **Preview** header with the file name, and the preview below it.
- As you move the cursor to different files, the preview updates in real-time.
- The active panel keeps its full file list; switching panels with `Tab` swaps which side shows the preview.

Press `Ctrl+Q` again to turn preview mode off and bring back the panel's file list.

### Supported Preview Types

| File Type | Preview Capability |
|-----------|--------------------|
| **Images** (PNG, JPEG, GIF, HEIC, WebP, TIFF, SVG) | Full image preview with scaling |
| **Text and code** (TXT, XML, YAML, Swift, Python, etc.) | Syntax-highlighted text preview |
| **Markdown, JSON, CSV/TSV, plist, HTML** | Rendered or structured preview |
| **PDFs** | PDF rendering |
| **Office and iWork documents**, **HWP / HWPX** | Document preview |
| **Videos** (MP4, MOV, AVI, MKV, WebM, M4V) | Video player |
| **Archives** | Contents listing |
| **3D models, SQLite databases, fonts** | Model viewer, table browser, font sample |
| **Directories** | Size, dates, and a breakdown of the contents |
| **Other types** (including audio) | macOS Quick Look preview |

### Quick Look Integration

Press `F3` (View) to open the file under the cursor, or the marked files, in a viewer:

- PDFs, Office and iWork documents, and several marked files at once open in the macOS **Quick Look** panel.
- Other files open in Unifyl's own viewer window, which shows the same previews as the Preview Panel.
- A cloud-only file is downloaded first; a file inside an archive is extracted to a temporary copy first.

`Space` does not open Quick Look in Unifyl: it marks the item under the cursor (and computes a folder's size).

---

## Thumbnail Grid Mode

### Enabling Thumbnail Grid

Press `Ctrl+G` (**View ▸ Thumbnail Grid**) to toggle **Thumbnail Grid Mode** in the active panel:

- The file list transforms into a visual grid of thumbnails.
- Particularly useful for directories containing images, screenshots, or design assets.
- Each thumbnail shows the file icon or image preview with the filename below.

Press `Ctrl+G` again to return to the standard list view.

### Grid Behavior

In thumbnail grid mode:

- **Navigation** works the same as in list view -- arrow keys, Return to enter, Backspace to go up.
- **Selection** -- `Insert` marks the item and moves on; `Cmd+A` marks everything.
- **Arrow keys** navigate in a 2D grid pattern (up/down/left/right move between rows and columns).
- **Sort order** affects the arrangement of thumbnails (e.g., sort by date to see the newest images first).
- **File operations** work identically -- F5, F6, F8 etc. apply to selected/cursor items.

> **Tip:** Thumbnail grid mode is excellent for quickly browsing through image directories. Combine it with the filter (`Cmd+F`) to show only specific file types (e.g., type `*.png` to see only PNG files).

---

## Folder Tree Sidebar

Press `Ctrl+T` (**View ▸ Folder Tree**) to toggle the **Folder Tree** for the active panel:

- A hierarchical tree of the whole disk, starting at `/`, opens over the opposite panel.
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
| **Kind** | File type |
| **Extension** | File extension (when the Extension column is shown) |

Click the same column header again to toggle between ascending and descending order. An arrow indicator in the column header shows the current sort direction.

### Sort Options

The same sort orders are available from the keyboard and from **View ▸ Sort By**:

| Shortcut | Sort Order |
|----------|------------|
| `Ctrl+Opt+N` | Sort by Name |
| `Ctrl+Opt+S` | Sort by Size |
| `Ctrl+Opt+D` | Sort by Date |
| `Ctrl+Opt+K` | Sort by Kind |
| `Ctrl+Opt+E` | Sort by Extension |
| `Ctrl+Opt+R` | Reverse the current order |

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
| Row height at the default font | 17 px | 26 px |
| Icon size | 16 px | 20 px |
| macOS edge inset | none | standard |
| Files visible per screen | ~50% more | fewer, more airy |

Compact is what makes the panel match Total Commander's information density out
of the box. Comfortable is the original macOS-native spacing; the View menu and
the command palette switch between them. It has no default shortcut; you can
assign one in Settings ▸ Keyboard Shortcuts.

Pairs with the font size: `Cmd+−` steps the panel font down (range 9–24 pt) and
the row height follows it — one formula drives both the initial value and every
change, so two people at the same font size now see the same density.

> **The default panel font is 11 pt** as of 1.6.0, down from 13. If you ever
> adjusted the size yourself, your setting was kept.

---

## Hidden Files

Press `Cmd+Shift+.` to toggle the visibility of hidden files (files starting with `.`, and items macOS marks as hidden):

- When hidden files are **visible**: All files are shown, including dotfiles, `.DS_Store`, etc.
- When hidden files are **hidden**: Those items are filtered out of the display.

The hidden files setting is global (applies to both panels, all tabs) and is saved across sessions.

> **Tip:** This shortcut matches the macOS Finder shortcut for showing/hiding hidden files, so the behavior is familiar.

---

## Column Configuration

The file list displays the following columns by default:

| Column | Description | Default Width |
|--------|-------------|---------------|
| **Name** | File type icon and filename with extension (always shown) | 300px |
| **Size** | Human-readable file size | 80px |
| **Date Modified** | Last modification date and time | 150px |
| **Kind** | File type | 100px |

Optional columns, hidden by default: **Date Created**, **Extension**, **Permissions** (e.g., rwxr-xr-x), **Tags**, **Cloud status**, **Comment** and **Path**. Turn any column on or off in **Settings ▸ General ▸ File List Columns**, or right-click a column header.

Column widths are adjustable by dragging the column dividers. Widths are saved automatically for each panel; the header's right-click menu has **Reset Column Widths**.

In Smart Folder mode, the **Path** column is always shown, with the source directory of each file, since files in a Smart Folder can come from different directories.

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
| `Opt+Down` | Folder history |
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
