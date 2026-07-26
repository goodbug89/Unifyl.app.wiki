# Search and Filter

Unifyl Basic provides multiple search and filtering capabilities, from real-time directory filtering to multi-criteria Advanced Search with boolean logic. This page covers all search features in detail.

![Advanced Search](images/advanced-search.png)

---

## Table of Contents

- [Real-Time Filter (Cmd+F)](#real-time-filter-cmdf)
  - [How the Filter Works](#how-the-filter-works)
  - [Filter Behavior Details](#filter-behavior-details)
  - [Filter and Selection Interaction](#filter-and-selection-interaction)
- [Advanced Search (Cmd+Shift+F)](#advanced-search-cmdshiftf)
- [Saved Searches](#saved-searches)
  - [Opening Advanced Search](#opening-advanced-search)
  - [Search Scope](#search-scope)
  - [Search Criteria](#search-criteria)
  - [Operators by Field](#operators-by-field)
  - [Boolean AND Logic](#boolean-and-logic)
  - [Adding and Removing Criteria](#adding-and-removing-criteria)
  - [Subfolders Toggle](#subfolders-toggle)
  - [Search Results](#search-results)
  - [Result Actions](#result-actions)
- [Content Search (Opt+Cmd+F)](#content-search-optcmdf)
- [AI Semantic Search (Opt+Cmd+S)](#ai-semantic-search-optcmds)
- [Duplicate File Finder (Cmd+Shift+U)](#duplicate-file-finder-cmdshiftu)
- [Search Shortcut Summary](#search-shortcut-summary)
- [Tips and Best Practices](#tips-and-best-practices)

---

## Real-Time Filter (Cmd+F)

The real-time filter is the fastest way to narrow down the file list in the current directory.

### How the Filter Works

1. Press `Cmd+F` to open the filter bar at the top of the active panel.
2. Start typing a filter string.
3. As you type, the file list **instantly** updates to show only items whose names match the filter.
4. Press `Escape` to close the filter and restore the full file list.
5. Press `Return` to close the filter bar while keeping the filter active.

The filter matches **file names** using a case-insensitive substring match. For example:

| Filter Text | Matches |
|-------------|---------|
| `pdf` | `report.pdf`, `My_PDF_File.pdf`, `pdf-guide.txt` |
| `2024` | `report-2024.xlsx`, `2024-01-backup.zip` |
| `img` | `IMG_0001.jpg`, `background-img.png` |

### Filter Behavior Details

- **Case-insensitive**: Typing `pdf` matches `PDF`, `Pdf`, `pdf`.
- **Substring match**: The filter text can appear anywhere in the filename.
- **Directories included**: Both files and directories are filtered.
- **`..` always visible**: The parent directory entry (`..`) is never filtered out, ensuring you can always navigate up.
- **Real-time**: The filter updates with every keystroke, with no delay.
- **Per-tab**: Each tab has its own independent filter state.
- **Not persisted**: Filters are cleared when you close the tab, switch directories, or quit the app.

### Filter and Selection Interaction

When a filter is active:

- **Existing selections are preserved**: Items that were selected before the filter remain selected, even if hidden.
- **`Cmd+A` selects visible items only**: Select All applies only to items currently shown by the filter.
- **Operations apply to visible selected items**: If you press `F5` (Copy), only the selected items that are currently visible are included.

> **Tip:** Use the filter to quickly find and select files of a specific type. For example, press `Cmd+F`, type `png`, press `Cmd+A` to select all PNG files, then press `F5` to copy them.

---

## Advanced Search (Cmd+Shift+F)

Advanced Search is a powerful multi-criteria search tool that can search across directory trees using various file attributes.

### Opening Advanced Search

- Press `Cmd+Shift+F` to open the Advanced Search window.
- Or use the **Search** menu > **Advanced Search**.
- Or use the Command Palette (`Cmd+Shift+P`) and type "Advanced Search".

The Advanced Search window opens as a separate panel with a search scope selector, criteria builder, and results area.

### Search Scope

At the top of the Advanced Search window, you can set the search scope:

| Element | Description |
|---------|-------------|
| **Search in:** | Shows the current search directory |
| **Change...** | Opens a directory picker to select a different search root |
| **Include subfolders** | Toggle to search recursively or only in the top-level directory |

By default, the search scope is set to the active panel's current directory. You can change it to any directory on your system.

### Search Criteria

Each search criterion consists of three parts:

```
[Field] [Operator] [Value]
```

For example:

```
[File Name] [contains] [report]
[Size]      [>]        [100MB]
[Modified]  [within last] [30] (days)
```

#### Available Search Fields

| Field | Description | Example Values |
|-------|-------------|----------------|
| **File Name** | The file or directory name | `report`, `IMG_*`, `^backup-\d+` (regex) |
| **Extension** | The file extension (without the dot) | `pdf`, `jpg`, `swift` |
| **Size** | The file size | `100MB`, `1GB`, `500KB` |
| **Modified Date** | The last modification date | `7` (days), `2024-01-15` |
| **Created Date** | The creation date | `30` (days), `2024-06-01` |
| **Contents** | Text inside the file | `TODO`, `import Foundation` |
| **Tag** | macOS color tags | `Red`, `Blue`, or empty (= has any tag) |

### Operators by Field

Each field supports specific operators:

#### File Name Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `contains` | Substring match (case-insensitive) | `report` matches "Annual_Report_2024.pdf" |
| `equals` | Exact match (case-insensitive) | `README.md` matches only "README.md" |
| `regex` | Regular expression match | `^IMG_\d{4}\.jpg$` matches "IMG_0001.jpg" |

#### Extension Operator

| Operator | Description | Example |
|----------|-------------|---------|
| `equals` | Exact extension match | `pdf` matches all `.pdf` files |

> **Note:** Do not include the dot in the extension value. Enter `pdf`, not `.pdf`.

#### Size Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `>` (greater than) | Files larger than the value | `100MB` finds files > 100 MB |
| `<` (less than) | Files smaller than the value | `1KB` finds files < 1 KB |
| `between` | Files within a size range | `10MB` to `500MB` |

Size values support units:
- `KB` -- kilobytes (1,000 bytes)
- `MB` -- megabytes (1,000,000 bytes)
- `GB` -- gigabytes (1,000,000,000 bytes)
- Bare numbers are treated as bytes.

#### Date Operators

| Operator | Description | Value Format |
|----------|-------------|--------------|
| `within last` | Modified/created within the last N days | Number of days (e.g., `7`, `30`, `365`) |
| `before` | Modified/created before a specific date | `yyyy-MM-dd` format (e.g., `2024-01-15`) |
| `after` | Modified/created after a specific date | `yyyy-MM-dd` format (e.g., `2024-06-01`) |

#### Contents Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `contains` | Case-insensitive substring match in file text | `TODO` finds files containing "TODO" |
| `regex` | Regular expression match in file text | `import\s+Foundation` |

> **Warning:** Content search reads file contents, which can be slow for large directories. Files larger than 5 MB are automatically skipped to prevent excessive scan times.

#### Tag Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `contains` | Tag name substring match | `Red` finds items tagged Red |
| `equals` | Exact tag name match | `Blue` matches only the Blue tag |

In the tag criterion row, color buttons are provided for quick selection instead of typing the tag name.

An **empty value** for the tag field means "has any tag" -- matching all files that have at least one macOS color tag.

### Boolean AND Logic

When you specify multiple criteria, they are combined with **AND** logic:

```
All criteria must match for a file to appear in results.
```

For example, if you set:

```
[File Name] [contains] [report]
AND
[Extension] [equals]   [pdf]
AND
[Size]      [>]        [1MB]
```

Only files whose name contains "report", have a `.pdf` extension, AND are larger than 1 MB will appear in results.

> **Note:** There is no OR logic between criteria. Each criterion acts as an additional filter that narrows the results. If you need OR logic, run separate searches.

Criteria with **empty values are automatically skipped**. This means if you add a criterion but leave its value blank, it is ignored and does not affect the search.

### Adding and Removing Criteria

- Click **"+ Add Condition"** to add a new criterion row.
- Click the **red minus button** (--) on a criterion row to remove it.
- You must have at least one criterion with a non-empty value to run a search.
- There is no limit to the number of criteria you can add.

### Subfolders Toggle

The **"Include subfolders"** toggle controls whether the search is recursive:

| Setting | Behavior |
|---------|----------|
| **On** (default) | Search the specified directory and all its subdirectories recursively |
| **Off** | Search only the top-level contents of the specified directory |

### Search Results

Results are displayed in a list below the criteria section:

| Column | Description |
|--------|-------------|
| **Checkbox** | Toggle selection for this result |
| **Name** | The file name |
| **Size** | Human-readable file size |
| **Modified** | Last modification date and time |
| **Path** | The parent directory path (useful when searching with subfolders) |

Additional result features:

- **Select All** toggle: Check/uncheck all results at once (or `Cmd+A`).
- **Result count**: Shows "N found, M selected" at the top of the results.
- **Double-click to navigate**: Double-click any result to close Advanced Search and navigate the active panel to that file's directory, with the file highlighted.
- **Safety limit**: Results are capped at 5,000 items to prevent memory issues in very large searches.
- **Status message**: Shows scan progress (e.g., "Scanning... 15,000 checked, 142 matched").

### Result Actions

The action bar at the bottom of the Advanced Search window provides:

| Button | Action | Description |
|--------|--------|-------------|
| **Add to Smart Folder** | `Ctrl+S` context | Add selected results to the Smart Folder cart |
| **Copy to...** | Opens directory picker | Copy selected results to a chosen directory |
| **Move to...** | Opens directory picker | Move selected results to a chosen directory |
| **Delete** | Trash | Move selected results to the macOS Trash |
| **Navigate** | Go to file | Navigate the active panel to the first selected result's location |

> **Tip:** The "Add to Smart Folder" action is particularly powerful -- it lets you collect search results from one search and combine them with results from other searches in the Smart Folder cart for batch processing.

---

## Saved Searches

A search you build in Advanced Search can be kept and re-applied. Added in
1.6.0, next to **Add Condition**, as a **Saved** menu.

**What is saved:** the full condition list, the scope folder, and the
include-subfolders toggle — everything the form holds. Not the results.

| Action | How |
|---|---|
| Save the current form | **Saved ▸ Save Current Search…**, give it a name |
| Re-apply | **Saved ▸** pick the template |
| Overwrite | Save again under the same name |
| Delete | **Saved ▸ Manage…** |

Applying a template **fills the form without running it**, so you can adjust
the scope or tweak a condition before pressing Search. This is deliberate: the
usual reason to reach for a saved search is "the same query, somewhere else".

Templates persist across launches. If the stored templates ever fail to
decode — a schema change, a truncated write — the corrupt data is set aside
for recovery rather than silently discarded, and you get an empty list instead
of a crash.

**Worth saving:** the queries you rebuild by hand. "Anything over 100 MB
modified this month", "`*.mov` outside the Movies folder", "files with no
extension" — each is four or five conditions you never have to assemble twice.

---

## Content Search (Opt+Cmd+F)

Content Search allows you to search inside file contents (similar to `grep`):

1. Press `Opt+Cmd+F` to open the Content Search tool.
2. Enter a search term or regex pattern.
3. Set the search scope directory.
4. Results show files that contain the search term, with context snippets.

Content search limitations:
- Only text-based files are searched (binary files are skipped).
- Files larger than 5 MB are skipped for performance.
- Encoding detection is automatic (UTF-8 is assumed for unknown encodings).

---

## AI Semantic Search (Opt+Cmd+S)

AI Semantic Search uses local machine learning models to search files by meaning rather than exact text:

1. Press `Opt+Cmd+S` to open the AI Semantic Search.
2. Type a natural language query (e.g., "photos from last vacation", "tax documents 2024", "project proposal").
3. The AI engine uses local embeddings and a vector database to find semantically related files.
4. Results are ranked by relevance score.

**Key characteristics:**
- **Privacy-first**: All AI processing runs locally on your Mac using CoreML and the Apple Neural Engine.
- **No internet required**: The embedding models are stored locally.
- **Requires indexing**: Files must be indexed before they can be found by semantic search. Indexing happens in the background.
- **Pro feature**: AI Semantic Search is available in the Pro edition.

---

## Duplicate File Finder (Cmd+Shift+U)

Find duplicate files using content hashing:

1. Press `Cmd+Shift+U` to open the Duplicate File Finder.
2. Select the directory to scan.
3. The tool computes hashes for all files and groups exact duplicates.
4. Review duplicate groups and choose which copies to keep or remove.

The duplicate finder uses progressive hashing:
- First compares file sizes (fast elimination of non-duplicates).
- Then compares partial hashes (first and last blocks).
- Finally compares full file hashes for confirmation.

---

## Search Shortcut Summary

| Shortcut | Feature | Description |
|----------|---------|-------------|
| `Cmd+F` | Real-Time Filter | Filter the current directory by filename |
| `Cmd+Shift+F` | Advanced Search | Multi-criteria search across directory trees |
| `Opt+Cmd+F` | Content Search | Search inside file contents |
| `Opt+Cmd+S` | AI Semantic Search | Natural language search using AI (Pro) |
| `Cmd+Shift+U` | Duplicate Finder | Find duplicate files by content hash |
| `Ctrl+S` | Smart Folders | Add cursor/selected items to Smart Folder cart |

---

## Tips and Best Practices

### For Quick Filtering

- **Use `Cmd+F` for in-directory filtering.** It is instant and requires no configuration. Just type and the list updates.
- **Combine filter with selection.** Filter to show only `.png` files, then `Cmd+A` to select all of them.
- **Close the filter with `Escape`** to see the full list again. Your selection is preserved.

### For Advanced Search

- **Start with fewer criteria** and add more to narrow results. It is easier to refine a broad search than to debug a search with too many conditions that returns no results.
- **Use the "Include subfolders" toggle** wisely. Searching a deep directory tree (like your entire home directory) with content search enabled can take several minutes.
- **Use date criteria for recent files.** "Modified within last 7 days" is a very effective way to find recently changed files.
- **Combine name and extension criteria.** To find all PDFs containing "invoice", use: `[File Name] [contains] [invoice]` AND `[Extension] [equals] [pdf]`.
- **Use the size criterion to find large files.** `[Size] [>] [100MB]` quickly identifies files consuming disk space.
- **Regex for complex patterns.** Use the `regex` operator on File Name for patterns like `^IMG_\d{4}\.jpg$` (matches `IMG_0001.jpg` through `IMG_9999.jpg`).

### For Smart Folder Integration

- **Build collections from multiple searches.** Run an Advanced Search, select results, click "Add to Smart Folder". Then run a different search and add those results too. The Smart Folder accumulates files from all sources.
- **Use Smart Folder for cross-directory batch operations.** Once you have collected files from various directories into the Smart Folder, you can copy, move, or delete them all at once.

### Performance Considerations

- **Content search is the slowest criterion.** If you combine content search with other criteria, the other criteria are evaluated first (filename, extension, size, date), and only files that pass all other criteria have their contents searched. This is much faster than searching all file contents.
- **The 5,000-result safety limit** prevents memory issues. If your search would return more than 5,000 results, consider narrowing the criteria or scope.
- **Searching system directories** (like `/System`, `/Library`) may return many results and take longer. Narrow the scope to your user directories when possible.
