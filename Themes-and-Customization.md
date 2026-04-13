# Themes and Customization

Unifyl offers a comprehensive theming and visual customization system. From 12 built-in themes to a full custom theme editor, file type color coding, and SVG icon packs, you can tailor every visual aspect of the application to your preferences.

![Theme Editor](images/theme-editor.png)

---

## Table of Contents

- [Overview](#overview)
- [Dark, Light, and Auto Mode](#dark-light-and-auto-mode)
- [Built-in Themes](#built-in-themes)
- [Custom Theme Editor](#custom-theme-editor)
  - [Opening the Theme Editor](#opening-the-theme-editor)
  - [Color Tokens](#color-tokens)
  - [Live Preview](#live-preview)
  - [Creating a Theme from Scratch](#creating-a-theme-from-scratch)
  - [Editing an Existing Theme](#editing-an-existing-theme)
- [Theme Export and Import (.ultratheme)](#theme-export-and-import-ultratheme)
  - [Exporting a Theme](#exporting-a-theme)
  - [Importing a Theme](#importing-a-theme)
  - [Community Sharing](#community-sharing)
- [File Type Color Coding](#file-type-color-coding)
  - [Default Color Assignments](#default-color-assignments)
  - [Customizing File Colors](#customizing-file-colors)
  - [Color Coding Rules](#color-coding-rules)
- [SVG Icon Packs](#svg-icon-packs)
  - [Built-in Icon Themes](#built-in-icon-themes)
  - [Icon Theme Presets (100+)](#icon-theme-presets-100)
  - [Downloading Icon Themes from GitHub](#downloading-icon-themes-from-github)
  - [Icon Theme Management](#icon-theme-management)
  - [Custom SVG Icons](#custom-svg-icons)
- [Font Customization](#font-customization)
- [Toolbar Customization](#toolbar-customization)
- [Keyboard Shortcuts](#keyboard-shortcuts)

---

## Overview

Unifyl's visual customization is organized into several layers:

| Layer | What It Controls | Where to Configure |
|-------|-----------------|-------------------|
| **Appearance mode** | Light/Dark/Auto | Settings > General or system menu bar |
| **Theme** | Overall color scheme (backgrounds, text, accents) | Settings > Themes or View menu |
| **File colors** | Per-file-type text colors in file list | Settings > File Colors |
| **Icon theme** | File and folder icons | Settings > Icon Themes |
| **Font** | File list and viewer fonts | Settings > General |
| **Toolbar** | Which buttons appear in the toolbar | View > Customize Toolbar |

All customization changes take effect immediately with no restart required.

---

## Dark, Light, and Auto Mode

Unifyl supports three appearance modes:

| Mode | Behavior |
|------|----------|
| **Light** | Always use light appearance regardless of system setting |
| **Dark** | Always use dark appearance regardless of system setting |
| **Auto** | Follow macOS system appearance (switches automatically) |

**Changing appearance mode:**

- **Settings:** Settings > General > Appearance
- **Menu:** View > Appearance > Light / Dark / Auto
- **Command Palette:** Cmd+Shift+P, type "Appearance"

Each built-in theme provides both light and dark variants. When in Auto mode, the theme automatically switches between its light and dark variant as the system appearance changes.

---

## Built-in Themes

Unifyl ships with 12 carefully crafted themes, each with light and dark variants:

| # | Theme Name | Description | Primary Accent |
|---|-----------|-------------|----------------|
| 1 | **Default** | Clean, macOS-native feel with system colors | System Blue |
| 2 | **Classic Navy** | Traditional file manager aesthetic, deep navy backgrounds | Navy Blue |
| 3 | **Midnight** | Pure dark theme with high contrast | Electric Blue |
| 4 | **Nord** | Based on the popular Nord color palette, muted arctic tones | Nord Frost Blue |
| 5 | **Solarized Light** | Ethan Schoonover's Solarized palette, warm tones | Solarized Yellow |
| 6 | **Solarized Dark** | Solarized dark variant, easy on eyes for long sessions | Solarized Cyan |
| 7 | **Monokai** | Inspired by the classic Monokai editor theme | Monokai Pink |
| 8 | **Dracula** | Based on the Dracula color scheme, rich purples | Dracula Purple |
| 9 | **One Dark** | Atom One Dark inspired, balanced contrast | One Dark Blue |
| 10 | **Gruvbox** | Retro groove color scheme, warm earth tones | Gruvbox Orange |
| 11 | **Catppuccin** | Pastel color palette, soothing and modern | Catppuccin Mauve |
| 12 | **Tokyo Night** | Inspired by Tokyo city lights, cool blues and purples | Tokyo Night Blue |

**Switching themes:**

- **Settings:** Settings > Themes > select from the grid
- **Menu:** View > Theme > (theme name)
- **Command Palette:** Cmd+Shift+P, type theme name
- **Keyboard:** No default shortcut, but can be assigned in Settings > Keyboard Shortcuts

Each theme in the Settings grid shows a small preview swatch with the key colors, so you can visually compare before switching.

---

## Custom Theme Editor

The Custom Theme Editor provides full control over every color in Unifyl's interface.

![Theme Editor](images/theme-editor.png)

### Opening the Theme Editor

- **Settings:** Settings > Themes > click **Edit** on any theme, or click **Create New Theme**
- **Menu:** View > Theme > Edit Theme...
- **Command Palette:** Cmd+Shift+P, type "Theme Editor"

### Color Tokens

The theme system uses 20+ color tokens that control different parts of the interface. Each token can be set independently for both Light and Dark appearances.

**Background colors:**

| Token | Controls |
|-------|----------|
| `background.primary` | Main window background |
| `background.secondary` | Secondary panels (sidebar, info bar) |
| `background.tertiary` | Nested panels, popovers |
| `background.selected` | Selected row/item background |
| `background.hover` | Hovered row/item background |
| `background.toolbar` | Toolbar background |
| `background.statusBar` | Status bar background |

**Text colors:**

| Token | Controls |
|-------|----------|
| `text.primary` | Main text (filenames, content) |
| `text.secondary` | Secondary text (file sizes, dates, metadata) |
| `text.disabled` | Disabled/grayed out text |
| `text.accent` | Links, interactive text |
| `text.selected` | Text color when selected |

**Border and separator colors:**

| Token | Controls |
|-------|----------|
| `border.primary` | Panel borders, dividers |
| `border.focused` | Focused element border |
| `border.subtle` | Subtle separators between rows |

**Accent and semantic colors:**

| Token | Controls |
|-------|----------|
| `accent.primary` | Primary accent color (buttons, active indicators) |
| `accent.secondary` | Secondary accent (badges, counts) |
| `semantic.success` | Success indicators (green) |
| `semantic.warning` | Warning indicators (yellow) |
| `semantic.error` | Error indicators (red) |
| `semantic.info` | Info indicators (blue) |

**File list specific:**

| Token | Controls |
|-------|----------|
| `fileList.alternateRow` | Alternate row background (zebra striping) |
| `fileList.gridLine` | Grid line color between columns |
| `fileList.headerBackground` | Column header background |
| `fileList.headerText` | Column header text color |

### Live Preview

As you modify any color token, the preview pane on the right side of the Theme Editor updates in real-time. The preview shows a miniature representation of:

- File list with sample files (folders, images, code files, documents)
- Toolbar with sample buttons
- Status bar with sample text
- Selected and hovered states
- Path bar / breadcrumb

This lets you see exactly how your changes look before applying them.

### Creating a Theme from Scratch

1. Open the Theme Editor
2. Click **Create New Theme**
3. Enter a theme name
4. Optionally select a base theme to start from (or start with all defaults)
5. Modify color tokens using the color picker for each token
6. Toggle between Light and Dark tabs to set colors for both appearances
7. Click **Save**

The new theme appears in your theme list and can be selected like any built-in theme.

### Editing an Existing Theme

1. Select the theme you want to modify
2. Click **Edit** (or double-click the theme swatch)
3. Modify colors as desired
4. Click **Save** to update the theme, or **Save As** to create a copy

**Note:** Built-in themes cannot be overwritten. Clicking **Edit** on a built-in theme automatically creates a copy with "(Custom)" appended to the name.

---

## Theme Export and Import (.ultratheme)

### Exporting a Theme

To share your custom theme:

1. Open Settings > Themes
2. Right-click the theme you want to export
3. Select **Export Theme...**
4. Choose a save location
5. The theme is saved as a `.ultratheme` file

The `.ultratheme` file is a JSON-based format containing:
- Theme name and metadata (author, description, version)
- All color tokens for both Light and Dark appearances
- Optional preview image

**File structure example:**

```json
{
  "name": "My Custom Theme",
  "author": "Your Name",
  "description": "A warm, earthy theme for comfortable file browsing",
  "version": "1.0",
  "appearance": {
    "light": {
      "background.primary": "#FAFAF5",
      "background.secondary": "#F0EDE5",
      "text.primary": "#2D2A24",
      "accent.primary": "#B87333"
    },
    "dark": {
      "background.primary": "#1E1C18",
      "background.secondary": "#2A2720",
      "text.primary": "#E8E4DB",
      "accent.primary": "#D4944C"
    }
  }
}
```

### Importing a Theme

To install a theme from a `.ultratheme` file:

1. Double-click the `.ultratheme` file in Finder or Unifyl (auto-imports)
2. Or: Settings > Themes > click **Import Theme** button > select the file

After importing, the theme appears in your theme list and can be selected immediately.

### Community Sharing

The `.ultratheme` format is designed for sharing. You can:
- Share themes via email, messaging, or file sharing
- Post themes to community forums or GitHub repositories
- Browse and download community-created themes

---

## File Type Color Coding

File type color coding assigns different text colors to files based on their type, making it easy to visually distinguish file categories at a glance in the file list.

### Default Color Assignments

| File Category | Default Color (Dark) | Default Color (Light) | Extensions |
|--------------|---------------------|----------------------|------------|
| **Folders** | White (bold) | Black (bold) | (directories) |
| **Executables** | Green | Dark Green | `.app`, `.exe`, `.sh`, `.command`, `.bat` |
| **Images** | Magenta | Purple | `.jpg`, `.png`, `.gif`, `.tiff`, `.heic`, `.svg`, `.webp`, `.bmp`, `.ico`, `.psd` |
| **Videos** | Pink | Dark Pink | `.mp4`, `.mov`, `.avi`, `.mkv`, `.webm`, `.flv`, `.wmv` |
| **Audio** | Cyan | Teal | `.mp3`, `.flac`, `.wav`, `.aac`, `.ogg`, `.m4a`, `.aiff`, `.wma` |
| **Archives** | Red | Dark Red | `.zip`, `.7z`, `.tar`, `.gz`, `.bz2`, `.xz`, `.rar`, `.zst`, `.dmg`, `.iso` |
| **Documents** | Blue | Dark Blue | `.pdf`, `.doc`, `.docx`, `.xls`, `.xlsx`, `.ppt`, `.pptx`, `.pages`, `.numbers`, `.key` |
| **Code** | Yellow | Dark Yellow | `.swift`, `.py`, `.js`, `.ts`, `.java`, `.c`, `.cpp`, `.rs`, `.go`, `.rb`, `.php` |
| **Data** | Orange | Dark Orange | `.json`, `.yaml`, `.xml`, `.csv`, `.sql`, `.db`, `.sqlite` |
| **Config** | Gray | Dark Gray | `.env`, `.ini`, `.conf`, `.cfg`, `.toml`, `.plist` |
| **Text** | Default | Default | `.txt`, `.md`, `.rtf`, `.log` |
| **System/Hidden** | Dim Gray | Light Gray | `.DS_Store`, `.gitignore`, dotfiles |
| **Symlinks** | Italic + Cyan | Italic + Teal | (any symlinked file) |

### Customizing File Colors

To customize file type colors:

1. Open **Settings > File Colors**
2. Each file category is listed with a color swatch
3. Click the color swatch to open the macOS color picker
4. Select a new color
5. Changes apply immediately to all file lists

**Per-category toggle:** Each category has an on/off toggle. Turning off a category makes those files use the default text color instead of the category color.

**Custom categories:** You can create custom color rules:

1. Click **Add Rule** at the bottom of the File Colors settings
2. Enter a pattern (e.g., `*.test.js`, `Makefile`, `*.min.*`)
3. Choose a color
4. Set priority (custom rules override default categories)

### Color Coding Rules

The color assignment follows a priority system:

1. **Custom rules** (highest priority) — user-defined patterns
2. **macOS tags** — if a file has a macOS color tag, that color dot is shown alongside the file type color
3. **Category colors** — based on file extension matching
4. **Default color** — if no rule matches

**Important:** File type colors affect the filename text color in the file list. They do not affect the file icon, which is controlled by the Icon Theme system.

---

## SVG Icon Packs

Unifyl uses SVG-based icon themes for file and folder icons in the file list, providing crisp, scalable icons at any display resolution.

![Icon Themes](images/icon-themes.png)

### Built-in Icon Themes

Unifyl ships with 5 built-in icon themes:

| # | Icon Theme | Description | Icons |
|---|-----------|-------------|-------|
| 1 | **Unifyl Default** | Custom-designed icons matching macOS aesthetics | 200+ icons |
| 2 | **Minimal** | Clean, simple outline icons | 150+ icons |
| 3 | **Material** | Material Design inspired, filled icons | 200+ icons |
| 4 | **Seti** | Based on the popular Seti UI icon set from VS Code | 180+ icons |
| 5 | **Catppuccin Icons** | Pastel-colored icons matching the Catppuccin palette | 200+ icons |

Each icon theme includes icons for:
- Common file types (documents, images, videos, audio, code, archives)
- Programming languages (Swift, Python, JavaScript, TypeScript, Rust, Go, Java, C/C++, Ruby, PHP, and 50+ more)
- Configuration files (Dockerfile, Makefile, .gitignore, package.json, tsconfig.json, etc.)
- Folder types (node_modules, .git, src, build, docs, tests, etc.)
- Special files (README, LICENSE, .env, .editorconfig, etc.)

### Icon Theme Presets (100+)

Beyond the 5 built-in themes, Unifyl provides access to 100+ community icon theme presets that can be downloaded on demand.

**Browsing presets:**

1. Open **Settings > Icon Themes**
2. Click the **Browse Presets** tab
3. Scroll through the categorized preset list:
   - **Popular** — Most downloaded presets
   - **Minimal** — Clean, simple icon sets
   - **Colorful** — Vibrant, distinctive icons
   - **Monochrome** — Single-color icon sets
   - **Language-specific** — Optimized for specific ecosystems (Web, iOS, Python, etc.)

Each preset shows:
- Preview grid of sample icons
- Icon count
- Author name
- Download size
- Rating / download count

### Downloading Icon Themes from GitHub

Icon theme presets are hosted on GitHub and downloaded directly within Unifyl:

1. Browse presets in Settings > Icon Themes > Browse Presets
2. Click **Download** on any preset
3. The preset downloads (typically 1-5 MB of SVG files)
4. Once downloaded, the preset appears in your installed themes list
5. Select it to apply immediately

**Manual GitHub installation:**

You can also install icon themes manually from any GitHub repository:

1. Settings > Icon Themes > click **Install from URL...**
2. Paste the GitHub repository URL (e.g., `https://github.com/user/unifyl-icons-mytheme`)
3. Unifyl clones the repository and installs the icon theme
4. The repository must contain a `theme.json` manifest and SVG icon files

**Repository structure for icon themes:**

```
unifyl-icons-mytheme/
├── theme.json              # Theme manifest (name, author, icon mappings)
├── icons/
│   ├── file.svg            # Default file icon
│   ├── folder.svg          # Default folder icon
│   ├── folder-open.svg     # Open folder icon
│   ├── swift.svg           # Swift file icon
│   ├── python.svg          # Python file icon
│   ├── javascript.svg      # JavaScript file icon
│   └── ...                 # Additional icons
└── README.md               # Optional description
```

**Auto-update:** Downloaded icon themes check for updates periodically. When an update is available, a badge appears in Settings > Icon Themes.

### Icon Theme Management

**Settings > Icon Themes** provides full management of installed icon themes:

| Action | Description |
|--------|-------------|
| **Select** | Click a theme to make it active |
| **Preview** | Hover over a theme to see a larger preview grid |
| **Delete** | Right-click > Delete (built-in themes cannot be deleted) |
| **Update** | Right-click > Check for Update (GitHub-sourced themes) |
| **Export** | Right-click > Export as .zip (for sharing) |
| **Reveal** | Right-click > Show in Finder (opens the icon theme directory) |

**Icon theme directory:** Custom and downloaded icon themes are stored in:
```
~/Library/Application Support/Unifyl/IconThemes/
```

### Custom SVG Icons

You can create your own icons or modify existing ones:

**Requirements for SVG icons:**
- SVG 1.1 format
- Recommended viewBox: `0 0 24 24` (24x24 base size)
- Use `currentColor` for dynamic theme color support
- Keep file size under 10 KB per icon
- Avoid embedded raster images — pure vector only

**Creating a custom icon theme:**

1. Create a directory with your SVG icon files
2. Create a `theme.json` manifest:

```json
{
  "name": "My Icons",
  "author": "Your Name",
  "version": "1.0",
  "description": "My custom icon theme for Unifyl",
  "iconDefinitions": {
    "file": "icons/file.svg",
    "folder": "icons/folder.svg",
    "folder-open": "icons/folder-open.svg"
  },
  "fileExtensions": {
    "swift": "icons/swift.svg",
    "py": "icons/python.svg",
    "js": "icons/javascript.svg"
  },
  "fileNames": {
    "Dockerfile": "icons/docker.svg",
    "Makefile": "icons/makefile.svg",
    ".gitignore": "icons/git.svg"
  },
  "folderNames": {
    "node_modules": "icons/folder-node.svg",
    ".git": "icons/folder-git.svg",
    "src": "icons/folder-src.svg"
  }
}
```

3. Place the directory in `~/Library/Application Support/Unifyl/IconThemes/`
4. The theme appears in Settings > Icon Themes

**Icon resolution priority:**
1. `fileNames` — exact filename match (highest priority)
2. `fileExtensions` — extension match
3. `folderNames` — exact folder name match
4. `iconDefinitions.file` / `iconDefinitions.folder` — default fallback

---

## Font Customization

Unifyl allows customization of fonts used in the file list and viewers:

**Settings > General > Fonts:**

| Setting | Description | Default |
|---------|-------------|---------|
| **File list font** | Font used for filenames and metadata columns | System (SF Pro) |
| **File list font size** | Size in points | 13 pt |
| **Viewer font** | Font used in text/code viewers | SF Mono |
| **Viewer font size** | Size in points | 13 pt |
| **Terminal font** | Font used in the inline terminal | SF Mono |
| **Terminal font size** | Size in points | 12 pt |

**Quick font size adjustment:**

- In file list: **Cmd+=** to increase, **Cmd+-** to decrease
- In viewers: Same shortcuts
- **Cmd+0** resets to default size

**Monospace requirement:** Viewer and Terminal fonts must be monospaced. The font picker filters to show only monospaced fonts for these settings.

---

## Toolbar Customization

Customize the toolbar buttons displayed at the top of the main window:

1. Right-click the toolbar area
2. Select **Customize Toolbar...**
3. Drag buttons from the palette to add, or drag buttons off the toolbar to remove
4. Rearrange buttons by dragging within the toolbar
5. Click **Done**

**Available toolbar items:**

| Item | Description |
|------|-------------|
| Back / Forward | Navigation history |
| Path Bar | Breadcrumb path display |
| View Mode | Switch between list, column, icon views |
| Sort | Sort order dropdown |
| Search | Filter bar toggle |
| New Folder | Create new folder |
| Terminal | Toggle inline terminal |
| Compare | Open comparison tools |
| Sync | Open folder sync |
| Archive | Compress selected files |
| Spacer | Fixed-width space |
| Flexible Space | Expanding space |

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| **Cmd+=** | Increase font size |
| **Cmd+-** | Decrease font size |
| **Cmd+0** | Reset font size |
| **Cmd+Shift+P** | Command Palette (search for theme/appearance commands) |

---

*See also: [Settings](Settings.md) for all customization preferences, [Command Palette](Command-Palette.md) for quick theme switching, [Tags](Tags.md) for macOS tag color dots in the file list.*
