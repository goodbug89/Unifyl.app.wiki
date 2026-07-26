# Selection

Understanding how selection works in Unifyl Basic is essential for efficient file management. Unifyl uses a dual-concept model: a **cursor** (your current position) and **selection** (explicitly marked items). This page covers every aspect of the selection system.

---

## Table of Contents

- [Cursor vs. Selection](#cursor-vs-selection)
- [The Cursor](#the-cursor)
  - [Moving the Cursor](#moving-the-cursor)
  - [Cursor Visual Appearance](#cursor-visual-appearance)
  - [Cursor After Operations](#cursor-after-operations)
- [Selecting Items](#selecting-items)
- [Group Selection (Total Commander Parity)](#group-selection-total-commander-parity)
  - [Insert Key -- Toggle and Advance](#insert-key----toggle-and-advance)
  - [Space Key -- Toggle in Place](#space-key----toggle-in-place)
  - [Shift+Arrow -- Extend Selection](#shiftarrow----extend-selection)
  - [Cmd+A -- Select All / Deselect All](#cmda----select-all--deselect-all)
  - [Cmd+Shift+A -- Invert Selection](#cmdshifta----invert-selection)
  - [Mouse Click Selection](#mouse-click-selection)
- [selectedOrCursorItems -- The Core Pattern](#selectedorcursoritems----the-core-pattern)
  - [The Rule](#the-rule)
  - [Examples](#examples)
  - [Why This Design?](#why-this-design)
- [Selection and the Status Bar](#selection-and-the-status-bar)
- [Selection Across Tabs and Panels](#selection-across-tabs-and-panels)
- [Selection and Filters](#selection-and-filters)
- [Selection in Thumbnail Grid Mode](#selection-in-thumbnail-grid-mode)
- [Selection in Smart Folder Mode](#selection-in-smart-folder-mode)
- [macOS Tags via Selection](#macos-tags-via-selection)
- [Common Selection Workflows](#common-selection-workflows)
- [Selection Shortcut Summary](#selection-shortcut-summary)

---

## Cursor vs. Selection

This is the most important concept to understand in Unifyl:

| Concept | Purpose | Visual | Quantity |
|---------|---------|--------|----------|
| **Cursor** | Shows your current position in the file list; indicates which item you are "looking at" | A single highlighted row (typically a colored background bar) | Always exactly **one** item |
| **Selection** | Marks items for batch operations; indicates which items will be affected by the next operation | A distinct visual mark (e.g., colored text, checkmark, or highlight) separate from the cursor | **Zero or more** items |

The cursor and selection are independent:

- The cursor can be on a selected item or an unselected item.
- You can have many items selected while the cursor is on a completely different, unselected item.
- Moving the cursor does **not** change the selection.
- Selecting items does **not** change the cursor (except for `Insert`, which advances it).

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
| Click on a row | Move cursor to that row |

The cursor wraps around: pressing `Down` on the last item moves to the first item, and `Up` on the first item moves to the last.

### Cursor Visual Appearance

The cursor is displayed as a highlighted background row that is visually distinct from selection highlighting:

- In the default theme, the cursor appears as a blue-tinted background row.
- Selected items have a different visual treatment (typically a subtle color overlay or checkmark indicator).
- When the cursor is on a selected item, both visual indicators are combined.

### Cursor After Operations

After certain operations, the cursor position is adjusted:

| Operation | Cursor Behavior |
|-----------|----------------|
| **Delete** | Cursor moves to the next item after the deleted item(s) |
| **Rename** | Cursor stays on the renamed item |
| **New Folder** | Cursor moves to the newly created folder |
| **Navigate into directory** | Cursor moves to the first item in the new directory |
| **Navigate up** | Cursor moves to the directory you just exited |
| **Directory reload** | Cursor tries to maintain its position; if the item no longer exists, it moves to the nearest valid position |

---

## Selecting Items

### Insert Key -- Toggle and Advance

**`Insert`** is the primary selection key in Unifyl and the most efficient way to select multiple files:

1. Press `Insert` on an item to **toggle its selection** (selected becomes unselected, or unselected becomes selected).
2. The cursor **automatically advances** to the next item.

This "toggle and advance" behavior is designed for rapid sequential selection:

```
File list:            After pressing Insert 3 times:
  file1.txt           [*] file1.txt       (selected, cursor was here)
  file2.txt  <cursor  [*] file2.txt       (selected)
  file3.txt           [*] file3.txt       (selected)
  file4.txt            >  file4.txt       (cursor is now here)
  file5.txt               file5.txt
```

This is the classic "Total Commander style" selection and is the fastest way to select a batch of contiguous files.

> **Tip:** Press `Insert` repeatedly to select several consecutive files. The cursor advances automatically, so you just keep pressing `Insert` until all desired files are selected.

### Space Key -- Toggle in Place

**`Space`** toggles the selection of the cursor item **without advancing the cursor**:

1. Press `Space` on an item to toggle its selection.
2. The cursor **stays on the same item**.

This is useful when:
- You want to select a single item without moving the cursor.
- You want to toggle selection on scattered (non-contiguous) items by moving the cursor with arrow keys between `Space` presses.

```
Workflow for selecting scattered items:
1. Move cursor to item A → press Space (selects A)
2. Move cursor to item D → press Space (selects D)
3. Move cursor to item G → press Space (selects G)
Result: items A, D, and G are selected.
```

### Shift+Arrow -- Extend Selection

**`Shift+Up`** and **`Shift+Down`** extend the selection in the direction of the arrow:

- `Shift+Down`: Select the current item AND move the cursor down.
- `Shift+Up`: Select the current item AND move the cursor up.

This is useful for selecting a contiguous range starting from the current cursor position:

```
Starting position:     After Shift+Down 3 times:
  file1.txt             [*] file1.txt  <was here
  file2.txt  <cursor    [*] file2.txt
  file3.txt             [*] file3.txt
  file4.txt             [*] file4.txt  <cursor now here
  file5.txt                 file5.txt
```

> **Note:** If you extend in one direction and then reverse direction with the opposite Shift+Arrow, items are deselected as the cursor retracts.

### Cmd+A -- Select All / Deselect All

**`Cmd+A`** toggles between selecting all items and deselecting all items:

- If **not all items** are currently selected: `Cmd+A` selects all items in the current directory.
- If **all items** are already selected: `Cmd+A` deselects all items.

This toggle behavior is consistent with the Total Commander model and allows quick "select all" and "clear selection" using the same keystroke.

The `..` (parent directory) entry is **never** included in selection, even when "select all" is pressed.

### Cmd+Shift+A -- Invert Selection

**`Cmd+Shift+A`** inverts the entire selection:

- Every selected item becomes unselected.
- Every unselected item becomes selected.

This is useful when you want to select "everything except" a few items:

1. Select the items you want to **exclude** (using `Insert` or `Space`).
2. Press `Cmd+Shift+A` to invert the selection.
3. Now everything **except** the originally selected items is selected.

### Mouse Click Selection

- **Single click** on a row: Moves the cursor to that row (does not change selection).
- **Cmd+Click** on a row: Toggles the selection of that row (like `Space`).
- **Shift+Click** on a row: Selects all items between the cursor and the clicked row (like holding `Shift+Down` multiple times).

---

## Group Selection (Total Commander Parity)

1.5.0 filled in the group-selection commands Total Commander users reach for by
muscle memory. All of them live in the **Edit** menu, appear in the command
palette, and are rebindable in Settings ▸ Key Bindings.

### Select / Unselect by Pattern

**Edit ▸ Select by Pattern…** and **Unselect by Pattern…** mark or unmark every
item in the active panel matching a Total Commander-style mask.

| Mask | Selects |
|---|---|
| `*.txt` | every `.txt` file |
| `*.txt;*.doc` | either extension — masks split on `;`, `,` or space are OR'd |
| `report*` | names starting with `report` |
| `*.* \| *.bak;*.tmp` | everything **except** `.bak` and `.tmp` — `\|` splits include from exclude |

A toast reports how many items the mask matched, so a mask that hits nothing is
visibly a miss rather than a no-op.

### The Numpad Gray Keys

In the file list the keypad keys do what they do in Total Commander:

| Key | Action |
|---|---|
| keypad `+` | Select by Pattern |
| keypad `−` | Unselect by Pattern |
| keypad `*` | Invert Selection |
| `Alt` + keypad `+` | Select Same Extension |

These are matched by keypad key code, not by character, so the top-row `+ − *`
still flow into type-ahead search where you expect them to.

### Select Same Extension

**Edit ▸ Select Same Extension** adds every file in the panel sharing the
cursor item's extension to the selection. Put the cursor on any `.png` and one
keystroke marks all of them.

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

Every file operation in Unifyl follows this decision logic:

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
3. **No ambiguity**: The rule is simple and consistent across all operations. You always know what will be affected.

---

## Selection and the Status Bar

The status bar at the bottom of each panel displays selection information:

```
5 items, 2 selected (1.2 MB)
```

| Component | Description |
|-----------|-------------|
| **Total items** | The number of items in the current directory (or visible items if filtered) |
| **Selected count** | The number of explicitly selected items (0 if no selection) |
| **Selected size** | The total size of all selected files (only files, not directories unless their size is computed) |

When no items are selected, the status bar shows only the total item count:

```
5 items
```

This provides at-a-glance feedback on your current selection state.

---

## Selection Across Tabs and Panels

- **Each tab maintains its own selection.** Switching tabs preserves the selection in the tab you left.
- **Each panel has independent selection.** Switching focus between panels does not affect either panel's selection.
- **Selection does not cross tabs or panels.** A file operation applies only to the selection in the active panel's active tab.

---

## Selection and Filters

When a filter is active (`Cmd+F`):

- **Selection applies to visible items only.** You can only select items that pass the current filter.
- **Previously selected items that are hidden by the filter remain selected** but are not visible and are not affected by operations.
- **Clearing the filter** reveals previously selected items with their selection intact.
- **`Cmd+A` (Select All) during a filter** selects only the visible (filtered) items.

---

## Selection in Thumbnail Grid Mode

In thumbnail grid mode (`Ctrl+G`):

- Selection works identically to list mode.
- `Insert` toggles selection and advances to the next thumbnail.
- `Space` toggles selection of the current thumbnail.
- `Cmd+A` selects all visible thumbnails.
- Selected thumbnails show a visual indicator (e.g., a checkmark overlay or highlighted border).
- Arrow keys navigate in a 2D grid pattern; `Shift+Arrow` extends selection accordingly.

---

## Selection in Smart Folder Mode

When the Smart Folder cart is displayed in a panel (see [Smart Folders](Smart-Folders)):

- Selection works the same as in normal mode.
- The selected items in the Smart Folder view can be operated on (copy, move, delete) just like in a regular directory.
- The only difference is that items in the Smart Folder may come from different source directories, so the "Path" column shows each item's origin.

---

## macOS Tags via Selection

You can apply macOS color tags to selected items (or the cursor item if nothing is selected):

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

Tags are written to the macOS extended attributes, so they are visible in Finder and other macOS applications that support tags.

---

## Common Selection Workflows

### Select a contiguous range

1. Move cursor to the first file in the range.
2. Hold `Shift` and press `Down` repeatedly to extend the selection to the last file in the range.

### Select specific scattered files

1. Move cursor to the first file.
2. Press `Space` to select it.
3. Move cursor to the next desired file.
4. Press `Space` again.
5. Repeat for all desired files.

### Select all except a few

1. Press `Cmd+A` to select all.
2. Move cursor to each file you want to exclude.
3. Press `Space` to deselect it.

### Select all of one type (using filter)

1. Press `Cmd+F` to open the filter.
2. Type the extension (e.g., `pdf`).
3. Press `Cmd+A` to select all visible (filtered) items.
4. Press `Escape` to close the filter (selection persists on the filtered items).

### Quick copy of a single file

1. Move cursor to the file (no selection needed).
2. Press `F5` to copy to the opposite panel.

> **Tip:** The `Insert` key is the most powerful selection tool for batch operations. Its "toggle and advance" behavior lets you rapidly select a sequence of files with minimal keystrokes.

---

## Selection Shortcut Summary

| Shortcut | Action | Cursor Movement |
|----------|--------|-----------------|
| `Insert` | Toggle selection | Advances to next item |
| `Space` | Toggle selection | Stays in place |
| `Shift+Up` | Select and extend up | Moves up |
| `Shift+Down` | Select and extend down | Moves down |
| `Cmd+A` | Select all / deselect all | No change |
| `Cmd+Shift+A` | Invert selection | No change |
| `Cmd+Click` | Toggle clicked item | Moves to clicked row |
| `Shift+Click` | Select range to clicked row | Moves to clicked row |
| `Ctrl+1` through `Ctrl+7` | Apply macOS color tag | No change |
| `Ctrl+0` | Clear all tags | No change |
