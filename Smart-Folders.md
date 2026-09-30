# Smart Folders

Smart Folders in Unifyl are a **virtual file cart** -- a way to collect files from different directories across your filesystem and work with them as a group. Unlike macOS Spotlight Smart Folders (which are saved searches), Unifyl Smart Folders are a manually curated collection of files you pick, regardless of where they live.

Smart Folders are a Pro feature: adding files with `Ctrl+S` or the context menu, and the **Smart Folders…** preset window, require Pro.

![Smart Folder Panel](images/smart-folder.png)

---

## Table of Contents

- [Concept and Use Cases](#concept-and-use-cases)
- [Adding Files to the Smart Folder Cart](#adding-files-to-the-smart-folder-cart)
  - [From the File List (Ctrl+S)](#from-the-file-list-ctrls)
  - [From Advanced Search Results](#from-advanced-search-results)
  - [From the Context Menu](#from-the-context-menu)
- [Viewing the Smart Folder Cart](#viewing-the-smart-folder-cart)
  - [Opening the Smart Folder Panel](#opening-the-smart-folder-panel)
  - [Panel Mode Display](#panel-mode-display)
  - [The Path Column](#the-path-column)
- [Operations on Smart Folder Items](#operations-on-smart-folder-items)
  - [Copy](#copy)
  - [Move](#move)
  - [Delete](#delete)
  - [Open / Edit](#open--edit)
  - [Other Operations](#other-operations)
- [Managing the Cart](#managing-the-cart)
  - [Removing Items from the Cart](#removing-items-from-the-cart)
  - [Clearing the Cart](#clearing-the-cart)
  - [Cart Persistence](#cart-persistence)
- [Smart Folder Presets](#smart-folder-presets)
  - [Built-in Presets](#built-in-presets)
  - [Custom Smart Folder Criteria](#custom-smart-folder-criteria)
- [Smart Folder vs. Selection](#smart-folder-vs-selection)
- [Workflows and Examples](#workflows-and-examples)
- [Keyboard Shortcut Summary](#keyboard-shortcut-summary)
- [Important Behavior Notes](#important-behavior-notes)

---

## Concept and Use Cases

The Smart Folder cart solves a common file management problem: **operating on files that live in different directories.**

In a traditional file manager, if you want to copy 5 files from 5 different directories to one destination, you would need to:
1. Navigate to directory A, copy file 1.
2. Navigate to directory B, copy file 2.
3. Repeat 3 more times.

With Smart Folders, you:
1. Navigate to each directory and add the file to the cart (`Ctrl+S`).
2. Open the Smart Folder cart.
3. Copy all 5 files at once.

**Common use cases:**

| Use Case | Description |
|----------|-------------|
| **Collecting deliverables** | Gather files from multiple project directories into one cart, then copy them all to a delivery folder |
| **Batch cleanup** | Browse through directories, adding files you want to delete to the cart, then delete them all at once |
| **Search result staging** | Run multiple Advanced Searches, adding results to the cart, then process them all together |
| **Cross-directory organization** | Collect scattered photos, documents, or assets from across your filesystem and move them to organized folders |
| **Selective backup** | Add important files from various locations to the cart, then copy them to a backup drive |

---

## Adding Files to the Smart Folder Cart

There are three ways to add files to the Smart Folder cart:

### From the File List (Ctrl+S)

The quickest way to add files to the Smart Folder cart:

1. In any panel, position the cursor on a file (or select multiple files).
2. Press `Ctrl+S`.
3. The file(s) are added to the Smart Folder cart, and the cart opens in the inactive panel.
4. The status bar confirms how many files were added ("Already in Smart Folder" if they were in the cart already).

The `Ctrl+S` shortcut follows the **selectedOrCursorItems** pattern:
- If items are selected, all selected items are added.
- If no items are selected, the cursor item is added.

> **Note:** The `..` (parent directory) entry is never added to the cart. Only local files can be collected: files in a remote connection or inside an archive are refused with a message.

### From Advanced Search Results

After running an [Advanced Search](Search-and-Filter):

1. Select the desired results using checkboxes or `Cmd+A`.
2. Click the **"Add to Smart Folder"** button in the action bar at the bottom of the search window.
3. The selected search results are added to the Smart Folder cart.
4. The Advanced Search window closes, and the Smart Folder cart opens automatically.

This is the most powerful way to populate the cart -- you can run multiple searches with different criteria and accumulate results in the cart across searches.

### From the Context Menu

Right-click on a file or selection in the file list:

1. Right-click to open the context menu.
2. Select **"Add to Smart Folder"** from the menu.
3. The item(s) are added to the cart, and the cart opens.

---

## Viewing the Smart Folder Cart

### Opening the Smart Folder Panel

There are multiple ways to open the Smart Folder cart:

| Method | Description |
|--------|-------------|
| `Cmd+Shift+S` | Keyboard shortcut to open (or close) the Smart Folder cart |
| `Ctrl+S` | Opens the cart after adding items (if not already open) |
| **Go ▸ Smart Folder Cart** | Menu bar access |

**Search ▸ Smart Folders…** opens a different window, the [preset searches](#smart-folder-presets), not the cart.

### Panel Mode Display

When the Smart Folder cart is opened, it displays in the **inactive panel** using a real **FileTableView** -- the same file list component used for regular directory browsing. This means:

- The Smart Folder panel looks and behaves exactly like a regular file list.
- You can sort, select, scroll, and operate on items just as you would in a normal directory.
- In place of the path bar, a header shows "Smart Folder", the item count and total size, how many are selected, a **Clear** button and a close (✕) button.
- The status bar shows the full source path of the item under the cursor.
- The Smart Folder panel has a special **Path** column (see below).

The active panel remains unchanged, allowing you to continue browsing and adding more files to the cart.

> **Important:** The Smart Folder panel mode uses the inactive panel. If you need to navigate in the panel currently showing the Smart Folder, close the Smart Folder first (✕ in its header, `Cmd+Shift+S`, or Back with `Cmd+[`).

### The Path Column

Because Smart Folder items can come from different directories across your filesystem, the file list includes an additional **Path** column:

```
Name                Size        Modified            Path
────────────────────────────────────────────────────────────────────────
report.pdf          2.1 MB      2024-03-15 10:30    /Users/you/Documents/Work
photo.jpg           4.5 MB      2024-03-10 14:22    /Users/you/Pictures/2024
notes.txt           12 KB       2024-03-14 09:15    /Users/you/Desktop
data.csv            890 KB      2024-03-12 16:45    /Users/you/Projects/Analysis
backup.zip          150 MB      2024-03-01 08:00    /Users/you/Downloads
```

The Path column shows the **parent directory** of each file, making it easy to identify where each item originated.

---

## Operations on Smart Folder Items

All standard file operations work on Smart Folder items. The **selectedOrCursorItems** pattern applies just as in normal mode.

### Copy

1. In the Smart Folder panel, select the items you want to copy (or position the cursor on a single item).
2. Press `F5` (Copy) or `Cmd+D`.
3. The items are copied to the other panel's current directory.

Because Smart Folder items come from different source directories, the copy operation pulls each file from its original location.

### Move

1. Select items in the Smart Folder panel.
2. Press `F6` (Move).
3. Items are moved from their original locations to the other panel's directory.

> **Warning:** Moving files from the Smart Folder removes them from their original locations. The moved items are then removed from the cart.

### Delete

1. Select items in the Smart Folder panel.
2. Press `F8` (Delete) or `Cmd+Delete`.
3. Items are moved to the Trash from their original locations.
4. Deleted items are removed from the Smart Folder cart.

### Open / Edit

- Press `Cmd+O` or `Return` to open a cart item with its default application.
- Press `F4` to edit the item in a text editor.
- Double-click to open the item.

These operations work normally since the cart stores references to real files on disk.

### Other Operations

| Operation | Behavior |
|-----------|----------|
| **Get Info** (`Cmd+I`) | Shows info for the selected cart item at its real path |
| **View** (`F3`) | Opens the item in the viewer (Quick Look for PDFs and documents) |
| **Compress** (`Opt+F5`) | Creates an archive containing the selected cart items |
| **Tags** (`Ctrl+1` - `Ctrl+7`) | Applies macOS tags to the selected items at their real paths (`Ctrl+0` clears them) |

---

## Managing the Cart

### Removing Items from the Cart

To remove specific items from the Smart Folder cart without deleting the actual files:

- Select the items you want to remove from the cart.
- Right-click and choose **"Remove from Smart Folder"**.
- The items are removed from the cart but remain untouched on disk.

> **Warning:** The `Delete` (`⌦`) key and `Cmd+Delete` do not remove items from the cart — they move the actual files to the Trash, as in any panel.

### Clearing the Cart

To remove all items from the Smart Folder cart:

- Click the **"Clear"** button in the Smart Folder panel header.

> **Important:** The Smart Folder cart is **never auto-closed when empty**. If you remove or clear all items, the empty cart panel remains visible. This is by design -- you must explicitly close the Smart Folder panel. This prevents confusion from the panel suddenly disappearing after operations.

### Cart Persistence

- The Smart Folder cart is **session-scoped**: It persists as long as the application is running.
- Quitting and relaunching Unifyl **clears the cart**. The cart is not saved across sessions.
- Adding items to the cart is additive -- items are appended to the existing cart contents.
- **Duplicate detection**: If you try to add a file that is already in the cart (same URL), it is not added again. No duplicate entries are created.

---

## Smart Folder Presets

In addition to the manual file cart, Unifyl provides Smart Folder **presets** -- predefined search criteria that automatically find matching files.

### Built-in Presets

| Preset | Icon | What It Finds |
|--------|------|---------------|
| **Recent 7 Days** | Clock | Files modified within the last 7 days |
| **Large Files (>100MB)** | Drive | Files larger than 100 MB |
| **Images** | Photo | Image files (jpg, jpeg, png, gif, bmp, tiff, heic, webp, svg, raw, cr2, nef) |
| **Documents** | Document | Document files (pdf, doc, docx, xls, xlsx, ppt, pptx, txt, rtf, pages, numbers, key, odt, ods, csv, md) |
| **Downloads Today** | Download | Files in the Downloads folder modified today |

To use a preset:

1. Open the Smart Folders window with **Search ▸ Smart Folders…** (separate from the cart panel).
2. Click a preset in the sidebar.
3. The search runs in the active panel's current directory and its subfolders (**Downloads Today** always searches your Downloads folder).
4. Results appear in the right-side results list, capped at 5,000 items.
5. Double-click a result to open its folder in the active panel, or click "Open in Panel" to go to the first result's directory.

### Custom Smart Folder Criteria

Click **"Custom..."** in the Smart Folder sidebar to define your own search. Pick one criterion:

| Criterion | Options |
|-----------|---------|
| **File Extension** | Enter comma-separated extensions (e.g., `jpg,png,pdf`) |
| **Name Pattern** | Enter a regex pattern to match filenames (case-insensitive) |
| **File Size** | Greater than, Less than, or Between -- with a size value in MB |
| **Modified Date** | Within last N days, Before a date, or After a date |

After configuring the criterion, click **"Search"** to run the custom search in the active panel's current directory. Results are capped at 5,000 items.

---

## Smart Folder vs. Selection

It is important to understand the difference between the Smart Folder cart and regular selection:

| Feature | Selection | Smart Folder Cart |
|---------|-----------|-------------------|
| **Scope** | Single directory (single tab) | Cross-directory (any files from anywhere) |
| **Persistence** | Cleared on directory change | Persists until explicitly cleared |
| **Capacity** | All items in the current directory | Any number of files from any directories |
| **Visual** | Highlighted items in the file list | Separate panel with Path column |
| **Operations** | Standard file operations | Standard file operations (from original paths) |
| **Creation** | `Insert`, `Space`, `Shift+Arrow`, `Cmd+A` | `Ctrl+S`, Advanced Search, context menu |

**When to use Selection:** For operations on files in the same directory (the common case).

**When to use Smart Folder:** For operations that span multiple directories -- collecting files from various locations before performing a batch operation.

---

## Workflows and Examples

### Workflow 1: Collect and Copy Project Deliverables

**Goal:** Gather final deliverables from multiple project directories and copy them to a delivery folder.

1. Navigate to `~/Projects/Design/` -- select `logo-final.png` -- press `Ctrl+S`.
2. Navigate to `~/Projects/Copy/` -- select `website-copy.docx` -- press `Ctrl+S`.
3. Navigate to `~/Projects/Dev/` -- select `app-v2.0.zip` -- press `Ctrl+S`.
4. The Smart Folder cart is now open in the inactive panel with your 3 files.
5. In the panel you have been browsing, navigate to `~/Deliverables/Client-XYZ/`.
6. Switch to the Smart Folder panel (`Tab`).
7. Press `Cmd+A` to select all, then `F5` to copy.
8. All 3 files are copied to the delivery folder.

### Workflow 2: Search and Batch Delete Old Large Files

**Goal:** Find and delete large files older than a year.

1. Press `Cmd+Shift+F` to open Advanced Search.
2. Add criterion: `[Size] [>] [500MB]`.
3. Add criterion: `[Modified Date] [before] [2023-01-01]`.
4. Set scope to your home directory. Click Search.
5. Review results. Check the ones you want to delete.
6. Click **"Add to Smart Folder"** -- this adds them to the cart for review.
7. Switch to the Smart Folder panel (`Tab`) and review the collected files with their paths.
8. Select all (`Cmd+A`) and press `F8` to delete.

### Workflow 3: Collect Files from Search Results Across Multiple Searches

**Goal:** Gather all PDFs and all spreadsheets from a project directory.

1. Open Advanced Search (`Cmd+Shift+F`).
2. Search for `[Extension] [equals] [pdf]` in `~/Projects/`. Select all results. Click "Add to Smart Folder".
3. Open Advanced Search again.
4. Search for `[Extension] [equals] [xlsx]` in `~/Projects/`. Select all results. Click "Add to Smart Folder".
5. The Smart Folder cart now contains all PDFs and all XLSX files from the project.
6. Copy them all to a shared folder with `F5`.

### Workflow 4: Tag Collection for Organization

**Goal:** Add a macOS tag to scattered files.

1. Browse through your directories, adding files to the Smart Folder cart with `Ctrl+S`.
2. Switch to the Smart Folder panel (`Tab`).
3. Select all items (`Cmd+A`).
4. Press `Ctrl+4` to apply the Green tag to all collected files.

---

## Keyboard Shortcut Summary

| Shortcut | Action |
|----------|--------|
| `Ctrl+S` | Add cursor/selected items to Smart Folder cart |
| `Cmd+Shift+S` | Open / toggle the Smart Folder cart panel |
| `Cmd+A` | Select all items in the Smart Folder panel |
| `F5` | Copy selected Smart Folder items to the other panel |
| `F6` | Move selected Smart Folder items to the other panel |
| `F8` | Delete selected Smart Folder items (from original locations) |
| `Cmd+[` | Close the Smart Folder panel (as does ✕ in its header) |

---

## Important Behavior Notes

1. **The Smart Folder cart is never auto-closed.** Even when all items are removed or cleared, the empty cart panel stays open. You must close it explicitly. This prevents the disorienting experience of the panel disappearing unexpectedly.

2. **Files are referenced by URL.** The Smart Folder cart stores references (URLs) to files, not copies. If a file is moved, renamed, or deleted outside of Unifyl while it is in the cart, it no longer exists at that path and is left out the next time the cart is shown.

3. **Duplicate prevention.** Adding a file that is already in the cart (same file URL) is a no-op. The cart will not contain duplicate entries for the same file.

4. **Cross-volume support.** You can add files from different volumes (e.g., internal SSD, external drive, network mount) to the same Smart Folder cart. Operations respect the source and destination volumes.

5. **Smart Folder mode indicator.** When a panel is displaying the Smart Folder cart, the `isSmartFolderMode` flag is true. The path bar shows "Smart Folder" instead of a directory path. File watching (FSEvents) is disabled for the Smart Folder panel since it does not represent a real directory.

6. **The Smart Folder uses the real FileTableView.** The Smart Folder panel is not a simplified list -- it uses the same FileTableView component as regular directory browsing, which means full support for sorting, column resizing, selection, and all file operations.
