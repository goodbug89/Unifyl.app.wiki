# Media Tools

Unifyl provides a suite of media processing tools for video conversion, audio conversion, EXIF metadata editing, and PDF manipulation. These tools are designed for common media workflows -- converting videos for social media, batch-editing photo metadata, and splitting or merging PDF documents.

All of them live in the **Tools ▸ Media** submenu. The Media Converter and Audio Converter run external tools (`ffmpeg`, `afconvert`) that macOS sandboxing does not allow, so they are available only in the direct-download version, not the Mac App Store version; the EXIF Editor and PDF Tools are in both.

---

## Table of Contents

1. [Media Converter (Video)](#media-converter-video)
   - [Opening the Media Converter](#opening-the-media-converter)
   - [Conversion Presets](#conversion-presets)
   - [Custom Output Format](#custom-output-format)
   - [Output Directory](#output-directory)
   - [Conversion Process](#conversion-process)
   - [FFmpeg Detection](#ffmpeg-detection)
2. [Audio Converter](#audio-converter)
   - [Audio Presets](#audio-presets)
   - [Audio Output Formats](#audio-output-formats)
   - [Custom Audio Settings](#custom-audio-settings)
3. [EXIF Batch Editor](#exif-batch-editor)
   - [Opening the Editor](#opening-the-editor)
   - [Editable Fields](#editable-fields)
   - [Bulk Editing Workflow](#bulk-editing-workflow)
   - [Supported Image Formats](#supported-image-formats)
4. [PDF Tools](#pdf-tools)
   - [Merge PDFs](#merge-pdfs)
   - [Split PDF](#split-pdf)
   - [Page Thumbnails](#page-thumbnails)
5. [Feature Tier](#feature-tier)
6. [Screenshots](#screenshots)
7. [Troubleshooting](#troubleshooting)

---

## Media Converter (Video)

The Media Converter transforms video (and audio) files between formats using either FFmpeg (if installed) or Apple's AVFoundation framework as a fallback.

### Opening the Media Converter

1. **Select one or more media files** in the file list
2. **Menu**: Tools ▸ Media ▸ Media Converter…
3. **Command Palette**: `Cmd+Shift+P`, type "Media Converter"
4. **Context menu**: Right-click video or audio files > "Convert Media..."

The converter opens as a sheet (minimum 550x450 points) listing the source files.

### Conversion Presets

Unifyl provides 7 built-in presets optimized for common platforms and formats:

| Preset | Codec | Resolution | Audio | Best For |
|--------|-------|------------|-------|----------|
| **YouTube 1080p** | H.264 | 1920x1080 | AAC 192kbps | Standard YouTube uploads |
| **YouTube 4K** | H.264 | 3840x2160 | AAC 320kbps | High-quality YouTube uploads |
| **Instagram** | H.264 | 1080x1080 (square) | AAC 128kbps | Instagram feed posts |
| **TikTok / Shorts** | H.264 | 1080x1920 (9:16 vertical) | AAC 128kbps | TikTok, YouTube Shorts, Instagram Reels |
| **Audio MP3** | - | - | MP3 320kbps | Audio extraction to MP3 |
| **Audio AAC** | - | - | AAC 256kbps | Audio extraction to AAC |
| **Apple ProRes** | ProRes 422 | Original resolution | Original | Professional editing workflows |

When "Use Preset Profile" is toggled on, you select a preset from the radio button list. Each preset displays a brief description of its technical specifications below.

### Custom Output Format

Toggle off "Use Preset Profile" to access custom format options. The format picker is organized into two sections:

**Video Formats:**
- MP4 (H.264)
- MP4 (H.265/HEVC)
- MOV (ProRes)

**Audio Formats:**
- WAV
- AIFF
- FLAC
- MP3
- AAC (M4A)

### Output Directory

- By default, the output directory is set to the same directory as the first source file
- Click "Choose..." to select a different output directory via a standard macOS open panel
- The current output path is displayed in a truncated text label
- Each output is named `<original name>_converted.<extension>`

### Conversion Process

1. Select your source files, preset or custom format, and output directory
2. Click **Convert** (or press Return as the default action)
3. A progress bar appears with a status line such as "Converting 2/5: clip.mov"; when all files are done it reads "Completed: 5/5 files"
4. Errors are collected and displayed in a red "Errors" section below the output directory
5. Click **Cancel** (or press Escape) to close the converter

### FFmpeg Detection

On launch, the converter checks for FFmpeg availability by running `which ffmpeg`:

- **FFmpeg available**: A green checkmark badge "ffmpeg available" appears in the header. Formats and presets that prefer FFmpeg are encoded with it.
- **FFmpeg not available**: An orange info badge "Using AVFoundation (limited formats)" appears, and every conversion goes through Apple's AVFoundation export presets instead. Not every format can be produced that way — FLAC and MP3 output need FFmpeg — and the Instagram and TikTok / Shorts presets fall back to AVFoundation's 1920x1080 preset rather than the square or vertical sizes listed above.

The Audio AAC and Apple ProRes presets, and the MOV (ProRes) and AAC (M4A) formats, always use AVFoundation.

To install FFmpeg: `brew install ffmpeg`

---

## Audio Converter

The Audio Converter is a dedicated tool for converting audio files between formats with precise control over sample rate, bit depth, and bitrate.

### Audio Presets

9 built-in presets cover common audio conversion needs:

| Preset | Format | Sample Rate | Bit Depth | Bitrate |
|--------|--------|-------------|-----------|---------|
| **CD Quality (44.1kHz/16bit WAV)** | WAV | 44,100 Hz | 16-bit | Lossless |
| **Hi-Res (96kHz/24bit WAV)** | WAV | 96,000 Hz | 24-bit | Lossless |
| **MP3 320kbps** | MP3 | 44,100 Hz | 16-bit | 320 kbps |
| **MP3 192kbps** | MP3 | 44,100 Hz | 16-bit | 192 kbps |
| **AAC 256kbps** | AAC | 44,100 Hz | 16-bit | 256 kbps |
| **AAC 128kbps** | AAC | 44,100 Hz | 16-bit | 128 kbps |
| **ALAC Lossless** | ALAC | 44,100 Hz | 16-bit | Lossless |
| **FLAC Lossless** | FLAC | 44,100 Hz | 16-bit | Lossless |
| **AIFF CD Quality** | AIFF | 44,100 Hz | 16-bit | Lossless |

### Audio Output Formats

The Audio Converter supports 6 output formats:

| Format | Extension | Type | Supports Bitrate | Notes |
|--------|-----------|------|-------------------|-------|
| **WAV** | .wav | Lossless | No | Little-endian 16-bit integer |
| **AIFF** | .aiff | Lossless | No | Big-endian 16-bit integer |
| **FLAC** | .flac | Lossless compressed | No | Free Lossless Audio Codec |
| **MP3** | .mp3 | Lossy | Yes | `afconvert` may not be able to encode MP3 (see Troubleshooting) |
| **AAC** | .m4a | Lossy | Yes | Apple Audio Codec in M4A container |
| **ALAC** | .m4a | Lossless compressed | No | Apple Lossless in M4A container |

The converter uses macOS's built-in `afconvert` tool with the appropriate format and data format identifiers for each output type.

**Opening:** Tools ▸ Media ▸ Audio Converter…, or right-click audio files > "Convert Audio...". It opens as a sheet.

### Custom Audio Settings

When not using a preset, you can configure:
- **Output format**: Select from the 6 supported formats
- **Sample rate**: Choose from standard rates (22050, 44100, 48000, 88200, 96000, 176400, 192000 Hz)
- **Bit depth**: 16-bit, 24-bit or 32-bit
- **Output directory**: "Same directory as source" by default, or pick one with "Choose..."; each output keeps the original name with the new extension
- **Bitrate**: For lossy formats (MP3, AAC), select the target bitrate: 96, 128, 160, 192, 224, 256 or 320 kbps

---

## EXIF Batch Editor

The EXIF Batch Editor allows you to view and modify EXIF metadata across multiple image files at once. It uses Apple's `CGImageSource` / `CGImageDestination` APIs for reading and writing metadata.

### Opening the Editor

1. **Mark one or more image files** in the file list (or just put the cursor on one)
2. **Menu**: Tools ▸ Media ▸ EXIF Editor…
3. **Command Palette**: `Cmd+Shift+P`, type "EXIF / Metadata Editor"

The editor opens as an independent window titled "EXIF Editor", showing a table of the chosen images with their editable metadata fields. Non-image files in the selection are left out.

### Editable Fields

The metadata table has the following columns:

| Column | Description | Editable | Placeholder |
|--------|-------------|----------|-------------|
| **File** | Filename (display only) | No | - |
| **Date Taken** | Original capture date/time | Yes | `YYYY-MM-DD HH:mm` |
| **Author** | Creator/artist name | Yes | `Author` |
| **Copyright** | Copyright notice | Yes | `Copyright` |
| **Camera** | Camera model (display only) | No | - |
| **GPS Lat** | GPS latitude coordinate | Yes | `Latitude` |
| **GPS Lon** | GPS longitude coordinate | Yes | `Longitude` |

### Bulk Editing Workflow

1. Open the EXIF editor with multiple images selected
2. The table displays one row per image with all current metadata values
3. Click on any editable cell to modify its value — each row is edited separately
4. Click **Apply Changes** (or press Return) to write every row back to its file. Empty fields are left as they are in the file.
5. A status message confirms success or reports errors; if any file failed, a "View failures" list gives the reason per file

Only the metadata block is rewritten — the image data is copied through unchanged, so a JPEG is not re-compressed (a few multi-image formats fall back to re-encoding). For files up to 1 GiB, the original is kept as a hidden sidecar and the edit is recorded in Undo History, so **Edit ▸ Undo File Operation** (`Cmd+Z`) restores it.

### Supported Image Formats

The editor picks up files with these extensions, and writes them through `CGImageSource` / `CGImageDestination`:

- JPEG (.jpg, .jpeg)
- HEIC / HEIF (.heic, .heif)
- TIFF (.tiff, .tif)
- PNG (.png), GIF (.gif), BMP (.bmp), WebP (.webp) -- limited or no EXIF support in these formats
- DNG, CR2, NEF, ARW, .raw -- camera raw formats

---

## PDF Tools

The PDF Tools panel provides two core operations: merging multiple PDFs into one, and splitting a single PDF into parts. It uses Apple's PDFKit framework.

### Opening PDF Tools

1. **Menu**: Tools ▸ Media ▸ PDF Tools…
2. **Command Palette**: `Cmd+Shift+P`, type "PDF Merge / Split"

The panel opens as a sheet with a segmented control to switch between **Merge PDFs** and **Split PDF** (minimum 700x500 points). It starts empty — add the PDFs inside the panel.

### Merge PDFs

The Merge tab lets you combine multiple PDF files into a single document:

1. **Add PDFs**: Click "Add PDFs..." to open a file picker, or drag and drop PDF files into the drop zone
2. **Reorder**: Drag rows to rearrange the file order (the final PDF follows this order)
3. **Preview**: Each file shows a thumbnail of its first page and its page count
4. **Clear**: Click "Clear All" to remove all files and start over
5. **Merge**: Click **Merge PDFs** to combine all files
6. **Save**: Choose the output location for the merged PDF

The file count is displayed in the header (e.g., "3 file(s)"). When no files are added, a drop zone with the message "Drop PDF Files Here" is displayed.

### Split PDF

The Split tab lets you extract specific pages from a PDF:

1. **Select PDF**: Click "Select PDF..." to choose the PDF file to split
2. **Page thumbnails**: A grid of page thumbnails is generated for visual selection
3. **Page selection**: Click pages to select/deselect them. Use Shift+click for range selection.
4. **Page range input**: Enter page ranges in the "Page ranges:" field (e.g., "1-3, 5, 8-12")
5. **Extract**: Click **Extract Pages** to write the selected pages into a new PDF
6. **Save**: Choose the output location

The split view shows:
- Total page count
- Selected page count
- Visual thumbnails with selection highlighting

### Page Thumbnails

Both merge and split modes generate page thumbnails:
- Thumbnails are rendered using PDFKit's `PDFPage.thumbnail(of:for:)` method
- For merge mode: the first page of each file is shown as a preview
- For split mode: all pages of the source PDF are shown in a scrollable grid
- Thumbnails are stored as `NSImage` objects in memory

---

## Feature Tier

| Tool | Tier | Mac App Store version |
|------|------|-----------------------|
| Media Converter | Pro | Not available |
| Audio Converter | Pro | Not available |
| EXIF Batch Editor | Pro | Available |
| PDF Tools | Pro | Available |

---

## Screenshots

### Media Converter

![Media Converter](images/media-converter.png)

The Media Converter showing source files at the top, the preset selection with radio buttons (YouTube 1080p, YouTube 4K, Instagram, TikTok/Shorts, Audio MP3, Audio AAC, Apple ProRes), the output directory selector, and the Convert button. The "ffmpeg available" green checkmark badge is visible in the header.

### EXIF Batch Editor

![EXIF Editor](images/exif-editor.png)

The EXIF Batch Editor displaying a table of multiple image files with editable columns for Date Taken, Author, Copyright, Camera model, GPS Latitude, and GPS Longitude. Inline editing is shown for the Author field.

### PDF Tools

![PDF Tools](images/pdf-tools.png)

The PDF Tools panel in Split mode, showing a grid of page thumbnails with selected pages highlighted. The page range input field shows "1-3, 5" and the segmented control at the top allows switching between Merge and Split tabs.

---

## Troubleshooting

### Media Converter shows "Using AVFoundation (limited formats)"

FFmpeg is not installed or not in your PATH. Install it with:

```bash
brew install ffmpeg
```

Then restart Unifyl. The converter checks for FFmpeg each time it opens.

### Audio conversion fails for MP3 format

The Audio Converter encodes with macOS's built-in `afconvert`, which may not support MP3 encoding. Use AAC or ALAC as the output format, or convert to MP3 with the **Media Converter** with FFmpeg installed (its MP3 output uses FFmpeg).

### EXIF editor shows "No Image Files"

Ensure you have selected image files (not folders, PDFs, or other file types). The editor only includes files with the image extensions listed under [Supported Image Formats](#supported-image-formats).

### PDF merge produces a blank page

Check that all source PDF files are valid and not password-protected. Corrupted PDFs may cause issues. Try opening each file individually in Preview to verify.

### GPS coordinates not saving

GPS coordinates must be entered as decimal degrees (e.g., `37.7749` for latitude, `-122.4194` for longitude). Do not use degrees-minutes-seconds format.
