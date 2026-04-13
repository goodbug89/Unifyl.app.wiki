# Settings

Unifyl's Settings window provides centralized configuration for all aspects of the application. It is organized into 7 tabs, each covering a distinct area of customization.

**Opening Settings:** Press **Cmd+,** or choose the app menu > **Settings...**

![Keyboard Shortcuts](images/keyboard-shortcuts.png)

---

## Table of Contents

- [Overview](#overview)
- [General](#general)
  - [Language](#language)
  - [Appearance](#appearance)
  - [File List Options](#file-list-options)
  - [Default Sort](#default-sort)
  - [Hidden Files](#hidden-files)
  - [Startup Behavior](#startup-behavior)
  - [Updates](#updates)
- [Terminal](#terminal)
  - [Shell Selection](#shell-selection)
  - [Font and Size](#font-and-size)
  - [Colors](#colors)
  - [Behavior](#behavior)
  - [Variable Insertion](#variable-insertion)
- [File Colors](#file-colors)
  - [Category Colors](#category-colors)
  - [Custom Color Rules](#custom-color-rules)
  - [Color Toggle](#color-toggle)
- [AI](#ai)
  - [AI Model Provider](#ai-model-provider)
  - [AI Features Toggle](#ai-features-toggle)
  - [Privacy Settings](#privacy-settings)
  - [Performance](#performance)
- [Companion](#companion)
  - [iOS Companion App](#ios-companion-app)
  - [Pairing](#pairing)
  - [Sync Settings](#sync-settings)
- [Keyboard Shortcuts](#keyboard-shortcuts)
  - [The Shortcut List](#the-shortcut-list)
  - [Remapping a Shortcut](#remapping-a-shortcut)
  - [Recording a New Shortcut](#recording-a-new-shortcut)
  - [Conflict Detection](#conflict-detection)
  - [Resetting Shortcuts](#resetting-shortcuts)
  - [Searching Shortcuts](#searching-shortcuts)
  - [Command Categories](#command-categories)
- [Icon Themes](#icon-themes)
  - [Selecting an Icon Theme](#selecting-an-icon-theme)
  - [Built-in Themes](#built-in-themes)
  - [Preset Downloads](#preset-downloads)
  - [Custom SVG Themes](#custom-svg-themes)
  - [Icon Theme Management](#icon-theme-management)

---

## Overview

The Settings window uses a tab bar at the top with 7 tabs:

```
┌─────────────────────────────────────────────────────────────────────┐
│  [General] [Terminal] [File Colors] [AI] [Companion] [Shortcuts] [Icons]  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│                    (tab content area)                                 │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

All settings changes take effect immediately — there is no "Apply" or "Save" button. Changes are persisted automatically.

**Quick access:** Use the Command Palette (Cmd+Shift+P) and type the setting name to jump directly to the relevant tab and section.

---

## General

The General tab covers application-wide preferences including language, appearance, file list behavior, sorting, and startup options.

### Language

| Setting | Options | Default |
|---------|---------|---------|
| **Application language** | English, Korean (한국어), Japanese (日本語), Chinese Simplified (简体中文), Chinese Traditional (繁體中文), German, French, Spanish | System language |

Changing the language updates all menus, labels, dialogs, and messages. A restart is recommended for full effect, though most UI elements update immediately.

### Appearance

| Setting | Options | Default |
|---------|---------|---------|
| **Appearance mode** | Light, Dark, Auto (follow system) | Auto |
| **Theme** | 12 built-in + custom themes | Default |
| **Window opacity** | 50% - 100% slider | 100% |
| **Sidebar transparency** | On/Off | Off |

See [Themes and Customization](Themes-and-Customization.md) for detailed theme information.

### File List Options

| Setting | Description | Default |
|---------|-------------|---------|
| **Show file extensions** | Display file extensions in the name column | On |
| **Show file size** | Display the size column | On |
| **Show modification date** | Display the date column | On |
| **Show permissions** | Display Unix permissions column | Off |
| **Show owner** | Display file owner column | Off |
| **Show icon** | Display file type icon | On |
| **Show thumbnail** | Display image thumbnails instead of generic icons | Off |
| **Thumbnail size** | Small (16px), Medium (24px), Large (32px), Extra Large (48px) | Medium |
| **Alternate row colors** | Zebra striping on the file list | On |
| **Grid lines** | Show horizontal/vertical grid lines | Horizontal only |
| **Date format** | Relative ("2 hours ago"), Short ("03/15"), Medium ("Mar 15, 2024"), Long ("March 15, 2024 2:30 PM") | Medium |
| **Size format** | Decimal (1000-based: KB, MB, GB) or Binary (1024-based: KiB, MiB, GiB) | Decimal |
| **Single-click behavior** | Select (default) or Open | Select |
| **Double-click behavior** | Open (default) or Enter folder/run | Open |

### Default Sort

| Setting | Options | Default |
|---------|---------|---------|
| **Sort by** | Name, Date Modified, Date Created, Size, Extension, Kind | Name |
| **Sort direction** | Ascending, Descending | Ascending |
| **Folders first** | Always show folders before files | On |
| **Natural sort** | Sort numbers naturally (1, 2, 10 vs. 1, 10, 2) | On |
| **Case sensitivity** | Case-sensitive or case-insensitive name sorting | Case-insensitive |

### Hidden Files

| Setting | Description | Default |
|---------|-------------|---------|
| **Show hidden files** | Display files starting with `.` and system hidden files | Off |
| **Show system files** | Display macOS system files (.DS_Store, .Spotlight-V100, etc.) | Off |
| **Custom hidden patterns** | Additional patterns to hide (glob syntax) | `.git`, `node_modules` |

The hidden files toggle can also be quickly toggled with **Cmd+Shift+.** from the file list.

### Startup Behavior

| Setting | Options | Default |
|---------|---------|---------|
| **On startup** | Open home directory, Open last used directory, Open specific directory, Restore last session (all tabs) | Restore last session |
| **Default startup path** | Path to open when "Open specific directory" is selected | ~ (Home) |
| **Pane layout** | Single pane, Dual pane | Dual pane |
| **Restore window position** | Remember window position and size | On |
| **Open at login** | Launch Unifyl when macOS starts | Off |

### Updates

| Setting | Description | Default |
|---------|-------------|---------|
| **Check for updates** | Automatically check for updates (Sparkle framework) | On |
| **Update frequency** | Daily, Weekly, Monthly | Weekly |
| **Include beta versions** | Receive pre-release updates | Off |

---

## Terminal

The Terminal tab configures the inline terminal panel that appears at the bottom of the main window.

### Shell Selection

| Setting | Options | Default |
|---------|---------|---------|
| **Shell** | zsh, bash, fish, sh, Custom | zsh (system default) |
| **Custom shell path** | Path to custom shell binary | — |
| **Login shell** | Use the shell as a login shell (-l flag) | On |

### Font and Size

| Setting | Options | Default |
|---------|---------|---------|
| **Font** | Any installed monospace font | SF Mono |
| **Font size** | 8pt - 24pt | 12pt |
| **Line spacing** | 1.0 - 2.0 | 1.2 |
| **Cursor style** | Block, Underline, Bar | Block |
| **Cursor blink** | On/Off | On |

### Colors

The terminal supports custom color schemes with 16 ANSI colors:

| Color Index | Name | Default (Dark) | Default (Light) |
|-------------|------|----------------|-----------------|
| 0 | Black | `#1E1E1E` | `#000000` |
| 1 | Red | `#FF6B6B` | `#CC0000` |
| 2 | Green | `#69DB7C` | `#00730A` |
| 3 | Yellow | `#FFD43B` | `#856600` |
| 4 | Blue | `#74C0FC` | `#0055CC` |
| 5 | Magenta | `#DA77F2` | `#8800AA` |
| 6 | Cyan | `#66D9E8` | `#007070` |
| 7 | White | `#E9ECEF` | `#CCCCCC` |
| 8 | Bright Black | `#495057` | `#666666` |
| 9 | Bright Red | `#FF8787` | `#FF0000` |
| 10 | Bright Green | `#8CE99A` | `#00CC00` |
| 11 | Bright Yellow | `#FFE066` | `#CCCC00` |
| 12 | Bright Blue | `#91D5FF` | `#0088FF` |
| 13 | Bright Magenta | `#E599F7` | `#CC00CC` |
| 14 | Bright Cyan | `#99E9F2` | `#00CCCC` |
| 15 | Bright White | `#F8F9FA` | `#FFFFFF` |

Additional color settings:

| Setting | Description | Default |
|---------|-------------|---------|
| **Background** | Terminal background color | Theme-dependent |
| **Foreground** | Default text color | Theme-dependent |
| **Selection** | Selected text background | Semi-transparent blue |
| **Cursor** | Cursor color | Accent color |

**Presets:** Choose from built-in color presets (Solarized, Monokai, Dracula, Nord, One Dark, Gruvbox) or save your own.

### Behavior

| Setting | Description | Default |
|---------|-------------|---------|
| **Scrollback lines** | Number of lines to keep in scroll history | 10,000 |
| **Bell** | Visual bell (flash), Audio bell, or None | Visual |
| **Copy on select** | Automatically copy selected text to clipboard | Off |
| **Paste with Cmd+V** | Allow Cmd+V to paste into terminal | On |
| **Option as Meta** | Use Option key as Meta/Alt in terminal | Off |
| **Initial directory** | Current file list directory, Home, or Custom | Current directory |

### Variable Insertion

The inline terminal supports special variables that are replaced when a command is executed:

| Variable | Expansion | Example |
|----------|-----------|---------|
| `$F` | Full path of the focused file | `/Users/me/docs/report.pdf` |
| `$D` | Current directory path | `/Users/me/docs` |
| `$S` | Space-separated paths of all selected files | `/Users/me/docs/a.txt /Users/me/docs/b.txt` |
| `$f` | Filename with extension | `report.pdf` |
| `$n` | Filename without extension | `report` |
| `$e` | File extension only | `pdf` |
| `$O` | Other pane's current directory | `/Users/me/backup` |

**Example usage:** Type `cp $F $O/` in the terminal to copy the focused file to the other pane's directory.

---

## File Colors

The File Colors tab controls the text color of filenames in the file list based on file type.

### Category Colors

Each file category has a color picker and enable/disable toggle:

| Category | Default (Dark) | Default (Light) | Toggle |
|----------|---------------|-----------------|--------|
| **Folders** | White (bold) | Black (bold) | Always on |
| **Executables** | `#69DB7C` | `#1A7A1A` | On |
| **Images** | `#DA77F2` | `#8800AA` | On |
| **Videos** | `#F783AC` | `#CC3366` | On |
| **Audio** | `#66D9E8` | `#007070` | On |
| **Archives** | `#FF6B6B` | `#CC0000` | On |
| **Documents** | `#74C0FC` | `#0055CC` | On |
| **Code** | `#FFD43B` | `#856600` | On |
| **Data** | `#FFA94D` | `#CC6600` | On |
| **Config** | `#868E96` | `#555555` | On |
| **Text** | Default | Default | Off |
| **System/Hidden** | `#495057` | `#AAAAAA` | On |
| **Symlinks** | Italic + `#66D9E8` | Italic + `#007070` | On |

### Custom Color Rules

Create custom color rules that override category defaults:

1. Click **Add Rule**
2. Configure the rule:

| Field | Description | Example |
|-------|-------------|---------|
| **Pattern** | Glob pattern for matching | `*.test.js` |
| **Color** | Text color | Blue |
| **Bold** | Bold text | Off |
| **Italic** | Italic text | On |
| **Priority** | Numeric priority (higher = takes precedence) | 100 |

**Example rules:**

| Pattern | Color | Use Case |
|---------|-------|----------|
| `*.min.js` | Gray | Distinguish minified files |
| `*.test.*` | Green | Highlight test files |
| `Makefile` | Yellow | Mark build files |
| `*.lock` | Dim gray | De-emphasize lock files |
| `TODO*` | Red bold | Highlight TODO files |

### Color Toggle

The master toggle at the top of the File Colors tab enables or disables all file color coding at once. When disabled, all files use the default text color.

---

## AI

The AI tab configures Unifyl's AI-powered features. All AI processing runs locally on your Mac.

![AI Settings](images/ai-settings.png)

### AI Model Provider

| Setting | Description | Default |
|---------|-------------|---------|
| **Provider** | CoreML (local only) | CoreML |
| **Vision model** | Model for image analysis (AI Rename, Image search) | MobileVLM v2 |
| **Text model** | Model for document analysis and NLP | DistilBERT |
| **Embedding model** | Model for semantic search embeddings | MiniLM-L6-v2 |

**Model management:**

| Action | Description |
|--------|-------------|
| **Download model** | Download a model that isn't yet installed |
| **Update model** | Check for newer model versions |
| **Delete model** | Remove a downloaded model to free disk space |
| **Model info** | View model details: size, version, capabilities, benchmark score |

**Available models:**

| Category | Model | Size | Speed | Quality |
|----------|-------|------|-------|---------|
| Vision (small) | MobileVLM v2 | 500 MB | Fast | Good |
| Vision (large) | LLaVA 1.6 7B | 4.2 GB | Moderate | Excellent |
| Text (small) | DistilBERT | 260 MB | Fast | Good |
| Text (large) | Phi-3 Mini | 2.3 GB | Moderate | Excellent |
| Embedding | MiniLM-L6-v2 | 90 MB | Very fast | Good |
| Embedding | BGE-M3 | 680 MB | Fast | Excellent |

### AI Features Toggle

Individual toggle for each AI feature:

| Feature | Description | Default |
|---------|-------------|---------|
| **AI Rename** | Generate descriptive filenames from content | On |
| **Semantic Search** | Search files by meaning, not just keywords | On |
| **Auto-Classification** | Suggest file organization categories | On |
| **Smart Tagging** | NLP-based keyword extraction for tag suggestions | On |
| **Duplicate Intelligence** | Perceptual hashing for near-duplicate detection | On |
| **Natural Language Commands** | Interpret natural language in Command Palette | On |

Disabling individual features saves processing power and memory.

### Privacy Settings

| Setting | Description | Default |
|---------|-------------|---------|
| **Processing location** | Local only (no cloud) | Local only |
| **Index location** | Where to store the vector database | ~/Library/Application Support/Unifyl/VectorDB/ |
| **Exclude directories** | Directories to exclude from AI indexing | ~/Library, /System, /Applications |
| **Clear index** | Delete all AI-generated data (embeddings, classifications) | — |

**Privacy guarantee:** All AI processing in Unifyl runs entirely on your Mac using Apple Neural Engine (Apple Silicon) or CPU (Intel). No file contents, filenames, or metadata are ever transmitted to any server. The AI settings page displays a permanent privacy badge confirming this.

### Performance

| Setting | Description | Default |
|---------|-------------|---------|
| **Background indexing** | Index files for AI search in the background | On |
| **Indexing priority** | CPU priority: Low (background), Medium, High | Low |
| **Max memory for AI** | Maximum RAM for AI models | 1 GB |
| **GPU acceleration** | Use Metal GPU for inference (Apple Silicon) | On |
| **Concurrent operations** | Number of files to process simultaneously | 4 |

---

## Companion

The Companion tab configures the iOS Companion App for remote file access from your iPhone or iPad.

### iOS Companion App

The Unifyl Companion app (available separately on the App Store) allows you to:

- Browse your Mac's file system from your iPhone/iPad
- Transfer files between Mac and iOS device
- Trigger file operations on your Mac remotely
- Access bookmarks and recent locations
- View file previews on mobile

### Pairing

| Step | Action |
|------|--------|
| 1 | Install Unifyl Companion on your iOS device |
| 2 | Ensure both devices are on the same Wi-Fi network |
| 3 | In Unifyl Settings > Companion, click **Enable Companion** |
| 4 | A 6-digit pairing code is displayed |
| 5 | Enter the code in the iOS app to pair |
| 6 | Optionally, scan the QR code displayed in Settings for instant pairing |

**Security:**
- All communication is encrypted with TLS 1.3
- Pairing generates a unique device certificate stored in Keychain
- Each paired device can be revoked from Settings > Companion > Paired Devices

### Sync Settings

| Setting | Description | Default |
|---------|-------------|---------|
| **Enable Companion** | Allow companion app connections | Off |
| **Port** | Network port for companion connections | 52736 |
| **Require authentication** | Prompt for Touch ID / Face ID on iOS before connecting | On |
| **File transfer limit** | Maximum file size for wireless transfer | 500 MB |
| **Auto-discovery** | Allow Bonjour discovery on local network | On |

---

## Keyboard Shortcuts

The Keyboard Shortcuts tab is where you can view, search, and remap every keyboard shortcut in Unifyl.

![Keyboard Shortcuts](images/keyboard-shortcuts.png)

### The Shortcut List

The shortcut list displays all 120+ remappable commands:

```
┌─────────────────────────────────────────────────────────────────────┐
│  🔍 Search shortcuts...                                             │
├─────────────────────────────────────────────────────────────────────┤
│  Category    │ Command                  │ Shortcut          │ Status │
│──────────────┼──────────────────────────┼───────────────────┼────────│
│  File        │ New Tab                  │ Cmd+T             │        │
│  File        │ Close Tab                │ Cmd+W             │        │
│  File        │ Copy Files               │ F5                │        │
│  File        │ Move Files               │ F6                │        │
│  File        │ Delete                   │ Cmd+Delete        │        │
│  File        │ Rename                   │ Return            │        │
│  File        │ Multi-Rename             │ Ctrl+M            │        │
│  Navigation  │ Go Back                  │ Cmd+[             │        │
│  Navigation  │ Go Forward               │ Cmd+]             │        │
│  Navigation  │ Go Up                    │ Cmd+Up            │        │
│  View        │ Toggle Hidden Files      │ Cmd+Shift+.       │        │
│  Compare     │ Compare Files            │ Cmd+D             │ ⚠      │
│  ...                                                                 │
├─────────────────────────────────────────────────────────────────────┤
│  Double-click a shortcut to change  │  120 commands  │  1 conflict  │
└─────────────────────────────────────────────────────────────────────┘
```

**Columns:**

| Column | Description |
|--------|-------------|
| **Category** | Command category (File, Navigation, View, Search, Compare, Tools, Developer, Automation) |
| **Command** | The command name |
| **Shortcut** | Current assigned shortcut |
| **Status** | Warning icon if there's a conflict |

### Remapping a Shortcut

To change a keyboard shortcut:

1. Find the command in the list (scroll or search)
2. Double-click the **Shortcut** column for that command
3. The cell enters recording mode (shows "Press shortcut...")
4. Press the desired key combination
5. The new shortcut is saved immediately

**Or:**

1. Select the command
2. Click the **Record Shortcut** button at the bottom
3. Press the desired key combination
4. Click **Accept** or press Return to confirm

### Recording a New Shortcut

When in recording mode:

- Press any key combination (modifier keys + letter/number/function key)
- Supported modifiers: Cmd, Opt (Alt), Ctrl, Shift
- Function keys: F1-F19
- Special keys: Return, Delete, Backspace, Tab, Space, Arrow keys, Home, End, Page Up/Down
- Escape cancels recording without changing the shortcut

**Examples of valid shortcuts:**

| Shortcut | Keys |
|----------|------|
| `Cmd+N` | Command + N |
| `Cmd+Shift+F` | Command + Shift + F |
| `Ctrl+Opt+D` | Control + Option + D |
| `F5` | F5 (no modifier) |
| `Cmd+F5` | Command + F5 |
| `Cmd+Opt+Shift+T` | Command + Option + Shift + T |

### Conflict Detection

Unifyl automatically detects when a newly assigned shortcut conflicts with an existing command.

**When a conflict is detected:**

1. A warning dialog appears: "Cmd+D is already assigned to 'Duplicate File'. Reassign?"
2. Options:
   - **Reassign** — Assign the shortcut to the new command; the old command becomes unassigned
   - **Cancel** — Keep the original assignment unchanged
   - **Assign Both** — Allow both commands to have the same shortcut (the active command depends on context)

**Conflict indicators:**

- A yellow warning icon appears in the **Status** column for conflicting commands
- The status bar shows the total number of conflicts
- Hovering over a conflict shows which other command shares the shortcut

**System shortcut protection:** Certain macOS system shortcuts cannot be overridden:

| Protected Shortcut | System Function |
|-------------------|-----------------|
| Cmd+Q | Quit application |
| Cmd+H | Hide application |
| Cmd+M | Minimize window |
| Cmd+Tab | App switcher |
| Cmd+Space | Spotlight |
| Cmd+, | Open Settings |

If you try to assign a protected shortcut, a message explains that it is reserved by macOS.

### Resetting Shortcuts

| Action | Description |
|--------|-------------|
| **Reset Single** | Right-click a command > "Reset to Default" |
| **Reset Category** | Right-click a category header > "Reset Category to Defaults" |
| **Reset All** | Click "Reset All to Defaults" button at the bottom |

A confirmation dialog is shown before resetting to prevent accidental loss of custom shortcuts.

### Searching Shortcuts

The search field at the top of the shortcut list filters by:

- **Command name:** Type "rename" to find all rename-related commands
- **Shortcut key:** Type "Cmd+D" to find which command uses that shortcut
- **Category:** Type "Developer" to show only developer commands

### Command Categories

All 120+ commands are organized into these categories:

| Category | Count | Examples |
|----------|-------|---------|
| **File** | 25+ | New Tab, Copy, Move, Delete, Rename, Compress, Get Info |
| **Edit** | 10+ | Undo, Redo, Cut, Copy, Paste, Select All |
| **Navigation** | 15+ | Back, Forward, Up, Home, Go to Folder, Bookmarks |
| **View** | 15+ | Hidden Files, Sort, Preview, Thumbnails, Font Size |
| **Search** | 8+ | Filter, Advanced Search, Content Search, AI Search |
| **Compare** | 8+ | File Diff, Binary Diff, Image Compare, Directory Compare, Sync, 3-Way Merge |
| **Tools** | 12+ | Checksum, Hex Editor, Log Viewer, EXIF, Backup |
| **Developer** | 10+ | Git Status, Git Commit, Git Push, Docker, SSH |
| **Automation** | 8+ | Terminal, Command Palette, Macro Record, Scheduler |
| **Window** | 5+ | Close Viewers, Minimize, Full Screen, Workspace |

---

## Icon Themes

The Icon Themes tab manages file and folder icon themes displayed in the file list.

![Icon Themes](images/icon-themes.png)

### Selecting an Icon Theme

The tab displays installed icon themes in a grid. Each theme shows a preview of sample icons. Click a theme to activate it immediately.

### Built-in Themes

5 icon themes are included with Unifyl:

| Theme | Style | Icon Count |
|-------|-------|------------|
| **Unifyl Default** | macOS-native, rounded | 200+ |
| **Minimal** | Thin outlines | 150+ |
| **Material** | Filled, Material Design | 200+ |
| **Seti** | VS Code Seti UI style | 180+ |
| **Catppuccin Icons** | Pastel colors | 200+ |

### Preset Downloads

Click the **Browse Presets** button to access 100+ downloadable icon theme presets.

| Column | Description |
|--------|-------------|
| **Preview** | Sample icons from the theme |
| **Name** | Theme name |
| **Author** | Creator name |
| **Icons** | Number of icons included |
| **Size** | Download size |
| **Status** | Not installed / Installed / Update available |

Click **Download** to install a preset. Downloaded themes appear in the main grid alongside built-in themes.

### Custom SVG Themes

To install a custom SVG icon theme:

1. Click **Install Custom Theme...**
2. Select a directory containing SVG files and a `theme.json` manifest
3. The theme is validated and installed
4. It appears in your icon theme grid

Alternatively, place the theme directory in `~/Library/Application Support/Unifyl/IconThemes/` and restart Unifyl.

See [Themes and Customization > Custom SVG Icons](Themes-and-Customization.md#custom-svg-icons) for the `theme.json` manifest format and SVG requirements.

### Icon Theme Management

Right-click any installed theme for options:

| Option | Description |
|--------|-------------|
| **Set as Active** | Activate this theme |
| **Update** | Check for updates (downloaded themes) |
| **Show in Finder** | Open the theme directory |
| **Export** | Export as .zip for sharing |
| **Delete** | Remove the theme (built-in themes cannot be deleted) |

---

*See also: [Themes and Customization](Themes-and-Customization.md) for the theme editor and file color details, [Command Palette](Command-Palette.md) for quick access to settings, [Multi-Rename](Multi-Rename.md) for AI rename settings, [Tags](Tags.md) for tag configuration.*
