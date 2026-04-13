# Multi-Rename Tool

The Multi-Rename Tool is one of Unifyl's most powerful batch file management features. It allows you to rename dozens, hundreds, or even thousands of files simultaneously using a rich set of renaming strategies — from simple find-and-replace to AI-powered intelligent renaming based on file contents.

**Open Multi-Rename:** Select files in any pane, then press **Ctrl+M** or choose **File > Multi Rename...** from the menu bar.

![Multi-Rename Tool](images/multi-rename.png)

---

## Table of Contents

- [Overview](#overview)
- [The Multi-Rename Interface](#the-multi-rename-interface)
- [Rename Modes](#rename-modes)
  - [Find and Replace](#find-and-replace)
  - [Regular Expression (Regex)](#regular-expression-regex)
  - [Numbering (Sequence)](#numbering-sequence)
  - [Case Conversion](#case-conversion)
  - [EXIF Date Insertion](#exif-date-insertion)
  - [AI Rename](#ai-rename)
- [Batch Extension Change](#batch-extension-change)
- [Live Preview](#live-preview)
- [Applying the Rename](#applying-the-rename)
- [Undo After Rename](#undo-after-rename)
- [Presets](#presets)
  - [Saving a Preset](#saving-a-preset)
  - [Loading a Preset](#loading-a-preset)
  - [Managing Presets](#managing-presets)
- [Advanced Tips](#advanced-tips)
- [Keyboard Shortcuts](#keyboard-shortcuts)

---

## Overview

The Multi-Rename Tool operates on the currently selected files in the active pane. If no files are selected, all visible files in the current directory are used. The tool provides a real-time preview of every rename operation before any changes are committed to disk, ensuring you can verify the results before applying.

Key capabilities:

- **Six rename modes** that can be combined in a single operation
- **Real-time preview** showing "before" and "after" filenames side by side
- **Full undo support** — every rename operation can be reversed with Cmd+Z
- **Preset system** — save complex rename configurations for reuse
- **Conflict detection** — warns if any renamed files would collide
- **CJK/Unicode support** — full support for Korean, Japanese, Chinese, and emoji filenames

---

## The Multi-Rename Interface

The Multi-Rename window is divided into several sections:

### Top: Mode Selector

A segmented control lets you switch between the six rename modes:

| Mode | Description |
|------|-------------|
| **Find & Replace** | Simple text substitution in filenames |
| **Regex** | Pattern-based renaming with capture groups |
| **Numbering** | Append or insert sequential numbers |
| **Case** | Change letter casing (upper, lower, title, sentence) |
| **EXIF Date** | Insert EXIF metadata dates into photo filenames |
| **AI Rename** | Use on-device AI to generate descriptive names |

### Middle: Configuration Panel

Each mode has its own set of configuration fields that appear when selected. All modes share common options:

- **Apply to**: Name only, Extension only, or Both
- **Scope**: Full name or specific character range (from position X to Y)

### Bottom: Preview Table

A two-column table shows every file that will be renamed:

| Column | Description |
|--------|-------------|
| **Original Name** | Current filename on disk |
| **New Name** | Proposed filename after renaming |
| **Status** | Green checkmark (valid), yellow warning (truncated), or red X (conflict) |

Files with conflicts are highlighted in red. Hovering over a conflict shows which other file shares the same target name.

### Footer: Action Buttons

- **Apply** (Return) — Execute the rename operation
- **Cancel** (Esc) — Close without changes
- **Reset** — Clear all fields to defaults
- **Preset** dropdown — Save/load preset configurations

---

## Rename Modes

### Find and Replace

The simplest rename mode. Searches for a text string in each filename and replaces it with another string.

**Fields:**

| Field | Description | Default |
|-------|-------------|---------|
| **Search for** | The text to find in filenames | (empty) |
| **Replace with** | The replacement text | (empty) |
| **Case sensitive** | Whether matching is case-sensitive | Off |
| **Replace all** | Replace all occurrences vs. first only | On |
| **Match whole word** | Only match if surrounded by word boundaries | Off |

**Examples:**

| Original | Search | Replace | Result |
|----------|--------|---------|--------|
| `IMG_2024_vacation.jpg` | `IMG_` | `Photo_` | `Photo_2024_vacation.jpg` |
| `report-draft-final-draft.pdf` | `-draft` | `` (empty) | `report-final.pdf` (Replace all) |
| `report-draft-final-draft.pdf` | `-draft` | `` (empty) | `report-final-draft.pdf` (First only) |

**Tips:**
- Leave "Replace with" empty to delete the matched text
- Use this mode to clean up common prefixes like `IMG_`, `DSC_`, `Screenshot `
- Works with Unicode characters including Korean (e.g., search for "사본" to remove " - 사본" copy suffixes)

---

### Regular Expression (Regex)

For advanced users who need pattern-based renaming. Uses Swift's native regex engine with full ICU regex syntax.

**Fields:**

| Field | Description | Default |
|-------|-------------|---------|
| **Pattern** | Regular expression to match | (empty) |
| **Replacement** | Replacement string with capture group references | (empty) |
| **Case insensitive** | Add `(?i)` flag | Off |
| **Global** | Replace all matches vs. first | On |

**Capture Group References:**

| Syntax | Meaning |
|--------|---------|
| `$0` | Entire match |
| `$1`, `$2`, ... | Numbered capture groups |
| `${name}` | Named capture groups |

**Examples:**

| Original | Pattern | Replacement | Result |
|----------|---------|-------------|--------|
| `photo_2024_03_15.jpg` | `(\d{4})_(\d{2})_(\d{2})` | `$1-$2-$3` | `photo_2024-03-15.jpg` |
| `John Smith - Resume.pdf` | `(\w+) (\w+)` | `$2_$1` | `Smith_John - Resume.pdf` |
| `IMG2847.CR2` | `^IMG(\d+)` | `RAW_$1` | `RAW_2847.CR2` |
| `ep01_s02_720p.mkv` | `ep(\d+)_s(\d+)` | `S$2E$1` | `S02E01_720p.mkv` |

**Named groups example:**

```
Pattern:    (?P<year>\d{4})-(?P<month>\d{2})-(?P<day>\d{2})
Replace:    ${day}.${month}.${year}
Before:     report-2024-03-15.pdf
After:      report-15.03.2024.pdf
```

**Regex quick reference (shown in the UI as a collapsible help section):**

| Pattern | Matches |
|---------|---------|
| `.` | Any single character |
| `\d` | Any digit (0-9) |
| `\w` | Word character (letter, digit, underscore) |
| `\s` | Whitespace |
| `+` | One or more of preceding |
| `*` | Zero or more of preceding |
| `?` | Zero or one of preceding |
| `[abc]` | Any of a, b, or c |
| `[^abc]` | Not a, b, or c |
| `^` | Start of string |
| `$` | End of string |
| `(...)` | Capture group |
| `(?:...)` | Non-capturing group |

---

### Numbering (Sequence)

Inserts sequential numbers into filenames. Essential for organizing photo shoots, document series, or any ordered collection.

**Fields:**

| Field | Description | Default |
|-------|-------------|---------|
| **Start at** | First number in the sequence | `1` |
| **Step** | Increment between numbers | `1` |
| **Padding** | Minimum number of digits (zero-padded) | `3` |
| **Position** | Where to insert: Prefix, Suffix, or At position N | Suffix |
| **Separator** | Character between number and name | `_` |
| **Base name** | Optional: replace entire name with this + number | (empty) |

**Padding examples:**

| Start | Step | Padding | Sequence |
|-------|------|---------|----------|
| 1 | 1 | 1 | 1, 2, 3, ... 10, 11 |
| 1 | 1 | 3 | 001, 002, 003, ... 010, 011 |
| 1 | 1 | 5 | 00001, 00002, 00003 |
| 100 | 10 | 4 | 0100, 0110, 0120 |
| 1 | 2 | 2 | 01, 03, 05, 07 |

**Position examples:**

| Original | Position | Separator | Start | Result |
|----------|----------|-----------|-------|--------|
| `photo.jpg` | Prefix | `_` | 1 | `001_photo.jpg` |
| `photo.jpg` | Suffix | `-` | 1 | `photo-001.jpg` |
| `photo.jpg` | At position 0 | `` | 1 | `001photo.jpg` |

**Base name mode:**

When a base name is provided, the original filename is completely replaced:

| Original | Base Name | Start | Padding | Result |
|----------|-----------|-------|---------|--------|
| `DSC_8847.jpg` | `Vacation` | 1 | 3 | `Vacation_001.jpg` |
| `DSC_8848.jpg` | `Vacation` | 1 | 3 | `Vacation_002.jpg` |
| `DSC_8849.jpg` | `Vacation` | 1 | 3 | `Vacation_003.jpg` |

**Sort order matters:** Files are numbered in the order they appear in the file list. Sort your files by name, date, or size before opening Multi-Rename to control the numbering order.

---

### Case Conversion

Changes the letter casing of filenames. Supports Unicode-aware casing for all scripts including Latin, Cyrillic, Greek, and CJK mixed text.

**Conversion modes:**

| Mode | Example Input | Example Output |
|------|--------------|----------------|
| **UPPERCASE** | `my document.pdf` | `MY DOCUMENT.pdf` |
| **lowercase** | `My Document.PDF` | `my document.pdf` |
| **Title Case** | `my important document.pdf` | `My Important Document.pdf` |
| **Sentence case** | `my important document.pdf` | `My important document.pdf` |
| **camelCase** | `my important document.pdf` | `myImportantDocument.pdf` |
| **PascalCase** | `my important document.pdf` | `MyImportantDocument.pdf` |
| **snake_case** | `My Important Document.pdf` | `my_important_document.pdf` |
| **kebab-case** | `My Important Document.pdf` | `my-important-document.pdf` |

**Options:**

| Option | Description | Default |
|--------|-------------|---------|
| **Apply to extension** | Also change extension casing | Off |
| **Smart articles** | Keep articles lowercase in Title Case (a, an, the, of, in, etc.) | On |
| **Preserve acronyms** | Keep sequences of 2+ uppercase letters (e.g., PDF, HTML) | Off |

**Smart articles example (Title Case):**

| Without smart articles | With smart articles |
|-----------------------|---------------------|
| `The Lord Of The Rings.epub` | `The Lord of the Rings.epub` |
| `War And Peace.epub` | `War and Peace.epub` |

---

### EXIF Date Insertion

Extracts date/time metadata from image files (JPEG, HEIC, TIFF, RAW formats) and inserts it into the filename. Uses the `DateTimeOriginal` EXIF tag by default, falling back to `DateTimeDigitized` and then `CreateDate`.

**Fields:**

| Field | Description | Default |
|-------|-------------|---------|
| **Date format** | strftime-style format string | `%Y-%m-%d` |
| **Position** | Prefix, Suffix, or Replace name | Prefix |
| **Separator** | Between date and original name | `_` |
| **Fallback** | What to do if no EXIF date exists | Skip file |

**Format tokens:**

| Token | Meaning | Example |
|-------|---------|---------|
| `%Y` | 4-digit year | 2024 |
| `%y` | 2-digit year | 24 |
| `%m` | Month (01-12) | 03 |
| `%d` | Day (01-31) | 15 |
| `%H` | Hour (00-23) | 14 |
| `%M` | Minute (00-59) | 30 |
| `%S` | Second (00-59) | 45 |
| `%B` | Month name | March |
| `%b` | Month abbreviation | Mar |
| `%A` | Weekday name | Friday |
| `%a` | Weekday abbreviation | Fri |

**Examples:**

| Original | Format | Position | Result |
|----------|--------|----------|--------|
| `IMG_2847.jpg` | `%Y-%m-%d` | Prefix | `2024-03-15_IMG_2847.jpg` |
| `IMG_2847.jpg` | `%Y%m%d_%H%M%S` | Replace | `20240315_143045.jpg` |
| `IMG_2847.jpg` | `%Y/%m-%B/%d` | Prefix | `2024/03-March/15_IMG_2847.jpg` |

**Fallback options for files without EXIF data:**

| Option | Behavior |
|--------|----------|
| **Skip file** | Leave filename unchanged |
| **Use file creation date** | Use filesystem creation date instead |
| **Use file modification date** | Use filesystem modification date instead |
| **Mark with prefix** | Add "NO_DATE_" prefix |

**Supported formats:** JPEG (.jpg, .jpeg), HEIC (.heic, .heif), TIFF (.tif, .tiff), Canon CR2/CR3, Nikon NEF, Sony ARW, Fuji RAF, DNG, PNG (limited metadata).

---

### AI Rename

The most innovative rename mode. Uses on-device CoreML models to analyze file contents and generate descriptive, meaningful filenames. All processing happens locally on your Mac using Apple Neural Engine — no data leaves your device.

**How it works:**

1. For **images**: A Vision Language Model (VLM) analyzes the image content and generates a descriptive name
2. For **documents** (PDF, DOCX, TXT): NLP extracts key topics and generates a summary-based name
3. For **code files**: Analyzes imports, class names, and function signatures to suggest a descriptive name
4. For **audio/video**: Extracts metadata (artist, title, album) when available

**Fields:**

| Field | Description | Default |
|-------|-------------|---------|
| **Naming style** | Descriptive, Compact, or Technical | Descriptive |
| **Max length** | Maximum filename length | 60 |
| **Language** | Output language for generated names | System language |
| **Include date** | Prepend date to AI-generated name | Off |
| **Separator** | Word separator in generated names | `_` |

**Naming style examples (for a photo of a sunset over the ocean):**

| Style | Generated Name |
|-------|---------------|
| **Descriptive** | `Golden_Sunset_Over_Pacific_Ocean_With_Sailboat.jpg` |
| **Compact** | `Sunset_Ocean_Sailboat.jpg` |
| **Technical** | `Landscape_Coastal_Sunset_16x9.jpg` |

**AI Rename for documents:**

| File Type | Original | AI-Generated Name |
|-----------|----------|-------------------|
| PDF | `scan_001.pdf` | `Tax_Return_2024_Federal_1040.pdf` |
| DOCX | `document.docx` | `Quarterly_Sales_Report_Q3_2024.pdf` |
| TXT | `notes.txt` | `Meeting_Notes_Product_Launch_Timeline.txt` |

**Performance:** AI Rename processes approximately 5-10 images per second on Apple Silicon Macs (M1 and later). Document analysis is typically faster. A progress bar shows the processing status for large batches.

**Privacy:** All AI processing uses CoreML models running locally on your Mac's Neural Engine. No files or file contents are transmitted to any server.

---

## Batch Extension Change

Available in all modes as an additional option. Changes the file extension for all selected files.

**Fields:**

| Field | Description |
|-------|-------------|
| **New extension** | The target extension (without dot) |
| **Only change from** | Optional: only change files with this current extension |

**Examples:**

| Setting | Original | Result |
|---------|----------|--------|
| New ext: `txt` | `data.csv` | `data.txt` |
| New ext: `jpg`, Only from: `jpeg` | `photo.jpeg` | `photo.jpg` |
| New ext: `jpg`, Only from: `jpeg` | `image.png` | `image.png` (unchanged) |

**Warning:** Changing file extensions does not convert the file format. A renamed `.png` to `.jpg` is still a PNG file internally. Use this for correcting mislabeled extensions or standardizing extension casing.

---

## Live Preview

The preview table updates in real-time as you modify any rename parameter. This is the core safety feature of Multi-Rename.

**Preview indicators:**

| Icon | Color | Meaning |
|------|-------|---------|
| Checkmark | Green | Valid rename, no conflicts |
| Warning triangle | Yellow | Name was truncated to fit filesystem limits |
| X circle | Red | Conflict — another file would have the same name |
| Dash | Gray | File skipped (e.g., no EXIF data in EXIF mode) |

**Conflict resolution:**

When two or more files would receive the same target name, all conflicting files are highlighted in red. You can resolve conflicts by:

1. Adjusting rename parameters (e.g., adding numbering)
2. Deselecting conflicting files from the rename batch (click the checkbox next to each file)
3. Combining modes — e.g., use EXIF Date + Numbering to ensure unique names

The **Apply** button is disabled when any unresolved conflicts exist.

---

## Applying the Rename

Once you are satisfied with the preview:

1. Click **Apply** or press **Return**
2. A confirmation dialog shows the total count: "Rename 47 files?"
3. Click **Rename** to proceed

The rename operation executes atomically — if any single rename fails (e.g., permission denied), the entire batch is rolled back and no files are changed. A summary dialog reports the result:

- Number of files successfully renamed
- Number of files skipped
- Any errors encountered

---

## Undo After Rename

Every Multi-Rename operation is recorded in Unifyl's undo history. To reverse a rename:

- Press **Cmd+Z** immediately after renaming, or
- Go to **Edit > Undo Multi-Rename**

The undo operation restores all original filenames. Undo remains available even after navigating to other directories, as long as you haven't quit the application.

**Undo limitations:**
- If a file has been moved, deleted, or modified by another application after renaming, undo may partially fail
- The undo entry is cleared when the application quits
- Only the most recent rename can be undone (undo does not stack for multiple rename operations)

---

## Presets

Presets save your entire Multi-Rename configuration — mode, all field values, and options — so you can reuse complex rename rules.

### Saving a Preset

1. Configure your rename operation
2. Click the **Preset** dropdown in the footer
3. Select **Save As New Preset...**
4. Enter a descriptive name (e.g., "Photo Date Prefix", "Clean Screenshot Names")
5. Click **Save**

### Loading a Preset

1. Click the **Preset** dropdown
2. Select a saved preset from the list
3. All fields are populated with the saved configuration
4. Modify if needed, then Apply

### Managing Presets

Click the **Preset** dropdown and select **Manage Presets...** to:

- **Rename** a preset
- **Delete** a preset
- **Export** a preset as a `.unifylrename` file (shareable)
- **Import** a preset from a `.unifylrename` file
- **Reorder** presets via drag-and-drop

**Built-in presets (included by default):**

| Preset Name | Description |
|-------------|-------------|
| Clean Screenshot Names | Removes macOS screenshot prefixes, reformats date |
| Photo Date Prefix | Adds EXIF date as `YYYY-MM-DD_` prefix |
| Lowercase + Hyphens | Converts to lowercase kebab-case |
| Remove Spaces | Replaces spaces with underscores |
| TV Show Format | Converts to `S01E01` format using regex |
| Music: Artist - Title | Reorganizes music filenames to `Artist - Title` format |

---

## Advanced Tips

### Combining multiple modes

While only one mode is active at a time in the UI, you can chain operations by applying one mode, then opening Multi-Rename again and applying a second mode. Each operation gets its own undo entry.

### Using Multi-Rename with Smart Folders

Smart Folders collect files from multiple directories. You can apply Multi-Rename to a Smart Folder's contents — all files will be renamed in their original locations.

### Handling very large batches

For batches over 1,000 files:
- The preview table uses lazy loading for performance
- AI Rename shows a progress bar with estimated time
- You can cancel AI analysis at any point; already-analyzed files retain their suggestions

### Character safety

Unifyl automatically sanitizes generated filenames by:
- Replacing `/` with `-`
- Replacing `:` with `-` (macOS restriction)
- Trimming leading/trailing whitespace and dots
- Truncating to 255 bytes (HFS+/APFS limit)

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| **Ctrl+M** | Open Multi-Rename (from file list) |
| **Return** | Apply rename |
| **Esc** | Cancel and close |
| **Cmd+Z** | Undo last rename (after applying) |
| **Tab** | Move between fields |
| **Cmd+1-6** | Switch rename mode (1=Find, 2=Regex, 3=Number, 4=Case, 5=EXIF, 6=AI) |
| **Cmd+S** | Save current configuration as preset |
| **Cmd+R** | Reset all fields |
| **Space** | Toggle selected file's inclusion in rename batch |

---

*See also: [Tags](Tags.md) for renaming files based on macOS tags, [Settings > Keyboard Shortcuts](Settings.md#keyboard-shortcuts) for customizing Multi-Rename shortcuts.*
