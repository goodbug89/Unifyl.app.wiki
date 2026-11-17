# Settings

Unifyl's Settings window collects the app's preferences in 7 tabs. This page lists what each tab actually contains, with the label you see in the window and its default.

**Opening Settings:** Press **Cmd+,** or choose **Unifyl > Settings...**

![Keyboard Shortcuts](images/keyboard-shortcuts.png)

---

## Table of Contents

- [Overview](#overview)
- [General](#general)
  - [Language](#language)
  - [File List Display](#file-list-display)
  - [File List Columns](#file-list-columns)
  - [Layout](#layout)
  - [Auto-pilot](#auto-pilot)
  - [Timing](#timing)
  - [Confirmations](#confirmations)
  - [Search](#search)
  - [Fun](#fun)
  - [Shortcut Cheat Sheet](#shortcut-cheat-sheet)
- [File Colors](#file-colors)
- [Icon Themes](#icon-themes)
  - [Built-in Themes](#built-in-themes)
  - [External Themes](#external-themes)
  - [Popular Icon Themes](#popular-icon-themes)
- [Plugins](#plugins)
- [Companion](#companion)
- [AI](#ai)
- [Keyboard Shortcuts](#keyboard-shortcuts)
  - [The Shortcut List](#the-shortcut-list)
  - [Recording a Shortcut](#recording-a-shortcut)
  - [Conflict Detection](#conflict-detection)
  - [Resetting Shortcuts](#resetting-shortcuts)
  - [Searching Shortcuts](#searching-shortcuts)
  - [Command Categories](#command-categories)
- [Things That Are Not in Settings](#things-that-are-not-in-settings)

---

## Overview

The Settings window has a tab bar with 7 tabs, in this order:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ [General] [File Colors] [Icon Themes] [Plugins] [Companion] [AI] [Keyboard Shortcuts] │
├──────────────────────────────────────────────────────────────────────────────┤
│                             (tab content area)                               │
└──────────────────────────────────────────────────────────────────────────────┘
```

Changes take effect immediately — there is no "Apply" or "Save" button. The window can be resized.

---

## General

The General tab is a single scrolling form with the sections below.

### Language

| Setting | Options | Default |
|---------|---------|---------|
| **App Language** | System Default, English, 한국어, 日本語, 简体中文, 繁體中文, Français, Deutsch, Español, Português, Italiano, Русский, العربية, ไทย, Tiếng Việt, Türkçe | System Default |

After you change the language, the tab shows "Restart the app to apply the language change." The new language appears after a restart.

### File List Display

| Setting | Options | Default |
|---------|---------|---------|
| **Color file names by type** | Folders, images, documents and code each get their own colour, the Total Commander way; off, names use the text colour and the icon carries the type | On |
| **Size format** | Abbreviated (4.2 MB), Bytes (4,404,019 B), Both (4,404,019 B (4.2 MB)) | Abbreviated |
| **Date format** | Short, Medium, Long, Relative ("2 hours ago"), ISO 8601 | Medium |
| **Row font size** | 9–24 pt slider (also changed by Cmd+= / Cmd+-) | 11 pt |
| **Link column widths across panels** | Both panels share one set of column widths; off gives each panel its own | On |
| **Show background size gauge** | On/Off | On |
| **Show git status dots** | On/Off | On |

### File List Columns

The Name column is always shown. Smart Folder mode always shows the Path column regardless of its toggle.

| Column | Default |
|--------|---------|
| **Size** | On |
| **Date Modified** | On |
| **Kind** | On |
| **Date Created** | Off |
| **Extension** | Off |
| **Permissions (rwxr-xr-x)** | Off |
| **Tags** | Off |
| **Path** | Off |
| **Cloud status** | Off |
| **Comment** | Off |

### Layout

| Setting | Description | Default |
|---------|-------------|---------|
| **Pinned tabs open folders in a new tab** | A pinned tab keeps its folder; entering another folder opens it in a new tab (Total Commander's locked tab) | Off |
| **Typing in the file list filters it** | Off: typing jumps the cursor to the first matching name. On: the first key opens the filter field with that character | Off |
| **Show path bar** | On/Off | On |
| **Show function key bar (F1–F8)** | On/Off | On |
| **Show operation queue bar** | On/Off | On |

### Auto-pilot

| Setting | Options | Default |
|---------|---------|---------|
| **Tidy watched folders automatically** | Propose a folder for each new file in the watched folders; nothing moves until you approve it in **Tools ▸ Auto-pilot Inbox…** (Pro) | Off |
| **Watched folders** | ~/Downloads, plus any folder added with **Add Folder…**. A watched folder is never a destination | ~/Downloads |

See [Auto-pilot](Auto-Pilot).

### Timing

| Setting | Range | Default |
|---------|-------|---------|
| **Folder hover-to-open delay** | 0.4–2.5 s — how long a drag must pause over a folder before it opens | 1.0 s |
| **Type-to-search reset** | 0.3–2.0 s — gap between keystrokes before type-ahead starts over | 0.75 s |
| **Status message duration** | 0.5–6.0 s — how long brief status messages stay visible | 1.5 s |
| **Double-click action** | Open / enter folder, Open with default app (always), Toggle selection | Open / enter folder |

### Confirmations

| Setting | Default |
|---------|---------|
| **Confirm before copying** | On |
| **Confirm before moving** | On |
| **Confirm before deleting (to Trash)** | On |
| **Confirm before permanent delete (bypassing Trash)** | On |
| **Confirm before overwriting on rename-copy** | On |
| **When a file already exists:** — Ask each time, Overwrite if newer, otherwise skip, Keep both (rename the incoming file), Skip, Always overwrite | Ask each time |
| **Verify file integrity after copy and move (SHA-256)** | Off |

The "When a file already exists" policy applies to copy, move, drag-and-drop and Copy As; anything other than "Ask each time" answers every conflict without a prompt. Integrity verification re-reads each copied file on both sides and compares SHA-256 checksums; a mismatch is reported and never deletes the original. It roughly doubles the I/O of a copy.

### Search

| Setting | Description | Default |
|---------|-------------|---------|
| **Multilingual filename search** | Typing Latin or Hangul in the file filter also matches the corresponding CJK characters ("wen" matches 文書, "neko" matches ねこ/ネコ, "문" matches 文書) | On |

### Fun

| Setting | Description | Default |
|---------|-------------|---------|
| **Playful touches** | Small celebration on large transfers and friendly empty-folder messages. Errors always stay serious | On |
| **Collect usage statistics (local only)** | Counts files and bytes you move, on this Mac only, never uploaded. Powers Tools > Statistics | On |

### Shortcut Cheat Sheet

The last section of the General tab is a read-only list of core keys (Return, Shift+Return / F2, Tab, Ctrl+T, Cmd+F, F3–F8, Insert, Cmd+A, Cmd+1…9, Backspace and others). To change a key, use the [Keyboard Shortcuts](#keyboard-shortcuts) tab.

---

## File Colors

The File Colors tab sets the color used for each file type in the file list. Each row has a color well:

| Category |
|----------|
| Folders |
| Images (png, jpg, gif...) |
| Videos (mp4, mov, mkv...) |
| Audio (mp3, flac, wav...) |
| Documents (pdf, doc, txt...) |
| Spreadsheets (xls, csv...) |
| Presentations (ppt, keynote...) |
| Source Code (swift, py, js...) |
| Archives (zip, tar, dmg...) |
| Executables (app, exe...) |
| Fonts (ttf, otf...) |
| System (plist, log, conf...) |
| Other Files |

**Reset to Defaults** restores the built-in colors. There are no pattern-based color rules and no master on/off switch.

---

## Icon Themes

The Icon Themes tab chooses the icon set used in the file list. Click a theme card to activate it; the active card shows a checkmark.

![Icon Themes](images/icon-themes.png)

### Built-in Themes

| Theme | Description |
|-------|-------------|
| **Default** | Vivid colors for both light and dark mode |
| **Monochrome** | All icons in a single blue accent color |
| **Pastel** | Soft pastel colors |
| **Neon** | Bright neon colors for dark backgrounds |
| **Minimal** | Thin line icons with understated colors |

### External Themes

Themes placed as `.json` files in `~/Library/Application Support/Unifyl/IconThemes/` appear here. **Open Themes Folder** opens that folder and **Refresh** rescans it.

### Popular Icon Themes

A searchable list of 100 themes inspired by popular icon packs, sorted by GitHub stars. **Install** adds a theme (entries marked **SVG** download their icon files); an installed theme shows **Apply** and a trash button to delete it.

---

## Plugins

The Plugins tab lists plugins loaded from `~/Library/Application Support/Unifyl/Plugins/` (`.unifylplugin` bundles).

- **Open Folder** opens the plugins folder; **Reload** reloads every plugin.
- **Loaded Plugins** shows each plugin with its type, version, author and requested permissions, plus a **Disable** button.
- **Load Failed** lists bundles that could not be loaded, with the reason.

In the Mac App Store edition this tab shows "Plugins are only available in the Direct Distribution version."

---

## Companion

The Companion tab controls the Mac-side server for the iOS Unifyl Companion app. The tab itself notes that the iOS app is not yet on the App Store; the settings are kept for when it is.

| Section | Setting | Default |
|---------|---------|---------|
| iOS Companion App | **Enable Companion Server** (shows "Running — port N" or "Server stopped") | Off |
| Network | **Port** (0 = auto-assign) | Auto |
| Network | **Max connections** (1–10) | 3 |
| Network | **Allow local network only** | On |
| Security | **Allow file modification (delete, rename, create folder)** — off means read and download only | Off |
| Security | **Keep server running when window is closed (menu bar mode)** | Off |
| Paired Devices | List of paired devices with **Unpair** | — |

---

## AI

The AI tab chooses which provider handles each AI capability.

| Capability (as labelled) | What it does | Default provider |
|--------------------------|--------------|------------------|
| **Embedding** | Generate vector embeddings of file contents | Built-in (CoreML) |
| **Classification** | Auto-classify file types and categories | Built-in (CoreML) |
| **Renaming** | Suggest names based on file contents | Built-in (CoreML) |
| **Summarization** | Generate file content summaries | Built-in (CoreML) |
| **Imagedescription** | Generate image content descriptions | Built-in (CoreML) |

Each picker offers **Built-in (CoreML)** plus any installed AI plugin that declares that capability. **Test Selected Model** runs a test embedding and reports the result in the tab.

---

## Keyboard Shortcuts

The Keyboard Shortcuts tab is where you view and remap the shortcuts in Unifyl's command catalogue (175 commands).

![Keyboard Shortcuts](images/keyboard-shortcuts.png)

### The Shortcut List

- A search field ("Search commands…") at the top.
- A category sidebar on the left.
- A table with **Command** and **Shortcut** columns. Each row has a **Record** button; a customised row is tinted and gets a reset button (↺, "Reset to default").
- Commands with no key show **None**.

### Recording a Shortcut

1. Click **Record** on the command's row. The shortcut cell shows "Press shortcut…".
2. Press the key combination. It is saved immediately.

While recording:

- **Escape** cancels without changing anything.
- **Delete** (Backspace) with no modifier clears the command's shortcut.
- Modifiers: Control, Option, Shift, Command. Function keys F1–F19, arrows, Return, Tab, Space, Home/End, Page Up/Down, Forward Delete and Insert are accepted.
- A bare letter or digit is refused, because unmodified letters and digits jump to a file by name.
- A key Unifyl cannot bind (for example a numeric-keypad key) is refused with an explanation instead of being saved.

### Conflict Detection

- If the key is already used by another command, a **Shortcut Conflict** alert asks "… is already assigned to "…". Reassign?". **Reassign** moves the key to the new command and leaves the old one without a shortcut; **Cancel** keeps the original assignment.
- Keys reserved by macOS — for example Cmd+Q, Cmd+H, Cmd+M, Cmd+C, Cmd+V, Cmd+X, Cmd+Z, Cmd+P and Cmd+Space — are refused with a "reserved by macOS" message.
- A few keys the file panel handles itself (for example Cmd+G for Go to path and Ctrl+M for Multi-Rename) are also refused, with the action they already perform.

### Resetting Shortcuts

| Action | How |
|--------|-----|
| **Reset one command** | Click the ↺ button on a customised row |
| **Reset a category** | Select the category (with the search field empty) and click **Reset "Category" to Defaults** |
| **Reset all** | Click **Reset All to Defaults** |

Both reset buttons ask for confirmation first, with Cancel as the default.

### Searching Shortcuts

The search field matches the command name, the category name, or the shortcut as displayed (for example `⌘D`). While searching, the category sidebar shows only categories with matches and each row shows its category.

### Command Categories

| Category | Commands | Examples |
|----------|---------:|---------|
| **File** | 35 | New Tab, Rename, Copy (F5), Move (F6), Compress to ZIP, Get Info |
| **Edit** | 22 | Undo File Operation, Copy Files, Select All, Invert Selection, Clipboard History |
| **Navigate** | 1 | Disconnect Remote |
| **AI** | 7 | AI Rename…, AI Category Tags…, AI Summarize… |
| **Tools** | 15 | Statistics…, Checksum, Hex Editor, Log Viewer, EXIF Editor |
| **View** | 20 | Toggle Hidden Files, Sort by Name, Preview Panel, Thumbnail Grid, Brief View |
| **General** | 1 | Restart Unifyl |
| **Navigation** | 25 | Back, Forward, Go to Folder, Directory Hotlist, Connect to Server |
| **Search** | 8 | Filter Current Directory, Advanced Search, Search File Contents |
| **Compare** | 9 | Compare Files, Compare Directories, 3-Way Merge, Folder Sync |
| **Developer** | 6 | Git Panel, Docker Container Explorer, SSH Tunnel Manager |
| **Automation** | 8 | Command Palette, Terminal Panel, Macro Recorder, Manage Plugins |
| **Selection** | 8 | Tag: Red … Tag: Gray, Clear Tags |
| **Function Keys** | 8 | F1 — Help … F8 — Delete |
| **Analysis** | 3 | Folder Heatmap, File X-Ray, File Monitor |

---

## Things That Are Not in Settings

These are often looked for in Settings but live elsewhere:

| What | Where |
|------|-------|
| Color theme | Toolbar **⋯** menu > Theme, or **View > Theme Editor…** — see [Themes and Customization](Themes-and-Customization) |
| Hidden files | **View > Toggle Hidden Files** (Cmd+Shift+.) |
| Sort order | **View > Sort By**, or click a column header |
| Updates | **Unifyl > Check for Updates…** (direct-download build only; the App Store edition updates through the App Store). There is no automatic-check or beta-channel setting |
| Terminal shell | Not configurable — the terminal panel runs commands through `/bin/zsh` |

---

*See also: [Themes and Customization](Themes-and-Customization) for the theme editor, [Command Palette](Command-Palette), [Multi-Rename](Multi-Rename), [Tags](Tags).*
