# Command Palette

The Command Palette is Unifyl's searchable command list — a keyboard-driven way to run a command by typing part of its name instead of hunting through menus or remembering its shortcut.

![Command Palette](images/command-palette.png)

---

## Table of Contents

- [Overview](#overview)
- [Opening the Command Palette](#opening-the-command-palette)
- [The Interface](#the-interface)
- [Searching Commands](#searching-commands)
  - [How Matching Works](#how-matching-works)
  - [Category Prefixes](#category-prefixes)
- [Command Categories](#command-categories)
  - [File](#file)
  - [Navigate](#navigate)
  - [View](#view)
  - [Edit](#edit)
  - [Tab](#tab)
  - [Panel](#panel)
  - [General](#general)
  - [Pro Tools](#pro-tools)
  - [AI](#ai)
- [Keyboard-Only Workflow](#keyboard-only-workflow)
- [Using as a Quick Launcher](#using-as-a-quick-launcher)
  - [Switch Theme](#switch-theme)
  - [Open Tool](#open-tool)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Tips and Tricks](#tips-and-tricks)

---

## Overview

The Command Palette lists about 140 commands (fewer in the Mac App Store edition, which leaves out the tools its sandbox cannot run). Instead of navigating menus or memorizing shortcuts, you can:

1. Press **Cmd+Shift+P** to open the palette
2. Type a few characters of what you want to do
3. Press **Return** to execute

You do not need the exact command name: typing "comp dir" finds "Compare Directories", and "hex" finds "Hex Editor".

---

## Opening the Command Palette

| Method | Action |
|--------|--------|
| **Cmd+Shift+P** | Default shortcut (remappable in Settings > Keyboard Shortcuts) |
| **Tools > Automation > Command Palette…** | Menu bar entry |
| **Toolbar ⋯ menu > Command Palette** | The toolbar's overflow menu |

The palette opens over the main window with the rest of the window dimmed. Clicking outside it closes it.

---

## The Interface

```
┌──────────────────────────────────────────────────────────┐
│  🔍  Search commands…                                    │
├──────────────────────────────────────────────────────────┤
│  FILE                                                    │
│  ▣  Copy to Opposite Panel                      ⌘D       │
│  ▣  Compare Files                               ⌥⌘C      │
│  NAVIGATE                                                │
│  ▣  Go Up                                       ⌘↑       │
│  PRO TOOLS                                               │
│  ▣  Hex Editor  PRO                                      │
│     ...                                                  │
└──────────────────────────────────────────────────────────┘
```

**Interface elements:**

| Element | Description |
|---------|-------------|
| **Search field** | Focused as soon as the palette opens; start typing immediately |
| **Group headers** | Results are grouped by category (File, Navigate, View, Edit, Tab, Panel, General, Pro Tools, AI) |
| **Command row** | Icon and the command's name, in the app's language |
| **PRO pill** | Shown on commands that need Unifyl Pro while Pro is not unlocked; running one opens the upgrade sheet |
| **Shortcut badge** | The command's keyboard shortcut, when it has one, shown on the right |

When nothing matches, the palette shows **No commands found**.

---

## Searching Commands

### How Matching Works

Search is case-insensitive and compares what you type against the command's displayed name and its English name. Results are ranked:

1. The name is exactly what you typed
2. The name starts with what you typed
3. The name contains what you typed
4. A word in the name starts with what you typed
5. Every word you typed appears somewhere in the name

The match is on whole characters in order, not on scattered letters — "cpy" does not find "Copy".

**Examples:**

| You Type | Finds | Why |
|----------|-------|-----|
| `new tab` | New Tab | Exact name |
| `hex` | Hex Editor | Name starts with "hex" |
| `rename` | Multi-Rename, Regex Rename with Preview, AI Smart Rename | "rename" appears in each name |
| `comp dir` | Compare Directories (and its Mark Newer / Mark Different by Content variants) | Both words appear in the name |
| `theme` | Theme Editor and every Theme: … command | "theme" appears in each name |

If Unifyl runs in another language, type the translated command name; the English name works as well.

### Category Prefixes

Type a category name followed by a colon to limit the list to that group. Anything after the colon is searched within the group.

| Prefix | Group |
|--------|-------|
| `file:` | File |
| `navigate:` | Navigate |
| `view:` | View |
| `edit:` | Edit |
| `tab:` | Tab |
| `panel:` | Panel |
| `general:` | General |
| `pro:` | Pro Tools |
| `ai:` | AI |

**Example:** `ai:` lists every AI command; `pro:hex` finds Hex Editor within Pro Tools.

---

## Command Categories

The palette's groups and the commands in each. A shortcut is listed where the command has one by default; every command can also be run from the palette without one. Commands marked *(Direct)* are not in the Mac App Store edition.

### File

| Command | Shortcut |
|---------|----------|
| Copy to Opposite Panel | Cmd+D |
| Move to Opposite Panel | Cmd+Shift+D |
| Delete Selected | Cmd+Delete |
| Open Selected | Cmd+O |
| New Folder | Cmd+Shift+N |
| Copy As… / Move As… | Ctrl+F5 / Ctrl+F6 |
| Edit Comment… | Ctrl+Z |
| Change Attributes… | Opt+Cmd+A |
| Calculate Occupied Space | Ctrl+L |
| File Permissions | — |
| Undo Last File Operation | Cmd+Z |
| Undo History | — |
| Compress… | — |
| Extract Here / Extract to New Folder | — |
| Test Archive Integrity | — |
| Download from Remote / Upload to Remote | — |
| Select for Compare | Ctrl+Opt+C |
| Compare with Selected | — |
| Compare Files | Opt+Cmd+C |
| Compare Directories / Compare Directories (Mark Newer) | — |
| Checksum Verification | — |
| Batch Change Extension | — |
| File Split / Merge | — |
| Text Tools | — |
| Regex Rename with Preview | — |
| Folder Sync | — |
| Diff Heatmap | — |
| File X-Ray (Binary Structure) | — |
| Tag Red, Tag Orange, Tag Yellow, Tag Green, Tag Blue, Tag Purple, Tag Gray | Ctrl+1 … Ctrl+7 |
| Clear Tags | Ctrl+0 |

### Navigate

| Command | Shortcut |
|---------|----------|
| Go Up | Cmd+Up |
| Go Back / Go Forward | Cmd+[ / Cmd+] |
| Go to Home | — |
| Bookmarks | Cmd+B |
| Directory Hotlist | Ctrl+D |
| Folder History | Opt+Down |
| Volumes for Left Panel / Volumes for Right Panel | Opt+F1 / Opt+F2 |
| Open Cursor Folder in Opposite Panel | Ctrl+Opt+Right |
| Exit Archive | — |
| Disconnect Remote Panel | — |
| Save Current Layout / Restore Layout | — |
| Git History *(Direct)* | — |

### View

| Command | Shortcut |
|---------|----------|
| Toggle Hidden Files | Cmd+Shift+. |
| Toggle Compact List Density | — |
| Sort by Name / Size / Date / Kind | — |
| Sort by Extension | Ctrl+Opt+E |
| Reverse Sort Order | Ctrl+Opt+R |
| Brief View | Ctrl+Opt+B |
| Linked Browsing | Opt+Cmd+L |
| Refresh Both Panels | — |
| Panels Above Each Other | — |
| Theme Editor | — |
| Theme: … (one per built-in theme) | — |

### Edit

| Command | Shortcut |
|---------|----------|
| Deselect All | Ctrl+Cmd+A |
| Restore Selection | Ctrl+Opt+/ |
| Select Same Name | — |
| Mirror Selection to Opposite Panel | — |
| Save Selection to File… / Load Selection from File… | — |
| Copy Listing (Name, Size, Date) | — |
| Save Listing to File… | — |
| Show Context Menu | Shift+F10 |

### Tab

| Command | Shortcut |
|---------|----------|
| New Tab | Cmd+T |
| Close Tab | Cmd+W |
| Reopen Closed Tab | Cmd+Shift+T |

### Panel

| Command | Shortcut |
|---------|----------|
| Switch Panel Focus | Tab |

### General

| Command | Shortcut |
|---------|----------|
| Open Command Palette | Cmd+Shift+P |
| File History | — |
| Statistics | — |
| Reclaim Space | — |
| Large File Finder | — |
| Folder Report Export | — |
| Convert Text Encoding to UTF-8 | — |
| Log Viewer (Tail File) | — |
| Tips | — |
| Toggle Terminal Panel *(Direct)* | Opt+Cmd+T |
| Toggle Quick Terminal *(Direct)* | ` (backtick) |
| Media Info, Media Converter, Subtitle Preview, Audio Converter, Audio Metadata Editor *(Direct)* | — |
| Git Panel *(Direct)* | — |
| Restart Unifyl *(Direct)* | Opt+Cmd+R |

### Pro Tools

| Command | Shortcut |
|---------|----------|
| Multi-Rename | Cmd+Shift+R |
| Search File Contents | Opt+Cmd+F |
| Find Duplicate Files | Cmd+Shift+U |
| Clipboard History | Ctrl+H |
| Compare Directories (Mark Different by Content) | — |
| 3-Way File Merge | — |
| Hex Editor | — |
| EXIF / Metadata Editor | — |
| PDF Merge / Split | — |
| Smart Folders | — |
| Folder Size Heatmap | — |
| File Monitor | — |
| Incremental Backup | — |
| App Uninstaller | — |
| Macro Recorder | — |
| Manage Automations / Run Automations on Selection *(Direct)* | — |
| Scheduled Tasks *(Direct)* | — |
| SSH Tunnel Manager *(Direct)* | — |
| Docker Container Explorer *(Direct)* | — |
| Process File Map (lsof) *(Direct)* | — |
| Port / Socket Viewer *(Direct)* | — |

### AI

| Command | Shortcut |
|---------|----------|
| AI Semantic Search | Opt+Cmd+S |
| AI Category Tags | — |
| AI Smart Rename | — |
| AI Smart Tagging | — |
| AI Natural Language Command | — |
| AI Summarize | — |
| AI Folder Suggestions | — |
| Find Similar Files | — |

---

## Keyboard-Only Workflow

The Command Palette works entirely from the keyboard:

| Step | Key | Action |
|------|-----|--------|
| 1 | **Cmd+Shift+P** | Open palette |
| 2 | Type characters | Filter commands |
| 3 | **Up/Down arrows** | Move through the results, in the order shown |
| 4 | **Return** | Execute selected command |
| 5 | **Esc** | Cancel and close |

The selection returns to the first result whenever the search text changes. You can also click a row to run it.

---

## Using as a Quick Launcher

### Recent Folders

Start typing a folder's name and the folders you visit most appear alongside the commands as **Recent Folder: *name***. Choose one to open it in the active panel. Up to eight are offered, ranked by how often and how recently you went there.

### Help

**Unifyl Help** opens the built-in manual (also F1 or ⌘?).

### Switch Theme

Type `theme` to see a **Theme: …** command for each built-in theme (for example Theme: Nord, Theme: Dracula). Choosing one switches to that theme.

### Open Tool

Type part of the tool's name to launch it:

| Input | Opens |
|-------|-------|
| `hex` | Hex Editor |
| `log` | Log Viewer (Tail File) |
| `exif` | EXIF / Metadata Editor |
| `checksum` | Checksum Verification |
| `git` | Git Panel, Git History *(Direct)* |
| `terminal` | Toggle Terminal Panel, Toggle Quick Terminal *(Direct)* |

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| **Cmd+Shift+P** | Open Command Palette |
| **Return** | Execute selected command |
| **Esc** | Close Command Palette |
| **Up/Down** | Navigate command list |

---

## Tips and Tricks

### Discovering keyboard shortcuts
Search for a command to see its shortcut badge on the right. To change a shortcut, use **Settings > Keyboard Shortcuts**.

### Chaining with other tools
Many palette commands open dialogs or tools that have their own keyboard workflows. For example: Cmd+Shift+P > "multi rename" > Return opens Multi-Rename, where you can continue working entirely with the keyboard.

### Pro commands
Commands that need Unifyl Pro stay in the list with a **PRO** pill, so you can see what is there. Running one without Pro opens the upgrade sheet instead.

---

*See also: [Settings > Keyboard Shortcuts](Settings#keyboard-shortcuts) for customizing shortcuts, [Themes and Customization](Themes-and-Customization) for theme switching, [Multi-Rename](Multi-Rename) for the rename tool.*
