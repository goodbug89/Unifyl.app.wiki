# Compare and Sync

Unifyl provides a set of comparison and synchronization tools for files and directories. From a quick side-by-side text diff to a previewed folder sync, these tools help you identify differences and reconcile file collections across locations.

![Diff Heatmap](images/diff-heatmap.png)

---

## Table of Contents

- [Overview](#overview)
- [File Comparison](#file-comparison)
  - [Compare Files](#compare-files)
  - [Select for Compare](#select-for-compare)
  - [Binary Files](#binary-files)
- [Directory Comparison](#directory-comparison)
  - [Launching a Directory Comparison](#launching-a-directory-comparison)
  - [The Comparison View](#the-comparison-view)
  - [Comparison Methods](#comparison-methods)
  - [Filtering Results](#filtering-results)
  - [Acting on Differences](#acting-on-differences)
  - [Marking Differences in the Panels](#marking-differences-in-the-panels)
- [Diff Heatmap](#diff-heatmap)
- [Folder Sync](#folder-sync)
  - [Directions](#directions)
  - [Sync Preview](#sync-preview)
  - [Applying Sync](#applying-sync)
- [3-Way Merge](#3-way-merge)
  - [Opening a 3-Way Merge](#opening-a-3-way-merge)
  - [The Merge Window](#the-merge-window)
  - [Resolving Conflicts](#resolving-conflicts)
  - [Saving the Merged Result](#saving-the-merged-result)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Tips and Best Practices](#tips-and-best-practices)

---

## Overview

All comparison tools live in the **Tools ▸ Compare** submenu, and every one of them is also in the Command Palette (Cmd+Shift+P):

| Tool | Menu Path | Shortcut | Tier |
|------|-----------|----------|------|
| Compare Files | Tools ▸ Compare ▸ Compare Files… | Cmd+Opt+C | Free |
| Select for Compare | Tools ▸ Compare ▸ Select for Compare | Ctrl+Opt+C | Free |
| Compare with Selected | Tools ▸ Compare ▸ Compare with “*name*” | — | Free |
| Directory Compare | Tools ▸ Compare ▸ Compare Directories… | — | Pro |
| Mark Newer | Tools ▸ Compare ▸ Compare Directories (Mark Newer) | — | Pro |
| Mark Different by Content | Tools ▸ Compare ▸ Compare Directories (Mark Different by Content) | — | Pro |
| 3-Way Merge | Tools ▸ Compare ▸ 3-Way Merge… | — | Pro |
| Diff Heatmap | Tools ▸ Compare ▸ Diff Heatmap… | — | Pro |
| Folder Sync | Tools ▸ Compare ▸ Folder Sync… | — | Pro |

Items without a default shortcut can be given one in **Settings ▸ Keyboard Shortcuts**.

Compare Files, Directory Compare and 3-Way Merge open as independent windows via the **ViewerWindowManager** — they can be resized and repositioned, and several can be open at once. Diff Heatmap and Folder Sync open as sheets on the main window.

---

## File Comparison

### Compare Files

The file diff window shows two text files side by side with line-by-line difference highlighting, computed with the Myers diff algorithm.

**Opening a file diff:**

1. Put the cursor on a file (or mark one) in the active panel
2. Press **Cmd+Opt+C** or choose **Tools ▸ Compare ▸ Compare Files…**
3. Unifyl pairs it with the **same-named file in the other panel**; if there is none, it uses the first file listed in the other panel

If the other panel has no files at all, Unifyl says so instead of opening an empty comparison.

**The diff window:**

```
┌───────────────────────────────────────────────────────────────────┐
│ ⓧ config.json            +2 −1 ✎1   ⌃ 1 of 3 ⌄  [All|Changes|Added|Removed] │
├─────────────────────────────────┬─────────────────────────────────┤
│  config.json                    │  config.json                    │
├─────────────────────────────────┼─────────────────────────────────┤
│ 1    {                          │ 1    {                          │
│ 2    "name": "MyApp",           │ 2    "name": "MyApp",           │
│ 3 ~  "version": "1.0.0",        │ 3 ~  "version": "1.1.0",        │
│ 4    "debug": false,            │ 4    "debug": false,            │
│ 5 -  "port": 8080               │                                 │
│                                 │ 5 +  "port": 9090,              │
│                                 │ 6 +  "workers": 4               │
│ 6    }                          │ 7    }                          │
└─────────────────────────────────┴─────────────────────────────────┘
```

**Color coding:**

| Marker | Color | Meaning |
|--------|-------|---------|
| `-` | Red | Line removed (exists in left, not in right) |
| `+` | Green | Line added (exists in right, not in left) |
| `~` | Orange | Line modified |
| (none) | — | Identical line |

The toolbar shows the added / removed / modified counts, a **"3 of 12"** position counter, and a segmented filter:

| Filter | Shows |
|--------|-------|
| **All** | Every line |
| **Changes** | Only lines that differ |
| **Added** | Added and modified lines |
| **Removed** | Removed and modified lines |

**Navigation:** **Cmd+Down** jumps to the next difference and **Cmd+Up** to the previous one; both wrap around at the ends. The current difference is marked with an accent stripe at the left edge.

The diff window is read-only. Files larger than 20 MB are not diffed.

### Select for Compare

To compare two files that are not in the same place — different folders, a later tab, or two files in the same panel:

1. Put the cursor on the first file and press **Ctrl+Opt+C** (**Tools ▸ Compare ▸ Select for Compare**)
2. Move to the second file anywhere
3. Choose **Tools ▸ Compare ▸ Compare with “*first file*”**

Both steps work on local files only.

### Binary Files

If either file contains a NUL byte in its first 8 KB, it is treated as binary. The diff window then does not show a line diff; it only reports **"[Binary files are identical]"** or **"[Binary files differ]"**. For byte-level inspection, open each file in the [Hex Editor](Hex-Editor).

---

## Directory Comparison

### Launching a Directory Comparison

1. Navigate the two panels to the two directories you want to compare
2. Choose **Tools ▸ Compare ▸ Compare Directories…** (or run "Compare Directories" from the Command Palette)

The active panel's folder becomes the **left** side of the window and the other panel's folder the **right** side. Directory Compare reads both folders from this Mac, so it refuses a remote connection, an open archive or a Smart Folder — use [Folder Sync](#folder-sync) for a remote comparison.

### The Comparison View

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ Directory Compare  app-v1 ⇄ app-v2   ☐ Recursive ☐ Content  [All|Different|Left Only|Right Only]  Sync All  Refresh │
├──────────────────────────────────────────────────────────────────────────────┤
│ 142 identical   23 different   5 left only   8 right only     178 total items │
├──────────┬───────────────────┬───────────┬────────────┬──────────────┬──────────────┬─────────┤
│ Status   │ Name              │ Left Size │ Right Size │ Left Modified│Right Modified│ Actions │
│ Same     │ README.md         │  2.1 KB   │  2.1 KB    │ Mar 15, 2026 │ Mar 15, 2026 │   ⋯     │
│ Modified │ config.json       │  1.4 KB   │  1.8 KB    │ Mar 15, 2026 │ Mar 16, 2026 │   ⋯     │
│ Left     │ old_module.swift  │  5.2 KB   │     —      │ Mar 10, 2026 │      —       │   ⋯     │
│ Right    │ new_feature.swift │     —     │  3.7 KB    │      —       │ Mar 16, 2026 │   ⋯     │
└──────────┴───────────────────┴───────────┴────────────┴──────────────┴──────────────┴─────────┘
```

### Comparison Methods

The Directory Compare window has two checkboxes in its toolbar that control how the scan runs:

| Control | Effect |
|---------|--------|
| **Recursive** | Descend into subdirectories. Off by default — only the top level of each folder is compared. |
| **Content** | Compare file contents instead of metadata. Slower, exact. |

| Mode | How two same-named files are judged |
|------|-------------------------------------|
| **Default (Content off)** | Same size **and** modification times within 2 seconds → Same. The 2-second tolerance exists because FAT/exFAT, SMB and many remotes store coarse timestamps, and requiring exact equality flagged untouched files as Modified on every compare. |
| **Content on** | Sizes are checked first as a cheap reject, then both files are memory-mapped and compared byte for byte. |

Directories that exist on both sides are always reported as Same — a folder is a container, and any difference inside it shows up on its children (turn on Recursive to see them).

### Filtering Results

A segmented picker in the toolbar restricts the table to one status:

| Filter | Shows |
|--------|-------|
| **All** | Every entry |
| **Different** | Only files that differ between the two directories |
| **Left Only** | Only files missing from the right directory |
| **Right Only** | Only files missing from the left directory |

In Recursive mode the table is a tree: children appear only under folders you have expanded.

### Acting on Differences

Each row carries a **⋯** actions menu. Which entries appear depends on the row's status, and the menu is disabled entirely on rows marked Same:

| Action | Available on |
|--------|--------------|
| **Copy → Right** | Left Only, Modified |
| **Copy ← Left** | Right Only, Modified |
| **Delete Left** | Left Only |
| **Delete Right** | Right Only |

Every one of these asks for confirmation before it runs.

**Sync All** (toolbar) resolves the whole comparison in one step: left-only files are copied to the right, right-only files are copied to the left, and modified files are overwritten left → right. The confirmation dialog states the exact counts for all three before you commit. The button is disabled when nothing differs.

For a per-file plan with a direction choice and a preview, use [Folder Sync](#folder-sync) instead.

### Marking Differences in the Panels

Two Total Commander-style commands compare the two panels without opening a window and simply **mark** files in both panels, so you can copy the marked set with F5:

| Command | Marks |
|---------|-------|
| **Compare Directories (Mark Newer)** | Files that exist only on one side, or are newer than the same-named file on the other side |
| **Compare Directories (Mark Different by Content)** | Same-named files whose bytes differ, plus files unique to each side (dates are not consulted; local files only) |

A notification reports how many files were marked on each side.

---

## Diff Heatmap

**Tools ▸ Compare ▸ Diff Heatmap…** shows the difference between the left panel's folder and the right panel's folder as a grid of colored blocks, one block per file.

![Diff Heatmap](images/diff-heatmap.png)

**Color meanings:**

| Color | Status | Description |
|-------|--------|-------------|
| **Green** | Identical | File exists in both directories with identical content |
| **Yellow** | Modified | File exists in both directories but content differs |
| **Red** | Only Left | File exists only in the left directory |
| **Blue** | Only Right | File exists only in the right directory |

A badge row above the grid shows the count for each of the four statuses plus the total file count. Clicking a block opens a detail panel with that file's paths, sizes and dates. The heatmap always walks the tree recursively and skips hidden files.

**How the heatmap decides "identical":** if the two files differ in size they are Modified immediately. If the sizes match, both files are streamed and compared byte for byte, stopping at the first difference — so the common "changed near the top" case costs one 64 KB chunk rather than the whole file. Equal size and equal modification date are *not* enough to be called identical here; only the bytes are.

---

## Folder Sync

Folder Sync compares the left panel's folder with the right panel's folder recursively, shows a per-file plan, and copies only what you leave ticked. Either panel may be a remote connection.

![Folder Sync](images/folder-sync.png)

### Directions

| Direction | Only Left | Only Right | Different |
|-----------|-----------|------------|-----------|
| **Left → Right** | Copied to right | Skipped | Left copy overwrites right |
| **Right → Left** | Skipped | Copied to left | Right copy overwrites left |
| **Both Directions** | Copied to right | Copied to left | The newer copy overwrites the older one |

Folder Sync **never deletes** a file that exists on only one side. In Both Directions, a pair whose modification times are too close to tell apart (2 seconds locally, 90 seconds when a side is remote) or that lacks a date is skipped rather than guessed.

**How files are compared:** by size, then by modification time within the same tolerance. Turn on **Compare contents** to compare SHA-256 hashes instead — slower, but it catches in-place edits that keep both size and date. Hidden files are skipped.

### Sync Preview

Folder Sync compares as soon as it opens (click **Compare** to run it again). Each row shows:

| Column | Content |
|--------|---------|
| **Include** | Checkbox — untick to leave this file out |
| **Status** | Only Left, Only Right, Different or Identical |
| **Plan** | **→** will copy to right, **←** will copy to left, **–** will skip (hover for the reason) |
| **File** | Relative path |
| **Left Size / Right Size** | File sizes |
| **Left Date / Right Date** | Modification dates |

The plan column updates live as you switch direction, and a summary above the list reads e.g. "178 entries — will copy 12 →, 3 ←, skip 163". Identical files are hidden unless **Show identical** is on.

### Applying Sync

1. Click **Sync *N* Item(s)** (or press Return)
2. Files are copied according to the plan; the button turns into **Stop**, which cancels the remaining copies
3. When it finishes, the status line reports how many were synced, skipped and failed, failures are listed with their reasons, and the comparison refreshes

A local file that is overwritten goes to the Trash first, so its previous version can be recovered. Uploads to a remote are written under a temporary name and renamed into place, so an interrupted transfer never leaves a truncated file under the real name.

---

## 3-Way Merge

The 3-Way Merge tool resolves conflicting changes when two people have modified the same text file independently, using the common ancestor (base) to decide which changes merge cleanly.

### Opening a 3-Way Merge

1. Put the cursor on your version of the file
2. Choose **Tools ▸ Compare ▸ 3-Way Merge…**
3. The window opens with **Left (Ours)** set to the cursor file and **Right (Theirs)** set to the same-named file in the other panel (or that panel's first file)
4. Pick the **Base** file with **Browse…** — any of the three can be changed the same way
5. Click **Analyze Merge**

All three files must be readable as UTF-8 text. Windows (CRLF) line endings are normalized before merging.

### The Merge Window

After analysis the window is split in two:

| Area | Description |
|------|-------------|
| **Conflicts (*N*)** (left) | One row per conflict, showing the Ours and Theirs text with **Left**, **Right** and **Both** buttons |
| **Merged Result** (right) | The full merged text, editable, with conflict markers highlighted |

Changes made on only one side, or identically on both, are merged automatically. The status line reads "Clean merge - no conflicts" or "*N* conflict(s) found".

### Resolving Conflicts

| Option | Result |
|--------|--------|
| **Left** | Use the left (ours) text for this conflict |
| **Right** | Use the right (theirs) text |
| **Both** | Left text followed by right text |
| **Accept All Left** / **Accept All Right** | Resolve every remaining conflict one way |

A resolved conflict is labelled **Resolved**. You can also edit the Merged Result text directly.

### Saving the Merged Result

Click **Save Merged...** (or press Return) and choose a file name in the save dialog; the result is written as UTF-8 text. It never overwrites the input files unless you pick one of them yourself.

Unresolved conflicts are saved as conflict markers:

```
<<<<<<< LEFT
your version here
=======
their version here
>>>>>>> RIGHT
```

This is the same marker shape Git uses, so you can finish the resolution in another tool.

---

## Keyboard Shortcuts

| Shortcut | Where | Action |
|----------|-------|--------|
| **Cmd+Opt+C** | Panels | Compare Files |
| **Ctrl+Opt+C** | Panels | Select for Compare |
| **Cmd+Down** | File diff | Next difference |
| **Cmd+Up** | File diff | Previous difference |
| **Return** | Folder Sync | Sync the ticked items |
| **Esc** | Folder Sync | Cancel — or Stop while a sync is running |
| **Esc** | Diff Heatmap | Close |
| **Return** | 3-Way Merge | Save Merged... |
| **Esc** | 3-Way Merge | Close |

---

## Tips and Best Practices

### Comparing files across panels
The fastest workflow: open the two folders side by side, put the cursor on a file, and press Cmd+Opt+C. Unifyl diffs it against the same-named file in the other panel.

### Using Directory Compare before Sync
Run a directory comparison first to review what differs, then use Folder Sync to copy in one direction with a preview.

### Remote directories
Directory Compare and Diff Heatmap read local folders only. For a comparison that involves a remote connection, use Folder Sync — it lists both sides through the connection, and with **Compare contents** on it downloads remote files to hash them.

---

*See also: [Viewers](Viewers) for the viewer windows, [Hex Editor](Hex-Editor) for byte-level inspection, [Settings](Settings) for rebinding shortcuts.*
