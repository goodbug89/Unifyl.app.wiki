# Compare and Sync

Unifyl provides a comprehensive suite of comparison and synchronization tools for files and directories. From quick text diffs to full bidirectional folder synchronization, these tools help you identify differences and reconcile file collections across locations.

![Diff Heatmap](images/diff-heatmap.png)

---

## Table of Contents

- [Overview](#overview)
- [File Comparison](#file-comparison)
  - [Text Diff](#text-diff)
  - [Binary Hex Comparison](#binary-hex-comparison)
  - [Image Overlay Comparison](#image-overlay-comparison)
- [Directory Comparison](#directory-comparison)
  - [Launching a Directory Comparison](#launching-a-directory-comparison)
  - [The Comparison View](#the-comparison-view)
  - [Diff Heatmap Visualization](#diff-heatmap-visualization)
  - [Filtering Results](#filtering-results)
  - [Acting on Differences](#acting-on-differences)
- [Folder Sync](#folder-sync)
  - [Sync Modes](#sync-modes)
  - [Sync Preview](#sync-preview)
  - [Applying Sync](#applying-sync)
  - [Sync Profiles](#sync-profiles)
- [3-Way Merge](#3-way-merge)
  - [Opening a 3-Way Merge](#opening-a-3-way-merge)
  - [The Merge Interface](#the-merge-interface)
  - [Resolving Conflicts](#resolving-conflicts)
  - [Saving the Merged Result](#saving-the-merged-result)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Tips and Best Practices](#tips-and-best-practices)

---

## Overview

Unifyl's comparison tools are accessible from the **Compare** menu and through keyboard shortcuts:

| Tool | Menu Path | Shortcut | Description |
|------|-----------|----------|-------------|
| File Diff | Compare > Compare Files | Cmd+D | Side-by-side text comparison |
| Binary Diff | Compare > Compare Binary | Cmd+Shift+D | Hex-level byte comparison |
| Image Overlay | Compare > Compare Images | — | Visual image comparison |
| Directory Diff | Compare > Compare Directories | Cmd+Opt+D | Recursive directory comparison |
| Folder Sync | Compare > Synchronize Folders | Cmd+Opt+S | Directory synchronization |
| 3-Way Merge | Compare > 3-Way Merge | Cmd+Opt+M | Three-file merge with conflict resolution |

All comparison viewers open as independent windows via the **ViewerWindowManager** — they can be resized, repositioned, and multiple comparison windows can be open simultaneously.

---

## File Comparison

### Text Diff

The text diff viewer shows two files side by side with line-by-line difference highlighting. It uses a Myers diff algorithm optimized for readability.

**Opening a text diff:**

1. Select a file in the left pane and a file in the right pane (or select two files in the same pane)
2. Press **Cmd+D** or choose **Compare > Compare Files**
3. The diff viewer window opens

**The diff viewer interface:**

```
┌─────────────────────────────────┬─────────────────────────────────┐
│  Left File: config_old.json     │  Right File: config_new.json    │
├─────────────────────────────────┼─────────────────────────────────┤
│ 1  {                            │ 1  {                            │
│ 2    "name": "MyApp",           │ 2    "name": "MyApp",           │
│ 3 -  "version": "1.0.0",       │ 3 +  "version": "1.1.0",       │
│ 4    "debug": false,            │ 4    "debug": false,            │
│ 5 -  "port": 8080               │ 5 +  "port": 9090,             │
│ 6                               │ 6 +  "workers": 4              │
│ 7  }                            │ 7  }                            │
├─────────────────────────────────┴─────────────────────────────────┤
│  3 differences found  │  ◄ Prev  ► Next  │  Ignore whitespace ☐  │
└───────────────────────────────────────────────────────────────────┘
```

**Color coding:**

| Color | Meaning |
|-------|---------|
| **Red background** | Line removed (exists in left, not in right) |
| **Green background** | Line added (exists in right, not in left) |
| **Yellow background** | Line modified (different content) |
| **Yellow character highlight** | Specific characters that changed within a modified line |
| **No highlight** | Identical lines |

**Diff options (toolbar):**

| Option | Description | Default |
|--------|-------------|---------|
| **Ignore whitespace** | Treat lines differing only in whitespace as identical | Off |
| **Ignore case** | Case-insensitive comparison | Off |
| **Ignore blank lines** | Skip blank line differences | Off |
| **Ignore line endings** | Treat LF and CRLF as identical | On |
| **Context lines** | Number of identical lines shown around each diff | 3 |
| **Syntax highlighting** | Color code by language syntax | On |
| **Word-level diff** | Highlight changed words instead of whole lines | On |
| **Inline diff** | Show changes inline instead of side-by-side | Off |

**Navigation:**

| Shortcut | Action |
|----------|--------|
| **Cmd+Down** / **F4** | Jump to next difference |
| **Cmd+Up** / **Shift+F4** | Jump to previous difference |
| **Cmd+G** | Go to line number |
| **Cmd+F** | Find text in either file |
| **Cmd+1** | Focus left pane |
| **Cmd+2** | Focus right pane |

**Editing in the diff viewer:**

The diff viewer is read-only by default. You can enable editing for either side via the toolbar toggle. When editing is enabled:

- Changes are highlighted in real-time as you type
- The diff recalculates dynamically
- Press **Cmd+S** to save changes back to the file
- Press **Cmd+Z** to undo edits within the diff viewer

**Syntax highlighting:** The diff viewer detects file types and applies syntax highlighting for 50+ languages, matching the [Text Viewer](Viewers.md#text-viewer) syntax support.

### Binary Hex Comparison

For binary files (executables, images, data files), the hex comparison view shows byte-level differences in a dual-pane hex editor layout.

**Opening a binary comparison:**

1. Select two binary files
2. Press **Cmd+Shift+D** or choose **Compare > Compare Binary**

**The binary diff interface:**

```
┌─ Left: image_v1.dat ─────────────┬─ Right: image_v2.dat ─────────────┐
│ Offset   Hex                ASCII │ Offset   Hex                ASCII │
│ 00000000 89 50 4E 47 0D 0A .PNG.. │ 00000000 89 50 4E 47 0D 0A .PNG.. │
│ 00000010 1A 0A 00 00 00 0D ......  │ 00000010 1A 0A 00 00 00 0D ...... │
│ 00000020 49 48 44 52 00 00 IHDR.. │ 00000020 49 48 44 52 00 00 IHDR.. │
│ 00000030 03 20 00 00 02 58 . ...X │ 00000030 04 00 00 00 03 00 ...... │  ← diff
│ ...                               │ ...                               │
├───────────────────────────────────┴───────────────────────────────────┤
│  First diff at offset 0x30  │  12 byte regions differ  │  97.2% match │
└───────────────────────────────────────────────────────────────────────┘
```

**Features:**

- Side-by-side hex display with synchronized scrolling
- Differing bytes highlighted in red/green
- Jump between differences with Cmd+Down/Cmd+Up
- Summary bar showing total number of differing byte regions and match percentage
- Search for hex patterns in either file
- Configurable bytes per row (8, 16, 32)

### Image Overlay Comparison

For image files, Unifyl provides visual comparison modes that go beyond raw data comparison.

**Opening an image comparison:**

1. Select two image files (same or different formats)
2. Choose **Compare > Compare Images**

**Comparison modes (switchable via toolbar):**

| Mode | Description |
|------|-------------|
| **Side by Side** | Both images displayed next to each other, synchronized zoom/pan |
| **Overlay** | Images layered on top of each other with adjustable opacity slider |
| **Difference** | Pixel-level difference map — identical pixels are black, differences are highlighted |
| **Onion Skin** | Fade between images with a slider (0% = left image, 100% = right image) |
| **Swipe** | Vertical or horizontal swipe bar to reveal one image or the other |
| **Flicker** | Auto-toggle between images at adjustable speed (highlights subtle changes) |

**Comparison statistics shown below the images:**

| Metric | Description |
|--------|-------------|
| **Dimensions** | Resolution of each image |
| **File size** | Size of each image file |
| **Pixel difference** | Percentage of pixels that differ |
| **Color space** | sRGB, Display P3, etc. |
| **SSIM** | Structural Similarity Index (1.0 = identical) |
| **Peak difference** | Maximum color distance between any two corresponding pixels |

**Zoom controls:**

- Scroll wheel to zoom in/out
- Cmd+0 to fit to window
- Cmd+= to zoom to 100% (actual pixels)
- Click and drag to pan (when zoomed in)
- Zoom and pan are synchronized between both images in side-by-side mode

---

## Directory Comparison

### Launching a Directory Comparison

There are several ways to compare two directories:

1. **Dual pane:** Navigate to one directory in the left pane and another in the right pane, then press **Cmd+Opt+D**
2. **Menu:** Choose **Compare > Compare Directories** and select two directories
3. **Command Palette:** Open Command Palette (Cmd+Shift+P) and type "Compare Directories"
4. **Drag-and-drop:** Drag a folder onto the Compare Directories button in the toolbar

The comparison runs recursively through all subdirectories. A progress indicator shows the scan status for large directory trees.

### The Comparison View

The directory comparison opens in a dedicated window with a merged directory tree:

```
┌──────────────────────────────────────────────────────────────────────┐
│  Compare: ~/Projects/app-v1       ←→      ~/Projects/app-v2         │
├──────────────────────────────────────────────────────────────────────┤
│  Status │ Name              │ Left Size │ Right Size │ Left Date     │
│─────────┼───────────────────┼───────────┼────────────┼───────────────│
│  ●green │ README.md         │  2.1 KB   │  2.1 KB    │ Mar 15 10:00  │
│  ●yellow│ config.json       │  1.4 KB   │  1.8 KB    │ Mar 15 10:00  │
│  ●red   │ old_module.swift  │  5.2 KB   │     —      │ Mar 10 09:00  │
│  ●blue  │ new_feature.swift │     —     │  3.7 KB    │      —        │
│  ●green │ assets/           │  [dir]    │  [dir]     │               │
│  ●yellow│   logo.png        │  45 KB    │  52 KB     │ Mar 12 14:00  │
│  ●green │   icon.svg        │  1.2 KB   │  1.2 KB    │ Mar 12 14:00  │
│  ...                                                                 │
├──────────────────────────────────────────────────────────────────────┤
│  Summary: 142 identical, 23 modified, 5 left only, 8 right only     │
└──────────────────────────────────────────────────────────────────────┘
```

### Diff Heatmap Visualization

The most distinctive feature of Unifyl's directory comparison is the **Diff Heatmap** — a color-coded visual representation of file status across the entire directory tree.

![Diff Heatmap](images/diff-heatmap.png)

**Color meanings:**

| Color | Hex Code | Status | Description |
|-------|----------|--------|-------------|
| **Green** | `#34C759` | Identical | File exists in both directories with identical content |
| **Yellow** | `#FF9500` | Modified | File exists in both directories but content differs |
| **Red** | `#FF3B30` | Left only | File exists only in the left directory |
| **Blue** | `#007AFF` | Right only | File exists only in the right directory |
| **Gray** | `#8E8E93` | Skipped | File was excluded by filter rules |

**Heatmap display modes:**

| Mode | Description |
|------|-------------|
| **Status dot** | Small colored dot next to each filename (default) |
| **Full row** | Entire row background tinted with the status color |
| **Treemap** | Visual block diagram showing relative sizes, colored by status |
| **Bar chart** | Summary bar chart at the top showing counts per category |

**The Treemap view** is particularly useful for identifying large modified or unique files at a glance. Each rectangle's area represents the file's size, and the color indicates its comparison status.

### Comparison Methods

Unifyl uses multiple methods to determine file equality:

| Method | Speed | Accuracy | When Used |
|--------|-------|----------|-----------|
| **Size only** | Fastest | Low | Quick scan mode |
| **Size + Date** | Fast | Medium | Default first pass |
| **Content (hash)** | Moderate | High | Default second pass for same-size files |
| **Byte-by-byte** | Slowest | Exact | Verification mode |

By default, Unifyl uses a two-pass strategy:
1. **Quick pass:** Compare file sizes and modification dates to categorize most files
2. **Content pass:** For files with matching sizes, compute SHA-256 hashes to detect content differences

You can configure the comparison method in the toolbar dropdown.

### Filtering Results

The filter bar at the top of the comparison view lets you show/hide categories:

| Filter Button | Effect |
|---------------|--------|
| **Show Identical** (green) | Toggle visibility of identical files |
| **Show Modified** (yellow) | Toggle visibility of modified files |
| **Show Left Only** (red) | Toggle visibility of files only in the left directory |
| **Show Right Only** (blue) | Toggle visibility of files only in the right directory |

**Name filter:** Type in the filter field to show only files matching a pattern (supports wildcards: `*.swift`, `config*`).

**Exclude patterns:** Configure patterns to exclude from comparison:
- Default exclusions: `.DS_Store`, `.git/`, `node_modules/`, `__pycache__/`
- Custom exclusions: Add via the gear icon in the toolbar

### Acting on Differences

After reviewing the comparison, you can act on the differences:

**Single file actions (right-click context menu):**

| Action | Description |
|--------|-------------|
| **Copy Left → Right** | Copy file from left directory to right |
| **Copy Right → Left** | Copy file from right directory to left |
| **Delete Left** | Delete file from left directory |
| **Delete Right** | Delete file from right directory |
| **Open Diff** | Open file-level text/binary diff |
| **Open in Viewer** | Open file in appropriate viewer |

**Batch actions (select multiple files):**

| Action | Description |
|--------|-------------|
| **Equalize → Right** | Copy all selected files from left to right |
| **Equalize → Left** | Copy all selected files from right to left |
| **Synchronize...** | Open Folder Sync with selected files |

---

## Folder Sync

Folder Sync goes beyond comparison by providing a managed synchronization workflow with preview, conflict resolution, and execution tracking.

![Folder Sync](images/folder-sync.png)

### Sync Modes

| Mode | Description | Use Case |
|------|-------------|----------|
| **Mirror Left → Right** | Right directory becomes identical to left. Extra files in right are deleted. | Backup to external drive |
| **Mirror Right → Left** | Left directory becomes identical to right. Extra files in left are deleted. | Restore from backup |
| **Bidirectional** | Newer files overwrite older files in either direction. New files are copied both ways. | Two-way sync between workstations |
| **Update Left → Right** | Copy newer/new files from left to right. Never delete from right. | Safe one-way update |
| **Update Right → Left** | Copy newer/new files from right to left. Never delete from left. | Safe one-way update |

### Sync Preview

Before any files are changed, Folder Sync shows a detailed preview:

```
┌──────────────────────────────────────────────────────────────────────┐
│  Folder Sync Preview                                                  │
├──────────────────────────────────────────────────────────────────────┤
│  Action │ File                    │ Size      │ Reason                │
│─────────┼─────────────────────────┼───────────┼───────────────────────│
│   →     │ config.json             │ 1.8 KB    │ Modified (newer)      │
│   →     │ new_feature.swift       │ 3.7 KB    │ New file              │
│   ←     │ styles.css              │ 4.2 KB    │ Modified (newer)      │
│   ✕     │ old_module.swift        │ 5.2 KB    │ Deleted on right      │
│   ≡     │ README.md               │ 2.1 KB    │ Identical (skip)      │
│ ⚠ CONFLICT │ data.db              │ 8.1 KB    │ Modified on both sides│
├──────────────────────────────────────────────────────────────────────┤
│  Summary: 12 copy →, 3 copy ←, 2 delete, 1 conflict, 156 skip      │
│                                                                       │
│  Total data transfer: 24.7 MB                                        │
└──────────────────────────────────────────────────────────────────────┘
```

**Action icons in the preview:**

| Icon | Action |
|------|--------|
| → | Copy from left to right |
| ← | Copy from right to left |
| ✕ | Delete file |
| ≡ | Skip (identical) |
| ⚠ | Conflict — requires manual decision |

**Conflict resolution (bidirectional mode):**

When a file has been modified on both sides since the last sync, a conflict is raised. For each conflict, you can choose:

| Resolution | Description |
|------------|-------------|
| **Use Left** | Overwrite right with left version |
| **Use Right** | Overwrite left with right version |
| **Use Newer** | Keep whichever version has the later modification date |
| **Keep Both** | Rename one copy with a suffix (e.g., `file_conflict_left.txt`) |
| **Skip** | Leave both files unchanged |
| **Open Diff** | View the differences before deciding |

**Per-file override:** You can override the automatic sync action for any individual file by clicking the action icon and selecting a different action from the dropdown.

### Applying Sync

Once you have reviewed the preview and resolved all conflicts:

1. Click **Apply Sync** (or press Return)
2. A confirmation dialog summarizes the operations: "Copy 12 files, delete 2 files, skip 1 conflict. Proceed?"
3. Click **Sync** to execute

During execution:
- A progress bar shows overall completion
- Current file being transferred is displayed
- Speed and estimated time remaining are shown
- You can **Pause** or **Cancel** the sync at any time
- Pausing preserves progress — resume to continue where you left off

**Post-sync report:**

After completion, a report shows:
- Files copied successfully
- Files that failed (with error reasons)
- Total data transferred
- Time elapsed

### Sync Profiles

Save your sync configurations as reusable profiles:

1. Configure a sync operation (source, destination, mode, exclusions)
2. Click **Save Profile** in the toolbar
3. Name the profile (e.g., "Backup to NAS", "Sync with Laptop")

**Saved profile settings:**

- Source and destination paths
- Sync mode (mirror, bidirectional, update)
- Exclude patterns
- Conflict resolution strategy
- Whether to preserve permissions and timestamps

**Loading a profile:** Click the **Profile** dropdown to select a saved profile. All settings are restored, and you can start the preview immediately.

**Scheduling:** Sync profiles can be connected to the **Automation Scheduler** for recurring execution. See the Automation documentation for setting up cron-based sync schedules.

---

## 3-Way Merge

The 3-Way Merge tool is designed for resolving conflicting changes when two people have modified the same file independently. It uses a common ancestor (base) file to intelligently determine which changes belong to which editor.

### Opening a 3-Way Merge

1. Choose **Compare > 3-Way Merge** from the menu
2. Select three files:
   - **Left (Ours):** Your version of the file
   - **Right (Theirs):** The other version of the file
   - **Base (Ancestor):** The common ancestor / original version
3. The merge window opens

Alternatively, if you have two files selected, choose 3-Way Merge and Unifyl will prompt for the base file.

### The Merge Interface

The 3-Way Merge window is divided into four panels:

```
┌──────────────────┬──────────────────┬──────────────────┐
│   Left (Ours)    │   Base (Ancestor)│  Right (Theirs)  │
│                  │                  │                  │
│  Line 1          │  Line 1          │  Line 1          │
│  Line 2 (mod A)  │  Line 2 (orig)   │  Line 2 (mod B)  │
│  Line 3          │  Line 3          │  Line 3          │
│  Line 4 (added)  │                  │  Line 4 (added)  │
│                  │                  │  Line 5 (added)  │
├──────────────────┴──────────────────┴──────────────────┤
│                    Merge Result                         │
│                                                         │
│  Line 1                                                 │
│  <<<< CONFLICT: Line 2 >>>>                            │
│  Line 3                                                 │
│  Line 4 (from left)                                     │
│  Line 4 (from right)                                    │
│  Line 5 (from right)                                    │
└─────────────────────────────────────────────────────────┘
```

**Panel descriptions:**

| Panel | Position | Description |
|-------|----------|-------------|
| **Left (Ours)** | Top-left | Your version of the file |
| **Base** | Top-center | The common ancestor |
| **Right (Theirs)** | Top-right | The other version |
| **Result** | Bottom | The merged output (editable) |

All four panels have synchronized scrolling — scrolling any panel scrolls all others to the corresponding position.

### Change Categories

The merge engine categorizes every change:

| Category | Description | Auto-Resolution |
|----------|-------------|-----------------|
| **Left-only change** | Modified only in left (vs. base) | Auto-accept left |
| **Right-only change** | Modified only in right (vs. base) | Auto-accept right |
| **Identical change** | Same modification in both left and right | Auto-accept (either) |
| **Conflict** | Different modifications in left and right | Requires manual resolution |

Non-conflicting changes are automatically merged into the result. Only conflicts require your attention.

### Resolving Conflicts

Each conflict is highlighted in the result panel with a distinct marker. Click on a conflict to see resolution options:

| Option | Shortcut | Description |
|--------|----------|-------------|
| **Accept Left** | Cmd+1 | Use the left (ours) version |
| **Accept Right** | Cmd+2 | Use the right (theirs) version |
| **Accept Both (Left First)** | Cmd+3 | Include both versions, left above right |
| **Accept Both (Right First)** | Cmd+4 | Include both versions, right above left |
| **Edit Manually** | Cmd+E | Edit the result text directly |

**Conflict navigation:**

| Shortcut | Action |
|----------|--------|
| **Cmd+Down** | Jump to next conflict |
| **Cmd+Up** | Jump to previous conflict |
| **Cmd+Shift+R** | Reset conflict to unresolved |

**Conflict counter:** The status bar shows "Conflict 3 of 7 (4 remaining)" to track your progress.

### Saving the Merged Result

Once all conflicts are resolved (the conflict counter shows 0 remaining):

1. Click **Save** or press **Cmd+S**
2. Choose the save destination:
   - **Overwrite Left** — Replace the left file with the merged result
   - **Overwrite Right** — Replace the right file with the merged result
   - **Save As...** — Save to a new file
3. Confirm the save

**Partial save:** You can save even with unresolved conflicts. Unresolved conflicts are written as conflict markers in the output:

```
<<<<<<< LEFT
your version here
=======
their version here
>>>>>>> RIGHT
```

This matches the standard Git conflict marker format, allowing you to continue resolution in another tool if needed.

---

## Keyboard Shortcuts

### File Diff

| Shortcut | Action |
|----------|--------|
| **Cmd+D** | Open file diff |
| **Cmd+Down** / **F4** | Next difference |
| **Cmd+Up** / **Shift+F4** | Previous difference |
| **Cmd+F** | Find in files |
| **Cmd+G** | Go to line |
| **Cmd+S** | Save edited file |
| **Esc** | Close diff window |

### Directory Comparison

| Shortcut | Action |
|----------|--------|
| **Cmd+Opt+D** | Open directory comparison |
| **Cmd+Down** | Next difference |
| **Cmd+Up** | Previous difference |
| **Cmd+R** | Refresh comparison |
| **Cmd+F** | Filter by name |
| **Return** | Open selected file's diff |
| **Esc** | Close comparison window |

### Folder Sync

| Shortcut | Action |
|----------|--------|
| **Cmd+Opt+S** | Open folder sync |
| **Return** | Apply sync |
| **Space** | Toggle file inclusion |
| **Cmd+R** | Refresh comparison |
| **Esc** | Close sync window |

### 3-Way Merge

| Shortcut | Action |
|----------|--------|
| **Cmd+Opt+M** | Open 3-way merge |
| **Cmd+1** | Accept left for current conflict |
| **Cmd+2** | Accept right for current conflict |
| **Cmd+3** | Accept both (left first) |
| **Cmd+4** | Accept both (right first) |
| **Cmd+E** | Edit conflict manually |
| **Cmd+Down** | Next conflict |
| **Cmd+Up** | Previous conflict |
| **Cmd+S** | Save merged result |
| **Esc** | Close merge window |

---

## Tips and Best Practices

### Comparing files across panes
The fastest workflow: navigate to the first directory in the left pane and the second in the right pane. Select a file in each pane, then press Cmd+D. Unifyl automatically compares the left-selected file with the right-selected file.

### Comparing files with the same name
If both panes contain files with the same name, you can select a file in one pane and Unifyl will automatically match it with the same-named file in the other pane.

### Using Directory Comparison before Sync
Always run a directory comparison first to review differences before synchronizing. The comparison view lets you inspect individual file diffs before committing to a sync operation.

### Performance with large directories
For directories with 100,000+ files, the comparison scan may take 10-30 seconds. The progress indicator shows the current phase (scanning, hashing, comparing). You can start reviewing results as they stream in — the view updates incrementally.

### Remote directory comparison
Directory comparison works with remote filesystems (SFTP, FTP, WebDAV, cloud storage). For remote comparisons, Unifyl downloads file metadata first and fetches content hashes on demand, minimizing bandwidth usage.

---

*See also: [Viewers](Viewers.md) for the hex and text viewer details, [Archive Virtual Folders](Archive-Virtual-Folders.md) for comparing archive contents, [Settings](Settings.md) for default comparison preferences.*
