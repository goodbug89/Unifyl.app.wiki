# Folder Analysis

Unifyl provides visual analysis tools for understanding directory contents, comparing directories, finding large files, and detecting duplicates. These tools use a treemap, color coding, and content-based (optionally AI-assisted) duplicate detection to help you reclaim disk space and understand your file system.

---

## Table of Contents

1. [Folder Size Heatmap](#folder-size-heatmap)
   - [Opening the Heatmap](#opening-the-heatmap)
   - [Treemap Visualization](#treemap-visualization)
   - [Type Breakdown](#type-breakdown)
   - [Color by File Type](#color-by-file-type)
   - [Click to Navigate](#click-to-navigate)
   - [Scanning Process](#scanning-process)
2. [Diff Heatmap](#diff-heatmap)
   - [Opening the Diff Heatmap](#opening-the-diff-heatmap)
   - [Color Meaning](#color-meaning)
   - [Statistics Summary](#statistics-summary)
   - [Block Details](#block-details)
3. [Large File Finder](#large-file-finder)
   - [Opening Large File Finder](#opening-large-file-finder)
   - [Results Display](#results-display)
   - [Actions on Results](#actions-on-results)
4. [Duplicate File Finder](#duplicate-file-finder)
   - [Standard Duplicate Finder](#standard-duplicate-finder)
   - [Enhanced Duplicate Finder (AI)](#enhanced-duplicate-finder-ai)
   - [Duplicate Clusters](#duplicate-clusters)
   - [Space Savings](#space-savings)
   - [Keep Best Advisor](#keep-best-advisor)
5. [Feature Tier](#feature-tier)
6. [Screenshots](#screenshots)
7. [Troubleshooting](#troubleshooting)

---

## Folder Size Heatmap

The Folder Size Heatmap provides a treemap visualization of the largest files under the active panel's current folder, where each file is represented as a rectangle proportional to its size. This makes it instantly obvious which files are consuming the most disk space.

### Opening the Heatmap

1. **Menu**: Tools ▸ Disk & System ▸ Folder Heatmap…
2. **Command Palette**: `Cmd+Shift+P`, type "Folder Size Heatmap"

It scans the folder shown in the active panel and opens in its own panel window. Press Esc or click **Close** to close it.

### Treemap Visualization

The heatmap uses a treemap layout:

- Each file is represented as a rectangle
- Rectangle area is proportional to file size relative to the total directory size
- Files are sorted by size (descending) before layout, so the largest files get the most prominent positions
- The layout adapts to the window size

The view shows:
- The **folder name** and **Total** size of all scanned files in the header
- The file name and size inside each rectangle that is large enough to hold them; hover any rectangle for a tooltip with its name and size
- A "Scanning files..." indicator while the scan is in progress

### Type Breakdown

Above the treemap, a stacked bar and legend break the scanned files down by type. Each legend entry shows the type's total size, file count and share of the total (e.g. "Video 3.2 GB · 14 · 61.0%"). Hovering a type highlights it in the bar. The breakdown covers every scanned file, not only the 200 drawn in the treemap.

### Color by File Type

Each rectangle is colored according to its `FileCategory`, as determined by file extension:

| Category | Color |
|----------|-------|
| Image | Green |
| Video | Purple |
| Audio | Orange |
| Document | Blue |
| Code | Cyan |
| Archive | Brown |
| Spreadsheet | Mint |
| Presentation | Pink |
| Executable | Red |
| Font | Indigo |
| System | Gray |
| Other | System gray |

These are macOS system colors, so they adjust between light and dark mode.

### Click to Navigate

**Double-click** any rectangle to navigate the active panel to the folder containing that file; the heatmap closes.

### Scanning Process

The `FolderHeatmapViewModel` scans directories using the following process:

1. Creates a `FileManager.enumerator` for the target directory, skipping hidden files
2. Collects up to **2,000 files** from the directory tree
3. Filters out directories (only regular files are included)
4. Excludes zero-byte files
5. Sorts all results by size in descending order
6. Takes the top **200 files** for visualization to keep the treemap readable
7. The scan runs on a detached task at `.userInitiated` priority to avoid blocking the UI

Properties fetched per file:
- `fileSizeKey`: The file's size in bytes
- `isDirectoryKey`: To filter out directories
- `isHiddenKey`: To skip hidden files (combined with `.skipsHiddenFiles` option)

---

## Diff Heatmap

The Diff Heatmap shows a directory comparison as a grid of colored blocks, one per file, showing which files are identical, modified, or exist only on one side. It is also described in [Compare and Sync](Compare-and-Sync#diff-heatmap).

### Opening the Diff Heatmap

1. **Menu**: Tools ▸ Compare ▸ Diff Heatmap…
2. **Command Palette**: `Cmd+Shift+P`, type "Diff Heatmap"

The Diff Heatmap compares the left panel's folder with the right panel's folder, recursively and file by file (hidden files are skipped). It opens as a sheet; Esc closes it.

### Color Meaning

Each block in the diff heatmap is colored according to its comparison status:

| Status | Color | Meaning |
|--------|-------|---------|
| **Identical** | Green | File exists in both directories with the same content |
| **Modified** | Yellow | File exists in both directories but content differs |
| **Only Left** | Red | File exists only in the left directory |
| **Only Right** | Blue | File exists only in the right directory |

### Statistics Summary

The view displays aggregate statistics:

| Stat | Description |
|------|-------------|
| Identical count | Number of files that match in both directories |
| Modified count | Number of files that differ between directories |
| Only Left count | Number of files unique to the left directory |
| Only Right count | Number of files unique to the right directory |
| Total files | Number of blocks in the grid |

### Block Details

Each `DiffBlock` stores detailed comparison information:

| Property | Description |
|----------|-------------|
| `relativePath` | Path relative to the compared root directory |
| `name` | Filename |
| `status` | One of: identical, modified, onlyLeft, onlyRight |
| `leftSize` | File size in the left directory (nil if not present) |
| `rightSize` | File size in the right directory (nil if not present) |
| `leftDate` | Modification date in the left directory |
| `rightDate` | Modification date in the right directory |

Clicking on a block opens a detail panel beside the grid with its name, relative path, sizes and modification dates.

The `DiffHeatmapViewModel` compares directories by:
1. Enumerating all files in both left and right directories
2. Matching files by relative path
3. Comparing matched files: different sizes are Modified at once; equal sizes are compared byte by byte, stopping at the first difference
4. Classifying each file into one of the four status categories

---

## Large File Finder

The Large File Finder scans a directory tree and lists up to the 100 largest files above a size threshold, helping you identify candidates for deletion or archival.

### Opening Large File Finder

1. **Menu**: Search ▸ Find Large Files…
2. **Command Palette**: `Cmd+Shift+P`, type "Large File Finder"

It opens as a sheet, set to scan the active panel's current folder.

**Scan options (toolbar):**

| Option | Description |
|--------|-------------|
| **Scan:** / **Change...** | The folder to scan; Change... picks another |
| **Min Size:** | 1 MB, 10 MB, 50 MB, 100 MB (default), 500 MB or 1 GB |
| **Filter by extension** | Show only files with a given extension |
| **Scan** | Start the scan |

Hidden files and the contents of packages (such as `.app` bundles) are skipped.

### Results Display

The tool displays a table sorted by size (largest first) with:

- **Name** (with a type icon)
- **Size** in human-readable format
- **Last Accessed** date (the modification date when no access date is recorded)
- **Path**

The footer shows how many files are listed and their total size.

### Actions on Results

Each row has two action buttons:
- **Reveal in Panel** — navigates the active panel to the file's folder and selects the file
- **Move to Trash** — after a confirmation; the move is recorded in Undo History, so it can be undone

---

## Duplicate File Finder

Unifyl provides two duplicate finders, both in the **Search** menu: **Find Duplicate Files…** (`Cmd+Shift+U`) and **Enhanced Duplicate Scan…**. Both scan the active panel's current folder.

### Standard Duplicate Finder

The duplicate finder (`DuplicateFinderView`, **Search ▸ Find Duplicate Files…**) opens in its own panel window and scans as it opens:

1. Files are grouped by size first (files of different sizes cannot be duplicates); empty files are ignored
2. Within each size group, files are compared by SHA-256 (**Exact**), by a perceptual hash for images (**Visual**), and by on-device embedding similarity for text files (**Content** at 97%+ similarity, **Near** at 90–97%)
3. Hardlinks and APFS clones of the same file are not reported, since deleting one frees nothing
4. Results are listed as groups, with a header showing the group count and the wasted space

Select a group to see its files and tick the ones to remove. **Keep Newest, Delete Others** ticks every file except the most recently modified one; **Delete Selected** moves the ticked files to the Trash after a confirmation. Files that changed since the scan are skipped. **Rescan** runs the scan again.

### Enhanced Duplicate Finder (AI)

The enhanced duplicate finder (`EnhancedDuplicateView`, **Search ▸ Enhanced Duplicate Scan…**) uses analysis from the UnifylAI package. It opens as a sheet and scans on first open; **Scan** runs it again.

**Multi-Signal Scoring** (`MultiSignalScorer`) combines, per pair of files:
- SHA-256 content hash match for exact duplicates
- Perceptual hashing for visually similar images (images only)
- Embedding similarity for semantically similar documents
- Metadata: size ratio, filename similarity and matching extension

**Duplicate Clustering** (`DuplicateClusterer`):
- Groups related files into clusters based on similarity scores
- Each cluster represents a set of files that are duplicates or near-duplicates
- Clusters are displayed with confidence scores

**Filters:** toggle buttons **Exact Hash**, **Visual**, **Content** and **Mixed** show only clusters whose dominant signal matches, and the **Min Confidence** slider (50–100%, default 70%) hides weaker clusters.

### Duplicate Clusters

Each duplicate cluster is displayed as a `DuplicateClusterRow` showing:

- The cluster's dominant signal and confidence
- All files with their names, folders and sizes
- The recommended file to keep ("Keep: *name*")
- **Keep Best** (moves the other files to the Trash) and **Ignore** (removes the cluster from the list) buttons

**Apply All "Keep Best"** at the bottom applies Keep Best to every cluster currently shown.

### Space Savings

The `SpaceSavingsBar` at the top of the enhanced finder shows:

- The space that would be recovered ("… reclaimable") by keeping only one file per cluster
- A bar showing that amount as a share of the total size of all duplicates
- The number of clusters and duplicate files
- The `SpaceSavingsCalculator` computes cluster-level and total savings

### Keep Best Advisor

The `KeepBestAdvisor` in UnifylAI recommends which file to keep by scoring each file on:

- **Resolution**: Higher pixel count (images)
- **File size**: Larger files preferred (a proxy for quality/completeness)
- **Metadata**: Files with Finder tags or EXIF data score higher
- **Recency**: More recently modified versions preferred
- **Path depth**: Less deeply nested files preferred

The advisor marks one file as "Keep" and the rest as "Remove" in each cluster.

---

## Feature Tier

| Tool | Tier |
|------|------|
| Folder Size Heatmap | Pro |
| Diff Heatmap | Pro |
| Large File Finder | Pro |
| Duplicate File Finder (standard) | Pro |
| Enhanced Duplicates (AI) | Pro |

---

## Screenshots

### Folder Size Heatmap

![Folder Heatmap](images/folder-heatmap.png)

The Folder Size Heatmap showing a treemap visualization of a directory. Large rectangles represent big files (videos, disk images), with colors indicating file types. The total size and the type breakdown are displayed at the top. Hovering over a rectangle shows the file name and size.

### Diff Heatmap

![Diff Heatmap](images/diff-heatmap.png)

The Diff Heatmap comparing two directories. Green blocks indicate identical files, yellow blocks show modified files, red blocks are files only in the left directory, and blue blocks are files only in the right directory. The statistics bar at the top summarizes the counts for each category.

---

## Troubleshooting

### Heatmap shows only a few files

- The heatmap scans up to 2,000 files but only visualizes the top 200 by size
- Very deep directory trees with many small files may not show all files
- Hidden files are always excluded

### Heatmap scanning is slow

- Large directories with tens of thousands of files take longer to enumerate
- The scan is limited to 2,000 files to maintain responsiveness
- Network-mounted directories will be significantly slower

### Diff Heatmap shows all files as "Only Left" or "Only Right"

- Ensure both directories are at the correct level in the hierarchy
- Files are matched by relative path, so directory structure must be comparable
- The heatmap always compares the **left** panel's folder with the **right** panel's folder, whichever panel is active

### Duplicate finder reports false positives

- Groups marked **Exact** are byte-identical, so they cannot be false positives
- **Visual**, **Content** and **Near** groups are similar, not identical -- check the files before deleting
- In the enhanced finder, raise the **Min Confidence** slider or filter to **Exact Hash** to see only the strongest matches

### Space savings calculation seems wrong

- The savings calculator assumes you would keep exactly one copy of each file
- If a cluster contains files of different sizes (near-duplicates), the savings depend on which file is kept
