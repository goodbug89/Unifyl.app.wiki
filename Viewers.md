# Viewers — Press F3 for Instant Preview

> **One key. Any file.** Press `F3` on a file and it opens in a viewer window that picks the right renderer for the file type — in its own resizable, independent window. No plugins. No configuration.

Unifyl previews and inspects files without leaving the file manager. The **F3 viewer** renders text and code, images, Markdown, HTML, video, data files, fonts, 3D models and archives in its own window, and hands PDF and Office documents to macOS Quick Look. Dedicated tool windows — Hex Editor, Log Viewer, Media Info and others — open through the same **ViewerWindowManager** system, and several can be open at once.

| PDF Viewer | Code Viewer (JavaScript) |
|---|---|
| ![PDF Viewer](images/viewer-pdf.png) | ![Code Viewer](images/viewer-code-js.png) |

| Image Viewer | Code Viewer (Swift) |
|---|---|
| ![Image Viewer](images/viewer-image.png) | ![Code Viewer Swift](images/viewer-code-swift.png) |

![Hex Editor](images/hex-editor.png)

---

## Table of Contents

- [Overview](#overview)
- [ViewerWindowManager](#viewerwindowmanager)
- [What the F3 Viewer Shows](#what-the-f3-viewer-shows)
  - [View Modes: Auto, Text, Hex](#view-modes-auto-text-hex)
  - [Text and Code](#text-and-code)
  - [Images](#images)
  - [PDF and Office Documents](#pdf-and-office-documents)
  - [Markdown](#markdown)
  - [HTML and SVG](#html-and-svg)
  - [Video](#video)
  - [Data Files: JSON, CSV, Property Lists, SQLite](#data-files-json-csv-property-lists-sqlite)
  - [Fonts, 3D Models, Archives, HWPX](#fonts-3d-models-archives-hwpx)
  - [Everything Else](#everything-else)
- [Preview Panel](#preview-panel)
- [Tool Viewer Windows](#tool-viewer-windows)
- [Keyboard Shortcuts](#keyboard-shortcuts)

---

## Overview

**Opening a viewer:**

| Method | Action |
|--------|--------|
| **F3** | Open the file under the cursor (or the marked file) in the viewer |
| **F3 button** | The same, from the function key bar |
| **Space** | Mark (or unmark) the file under the cursor and show it in macOS Quick Look |
| **Ctrl+Q** | Turn the other panel into a live [Preview Panel](#preview-panel) |

**What F3 does, by case:**

| Case | Result |
|------|--------|
| One file | Opens the F3 viewer window, titled with the file name |
| PDF, Word, Excel, PowerPoint, Pages, Numbers, Keynote, RTF | Opens the macOS Quick Look panel instead, which pages through documents with thumbnails |
| Several files marked | Opens the macOS Quick Look panel with all of them, so you can page between them |
| A file inside an archive | The entry is extracted first, then shown |
| An online-only cloud file | The file is downloaded first (a notification shows progress), then shown |
| Folder | Nothing — F3 views files only |

---

## ViewerWindowManager

All viewer windows are managed by the **ViewerWindowManager**, which gives every viewer the same window behavior.

Each viewer instance is hosted in an independent `NSPanel` window:

- **Independence:** Each viewer is a separate window that can be moved, resized, minimized, or closed on its own
- **Multi-instance:** You can open several viewers at once — for example two text files side by side, or a Hex Editor next to an image
- **No modal blocking:** Viewers never block the main window; you can keep browsing while they are open
- **Stays put when you switch apps:** Viewer windows do not hide when you click into another application
- **Remembered frames:** Tool windows (Hex Editor, Log Viewer, Media Info, and so on) remember their last size and position

| Behavior | Description |
|----------|-------------|
| **Resizable** | All edges and corners are draggable |
| **Minimum size** | Each viewer has a minimum size (600×400 for the F3 viewer, 750×500 for the Hex Editor) |
| **Close with Esc** | Every viewer window closes when Esc is pressed |
| **Title bar** | The F3 viewer shows the file name; tool windows show the tool and file (e.g. "Hex: firmware.bin") |
| **New windows** | Each new window is offset slightly from the previous one so they don't stack exactly |

---

## What the F3 Viewer Shows

The F3 viewer picks a renderer from the file's extension (and, for files without an extension, from its first bytes):

| File type | Renderer |
|-----------|----------|
| Text and source code (`.txt`, `.log`, `.swift`, `.py`, `.js`, `.go`, `.rs`, `.c`, `.sh`, `.sql`, `.yaml`, `.xml`, `.ini`, `Makefile`, `Dockerfile`, …) | Text view with line numbers and syntax highlighting |
| Images (`.jpg`, `.png`, `.gif`, `.heic`, `.tiff`, `.webp`, `.bmp`, …) | Image view |
| `.svg` | Rendered SVG |
| `.md`, `.markdown` | Rendered Markdown |
| `.html`, `.htm`, `.xhtml` | Rendered web page |
| `.mp4`, `.mov`, `.avi`, `.mkv`, `.webm`, `.m4v` | Thumbnail strip + player |
| `.json`, `.geojson` | JSON tree |
| `.csv`, `.tsv` | Table |
| `.plist` | Property list tree |
| `.db`, `.sqlite`, `.sqlite3` | SQLite table browser |
| `.ttf`, `.otf`, `.woff`, `.woff2` | Font specimen |
| `.stl`, `.obj`, `.usdz`, `.dae`, `.scn` | 3D model |
| Archives (`.zip`, `.7z`, `.tar`, `.gz`, `.rar`, …) | Archive listing |
| `.hwp`, `.hwpx` | The document as laid-out pages |
| Anything else | macOS Quick Look view embedded in the window |

A small colored badge in the toolbar shows the detected format (for example "Swift", "JPEG", "SQLite").

### View Modes: Auto, Text, Hex

Three buttons in the viewer's toolbar switch how the current file is shown:

| Mode | Shows |
|------|-------|
| **Auto** | The renderer chosen for the file type (default) |
| **Text** | The file as text, whatever its type |
| **Hex** | The file in the [Hex Editor](Hex-Editor) grid |

### Text and Code

- **Line numbers** in a gutter
- **Syntax highlighting** (keywords, strings, comments, numbers, types) for Swift, Python, JavaScript/TypeScript (including JSX/TSX), HTML/XML/plist, CSS/SCSS, JSON, YAML, shell scripts, Go, Rust, C/C++/Objective-C, Java/Kotlin and SQL; other text files are shown plain
- **Encoding detection:** UTF-8, UTF-16 and UTF-32 with a byte order mark; otherwise UTF-8, then Windows-1252, then ASCII
- **Large files:** above 5 MB only the first 5 MB is shown, with a notice and an **Open in TextEdit** button
- Files without an extension are treated as text when their first 8 KB contain no NUL bytes; well-known names such as `README`, `LICENSE`, `Makefile`, `.gitignore` and `.env` are always text

### Images

The image is scaled to fit the window, with the file name underneath. Any format macOS can open is supported (JPEG, PNG, GIF, HEIC, TIFF, WebP, BMP and more).

### PDF and Office Documents

With F3, PDF and Office/iWork documents (and RTF) open in the **macOS Quick Look panel**, which brings page thumbnails. In the [Preview Panel](#preview-panel), a PDF is shown in a continuous-scroll PDF view instead; a password-protected PDF shows a message with an **Open in Preview** button, and Office documents use an embedded Quick Look view.

### Markdown

Markdown files up to 4 MB are rendered as styled HTML: headings, bold and italic, inline code and fenced code blocks, tables, task lists, links, images and horizontal rules. Scripts, inline event handlers and remote resources are blocked, and relative image paths are not resolved (inline `data:` images work).

### HTML and SVG

HTML files render in a WebKit view that can load CSS and images from the same folder. SVG files render centered and scaled to fit.

### Video

The viewer generates a strip of thumbnails across the video. Click a thumbnail to start playback from that point in an inline player with standard controls. Playback uses AVFoundation, so formats macOS cannot decode show an error.

### Data Files: JSON, CSV, Property Lists, SQLite

| Type | Viewer |
|------|--------|
| **JSON** | Collapsible tree of keys and values, with a "Search keys or values..." field |
| **CSV / TSV** | Table with row numbers, the detected encoding, and a row/column count; the first 5,000 rows are shown |
| **Property list** | Tree with values colored by type (String, Number, Bool, Date, Data, Dict, Array) |
| **SQLite** | List of tables; select one to see its first 100 rows |

### Fonts, 3D Models, Archives, HWPX

| Type | Viewer |
|------|--------|
| **Fonts** | Specimen of the font at several sizes, with an editable sample text |
| **3D models** | Interactive SceneKit view with vertex and face counts |
| **Archives** | Listing of the entries with a summary ("N files, N folders — size") |
| **HWP / HWPX** | The document as pages — tables, pictures, text boxes, fonts and colours (2.0.3). A password-protected document shows the short preview text it carries |

### Everything Else

Files no renderer handles are shown with an embedded macOS Quick Look view (this includes audio files). Folders and unreadable files show an info card with size, dates and kind.

---

## Preview Panel

**View ▸ Preview Panel** (Ctrl+Q) turns the **other** panel into a live preview of whatever is under the cursor in the active panel — the Total Commander "Quick View" workflow. It uses the same renderers as the F3 viewer (including the Auto / Text / Hex buttons) and follows the cursor as you move. Press Ctrl+Q again to return the panel to a file list.

---

## Tool Viewer Windows

These tools also open as independent ViewerWindowManager windows:

| Window | Opens from | Tier | Details |
|--------|-----------|------|---------|
| **Hex Editor** | Tools ▸ Hex Editor… | Pro | [Hex Editor](Hex-Editor) |
| **Log Viewer** | Tools ▸ Developer ▸ Log Viewer… | Pro | Tails a log file, with Find / Grep filtering and Auto-scroll |
| **Media Info** | Tools ▸ Media ▸ Media Info…, or right-click a video/audio file ▸ Media Info... | Pro, direct-download version only | [Media Tools](Media-Tools) |
| **EXIF Editor** | Tools ▸ Media ▸ EXIF Editor… | Pro | [Media Tools](Media-Tools#exif-batch-editor) |
| **Compare Files** | Tools ▸ Compare ▸ Compare Files… (Cmd+Opt+C) | Free | [Compare and Sync](Compare-and-Sync#compare-files) |
| **Directory Compare** | Tools ▸ Compare ▸ Compare Directories… | Pro | [Compare and Sync](Compare-and-Sync#directory-comparison) |
| **3-Way Merge** | Tools ▸ Compare ▸ 3-Way Merge… | Pro | [Compare and Sync](Compare-and-Sync#3-way-merge) |
| **Theme Editor** | View ▸ Theme Editor… (Cmd+Opt+Shift+T) | Free | [Themes and Customization](Themes-and-Customization#theme-editor) |

**Media Info** lists the file's name, size and container format; for video the codec, resolution, frame rate, bitrate, duration, color space and HDR; for each audio track the codec, sample rate, channels, bit depth, bitrate, duration and language; and any subtitle tracks.

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| **F3** | Open the file in the viewer |
| **Space** | Mark or unmark the file and show it in macOS Quick Look |
| **Ctrl+Q** | Toggle the Preview Panel |
| **Esc** | Close the viewer window |

---

*See also: [Compare and Sync](Compare-and-Sync) for the file diff viewer, [Hex Editor](Hex-Editor) for byte-level editing, [Themes and Customization](Themes-and-Customization) for colors.*
