# Hex Editor

Unifyl includes a built-in Hex Editor for inspecting and editing binary files at the byte level. It renders files in the traditional three-column hex dump format -- offset, hex bytes, and ASCII representation -- with support for navigation, pattern searching, byte editing, and saving changes.

---

## Table of Contents

1. [Overview](#overview)
2. [Opening the Hex Editor](#opening-the-hex-editor)
3. [Layout and Display](#layout-and-display)
   - [Offset Column](#offset-column)
   - [Hex Bytes Column](#hex-bytes-column)
   - [ASCII Column](#ascii-column)
4. [Navigation](#navigation)
   - [Go to Offset](#go-to-offset)
   - [Scrolling](#scrolling)
5. [Pattern Search](#pattern-search)
   - [Search Syntax](#search-syntax)
   - [Find Next and Wrap-Around](#find-next-and-wrap-around)
6. [Editing Bytes](#editing-bytes)
7. [Saving Changes](#saving-changes)
8. [Reverting Changes](#reverting-changes)
9. [Status Bar](#status-bar)
10. [Technical Details](#technical-details)
11. [Keyboard Shortcuts](#keyboard-shortcuts)
12. [Feature Tier](#feature-tier)
13. [Screenshots](#screenshots)
14. [Limitations](#limitations)

---

## Overview

The Hex Editor is designed for quick binary inspection and light editing tasks such as:

- Examining file headers and magic bytes
- Searching for specific byte patterns in binary files
- Patching individual bytes in executables, firmware, or data files
- Verifying file structure at the raw byte level
- Examining binary diff results at the byte level

It uses an NSTextView-based renderer for fast scrolling. Up to 10 MB of a file is loaded; for a larger file the first 10 MB is shown and can still be edited (see [File Size Limit](#file-size-limit)).

---

## Opening the Hex Editor

There are several ways to open a file in the Hex Editor:

| Method | Description |
|--------|-------------|
| **Menu** | Put the cursor on a file, then **Tools ▸ Hex Editor…** |
| **Command Palette** | `Cmd+Shift+P`, then type "Hex Editor" |

The menu item has no default shortcut; you can assign one in **Settings ▸ Keyboard Shortcuts**.

The Hex Editor opens as an independent NSPanel window (via ViewerWindowManager) titled "Hex: *filename*", with a minimum size of 750x500 points. You can open multiple Hex Editor windows simultaneously for different files.

The F3 viewer window also has a **Hex** mode button in its toolbar that shows the same grid for the file being viewed (see [Viewers](Viewers)).

---

## Layout and Display

The Hex Editor displays file contents in the classic three-column format, rendered using an NSTextView for performance. Each row shows 16 bytes.

### Offset Column

The leftmost column shows the byte offset of the first byte in each row, formatted as an 8-digit hexadecimal number followed by two spaces:

```
00000000  
00000010  
00000020  
```

The offset column is rendered in **blue** (system blue color) using a 12pt monospaced font.

### Hex Bytes Column

The middle column shows the hexadecimal representation of each byte, separated by spaces. Each byte is displayed as two uppercase hex digits:

```
4D 5A 90 00 03 00 00 00 04 00 00 00 FF FF 00 00
```

For the last row, if the file size is not a multiple of 16, the remaining positions are padded with spaces to maintain column alignment.

The hex bytes are rendered in the **default label color** (adapts to light/dark mode) using a 12pt monospaced font.

### ASCII Column

The rightmost column shows the ASCII representation of each byte. Printable characters (0x20 through 0x7E) are displayed as-is; all other bytes are shown as a dot (`.`):

```
MZ..............
```

The ASCII column is rendered in **green** (system green color) using a 12pt monospaced font.

### Row Structure

Each complete row in the display has this structure:

```
XXXXXXXX  XX XX XX XX XX XX XX XX XX XX XX XX XX XX XX XX  ................
```

Where:
- `XXXXXXXX` = 8-char hex offset (10 characters including trailing spaces)
- 16 hex byte pairs with spaces (48 characters + 1 separator space)
- 16 ASCII characters + newline

---

## Navigation

### Go to Offset

The toolbar includes a "Go to Offset" field where you can jump to any byte position:

1. Enter an offset in the "Offset:" text field
2. Supported formats:
   - **Hexadecimal**: Prefix with `0x` or `0X` (e.g., `0x1A2B`)
   - **Decimal**: Just enter the number (e.g., `6699`)
3. Press Return to jump to that offset
4. The cursor (selected byte) moves to the specified position and the view scrolls to show it

If the offset is out of range (negative or >= file size), a "Invalid offset" status message appears.

### Scrolling

The Hex Editor uses a standard NSScrollView with a vertical scroller. When you jump to an offset, the view calculates the target row and scrolls to that position based on an estimated line height of 16 points.

---

## Pattern Search

### Search Syntax

The "Find:" field in the toolbar accepts hex byte patterns:

- Enter bytes as pairs of hex digits, optionally separated by spaces
- Examples: `FF 00 AB`, `FF00AB`, `4D 5A`
- Minimum pattern length: 2 hex digits (1 byte)
- The pattern must have an even number of hex digits

### Find Next and Wrap-Around

1. Enter a hex pattern and press Return or click the magnifying glass button
2. The search starts from the byte **after** the currently selected byte
3. If a match is found:
   - The view scrolls to the match position
   - The matching bytes are highlighted with the system find highlight color (yellow background)
   - The selected byte moves to the start of the match
   - The status bar shows "Found at offset 0xXXXXXXXX"
4. If no match is found after the current position:
   - The search wraps around to the beginning of the file
   - If found, the status shows "Found at offset 0xXXXXXXXX (wrapped)"
5. If the pattern is not found anywhere: "Pattern not found"
6. Pressing Return again searches for the next occurrence

### Search Highlight

When a pattern is found, the matching hex bytes in the hex column are highlighted using `NSColor.findHighlightColor` (typically a yellow/gold background). The highlight is applied by adding a `.backgroundColor` attribute to the corresponding range in the attributed string.

---

## Editing Bytes

Editing is in **overwrite** mode — bytes are replaced in place; the file never grows or shrinks.

1. Click a hex digit or an ASCII character to place the caret there
2. Type:
   - **In the hex column:** hex digits `0`–`9`, `A`–`F` (either case). The first digit sets the byte's high nibble, the second its low nibble, and the caret moves on to the next byte.
   - **In the ASCII column:** any printable ASCII character (0x20–0x7E) replaces that byte, and the caret moves to the next byte.
3. The status bar shows the current byte's offset and value

Any other input — paste, delete, a selection replace, IME composition — is ignored so the grid layout stays intact.

The "(Modified)" indicator appears in orange next to the "Hex Editor" title when unsaved changes exist, and the Save and Revert buttons become active.

---

## Saving Changes

To save your modifications:

1. Click the **Save** button in the status bar, or
2. Press `Cmd+S` (keyboard shortcut is pre-configured)

Before writing, Unifyl checks that the file has not changed on disk since it was opened. If another program modified it, the save is refused ("Not saved — this file changed on disk since it was opened. Revert to reload it.") so that program's work is not overwritten.

How the file is written:
- **Whole file loaded:** the contents are replaced in place with the macOS-native replace, which keeps the file's permissions, ownership and extended attributes (Finder tags, comments)
- **Only the first 10 MB loaded:** just those bytes are written back at their offsets, leaving the rest of the file untouched

**Undo:** for files up to 1 GiB, a copy of the original is kept as a hidden sidecar next to the file (`.name.unifyl-bak.<timestamp>`) and the save is recorded in Undo History, so **Edit ▸ Undo File Operation** (`Cmd+Z`) restores the previous bytes.

On success:
- The `isDirty` flag resets
- "Saved successfully" appears in the status bar in green

On failure:
- An error message appears in red in the status bar

---

## Reverting Changes

Click the **Revert** button to discard all unsaved changes and reload the file from disk. This re-reads the file contents and resets the dirty state. The Revert button is disabled when there are no unsaved changes.

---

## Status Bar

The bottom status bar displays:

| Element | Description |
|---------|-------------|
| **Filename** | The name of the open file |
| **File size** | Total bytes (e.g., "1048576 bytes") |
| **Selected byte info** | When a byte is selected: `Offset: 0xXXXXXXXX (decimal) Value: 0xXX (decimal)` |
| **Status message** | Contextual messages (save confirmation, search results, errors) |
| **Revert button** | Disabled when not dirty |
| **Save button** | `Cmd+S`, disabled when not dirty |
| **Close button** | `Esc` to close the window |

---

## Technical Details

### Performance

The Hex Editor uses `NSViewRepresentable` to bridge an `NSTextView` into SwiftUI for optimal rendering performance:

- The entire hex dump is rendered as a single `NSMutableAttributedString` with color attributes
- Each row is composed of three colored segments (offset, hex, ASCII)
- The full grid is rebuilt only when the file is loaded or reverted; typing over a byte patches just that byte's hex and ASCII characters
- An `NSScrollView` wrapper provides native scrolling behavior

### File Size Limit

Files larger than **10 MB** are only partially loaded:

- Only the first 10 MB is loaded into memory
- The status bar says: "Showing the first 10 MB of a larger file — edits here are saved without touching the rest."
- Saving writes back only those first 10 MB; the unloaded tail of the file is preserved

### Color Scheme

The hex editor respects the system appearance (light/dark mode):

- Background: `NSColor.textBackgroundColor`
- Offset: `NSColor.systemBlue`
- Hex bytes: `NSColor.labelColor`
- ASCII: `NSColor.systemGreen`
- Search highlight: `NSColor.findHighlightColor`

---

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Save | `Cmd+S` |
| Close | `Esc` |
| Undo the last save | `Cmd+Z` in the main window (Edit ▸ Undo File Operation) |
| Go to Offset | Click the offset field and press Return |
| Find pattern | Click the find field and press Return |

---

## Feature Tier

The Hex Editor is a **Pro** feature. On the Free tier, choosing Tools ▸ Hex Editor… shows the upgrade sheet instead of opening the editor.

---

## Screenshots

### Hex Editor

![Hex Editor](images/hex-editor.png)

The Hex Editor showing a binary file with the three-column layout: blue offset numbers on the left, hex bytes in the center, and green ASCII representation on the right. The toolbar shows the Go to Offset and Find fields, and the status bar at the bottom displays the selected byte's offset and value.

---

## Limitations

1. **10 MB load limit**: Only the first 10 MB of a larger file is shown and editable. For bytes beyond that, use a dedicated hex editor like Hex Fiend.
2. **UTF-8 display**: The ASCII column only displays printable ASCII characters (0x20-0x7E). Extended characters are shown as dots.
3. **No structural parsing**: The Hex Editor shows raw bytes without understanding file format structures. Use File X-Ray for structured metadata inspection.
4. **Single search direction**: The find function always searches forward (with wrap-around). There is no backward search.
5. **No per-byte undo**: Individual byte edits cannot be undone one at a time while editing. Use Revert to discard unsaved changes, or `Cmd+Z` in the main window to undo a save.
6. **Overwrite only**: Bytes cannot be inserted or deleted.
