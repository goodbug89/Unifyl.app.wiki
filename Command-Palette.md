# Command Palette

The Command Palette is Unifyl's universal command launcher — a keyboard-driven interface for accessing any command, tool, setting, or action in the application without navigating menus or remembering shortcuts.

![Command Palette](images/command-palette.png)

---

## Table of Contents

- [Overview](#overview)
- [Opening the Command Palette](#opening-the-command-palette)
- [The Interface](#the-interface)
- [Searching Commands](#searching-commands)
  - [Fuzzy Search](#fuzzy-search)
  - [Search Syntax](#search-syntax)
  - [Category Prefixes](#category-prefixes)
- [Command Categories](#command-categories)
  - [File Operations](#file-operations)
  - [Navigation](#navigation)
  - [View](#view)
  - [Search](#search)
  - [Compare](#compare)
  - [Tools](#tools)
  - [Developer](#developer)
  - [Automation](#automation)
  - [Settings](#settings)
  - [Theme](#theme)
  - [Window](#window)
- [Keyboard-Only Workflow](#keyboard-only-workflow)
- [Recently Used Commands](#recently-used-commands)
- [Using as a Quick Launcher](#using-as-a-quick-launcher)
  - [Open File or Folder](#open-file-or-folder)
  - [Go to Bookmark](#go-to-bookmark)
  - [Switch Theme](#switch-theme)
  - [Open Tool](#open-tool)
  - [Run Macro](#run-macro)
- [AI Natural Language Commands](#ai-natural-language-commands)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Tips and Tricks](#tips-and-tricks)

---

## Overview

The Command Palette provides instant access to 200+ commands in Unifyl. Instead of navigating through menu hierarchies or memorizing dozens of keyboard shortcuts, you can:

1. Press **Cmd+Shift+P** to open the palette
2. Type a few characters of what you want to do
3. Press **Return** to execute

The palette uses fuzzy matching — you do not need to type the exact command name. Typing "comp dir" matches "Compare Directories", and "hex" matches "Open Hex Editor".

---

## Opening the Command Palette

| Method | Action |
|--------|--------|
| **Cmd+Shift+P** | Primary shortcut (always available) |
| **Automation > Command Palette** | Menu bar entry |
| **Toolbar button** | If the Command Palette button is added to the toolbar |

The palette opens as a floating panel centered at the top of the active window, similar to Spotlight or VS Code's command palette.

---

## The Interface

```
┌───────────────────────────────────────────────────────────────┐
│  🔍  Type a command...                                    ✕   │
├───────────────────────────────────────────────────────────────┤
│  ★  Compare Files                              Cmd+D          │
│  ★  Compare Directories                        Cmd+Opt+D      │
│     Compress Selected Files                    Cmd+Shift+C    │
│     Copy Files                                 F5             │
│     Copy Path to Clipboard                     Cmd+Opt+C      │
│     Create New Folder                          Cmd+Shift+N    │
│     ...                                                       │
├───────────────────────────────────────────────────────────────┤
│  120+ commands available  │  ↑↓ Navigate  │  ⏎ Execute        │
└───────────────────────────────────────────────────────────────┘
```

**Interface elements:**

| Element | Description |
|---------|-------------|
| **Search field** | Text input with auto-focus; start typing immediately |
| **Command list** | Scrollable list of matching commands |
| **Command name** | The command's display name |
| **Shortcut badge** | Keyboard shortcut (if assigned) shown on the right |
| **Star icon** | Indicates recently used commands (appear first) |
| **Category badge** | Small colored label showing the command's category |
| **Status bar** | Shows total matching commands and navigation hints |

---

## Searching Commands

### Fuzzy Search

The Command Palette uses intelligent fuzzy matching that:

- Matches characters in order but not necessarily consecutively
- Prioritizes matches at word boundaries
- Ranks by relevance (exact matches > prefix matches > fuzzy matches)
- Is case-insensitive

**Examples:**

| You Type | Top Match | Why |
|----------|-----------|-----|
| `comp dir` | Compare Directories | Matches "comp" in Compare, "dir" in Directories |
| `hex` | Open Hex Editor | Matches "Hex" |
| `cpy` | Copy Files | Matches "C", "p", "y" in "Copy" |
| `git push` | Git: Push | Matches "git" and "push" |
| `theme dark` | Set Theme: Midnight | Matches theme-related command with "dark" |
| `rnm` | Multi-Rename | Matches "R", "n", "m" in "Rename" |
| `new tab` | New Tab | Exact word match |

### Search Syntax

**Special search operators:**

| Operator | Example | Description |
|----------|---------|-------------|
| `>` prefix | `>git` | Show only commands from a specific category |
| `@` prefix | `@bookmark` | Search bookmarks and locations |
| `#` prefix | `#macro` | Search saved macros |
| `:` prefix | `:settings` | Jump directly to a settings section |
| Plain text | `compare` | Search all commands by name |

### Category Prefixes

Use the `>` prefix to filter by category:

| Prefix | Category |
|--------|----------|
| `>file` | File operations |
| `>nav` or `>go` | Navigation |
| `>view` | View options |
| `>search` | Search commands |
| `>compare` or `>diff` | Comparison tools |
| `>tools` | Utility tools |
| `>dev` | Developer tools |
| `>auto` | Automation |
| `>settings` or `>pref` | Settings |
| `>theme` | Theme switching |
| `>window` | Window management |

**Example:** Typing `>dev` shows only Developer category commands (Git, Docker, SSH, etc.).

---

## Command Categories

### File Operations

| Command | Shortcut | Description |
|---------|----------|-------------|
| New Tab | Cmd+T | Open a new tab |
| Close Tab | Cmd+W | Close the current tab |
| New Folder | Cmd+Shift+N | Create a new folder |
| Copy Files | F5 | Copy selected files to other pane |
| Move Files | F6 | Move selected files to other pane |
| Delete Files | Cmd+Delete | Move to Trash |
| Rename | Return | Inline rename |
| Multi-Rename | Ctrl+M | Open Multi-Rename tool |
| Compress | Cmd+Shift+C | Create archive from selection |
| Get Info | Cmd+I | File information |
| Duplicate | Cmd+D | Duplicate selected files |
| Create Alias | Cmd+L | Create symbolic link |
| Copy Path | Cmd+Opt+C | Copy file path to clipboard |
| Copy Name | Cmd+Shift+C | Copy filename to clipboard |

### Navigation

| Command | Shortcut | Description |
|---------|----------|-------------|
| Go Back | Cmd+[ | Navigate to previous directory |
| Go Forward | Cmd+] | Navigate to next directory |
| Go Up | Cmd+Up | Navigate to parent directory |
| Go Home | Cmd+Shift+H | Navigate to home directory |
| Go to Folder | Cmd+G | Open "Go to Folder" dialog |
| Go to Desktop | Cmd+Shift+D | Navigate to Desktop |
| Go to Downloads | Cmd+Shift+L | Navigate to Downloads |
| Go to Documents | Cmd+Shift+O | Navigate to Documents |
| Go to Applications | Cmd+Shift+A | Navigate to Applications |
| Open Bookmark | — | Select from saved bookmarks |
| Switch Pane | Tab | Move focus between panes |
| Focus Path Bar | Cmd+Opt+P | Focus the path bar for editing |

### View

| Command | Shortcut | Description |
|---------|----------|-------------|
| Toggle Hidden Files | Cmd+Shift+. | Show/hide hidden files |
| Toggle Dual Pane | Cmd+Opt+2 | Switch between single and dual pane |
| Toggle Preview | Cmd+Shift+I | Show/hide file preview panel |
| Toggle Thumbnails | — | Show/hide image thumbnails in list |
| Sort by Name | — | Sort file list by name |
| Sort by Date | — | Sort file list by modification date |
| Sort by Size | — | Sort file list by file size |
| Sort by Extension | — | Sort file list by file extension |
| Increase Font Size | Cmd+= | Increase file list font |
| Decrease Font Size | Cmd+- | Decrease file list font |
| Reset Font Size | Cmd+0 | Reset to default font size |

### Search

| Command | Shortcut | Description |
|---------|----------|-------------|
| Filter | Cmd+F | Activate real-time filename filter |
| Advanced Search | Cmd+Shift+F | Open Advanced Search panel |
| Search File Contents | — | Full-text content search |
| AI Semantic Search | — | AI-powered semantic file search |
| Find Duplicates | — | Launch duplicate file finder |

### Compare

| Command | Shortcut | Description |
|---------|----------|-------------|
| Compare Files | Cmd+D | Open file diff viewer |
| Compare Binary | Cmd+Shift+D | Open hex comparison |
| Compare Directories | Cmd+Opt+D | Open directory comparison |
| Compare Images | — | Open image overlay comparison |
| Synchronize Folders | Cmd+Opt+S | Open folder sync |
| 3-Way Merge | Cmd+Opt+M | Open 3-way merge tool |

### Tools

| Command | Shortcut | Description |
|---------|----------|-------------|
| Checksum | — | Calculate file checksums |
| Open Hex Editor | — | Open file in hex editor |
| Open Log Viewer | — | Open real-time log viewer |
| Open EXIF Editor | — | Edit image EXIF metadata |
| Incremental Backup | — | Run incremental backup |
| QR Code Generator | — | Generate QR code from text/URL |
| Media Info | — | Show media file information |

### Developer

| Command | Shortcut | Description |
|---------|----------|-------------|
| Git: Status | — | Show Git status panel |
| Git: Commit | — | Open Git commit dialog |
| Git: Push | — | Push to remote |
| Git: Pull | — | Pull from remote |
| Git: Stage File | — | Stage selected file |
| Git: Unstage File | — | Unstage selected file |
| Docker: List Containers | — | Show running Docker containers |
| SSH: Connect | — | Open SSH connection manager |
| SSH: Tunnel Manager | — | Manage SSH port forwarding |

### Automation

| Command | Shortcut | Description |
|---------|----------|-------------|
| Open Terminal | Cmd+Opt+T | Toggle inline terminal |
| Run Macro | — | Execute a saved macro |
| Record Macro | — | Start/stop macro recording |
| Open Scheduler | — | Open task scheduler |
| Plugin Manager | — | Open plugin management |

### Settings

| Command | Shortcut | Description |
|---------|----------|-------------|
| Open Settings | Cmd+, | Open Settings window |
| Settings: General | — | Jump to General tab |
| Settings: Terminal | — | Jump to Terminal tab |
| Settings: File Colors | — | Jump to File Colors tab |
| Settings: AI | — | Jump to AI tab |
| Settings: Keyboard Shortcuts | — | Jump to Keyboard Shortcuts tab |
| Settings: Icon Themes | — | Jump to Icon Themes tab |

### Theme

| Command | Shortcut | Description |
|---------|----------|-------------|
| Set Theme: Default | — | Switch to Default theme |
| Set Theme: Classic Navy | — | Switch to Classic Navy theme |
| Set Theme: Midnight | — | Switch to Midnight theme |
| Set Theme: Nord | — | Switch to Nord theme |
| Set Theme: Solarized Light | — | Switch to Solarized Light theme |
| Set Theme: Solarized Dark | — | Switch to Solarized Dark theme |
| Set Theme: Monokai | — | Switch to Monokai theme |
| Set Theme: Dracula | — | Switch to Dracula theme |
| Set Theme: One Dark | — | Switch to One Dark theme |
| Set Theme: Gruvbox | — | Switch to Gruvbox theme |
| Set Theme: Catppuccin | — | Switch to Catppuccin theme |
| Set Theme: Tokyo Night | — | Switch to Tokyo Night theme |
| Appearance: Light | — | Switch to Light mode |
| Appearance: Dark | — | Switch to Dark mode |
| Appearance: Auto | — | Switch to Auto mode |
| Open Theme Editor | — | Open the custom theme editor |

### Window

| Command | Shortcut | Description |
|---------|----------|-------------|
| Close All Viewers | Cmd+Opt+W | Close all viewer windows |
| Minimize | Cmd+M | Minimize window |
| Zoom | — | Toggle window zoom (maximize) |
| Enter Full Screen | Cmd+Ctrl+F | Toggle fullscreen mode |
| Save Workspace | — | Save current tab/pane layout |
| Load Workspace | — | Restore a saved workspace layout |

---

## Keyboard-Only Workflow

The Command Palette is designed for a complete keyboard-driven workflow:

| Step | Key | Action |
|------|-----|--------|
| 1 | **Cmd+Shift+P** | Open palette |
| 2 | Type characters | Filter commands |
| 3 | **Up/Down arrows** | Navigate results |
| 4 | **Return** | Execute selected command |
| 5 | **Esc** | Cancel and close |

**Additional keyboard interactions:**

| Key | Action |
|-----|--------|
| **Tab** | Auto-complete to the top match (fills search field) |
| **Cmd+Backspace** | Clear the search field |
| **Cmd+Up** | Jump to first result |
| **Cmd+Down** | Jump to last result |
| **Page Up / Page Down** | Scroll results by page |

**Tip:** You never need to use the mouse. The palette is designed so that every action can be discovered and executed with the keyboard alone.

---

## Recently Used Commands

The Command Palette remembers your recently executed commands and surfaces them at the top of the list:

- **Empty search field:** Shows up to 10 most recently used commands, marked with a star icon
- **While typing:** Recent matches are boosted in ranking, appearing higher than equally-relevant non-recent commands
- **Persistence:** Recent commands are saved across application restarts

This means the commands you use most frequently become easier to access over time — often just Cmd+Shift+P followed by Return to repeat the last command.

---

## Using as a Quick Launcher

Beyond executing built-in commands, the Command Palette serves as a quick launcher for various resources:

### Open File or Folder

Type `@` followed by a path segment to search for files and folders:

| Input | Behavior |
|-------|----------|
| `@downloads` | Navigate to ~/Downloads |
| `@project/src` | Navigate to a bookmarked path containing "project/src" |
| `@readme` | Navigate to any bookmarked location matching "readme" |

### Go to Bookmark

Type `@` to list all saved bookmarks. Start typing to filter:

```
@proj     →  Shows: /Users/me/Projects (bookmarked)
@nas      →  Shows: smb://nas.local/share (bookmarked remote)
```

### Switch Theme

Type `theme` to see all theme-switching commands. Select one to switch instantly with live preview — the theme changes as you highlight each option with arrow keys, and reverts if you press Esc.

### Open Tool

Type the tool name to launch it:

| Input | Opens |
|-------|-------|
| `hex` | Hex Editor (for selected file) |
| `log` | Log Viewer |
| `exif` | EXIF Editor |
| `checksum` | Checksum Calculator |
| `git` | Git Panel |
| `terminal` | Inline Terminal |

### Run Macro

Type `#` followed by a macro name to run a saved macro:

```
#cleanup   →  Runs the "cleanup" macro
#organize  →  Runs the "organize files" macro
```

---

## AI Natural Language Commands

When the AI engine is enabled, the Command Palette supports natural language input. Instead of knowing the exact command name, you can describe what you want to do:

| Natural Language Input | Interpreted Command |
|-----------------------|-------------------|
| "show me hidden files" | Toggle Hidden Files |
| "compare these two folders" | Compare Directories |
| "make a zip of selected files" | Compress Selected Files |
| "find large files over 1GB" | Advanced Search (pre-configured for size > 1GB) |
| "rename photos with dates" | Multi-Rename (EXIF Date mode) |
| "connect to my server" | SSH: Connect |
| "sort by newest first" | Sort by Date (descending) |

Natural language processing runs locally using CoreML. A small indicator shows when AI interpretation is active. If the AI interpretation is wrong, you can still scroll through the traditional command list.

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| **Cmd+Shift+P** | Open/close Command Palette |
| **Return** | Execute selected command |
| **Esc** | Close Command Palette |
| **Up/Down** | Navigate command list |
| **Tab** | Auto-complete |
| **Cmd+Backspace** | Clear search |
| **Page Up/Down** | Scroll by page |

---

## Tips and Tricks

### Discovering keyboard shortcuts
The Command Palette is an excellent way to discover keyboard shortcuts. Search for any command to see its assigned shortcut displayed on the right side. This is faster than browsing Settings > Keyboard Shortcuts.

### Repeating the last command
Press **Cmd+Shift+P** then immediately **Return** to repeat your most recently executed command.

### Theme preview
When browsing theme commands, the application live-previews each theme as you highlight it with arrow keys. Press Return to confirm, or Esc to revert to the previous theme.

### Chaining with other tools
Many palette commands open dialogs or tools that have their own keyboard workflows. For example: Cmd+Shift+P > "multi rename" > Return opens Multi-Rename, where you can continue working entirely with the keyboard.

### Command Palette in any context
The Command Palette works from any context in Unifyl — main window, viewer windows, settings, or while inside an archive. Some commands may be disabled depending on context (e.g., "Compare Files" requires files to be selected).

---

*See also: [Settings > Keyboard Shortcuts](Settings.md#keyboard-shortcuts) for customizing shortcuts, [Themes and Customization](Themes-and-Customization.md) for theme switching, [Multi-Rename](Multi-Rename.md) for the rename tool.*
