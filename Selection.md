# Selection

Understanding how selection works in Unifyl is essential for efficient file management. Unifyl uses a dual-concept model: a **cursor** (your current position) and **selection** (explicitly marked items). This page covers every aspect of the selection system.

---

## Table of Contents

- [Cursor vs. Selection](#cursor-vs-selection)
- [The Cursor](#the-cursor)
  - [Moving the Cursor](#moving-the-cursor)
  - [Cursor Visual Appearance](#cursor-visual-appearance)
  - [Cursor After Operations](#cursor-after-operations)
- [Selecting Items](#selecting-items)
  - [Insert Key -- Toggle and Advance](#insert-key----toggle-and-advance)
  - [Space Key -- Toggle and Advance](#space-key----toggle-and-advance)
  - [Shift+Arrow -- Toggle and Move](#shiftarrow----toggle-and-move)
  - [Cmd+A -- Select All](#cmda----select-all)
  - [Cmd+Shift+A -- Invert Selection](#cmdshifta----invert-selection)
  - [Mouse Selection](#mouse-selection)
- [Group Selection (Total Commander Parity)](#group-selection-total-commander-parity)
  - [Select / Unselect by Pattern](#select--unselect-by-pattern)
  - [The Numpad Gray Keys](#the-numpad-gray-keys)
  - [Select Same Extension](#select-same-extension)
  - [Left-Drag Marquee](#left-drag-marquee)
- [selectedOrCursorItems -- The Core Pattern](#selectedorcursoritems----the-core-pattern)
  - [The Rule](#the-rule)
  - [Examples](#examples)
  - [Why This Design?](#why-this-design)
- [Selection and the Status Bar](#selection-and-the-status-bar)
- [Selection Across Tabs and Panels](#selection-across-tabs-and-panels)
- [Selection and Filters](#selection-and-filters)
- [Selection in Thumbnail Grid Mode](#selection-in-thumbnail-grid-mode)
- [Selection in Smart Folder Mode](#selection-in-smart-folder-mode)
- [macOS Tags and the Cursor](#macos-tags-and-the-cursor)
- [Common Selection Workflows](#common-selection-workflows)
- [Selection Shortcut Summary](#selection-shortcut-summary)

---

## Cursor vs. Selection

This is the most important concept to understand in Unifyl:

| Concept | Purpose | Visual | Quantity |
|---------|---------|--------|----------|
| **Cursor** | Shows your current position in the file list; indicates which item you are "looking at" | A single highlighted row | Always exactly **one** item |
| **Selection** | Marks items for batch operations; indicates which items will be affected by the next operation | The item's name drawn in the mark colour (red unless the theme sets another) | **Zero or more** items |

The cursor and selection are independent:

- The cursor can be on a selected item or an unselected item.
- You can have many items selected while the cursor is on a completely different, unselected item.
- Moving the cursor with the arrow keys does **not** change the selection.
- The marking keys `Insert` and `Space` move the cursor to the next item after toggling; `Shift+Arrow` moves it in the arrow's direction.

---

## The Cursor

### Moving the Cursor

| Key | Action |
|-----|--------|
| `Up` | Move cursor up one item |
| `Down` | Move cursor down one item |
| `Home` | Jump cursor to the first item in the list |
| `End` | Jump cursor to the last item in the list |
| `Page Up` | Move cursor up by one visible page |
| `Page Down` | Move cursor down by one visible page |
| Letters / digits | Jump to the first name starting with what you type (type-ahead) |
| Click on a row | Move cursor to that row |

### Cursor Visual Appearance

The cursor is displayed as a highlighted row. Marked items are shown differently: their name is drawn in the mark colour. When the cursor is on a marked item, both are visible at once — the highlighted row with the name in the mark colour.

### Cursor After Operations

After certain operations, the cursor position is adjusted:

| Operation | Cursor Behavior |
|-----------|----------------|
| **New Folder** | Cursor moves to the newly created folder |
| **Navigate into directory** | Cursor starts on the first row (the `..` entry) |
| **Navigate up** | Cursor moves to the directory you just exited |
| **Directory reload** (including after a delete) | Cursor keeps its row position; if the list is now shorter than that, it goes back to the top |

Entering another folder also clears the marks in that tab. **Restore Selection** (`Ctrl+Opt+/`) brings back the marks that were cleared.

---

## Selecting Items

### Insert Key -- Toggle and Advance

**`Insert`** is the classic Total Commander selection key:

1. Press `Insert` on an item to **toggle its selection** (selected becomes unselected, or unselected becomes selected).
2. The cursor **automatically advances** to the next item.

This "toggle and advance" behavior is designed for rapid sequential selection:

```
File list:            After pressing Insert 3 times:
  file1.txt  <cursor  [*] file1.txt       (selected, cursor was here)
  file2.txt           [*] file2.txt       (selected)
  file3.txt           [*] file3.txt       (selected)
  file4.txt            >  file4.txt       (cursor is now here)
  file5.txt               file5.txt
```

This is the fastest way to select a batch of contiguous files from the keyboard.

> **Tip:** Press `Insert` repeatedly to select several consecutive files. The cursor advances automatically, so you just keep pressing `Insert` until all desired files are selected. Most Mac keyboards have no `Insert` key; `Space` does the same and adds a preview.

### Space Key -- Toggle and Advance

**`Space`** toggles the selection of the cursor item and **advances the cursor** to the next item, like `Insert`. In addition:

- On a **file**, it opens the file in Quick Look.
- On a **folder**, it calculates the folder's size and shows it in the Size column.

The status bar reminds you of this with a **Space preview** hint when the cursor is on a file.

### Shift+Arrow -- Toggle and Move

**`Shift+Up`** and **`Shift+Down`** toggle the selection of the cursor item and then move the cursor one row in the direction of the arrow.

This is useful for selecting a contiguous range starting from the current cursor position:

```
Starting position:     After Shift+Down 3 times:
  file1.txt  <cursor    [*] file1.txt  <was here
  file2.txt             [*] file2.txt
  file3.txt             [*] file3.txt
  file4.txt                 file4.txt  <cursor now here
  file5.txt                 file5.txt
```

> **Note:** Each press toggles the row the cursor is leaving, so a press on a row that is already marked unmarks it.

`Shift+Page Up`, `Shift+Page Down`, `Shift+Home` and `Shift+End` do the same for every row from the cursor to one page up or down, or to the first or last item.

### Cmd+A -- Select All

**`Cmd+A`** selects all items in the current directory. Pressing it again does not deselect; use **Deselect All** (`Ctrl+Cmd+A`) to clear the marks, or **Invert Selection** (`Cmd+Shift+A`).

The `..` (parent directory) entry is **never** included in selection, even when "select all" is pressed.

### Cmd+Shift+A -- Invert Selection

**`Cmd+Shift+A`** (or keypad `*`) inverts the entire selection:

- Every selected item becomes unselected.
- Every unselected item becomes selected.

This is useful when you want to select "everything except" a few items:

1. Select the items you want to **exclude** (using `Insert`, `Space` or Cmd+Click).
2. Press `Cmd+Shift+A` to invert the selection.
3. Now everything **except** the originally selected items is selected.

### Mouse Selection

- **Single click** on a row: Moves the cursor to that row (does not change selection).
- **Cmd+Click** on a row: Toggles the selection of that row and moves the cursor there.
- **Shift+Click** on a row: Marks every row from the cursor to the clicked row (adding to the existing marks) and moves the cursor there.
- **Right-click** on a row: Toggles the selection of that row.
- **Right-drag** over rows: Marks the rows the drag covers, adding to the existing marks; a right-drag that starts on a marked row unmarks the range instead.
- **Press and hold the right button** (about 0.8 seconds): Opens the context menu.

---

## Group Selection (Total Commander Parity)

1.5.0 filled in the group-selection commands Total Commander users reach for by
muscle memory. The commands live in the **Edit** menu and are rebindable in
Settings ▸ Keyboard Shortcuts.

### Select / Unselect by Pattern

**Edit ▸ Select by Pattern…** and **Unselect by Pattern…** mark or unmark every
item in the active panel matching a Total Commander-style mask.

| Mask | Selects |
|---|---|
| `*.txt` | every `.txt` file |
| `*.txt;*.doc` | either extension — masks split on `;`, `,` or space are OR'd |
| `report*` | names starting with `report` |
| `*.*` | every file, with or without an extension |
| `*.` | files with no extension (`Makefile`, `README`) |
| `*.* \| *.bak;*.tmp` | everything **except** `.bak` and `.tmp` — `\|` splits include from exclude |

Matching is case-insensitive. A toast reports how many items the mask matched, so a mask that hits nothing is
visibly a miss rather than a no-op. The dialog remembers your last ten masks.

### The Numpad Gray Keys

In the file list the keypad keys do what they do in Total Commander:

| Key | Action |
|---|---|
| keypad `+` | Select by Pattern |
| keypad `−` | Unselect by Pattern |
| keypad `*` | Invert Selection |

These are matched by keypad key code, not by character, so the top-row `+ − *`
still flow into type-ahead search where you expect them to.

### Select Same Extension

**Edit ▸ Select Same Extension** adds every file in the panel sharing the
cursor item's extension to the selection. Put the cursor on any `.png` and one
command marks all of them. It has no default shortcut; assign one in Settings ▸ Keyboard Shortcuts if you use it often.

### Left-Drag Marquee

Press and drag from the empty area **below** the file list to sweep a selection
rectangle over rows, Finder-style. Hold Shift or Cmd to add to the existing
marks instead of replacing them.

Rows are selected by the marquee's vertical span, so a straight up-or-down drag
works — you do not have to drag sideways across the names. The `..` parent entry
is never included.

The drag has to *start* on empty space. A drag that starts on a row is a file
drag, which is why the table now fills its scroll view even when only a few
rows are present: the space below them is part of the table.

---

## selectedOrCursorItems -- The Core Pattern

### The Rule

File operations in Unifyl follow this decision logic:

```
IF (one or more items are selected)
    → operate on ALL selected items
ELSE
    → operate on the CURSOR item (the single highlighted row)
```

This pattern is called **selectedOrCursorItems** and is the fundamental behavior of Unifyl's file operations.

### Examples

**Example 1: No selection, cursor on a file**

```
  > report.pdf      <cursor (no items are marked/selected)
    photo.jpg
    notes.txt
```

Pressing `F5` (Copy) copies `report.pdf` to the opposite panel.

**Example 2: Three items selected, cursor elsewhere**

```
  [*] report.pdf    (selected)
  [*] photo.jpg     (selected)
    > notes.txt     <cursor (not selected)
  [*] data.csv      (selected)
```

Pressing `F5` (Copy) copies `report.pdf`, `photo.jpg`, and `data.csv` (the three selected items) to the opposite panel. `notes.txt` (where the cursor is) is **not** included because there is a selection active.

**Example 3: Cursor on `..` with no selection**

```
  > ..              <cursor
    report.pdf
    photo.jpg
```

Pressing `F5` (Copy) does nothing, because `..` is never a valid target for file operations.

### Why This Design?

The **selectedOrCursorItems** pattern provides the best of both worlds:

1. **For single files**: No need to explicitly select -- just navigate to the file and press the operation key. This is faster than "select, then operate."
2. **For multiple files**: Select the batch first, then press the operation key once to apply to all of them.
3. **No ambiguity**: The rule is simple and consistent. You always know what will be affected.

---

## Selection and the Status Bar

The status bar at the bottom of each panel reflects the selection the Total Commander way — marked against total:

```
3 of 41 files, 1 of 6 folders · 12.4 MB of 1.2 GB
```

| Component | Description |
|-----------|-------------|
| **Files** | Marked files against the files in the folder |
| **Folders** | Marked folders against the folders in the folder |
| **Size** | Size of the marked items against the size of everything listed |

When nothing is marked, the status bar describes the cursor item instead (name, size and date, with a **Space preview** hint for files). With the cursor on `..`, it shows the folder's totals:

```
41 files, 6 folders · 1.2 GB
```

This provides at-a-glance feedback on your current selection state.

---

## Selection Across Tabs and Panels

- **Each tab maintains its own selection.** Switching tabs preserves the selection in the tab you left.
- **Each panel has independent selection.** Switching focus between panels does not affect either panel's selection.
- **Selection does not cross tabs or panels.** A file operation applies only to the selection in the active panel's active tab.
- **Entering another folder clears the tab's marks.** Restore Selection (`Ctrl+Opt+/`) brings them back.

---

## Selection and Filters

Unifyl has two filters, and they treat marks differently:

- **The toolbar filter field (`Cmd+F`)** reloads the listing with only the matching names. Selection then applies to what is listed: `Cmd+A` marks only the matching items. Marks on items the filter hides are dropped when the filter is applied, so clearing the filter does not bring them back.
- **The in-panel filter bar** (opened with `/` in the file list, or by typing when **Typing in the file list filters it** is on in Settings ▸ General) only hides rows. `Cmd+A` marks every item in the folder, including the hidden ones, and marked items that are hidden are still included in file operations. Closing the bar shows them again with their marks.

Entering another folder clears either filter. To mark only the items that match a name, [Select by Pattern](#select--unselect-by-pattern) is the direct route.

---

## Selection in Thumbnail Grid Mode

In thumbnail grid mode (`Ctrl+G`):

- `Insert` toggles selection and advances to the next thumbnail.
- `Cmd+A` selects all items.
- Arrow keys move the cursor across the grid.
- `Return` opens the item, `Backspace` goes to the parent folder, and typing jumps to a name.
- Marked thumbnails are filled with an orange tint; the cursor thumbnail has an accent-coloured ring.

---

## Selection in Smart Folder Mode

When the Smart Folder cart is displayed in a panel (see [Smart Folders](Smart-Folders)):

- Selection works the same as in normal mode.
- The selected items in the Smart Folder view can be operated on (copy, move, delete) just like in a regular directory.
- The only difference is that items in the Smart Folder may come from different source directories, so the "Path" column shows each item's origin.

---

## macOS Tags and the Cursor

You can apply a macOS color tag to the **cursor item**. Unlike file operations, tag shortcuts act on the cursor row only, not on the marked items:

| Shortcut | Tag Color |
|----------|-----------|
| `Ctrl+1` | Red |
| `Ctrl+2` | Orange |
| `Ctrl+3` | Yellow |
| `Ctrl+4` | Green |
| `Ctrl+5` | Blue |
| `Ctrl+6` | Purple |
| `Ctrl+7` | Gray |
| `Ctrl+0` | Clear all tags |

Applying a colour replaces the item's existing tags with that one tag. Tags are written as Finder tags, so they are visible in Finder and other macOS applications that support tags. Tags apply to local files only, not to items inside an archive or on a remote server.

---

## Common Selection Workflows

### Select a contiguous range

1. Move cursor to the first file in the range.
2. Hold `Shift` and press `Down` repeatedly to extend the selection to the last file in the range.

Or click the first file, then Shift+Click the last one.

### Select specific scattered files

1. Cmd+Click each file you want.

Or, from the keyboard: move the cursor to a file and press `Insert` (or `Space`, which also previews a file). The cursor moves on to the next row; move it to the next file you want and press the key again.

### Select all except a few

1. Press `Cmd+A` to select all.
2. Cmd+Click each file you want to exclude (or put the cursor on it and press `Insert`).

### Select all of one type

1. Choose **Edit ▸ Select by Pattern…** (or press keypad `+`).
2. Type the mask, e.g. `*.pdf`, and confirm.

Or put the cursor on one file of that type and choose **Edit ▸ Select Same Extension**.

### Quick copy of a single file

1. Move cursor to the file (no selection needed).
2. Press `F5` to copy to the opposite panel.

> **Tip:** The `Insert` key (or `Space`) is the most powerful selection tool for batch operations. Its "toggle and advance" behavior lets you rapidly select a sequence of files with minimal keystrokes.

---

## Selection Shortcut Summary

| Shortcut | Action | Cursor Movement |
|----------|--------|-----------------|
| `Insert` | Toggle selection | Advances to next item |
| `Space` | Toggle selection (Quick Look for a file, size for a folder) | Advances to next item |
| `Shift+Up` | Toggle selection | Moves up |
| `Shift+Down` | Toggle selection | Moves down |
| `Cmd+A` | Select all | No change |
| `Ctrl+Cmd+A` | Deselect all | No change |
| `Ctrl+Opt+/` | Restore the last cleared selection | No change |
| `Cmd+Shift+A` / keypad `*` | Invert selection | No change |
| keypad `+` / keypad `−` | Select / Unselect by Pattern | No change |
| `Cmd+Click` | Toggle clicked item | Moves to clicked row |
| `Shift+Click` | Select range to clicked row | Moves to clicked row |
| `Ctrl+1` through `Ctrl+7` | Apply macOS color tag to the cursor item | No change |
| `Ctrl+0` | Clear the cursor item's tags | No change |
