# Viewers — Press F3 for Instant Preview

> **One key. Any file.** Press `F3` on any file and the right viewer opens automatically — in its own resizable, independent window. No plugins. No configuration. It just works.

Unifyl includes **10 built-in viewers** for previewing and inspecting files without leaving the file manager. Every viewer opens as an independent, resizable window through the **ViewerWindowManager** system, supporting multiple simultaneous instances.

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
- [Built-in Viewers](#built-in-viewers)
  - [1. Text Viewer](#1-text-viewer)
  - [2. Hex Viewer / Editor](#2-hex-viewer--editor)
  - [3. Image Viewer](#3-image-viewer)
  - [4. PDF Viewer](#4-pdf-viewer)
  - [5. Video Viewer](#5-video-viewer)
  - [6. Audio Viewer](#6-audio-viewer)
  - [7. Web Viewer](#7-web-viewer)
  - [8. Markdown Viewer](#8-markdown-viewer)
  - [9. Code Viewer](#9-code-viewer)
  - [10. Media Info Viewer](#10-media-info-viewer)
- [Viewer Selection Logic](#viewer-selection-logic)
- [Common Viewer Features](#common-viewer-features)
- [Keyboard Shortcuts](#keyboard-shortcuts)

---

## Overview

Viewers are Unifyl's integrated file preview and inspection system. Rather than opening external applications, you can quickly inspect any file type directly within Unifyl.

**Opening a viewer:**

| Method | Action |
|--------|--------|
| **F3** | Open the appropriate viewer for the selected file |
| **Space** | Quick Look (macOS native, lighter weight) |
| **Double-click** | Opens file in default app (not a viewer) |
| **View menu** | View > Open in Viewer |
| **Right-click** | Context menu > View With > (specific viewer) |

**F3** automatically selects the best viewer based on file type. If you want to force a specific viewer (e.g., view a PNG in the Hex Viewer), use the right-click context menu.

---

## ViewerWindowManager

All viewers are managed by the **ViewerWindowManager**, which provides consistent windowing behavior across all viewer types.

### Architecture

Each viewer instance is hosted in an independent `NSPanel` window (a floating panel that sits above normal windows). This design provides:

- **Independence:** Each viewer is a separate window that can be moved, resized, minimized, or closed independently
- **Multi-instance:** You can open multiple viewers simultaneously — e.g., two text files side by side, or a hex view and image view at the same time
- **No modal blocking:** Viewers never block the main file manager window; you can continue browsing files while viewers are open
- **Persistent position:** Window positions and sizes are remembered per viewer type

### Window Behavior

| Behavior | Description |
|----------|-------------|
| **Float above main window** | Viewer panels float above the main Unifyl window by default |
| **Resizable** | All edges and corners are draggable for resizing |
| **Minimum size** | Each viewer type has a sensible minimum size (e.g., 400x300 for text, 600x400 for hex) |
| **Close with Esc** | All viewer windows close when Esc is pressed (EscClosablePanel pattern) |
| **Title bar** | Shows the filename and viewer type (e.g., "config.json - Text Viewer") |
| **Multi-monitor** | Viewers can be moved to any connected display |

### Managing Open Viewers

The **Window** menu lists all open viewer windows. Select one to bring it to front. **Cmd+W** closes the active viewer. **Cmd+Opt+W** closes all viewer windows.

---

## Built-in Viewers

### 1. Text Viewer

A full-featured text viewer with syntax highlighting for 50+ programming and markup languages.

**Features:**

| Feature | Description |
|---------|-------------|
| **Syntax highlighting** | Automatic language detection with 50+ language grammars |
| **Line numbers** | Toggleable line number gutter |
| **Word wrap** | Toggle between wrapped and horizontal-scroll modes |
| **Search** | Cmd+F to find text, with regex support |
| **Go to line** | Cmd+G to jump to a specific line number |
| **Encoding detection** | Auto-detects UTF-8, UTF-16, ASCII, EUC-KR, Shift-JIS, and more |
| **Large file support** | Efficiently handles files up to 100 MB (loads incrementally) |
| **Font customization** | Adjustable font family and size (Cmd+= / Cmd+-) |
| **Theme-aware** | Colors adapt to the current Unifyl theme (light/dark) |
| **Minimap** | Optional scrollbar minimap showing document overview |
| **Selection** | Click and drag to select, Cmd+A to select all, Cmd+C to copy |

**Supported languages (syntax highlighting):**

| Category | Languages |
|----------|-----------|
| **Systems** | C, C++, Objective-C, Rust, Go, Zig, Assembly |
| **Application** | Swift, Java, Kotlin, C#, Dart, Scala |
| **Scripting** | Python, Ruby, Perl, Lua, PHP, R |
| **Web** | JavaScript, TypeScript, HTML, CSS, SCSS, LESS, JSX, TSX, Vue, Svelte |
| **Shell** | Bash, Zsh, Fish, PowerShell, Batch |
| **Data** | JSON, YAML, TOML, XML, CSV, INI, Plist |
| **Markup** | Markdown, LaTeX, reStructuredText, AsciiDoc |
| **Database** | SQL, GraphQL |
| **Config** | Dockerfile, Makefile, Nginx, Apache, Git config, SSH config |
| **Other** | Regular expressions, Diff/Patch, Log files |

**Encoding handling:**

When a file is opened, the Text Viewer:
1. Checks for BOM (Byte Order Mark) to identify UTF-16/UTF-32
2. Attempts UTF-8 decoding
3. Falls back to heuristic detection (ICU character set detection)
4. Displays the detected encoding in the status bar
5. Allows manual encoding override via the encoding dropdown

### 2. Hex Viewer / Editor

A professional hex editor for inspecting and editing binary files at the byte level.

![Hex Editor](images/hex-editor.png)

**Layout:**

```
┌─ Hex Editor: firmware.bin ───────────────────────────────────────────┐
│ Offset     00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F  ASCII  │
│────────────────────────────────────────────────────────────────────── │
│ 00000000   4D 5A 90 00 03 00 00 00 04 00 00 00 FF FF 00 00  MZ..... │
│ 00000010   B8 00 00 00 00 00 00 00 40 00 00 00 00 00 00 00  ........│
│ 00000020   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ........│
│ 00000030   00 00 00 00 00 00 00 00 00 00 00 00 80 00 00 00  ........│
│ ...                                                                   │
├──────────────────────────────────────────────────────────────────────┤
│ Offset: 0x00000000  │  Value: 0x4D (77, 'M')  │  Size: 2.4 MB      │
│ Selection: 0 bytes   │  Encoding: Little-endian │  Modified: No      │
└──────────────────────────────────────────────────────────────────────┘
```

**Three-column display:**
1. **Offset column:** File position in hexadecimal
2. **Hex column:** Byte values in hexadecimal (16 bytes per row)
3. **ASCII column:** Printable ASCII representation (non-printable shown as `.`)

**Features:**

| Feature | Description |
|---------|-------------|
| **16-byte rows** | Standard hex display with configurable bytes per row (8, 16, 32) |
| **Pattern search** | Search for hex patterns (`4D 5A`), text strings, or regex |
| **Go to offset** | Jump to a specific byte offset (decimal or hex) |
| **Value inspector** | Shows the selected byte(s) as: signed/unsigned int (8/16/32/64-bit), float, double, in both little-endian and big-endian |
| **Editing** | Toggle edit mode to modify bytes directly; changes are highlighted |
| **Save** | Save edited file (Cmd+S); creates backup of original by default |
| **Bookmarks** | Mark important offsets for quick navigation |
| **Structure templates** | Apply known file format structures (PE header, ELF, PNG chunks, etc.) |
| **Data highlighting** | Highlight byte ranges with custom colors |
| **Statistics** | Byte frequency analysis, entropy calculation |

**Pattern search syntax:**

| Search Type | Example | Finds |
|-------------|---------|-------|
| Hex bytes | `89 50 4E 47` | PNG file signature |
| Text (ASCII) | `"Hello"` | ASCII text match |
| Text (UTF-8) | `"안녕"` | UTF-8 encoded Korean text |
| Wildcard | `4D 5A ?? ?? 03` | MZ header with any 2 bytes before 03 |
| Regex | `/[A-Z]{4}/` | Any 4 uppercase ASCII letters |

### 3. Image Viewer

A full-featured image viewer with zoom, pan, and metadata overlay.

**Supported formats:** JPEG, PNG, GIF (animated), TIFF, BMP, HEIC/HEIF, WebP, SVG, ICO, RAW (CR2, CR3, NEF, ARW, RAF, DNG), PSD (preview layer), EPS (rasterized preview).

**Features:**

| Feature | Description |
|---------|-------------|
| **Zoom** | Scroll wheel, pinch gesture, Cmd+=/Cmd+- , zoom slider |
| **Zoom levels** | Fit to window, 100% (actual pixels), 200%, custom percentage |
| **Pan** | Click and drag when zoomed in, trackpad two-finger scroll |
| **Rotation** | Cmd+R to rotate 90 degrees clockwise, Cmd+Shift+R counter-clockwise |
| **EXIF overlay** | Toggle EXIF data overlay on the image (camera, lens, settings) |
| **Histogram** | RGB/Luminosity histogram overlay |
| **Grid overlay** | Rule of thirds, golden ratio grid overlays |
| **Background** | Switchable background: checkerboard (transparency), white, black, gray |
| **Color picker** | Click any pixel to see its RGB/HSL/Hex color value |
| **Navigation** | Arrow keys to move to previous/next image in the directory |
| **Slideshow** | Auto-advance through images with configurable interval |
| **Animation** | GIF and animated PNG play automatically with frame controls |

**EXIF overlay information displayed:**

| Field | Example |
|-------|---------|
| Camera | Canon EOS R5 |
| Lens | RF 24-70mm f/2.8 |
| Focal Length | 50mm |
| Aperture | f/2.8 |
| Shutter Speed | 1/250s |
| ISO | 400 |
| Date Taken | 2024-03-15 14:30:45 |
| GPS | 37.5665, 126.9780 |
| Dimensions | 8192 x 5464 |
| File Size | 24.7 MB |
| Color Space | sRGB |

### 4. PDF Viewer

A multi-page PDF viewer with search, page navigation, and annotation viewing.

**Features:**

| Feature | Description |
|---------|-------------|
| **Multi-page** | Scroll through all pages continuously or page-by-page |
| **Page modes** | Single page, continuous scroll, two-page spread |
| **Zoom** | Fit width, fit page, custom zoom (25%-400%) |
| **Search** | Cmd+F to search text across all pages, highlights all matches |
| **Page navigation** | Page number input, thumbnail sidebar, Cmd+G to go to page |
| **Thumbnails** | Sidebar with clickable page thumbnails |
| **Table of contents** | Displays PDF outline/bookmarks if present |
| **Annotations** | Displays existing annotations (highlights, notes, links) |
| **Links** | Clickable hyperlinks and cross-references |
| **Copy text** | Select and copy text from the PDF |
| **Print** | Cmd+P to print the document |
| **Dark mode** | Optional inverted colors for comfortable reading in dark mode |

**Performance:** PDFs with 1000+ pages load progressively — the first page appears immediately while remaining pages load in the background. Memory usage is optimized by rendering only visible pages at full resolution.

### 5. Video Viewer

A video player with standard playback controls and seeking.

**Supported formats:** MP4, MOV, AVI, MKV, WebM, FLV, WMV, M4V, 3GP, OGG (via AVFoundation and system codecs).

**Features:**

| Feature | Description |
|---------|-------------|
| **Playback** | Play/Pause (Space), Stop |
| **Seeking** | Click on timeline, arrow keys (5s skip), Cmd+Arrow (30s skip) |
| **Speed** | 0.25x, 0.5x, 1x, 1.5x, 2x, 4x playback speed |
| **Volume** | Volume slider, mute toggle (M key) |
| **Fullscreen** | Cmd+F to toggle fullscreen |
| **Picture-in-Picture** | PiP button for floating mini player |
| **Frame stepping** | Period (.) for next frame, Comma (,) for previous frame |
| **Subtitles** | Display embedded subtitle tracks (SRT, ASS, VobSub) |
| **Audio tracks** | Switch between multiple audio tracks |
| **A-B Loop** | Set loop points for repeated playback of a section |
| **Screenshot** | Capture the current frame as a PNG image |

**Timeline features:**
- Hover over timeline to see timestamp preview thumbnail
- Chapter markers displayed on timeline (if embedded in file)
- Buffering indicator for remote files

### 6. Audio Viewer

An audio player with waveform visualization.

**Supported formats:** MP3, AAC, FLAC, WAV, AIFF, OGG, WMA, ALAC, Opus, M4A.

**Features:**

| Feature | Description |
|---------|-------------|
| **Waveform** | Visual waveform display of the entire audio file |
| **Spectrogram** | Optional frequency spectrogram visualization |
| **Playback** | Play/Pause (Space), Stop, seeking via click on waveform |
| **Speed** | 0.5x, 0.75x, 1x, 1.25x, 1.5x, 2x |
| **Volume** | Volume slider with VU meter |
| **Loop** | Loop entire track or A-B selection |
| **Metadata** | Display ID3/Vorbis tags: artist, album, title, track number, year |
| **Album art** | Display embedded album artwork |
| **Channels** | Show individual channels (L/R) or combined |

**Waveform interaction:**
- Click anywhere on the waveform to seek to that position
- Click and drag to select a range for A-B looping
- Scroll horizontally to navigate, vertically to zoom the amplitude

### 7. Web Viewer

A built-in web renderer for HTML, CSS, and JavaScript files.

**Features:**

| Feature | Description |
|---------|-------------|
| **Live rendering** | Renders HTML/CSS/JS in a WebKit view |
| **Local file links** | Resolves relative paths to local files (images, CSS, JS) |
| **JavaScript** | Full JavaScript execution support |
| **Responsive** | Resizable window shows responsive layout changes |
| **Developer tools** | Toggle element inspector (right-click > Inspect) |
| **Source view** | Toggle between rendered view and source code |
| **Reload** | Cmd+R to reload the page |
| **Navigation** | Back/Forward for multi-page sites |
| **Print** | Cmd+P to print the rendered page |

**Use cases:**
- Preview HTML email templates
- View static site generator output
- Test responsive layouts at different window sizes
- Inspect SVG files rendered in the browser

### 8. Markdown Viewer

A rendered Markdown viewer with support for common Markdown extensions.

**Features:**

| Feature | Description |
|---------|-------------|
| **Rendered output** | Full Markdown-to-HTML rendering |
| **GitHub Flavored Markdown** | Tables, task lists, strikethrough, autolinks |
| **Syntax highlighting** | Fenced code blocks with language-specific highlighting |
| **Math** | LaTeX math expressions (inline and block) via KaTeX |
| **Diagrams** | Mermaid diagram rendering |
| **Table of Contents** | Auto-generated sidebar TOC from headings |
| **Images** | Resolves relative image paths to local files |
| **Links** | Clickable links (opens in default browser for external URLs) |
| **Dark mode** | Adapts to system appearance |
| **Export** | Export rendered Markdown as PDF or HTML |
| **Split view** | Optional side-by-side source + rendered view |

**Supported Markdown syntax:**
- Headings (H1-H6)
- Bold, italic, strikethrough, inline code
- Ordered and unordered lists (nested)
- Task lists (checkboxes)
- Tables with alignment
- Block quotes
- Horizontal rules
- Images with alt text
- Links (inline and reference style)
- Fenced code blocks with language tags
- Footnotes
- Definition lists
- Abbreviations

### 9. Code Viewer

A specialized viewer optimized for source code files, extending the Text Viewer with additional developer features.

**Features (in addition to Text Viewer):**

| Feature | Description |
|---------|-------------|
| **Code folding** | Collapse/expand functions, classes, blocks |
| **Bracket matching** | Highlight matching brackets/braces/parentheses |
| **Symbol outline** | Sidebar listing functions, classes, methods, structs |
| **Indentation guides** | Visual vertical lines showing indentation levels |
| **Current line highlight** | Subtle highlight on the cursor line |
| **Column ruler** | Vertical line at configurable column (default: 80, 120) |
| **Whitespace visualization** | Toggle visibility of spaces, tabs, line endings |
| **Quick open** | If the file references other files (imports), Cmd+Click to open them |

**When is Code Viewer used instead of Text Viewer?**

The Code Viewer is selected automatically for recognized programming language files (detected by extension and content). It provides the same base functionality as the Text Viewer plus the additional developer features listed above. For plain text, logs, and data files, the simpler Text Viewer is used.

### 10. Media Info Viewer

A metadata inspector that displays comprehensive technical information about media files.

**Features:**

| Feature | Description |
|---------|-------------|
| **Container info** | Format, duration, file size, overall bitrate |
| **Video streams** | Codec, resolution, frame rate, bit depth, color space, HDR info |
| **Audio streams** | Codec, sample rate, channels, bitrate, language |
| **Subtitle tracks** | Format, language, embedded vs. external |
| **Chapter list** | Chapter titles and timestamps |
| **Metadata tags** | All embedded tags (title, artist, album, comment, etc.) |
| **Technical details** | Pixel format, scan type, matrix coefficients, transfer characteristics |
| **Export** | Copy all info to clipboard, or save as JSON/text file |

**Displayed information example (for a video file):**

```
Container:     Matroska (MKV)
Duration:      2:14:37
File Size:     8.2 GB
Overall Rate:  8,247 kbps

Video #1:
  Codec:       H.265 (HEVC) Main 10
  Resolution:  3840 x 2160
  Frame Rate:  23.976 fps
  Bit Rate:    7,500 kbps
  Bit Depth:   10 bit
  Color Space:  BT.2020
  HDR:         Dolby Vision Profile 8.1

Audio #1:
  Codec:       TrueHD + Atmos
  Channels:    7.1
  Sample Rate: 48,000 Hz
  Language:    English

Audio #2:
  Codec:       AAC-LC
  Channels:    Stereo
  Sample Rate: 48,000 Hz
  Bit Rate:    256 kbps
  Language:    Korean

Subtitle #1:  SRT, English
Subtitle #2:  ASS, Korean
```

**Supported file types:**
- Video: MP4, MKV, AVI, MOV, WebM, FLV, WMV, TS
- Audio: MP3, FLAC, AAC, WAV, AIFF, OGG, WMA, ALAC, Opus
- Image: JPEG, PNG, TIFF, HEIC, RAW formats (EXIF data)
- Documents: PDF (page count, producer, encryption status)

---

## Viewer Selection Logic

When you press **F3**, Unifyl selects the appropriate viewer based on file type:

| File Extension | Selected Viewer | Fallback |
|---------------|----------------|----------|
| `.txt`, `.log`, `.csv`, `.ini`, `.conf` | Text Viewer | — |
| `.swift`, `.py`, `.js`, `.ts`, `.java`, `.c`, `.cpp`, `.rs`, `.go` | Code Viewer | Text Viewer |
| `.md`, `.markdown` | Markdown Viewer | Text Viewer |
| `.html`, `.htm`, `.svg` | Web Viewer | Text Viewer |
| `.json`, `.yaml`, `.yml`, `.toml`, `.xml`, `.plist` | Code Viewer | Text Viewer |
| `.jpg`, `.jpeg`, `.png`, `.gif`, `.tiff`, `.heic`, `.webp`, `.bmp`, `.ico` | Image Viewer | — |
| `.cr2`, `.cr3`, `.nef`, `.arw`, `.raf`, `.dng` | Image Viewer | — |
| `.pdf` | PDF Viewer | — |
| `.mp4`, `.mov`, `.avi`, `.mkv`, `.webm`, `.flv`, `.wmv` | Video Viewer | — |
| `.mp3`, `.aac`, `.flac`, `.wav`, `.aiff`, `.ogg`, `.wma`, `.m4a`, `.opus` | Audio Viewer | — |
| `.exe`, `.bin`, `.dat`, `.dylib`, `.so`, `.o` (and any unknown binary) | Hex Viewer | — |

**Override:** Right-click any file and choose **View With >** to select a specific viewer, regardless of file type. For example, you can open a `.png` file in the Hex Viewer to inspect its binary structure.

**Content-based detection:** If the file extension is missing or unrecognized, Unifyl inspects the first 8,192 bytes to determine if the file is text (UTF-8/ASCII) or binary, and selects the Text Viewer or Hex Viewer accordingly.

---

## Common Viewer Features

These features are available in all viewer types:

| Feature | Shortcut | Description |
|---------|----------|-------------|
| **Close** | Esc / Cmd+W | Close the viewer window |
| **Font size** | Cmd+= / Cmd+- | Increase/decrease font size (text-based viewers) |
| **Copy** | Cmd+C | Copy selected content to clipboard |
| **Find** | Cmd+F | Search within the file |
| **Print** | Cmd+P | Print the file |
| **Open in external app** | Cmd+O | Open the file in its default macOS application |
| **Reveal in file list** | Cmd+Shift+R | Highlight the file in the main Unifyl pane |
| **Previous/Next file** | Cmd+[ / Cmd+] | Navigate to previous/next file in directory order |

---

## Keyboard Shortcuts

### Global

| Shortcut | Action |
|----------|--------|
| **F3** | Open file in appropriate viewer |
| **Space** | Quick Look (macOS native) |
| **Cmd+W** | Close active viewer window |
| **Cmd+Opt+W** | Close all viewer windows |
| **Esc** | Close active viewer window |

### Within Viewers

| Shortcut | Action |
|----------|--------|
| **Cmd+F** | Find / Search |
| **Cmd+G** | Go to line / page / offset |
| **Cmd+C** | Copy selection |
| **Cmd+A** | Select all |
| **Cmd+=** | Zoom in / increase font |
| **Cmd+-** | Zoom out / decrease font |
| **Cmd+0** | Reset zoom / fit to window |
| **Cmd+P** | Print |
| **Cmd+O** | Open in external application |
| **Cmd+[** | Previous file in directory |
| **Cmd+]** | Next file in directory |
| **Cmd+Shift+R** | Reveal in file list |

---

*See also: [Compare and Sync](Compare-and-Sync.md) for the file diff and binary comparison viewers, [Themes and Customization](Themes-and-Customization.md) for viewer color themes, [Settings](Settings.md) for default viewer preferences.*
