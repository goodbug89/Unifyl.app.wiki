# Themes and Customization

Unifyl offers a theming and visual customization system. From 12 built-in themes to a custom theme editor, file type color coding, and file icon themes, you can tailor how the application looks.

![Theme Editor](images/theme-editor.png)

---

## Table of Contents

- [Overview](#overview)
- [Light, Dark, and Automatic](#light-dark-and-automatic)
- [Built-in Themes](#built-in-themes)
- [Theme Editor](#theme-editor)
  - [Opening the Theme Editor](#opening-the-theme-editor)
  - [Theme List](#theme-list)
  - [Color Fields](#color-fields)
  - [Contrast Checks](#contrast-checks)
  - [Live Preview](#live-preview)
  - [Creating a Theme](#creating-a-theme)
  - [Editing a Built-in Theme](#editing-a-built-in-theme)
- [Theme Export and Import (.ultratheme)](#theme-export-and-import-ultratheme)
  - [Exporting a Theme](#exporting-a-theme)
  - [Importing a Theme](#importing-a-theme)
  - [File Format](#file-format)
- [File Type Color Coding](#file-type-color-coding)
  - [Categories](#categories)
  - [Customizing File Colors](#customizing-file-colors)
- [Icon Themes](#icon-themes)
  - [Built-in Icon Themes](#built-in-icon-themes)
  - [Popular Icon Themes (100)](#popular-icon-themes-100)
  - [External Icon Themes](#external-icon-themes)
- [Font Size](#font-size)
- [Keyboard Shortcuts](#keyboard-shortcuts)

---

## Overview

Unifyl's visual customization is organized into several layers:

| Layer | What It Controls | Where to Configure |
|-------|-----------------|-------------------|
| **Theme** | Overall color scheme (backgrounds, text, accent, selection) — and with it light or dark appearance | Toolbar **⋯ ▸ Theme**, the Command Palette, or View ▸ Theme Editor… |
| **File colors** | Per-file-type filename colors in the file list | Settings ▸ File Colors |
| **Icon theme** | File and folder icons in the file list | Settings ▸ Icon Themes |
| **Font size** | File list row text size | Settings ▸ General ▸ File List Display, or View ▸ Increase / Decrease Font Size |

All changes take effect immediately with no restart required.

---

## Light, Dark, and Automatic

There is no separate appearance switch: each built-in theme is either a light or a dark theme, and one theme — **macOS (Automatic)** — follows the system appearance and switches between light and dark with it.

When you create a custom theme, you choose its **Appearance** (Dark or Light) in the Theme Editor.

---

## Built-in Themes

Unifyl ships with 12 built-in themes:

| # | Theme Name | Appearance | Accent |
|---|-----------|------------|--------|
| 1 | **macOS (Automatic)** | Follows the system | System accent |
| 2 | **Midnight** | Dark | `#9B72CF` |
| 3 | **Nord** | Dark | `#88C0D0` |
| 4 | **Solarized Dark** | Dark | `#2AA198` |
| 5 | **Solarized Light** | Light | `#268BD2` |
| 6 | **Dracula** | Dark | `#FF79C6` |
| 7 | **One Dark** | Dark | `#61AFEF` |
| 8 | **Gruvbox** | Dark | `#D79921` |
| 9 | **Rosé Pine** | Dark | `#EB6F92` |
| 10 | **GitHub Light** | Light | `#0969DA` |
| 11 | **High Contrast** | Dark | `#FFD60A` |
| 12 | **Unifyl Dark Pro** (default) | Dark | `#6366F1` |

**Switching themes:**

- **Toolbar:** the **⋯** overflow menu ▸ **Theme** lists the built-in themes and your custom themes; the active one has a checkmark
- **Command Palette:** Cmd+Shift+P, type "Theme:" followed by the theme name (for example "Theme: Nord")
- **Theme Editor:** right-click a theme in the sidebar ▸ **Apply**

---

## Theme Editor

The Theme Editor lets you create your own themes from scratch or from any built-in theme.

![Theme Editor](images/theme-editor.png)

### Opening the Theme Editor

- **Menu:** View ▸ Theme Editor…
- **Keyboard:** Cmd+Opt+Shift+T
- **Toolbar:** **⋯** ▸ Theme ▸ Theme Editor...
- **Command Palette:** Cmd+Shift+P, type "Theme Editor"

It opens as an independent window; opening it again brings the existing window to the front.

The header has a **Live Apply** switch (when on, every color change is applied to the running app instantly) and **Import...** / **Export** buttons.

### Theme List

The sidebar has two sections:

- **Built-in Presets** — the 12 built-in themes. Selecting one loads its colors into the editor. Right-click for **Apply** or **Duplicate as Custom Theme**.
- **Custom Themes** — themes you created or imported. Right-click for **Apply** or **Delete**.

The active theme carries an **ACTIVE** badge. The **+** button at the bottom creates a new custom theme.

### Color Fields

Each theme has a **Theme Name**, an **Appearance** (Dark or Light) and the following colors. Every color has a color well and a hex text field.

**Chrome Colors:**

| Field | Controls |
|-------|----------|
| **Accent** | Accent color (buttons, active indicators) |
| **Background** | Main background |
| **Surface** | Panels and bars on top of the background |
| **Selection** | Selection color (the Preview draws marked filenames in it) |
| **Alt Row** | Alternate row background |
| **Cursor** | Cursor row highlight |
| **Text Primary** | Main text (filenames) |
| **Text Secondary** | Secondary text (sizes, dates) |

**File Category Colors** (optional): **Folder**, **Image Files**, **Archives**, **Documents**, **Executables**, **Hidden Files**. When the theme is applied, the first five replace those categories' colors in Settings ▸ File Colors; Hidden Files is stored in the theme but not applied to the file list. For the other categories (spreadsheets, presentations, code, audio, video, fonts and more), the **Open File Type Colors…** link opens Settings.

At the bottom:

- **Save Changes** — save without activating
- **Apply as Active Theme** — save and make it the app theme
- **Reset to Defaults** — reset every color (the name is kept)

### Contrast Checks

Below the chrome colors, the editor checks the palette as you edit and warns when primary text on the cursor row or secondary text on the background falls below a 4.5:1 contrast ratio, or when the surface is indistinguishable from the background. When nothing is wrong it reads "Contrast checks pass."

### Live Preview

The **Preview** pane shows sample file list rows drawn with the theme's colors: a marked folder (in the selection color), a folder under the cursor (cursor highlight), and several files (an image, an archive, a Markdown file, a shell script and a hidden file) in their category colors.

### Creating a Theme

1. Open the Theme Editor
2. Click **+** at the bottom of the sidebar
3. Enter a **Theme Name** and pick the **Appearance**
4. Adjust the colors
5. Click **Save Changes**, or **Apply as Active Theme** to use it right away

The new theme appears under **Custom Themes** and in the toolbar's Theme menu.

### Editing a Built-in Theme

Built-in themes are never modified. Select one in **Built-in Presets**, change its colors, and save — the result is stored as a new custom theme named "*Theme Name* (Copy)". **Duplicate as Custom Theme** in the right-click menu does the same without editing first.

---

## Theme Export and Import (.ultratheme)

### Exporting a Theme

1. Open the Theme Editor
2. Select the theme you want to share
3. Click **Export** in the header
4. Choose a save location — the file is named `<Theme Name>.ultratheme`

### Importing a Theme

1. Open the Theme Editor
2. Click **Import...** in the header
3. Select a `.ultratheme` file

The imported theme is added under **Custom Themes** (with a new internal id, so it never collides with an existing one) and opened in the editor. Themes exported by older versions of Unifyl are still accepted; missing colors are derived from the ones present.

### File Format

A `.ultratheme` file is plain JSON with the theme's fields:

```json
{
  "id": "0F4C1C7E-8A63-4E0B-9D41-2B7C5E8A1F20",
  "name": "My Custom Theme",
  "scheme": "dark",
  "accentHex": "#4A9EE0",
  "backgroundHex": "#16181D",
  "surfaceHex": "#1F232B",
  "selectionHex": "#2D3340",
  "altRowHex": "#1A1D24",
  "cursorHex": "#4A9EE0",
  "textPrimaryHex": "#E5E9F0",
  "textSecondaryHex": "#8F9AB0",
  "folderColorHex": "#89B4FA",
  "imageFileHex": "#F5C2E7",
  "archiveFileHex": "#F38BA8",
  "documentFileHex": "#A6E3A1",
  "executableFileHex": "#FAB387",
  "hiddenFileHex": "#6C7086"
}
```

`scheme` is `"dark"` or `"light"`. The six file-category fields are optional.

---

## File Type Color Coding

File type color coding gives filenames in the file list a different color by file category, so file types stand out at a glance.

### Categories

Settings ▸ File Colors lists 13 categories:

| Category | Examples |
|----------|----------|
| **Folders** | (directories) |
| **Images** | png, jpg, gif... |
| **Videos** | mp4, mov, mkv... |
| **Audio** | mp3, flac, wav... |
| **Documents** | pdf, doc, txt... |
| **Spreadsheets** | xls, csv... |
| **Presentations** | ppt, keynote... |
| **Source Code** | swift, py, js... |
| **Archives** | zip, tar, dmg... |
| **Executables** | app, exe... |
| **Fonts** | ttf, otf... |
| **System** | plist, log, conf... |
| **Other Files** | everything else |

Each category has separate default colors for light and dark appearance, chosen to stay readable on that background (for example, folders are bright gold on dark themes and dark amber on light ones).

### Customizing File Colors

1. Open **Settings ▸ File Colors**
2. Click a category's color well to open the macOS color picker
3. Pick a color — the change applies immediately to all file lists

A color you pick replaces that category's default in both light and dark appearance. **Reset to Defaults** restores the built-in colors. Applying a custom theme that sets file category colors (see [Color Fields](#color-fields)) also updates these settings.

File colors affect the filename text in the file list. They do not change the file icon, which comes from the icon theme.

---

## Icon Themes

Settings ▸ Icon Themes chooses the icons shown next to files and folders in the file list.

![Icon Themes](images/icon-themes.png)

### Built-in Icon Themes

Unifyl ships with 5 built-in icon themes. Each maps every file category to an SF Symbol and a color:

| # | Icon Theme | Description |
|---|-----------|-------------|
| 1 | **Default** | Vivid colors optimized for both light and dark mode |
| 2 | **Monochrome** | All icons in a single blue accent color for a clean, uniform look |
| 3 | **Pastel** | Soft pastel colors that are gentle on the eyes |
| 4 | **Neon** | Bright vivid neon colors that pop on dark backgrounds |
| 5 | **Minimal** | Thin line icons with subtle, understated colors |

Each theme card shows sample icons for folders, PDF, PNG, Swift, MP4, MP3, ZIP and CSV files. Click a card to apply it.

### Popular Icon Themes (100)

The **Popular Icon Themes** section lists 100 presets inspired by popular community icon packs, sorted by GitHub stars. Each entry shows its name, author and star count, and a search field filters by name or author.

- **Install** creates a color theme from the pack's palette, saves it, and applies it
- Three packs — **Material Icon Theme**, **Seti UI** and **VSCode Icons** — are marked **SVG**: installing them also downloads the pack's SVG file icons from GitHub, which are then used for the file types they cover
- An installed preset shows **Apply** and a delete button; the active one shows a checkmark

### External Icon Themes

You can add your own icon themes as JSON files:

- **Location:** `~/Library/Application Support/Unifyl/IconThemes/` — the **Open Themes Folder** button opens it
- **Refresh** rescans the folder; valid files appear under **External Themes**

An external theme uses the same format as the built-in ones: an `id`, `name`, `author`, `description`, `isBuiltIn` (false), and a `mappings` object that maps each file category to an SF Symbol name and an `[r, g, b, a]` color:

```json
{
  "id": "my-icons",
  "name": "My Icons",
  "author": "Your Name",
  "description": "My custom icon theme",
  "isBuiltIn": false,
  "mappings": {
    "directory": { "symbolName": "folder.fill", "color": [0.35, 0.6, 1.0, 1.0] },
    "image":     { "symbolName": "photo",       "color": [0.4, 0.9, 0.4, 1.0] },
    "code":      { "symbolName": "chevron.left.forwardslash.chevron.right", "color": [0.4, 0.85, 1.0, 1.0] }
  }
}
```

A file that cannot be read as a theme is set aside rather than deleted.

---

## Font Size

The file list row text size can be set from 9 to 24 points (default 11 pt):

- **Settings ▸ General ▸ File List Display ▸ Row font size** slider
- **View ▸ Increase Font Size** (Cmd+=) and **View ▸ Decrease Font Size** (Cmd+-)
- Toolbar **⋯** ▸ Font Size ▸ Increase / Decrease

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| **Cmd+=** | Increase font size |
| **Cmd+-** | Decrease font size |
| **Cmd+Opt+Shift+T** | Theme Editor |
| **Cmd+Shift+P** | Command Palette (type "Theme:" to switch themes) |

---

*See also: [Settings](Settings) for all customization preferences, [Command Palette](Command-Palette) for quick theme switching.*
