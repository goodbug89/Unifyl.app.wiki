# File Operations

Unifyl provides a comprehensive set of file operations designed for efficiency and safety. This page covers every file operation in detail, including the operation queue, undo system, and special handling for cloud and remote files.

![Unifyl Dual Pane Interface](images/hero-dual-pane.png)

---

## Table of Contents

- [Core Operations Overview](#core-operations-overview)
- [Copy (F5)](#copy-f5)
  - [Copy Workflow](#copy-workflow)
  - [Copy Confirmation Dialog](#copy-confirmation-dialog)
  - [Copy Behavior Details](#copy-behavior-details)
- [Move (F6)](#move-f6)
  - [Move Workflow](#move-workflow)
  - [Move vs. Copy-then-Delete](#move-vs-copy-then-delete)
- [Delete (F8)](#delete-f8)
  - [Delete Workflow](#delete-workflow)
  - [Trash vs. Permanent Deletion](#trash-vs-permanent-deletion)
- [New Folder (F7)](#new-folder-f7)
- [Rename (F2)](#rename-f2)
  - [Single File Rename](#single-file-rename)
  - [Multi-Rename Tool](#multi-rename-tool)
  - [Regex Rename](#regex-rename)
  - [Batch Extension Change](#batch-extension-change)
- [Open and Edit](#open-and-edit)
- [Compress and Extract](#compress-and-extract)
  - [Compress to ZIP](#compress-to-zip)
  - [Extract Archives](#extract-archives)
  - [Archive Browsing](#archive-browsing)
- [Clipboard Operations](#clipboard-operations)
  - [Copy Files to Clipboard](#copy-files-to-clipboard)
  - [Cut Files](#cut-files)
  - [Paste Files](#paste-files)
  - [Clipboard History](#clipboard-history)
- [Drag and Drop](#drag-and-drop)
- [Undo](#undo)
  - [Undoable Operations](#undoable-operations)
  - [Undo Behavior](#undo-behavior)
- [Verify File Integrity After Copy](#verify-file-integrity-after-copy)
- [Undo History](#undo-history)
- [Operation Queue](#operation-queue)
  - [Queue Behavior](#queue-behavior)
  - [Pause and Resume](#pause-and-resume)
  - [Progress Monitoring](#progress-monitoring)
  - [Conflict Resolution](#conflict-resolution)
- [File Permissions](#file-permissions)
- [Get Info](#get-info)
- [Cloud and Remote File Handling](#cloud-and-remote-file-handling)
- [selectedOrCursorItems Logic](#selectedorcursoritems-logic)

---

## Core Operations Overview

| Operation | Shortcut | Alternative | Description |
|-----------|----------|-------------|-------------|
| Copy | `F5` | `Cmd+D` | Copy items to the opposite panel (`Cmd+D` skips the confirmation dialog) |
| Move | `F6` | `Cmd+Shift+D` | Move items to the opposite panel (`Cmd+Shift+D` skips the confirmation dialog) |
| Delete | `F8` | `Cmd+Delete` | Move items to the Trash |
| New Folder | `F7` | `Cmd+Shift+N` | Create a new directory |
| Rename | `F2` | `Shift+Return`, `Shift+F6` | Rename the cursor item in place |
| Open | `Cmd+O` | `Return` (on files) | Open with default application |
| Edit | `F4` | -- | Open in TextEdit |
| Compress | `Opt+F5` | `Shift+F9` | Open the Compress dialog |
| Extract | `Opt+F9` | -- | Extract an archive into a new folder |
| Get Info | `Cmd+I` | `Opt+Return` | Show detailed file information |

`Shift+F5` duplicates the cursor/selected items in the same folder, and `Shift+F8` deletes permanently (see below).

All operations that modify files (copy, move, delete, rename) use the **selectedOrCursorItems** logic described at the bottom of this page.

---

## Copy (F5)

### Copy Workflow

1. **Select source files** in the active panel (or position the cursor on a single file).
2. **Ensure the inactive panel** is navigated to the desired destination directory.
3. Press `F5`.
4. The **Copy Confirmation Dialog** appears showing:
   - List of items to be copied
   - Source path
   - Destination path
5. Press `Return` or click **Copy** to proceed.

`Cmd+D` (**File ▸ Copy to Opposite Panel**) copies straight away without the dialog. You can also turn the dialog off in **Settings ▸ General ▸ Confirmations ▸ Confirm before copying**.

### Copy Confirmation Dialog

The confirmation dialog provides:

| Element | Description |
|---------|-------------|
| **Item list** | Names of the items being copied (the first 10, then a count of the rest) |
| **From** | The directory from which files are being copied |
| **To** | The directory to which files will be copied (editable, with **Browse...**) |
| **Copy button** | Confirm and start the operation |
| **Cancel button** | Abort without making any changes |

> **Tip:** You can edit the destination path directly in the confirmation dialog if you want to copy to a different location than the inactive panel's current directory. With a single item, the path includes the file name, so you can rename the copy in the same step.

### Copy Behavior Details

- **Directories**: When copying a directory, its entire contents are copied recursively, preserving the internal directory structure.
- **Symbolic links**: Symlinks are copied as symlinks (the link itself, not the target).
- **File attributes**: POSIX permissions, creation date, and modification date are preserved on the copies.
- **Progress**: A progress card shows the current file, overall progress, speed and estimated time remaining. Its speed-limit menu can throttle the copy (Unlimited, 1 MB/s, 5 MB/s, …).
- **Same volume**: Copies are performed using `FileManager.copyItem`, which is optimized by the filesystem (APFS clone-on-write when possible).
- **Cloud-only files**: An iCloud file that is not downloaded is fetched first; the progress card shows a **Downloading** phase.

---

## Move (F6)

### Move Workflow

1. Select source files in the active panel.
2. Ensure the inactive panel shows the destination.
3. Press `F6`.
4. Confirm in the Move Confirmation Dialog.

`Cmd+Shift+D` (**File ▸ Move to Opposite Panel**) moves straight away without the dialog.

### Move vs. Copy-then-Delete

- **Same volume**: Move is implemented as a rename operation, which is nearly instantaneous regardless of file size (the data does not move on disk, only the directory entry changes).
- **Cross-volume**: Move is implemented as copy-then-delete. The files are first copied to the destination volume, and only after successful copy is the source deleted.
- **Error handling**: If the source cannot be removed after the copy, the copy is removed again so you are not left with two; if that also fails, the error message says where the leftover copy is.

> **Warning:** Moving files across volumes (e.g., from an internal SSD to an external drive) takes as long as copying because the data must physically transfer. The progress dialog will show for large cross-volume moves.

---

## Delete (F8)

### Delete Workflow

1. Select files to delete (or position cursor on a single file).
2. Press `F8` (or `Cmd+Delete`, or the forward-delete key `⌦`).
3. A confirmation dialog lists the items and says they will be moved to the Trash.
4. Confirm to proceed.

The dialog can be turned off in **Settings ▸ General ▸ Confirmations ▸ Confirm before deleting (to Trash)**.

### Trash vs. Permanent Deletion

By default, Unifyl moves files to the **macOS Trash** (`~/.Trash`), not permanently deleting them:

- Trashed files can be recovered from the Trash in Finder.
- Trashed files can also be recovered using Unifyl's **Undo** (`Cmd+Z`) immediately after deletion.
- The Trash must be emptied (in Finder) for files to be permanently removed from disk.

`Shift+F8` deletes **permanently**, bypassing the Trash. It asks first unless you turned off **Confirm before permanent delete (bypassing Trash)**.

> **Note:** Files on remote filesystems (FTP, SFTP, etc.) have no Trash, so deleting them is permanent. The confirmation says so.

---

## New Folder (F7)

1. Press `F7` (or `Cmd+Shift+N`).
2. A dialog prompts for the new folder name (pre-filled with "New Folder", selected so you can type over it).
3. Enter the desired name and press `Return`.
4. The folder is created in the active panel's current directory.
5. The cursor moves to the newly created folder.

If a folder with the same name already exists, an error message appears and the operation is cancelled. Undo removes the new folder only while it is still empty.

---

## Rename (F2)

### Single File Rename

1. Move the cursor to the file you want to rename.
2. Press `F2` (or `Shift+Return`, or `Shift+F6`).
3. The filename becomes editable inline.
4. Edit the name (the extension is included in the editable text).
5. Press `Return` to confirm the new name.
6. Press `Escape` to cancel and keep the original name.

**Rename rules:**
- The filename cannot be empty.
- The filename cannot contain `/` (path separator).
- If a file with the new name already exists, an error appears.
- Renaming preserves all file attributes, permissions, and timestamps.

### Multi-Rename Tool

Press `Cmd+Shift+R` (**File ▸ Multi-Rename…**, Pro) to open the **Multi-Rename** tool for batch renaming. You build a list of rules that apply in order:

- **Find & Replace** and **Regex Replace**: Replace text patterns in filenames.
- **Add Prefix** / **Add Suffix**: Add text before or after the name.
- **Auto Number**: Add sequential numbers (e.g., `Photo_001.jpg`, `Photo_002.jpg`).
- **Change Case** and **Remove Characters**.
- **Pattern**: Build the name from a template — `[N]` name, `[E]` extension, `[C]` counter, `[D]` date.
- **AI Suggest**: Click **Generate AI Names** to get descriptive names from file content (for images: Vision classification plus EXIF date/location).
- **Preview**: See the original and renamed filenames side by side before applying.
- **Undo**: All multi-rename operations can be undone with `Cmd+Z`.

### Regex Rename

Available via **File ▸ Regex Rename…** (Pro) or the Command Palette, the Regex Rename tool allows renaming files using regular expressions. It works on the name without the extension:

- **Pattern (Regex)**: A regex pattern to match against filenames.
- **Replacement**: A replacement string with capture group references (`$1`, `$2`, etc.).
- **Case Insensitive** and **Replace All** options, plus a few ready-made presets.
- **Preview**: Live preview of the rename results before applying, with a count of name conflicts.

### Batch Extension Change

Change file extensions for multiple files at once:

- Select the files whose extensions you want to change.
- Open the tool via **File ▸ Batch Change Extension…** (Pro) or the Command Palette.
- Enter the new extension.
- Preview and confirm.

---

## Open and Edit

| Shortcut | Action | Description |
|----------|--------|-------------|
| `Cmd+O` | Open | Open the cursor/selected item with its default application |
| `Return` | Open/Enter | Open a file with default app, or enter a directory |
| `F4` | Edit | Open the cursor item in TextEdit |
| `Opt+Cmd+O` | Open in Opposite Panel | Navigate the opposite panel to the active panel's current directory |

**Open** uses macOS's default application associations (the same app that would open if you double-clicked in Finder).

**Edit** specifically opens the file in TextEdit, which is useful for quickly editing configuration files, scripts, or any text-based file regardless of its default association. Inside an archive, the edited file is written back into the archive when you save.

---

## Compress and Extract

### Compress to ZIP

1. Select the files and/or folders you want to compress.
2. Press `Opt+F5` (or `Shift+F9`) or use **File ▸ Compress…**.
3. A dialog appears where you can:
   - Set the archive name
   - Set the destination (pre-filled with the opposite panel's folder)
   - Choose the archive format (ZIP is default)
   - Optionally set a password (ZIP only)
   - Optionally move the originals to the Trash after packing
4. Confirm to create the archive.

Supported archive creation formats:
- ZIP (with optional password)
- TAR.GZ
- TAR

### Extract Archives

| Shortcut | Action |
|----------|--------|
| `Opt+F9` | **Extract to Folder…** — into a new folder named after the archive, next to it (`data 2` if `data` already exists) |
| *(unassigned)* | **Extract Here** — into the current directory; asks first if files would be overwritten |

Both are also on the **File** menu. A password-protected archive asks for its password.

Supported extraction formats: ZIP, 7-Zip, RAR, ALZ, TAR (plain, .gz/.tgz, .bz2, .xz, .zst), and single-file GZ and ZST.

7-Zip, RAR and ALZ rely on tools bundled only with the direct-download build; the Mac App Store build cannot include them.

### Archive Browsing

Unifyl can browse archives as **virtual folders**:

- Double-click (or press `Return` on) an archive file to enter it as if it were a directory.
- Navigate through the archive's internal directory structure.
- Copy files out of the archive to a real directory (drag or `F5`).
- The path bar shows the archive path with the internal subpath.
- Press `Backspace` to navigate up within the archive, or exit the archive entirely.

Supported browse formats: the same as for extraction.

> **Note:** Modifications inside archives (adding, editing, renaming, deleting archive entries) require extracting, modifying, and re-archiving. Unifyl handles this transparently for ZIP, TAR and 7-Zip archives. Changing an existing archive is a Pro feature; creating a new one is free.

---

## Clipboard Operations

### Copy Files to Clipboard

Press `Cmd+C` to copy selected/cursor files to the system clipboard. These files can then be pasted into Unifyl (another panel or tab) or into Finder.

### Cut Files

Press `Cmd+X` to cut files. When pasted, the files are **moved** (not copied) to the destination.

### Paste Files

Press `Cmd+V` to paste files from the clipboard into the active panel's current directory.

- If the clipboard contains **copied** files, they are duplicated.
- If the clipboard contains **cut** files, they are moved.

### Clipboard History

Press `Ctrl+H` (**Edit ▸ Clipboard History**, Pro) to open the **Clipboard History** window, which lists files you recently copied or cut. Click an entry to put it back on the clipboard, then paste with `Cmd+V`; double-click it to open its folder in the active panel.

---

## Drag and Drop

Unifyl supports macOS-native drag and drop:

- **Within Unifyl**: Drag files between panels, between tabs, or within a panel to move/copy them.
  - Default drag: **Copy** (since v1.6.6 — it used to be Move within a volume and Copy across volumes).
  - Hold `Cmd` or `Shift` while dragging: **Move**.
  - Hold `Opt`: **Copy** — the same as the default.
  - Dropping onto a panel that has an archive open puts the files **inside** the archive; dropping onto a remote connection **uploads** them. A drag can be undone with `Cmd+Z`, and Verify After Copy applies to it.
- **From Finder to Unifyl**: Drop files from Finder into a Unifyl panel to copy/move them.
- **From Unifyl to Finder**: Drag files from Unifyl to a Finder window or Desktop.
- **From Unifyl to other apps**: Drag files into any app that accepts file drops.

Drag and drop respects the same conflict resolution rules as keyboard-initiated operations.

---

## Undo

### Undoable Operations

Press `Cmd+Z` (**Edit ▸ Undo File Operation**) to undo the last file operation. There is no redo for file operations.

| Operation | Undo Action |
|-----------|-------------|
| Copy | Move the copies to the Trash (a copy whose contents changed since is left alone) |
| Move | Move the files back to their original location |
| Delete (Trash) | Restore from Trash to original location |
| Rename | Rename back to the original name |
| New Folder | Remove the newly created folder, if it is still empty |

The undo history is maintained as a stack. You can undo multiple operations in sequence by pressing `Cmd+Z` repeatedly.

### Undo Behavior

- **Undo is session-scoped**: The undo history is cleared when you quit Unifyl.
- **Trash restoration**: Undo of a delete operation restores the file from macOS Trash to its original path.
- **Conflict on undo**: If something new now occupies the original path, the restored item is placed next to it with `.unifyl-undo` added to its name instead of overwriting it.
- **Cross-volume undo**: Undoing a cross-volume move performs another cross-volume transfer (the data must physically transfer back).

> **Tip:** The undo system records the complete state of each operation, including source paths, destination paths, and original filenames. This makes it reliable even for complex batch operations.

---

## Verify File Integrity After Copy

**Settings ▸ General ▸ Confirmations ▸ Verify file integrity after copy and move (SHA-256)**

Off by default. With it on, every copy is read back and checked before Unifyl
calls it done: both sides are streamed in 1 MB chunks off the main thread and
their SHA-256 checksums compared. The progress card shows a **Verifying
integrity** phase after the transfer phase.

For a cross-volume move — which is a copy followed by a delete — verification
runs **after the copy and before the original is removed**. A mismatch there
deletes the bad copy and leaves the source exactly where it was; you never end
up with neither. (A whole folder moved across volumes in one piece is not
verified file by file.)

Covered paths: `F5`/`F6` copy and move, `Cmd+Shift+D` move, drag and drop, and
clipboard paste. The `Cmd+D` quick copy is not verified. Mismatches are
reported per file, and a failed verification never modifies the original.

The cost is one extra full read of both sides, so a 40 GB transfer roughly
doubles in wall-clock time. That is the trade for being able to answer "did it
arrive intact?" without running `shasum` yourself afterwards.

---

## Undo History

**Edit ▸ Undo History…** (also in the command palette) lists every undoable
file operation of the current session, newest first. Added in 1.6.0.

Each row shows the operation type, how many files, the destination, and a
relative timestamp. Expanding a row reveals the exact files involved — old →
new pairs for renames — plus a plain-language note of what undoing it would
do, for example "restores the file(s) from the Trash".

The top entry carries a **Next Undo** badge, and the **Undo Last Operation**
button steps back one operation at a time. `Cmd+Z` does the same thing blind;
the point of the timeline is that you can see what you are about to undo before
you do it.

The history is per-session and is not written to disk. Quitting Unifyl clears
it — the operations themselves are of course already on disk.

> Undo of a rename now reports honestly. If the renamed files have since been
> moved or deleted there is nothing to restore, and it says so instead of
> claiming success on zero files (fixed in 1.6.0).

---

## Operation Queue

### Queue Behavior

While a copy or move runs, it is listed in the **operation queue bar** at the bottom of the window (**Settings ▸ General ▸ Layout ▸ Show operation queue bar**, on by default):

- Each entry shows the operation, the item being processed and a progress bar.
- Copies and moves started with `F5`/`F6` also show a progress card over the window, with speed and estimated time remaining.
- You can continue browsing and selecting files while operations run in the background.

### Pause and Resume

During an active operation:

- Click the **pause** button on its entry in the queue bar to pause it.
- Click the **play** button to resume.
- Click **✕** on the entry, or **Cancel** on the progress card, to stop the operation.

Pausing takes effect between files: the file being copied finishes, and the next one waits. Nothing already copied is lost.

### Progress Monitoring

The progress display shows:

| Information | Description |
|-------------|-------------|
| **Current file** | The name of the file currently being processed |
| **File progress** | Progress of the current file; the label switches to **Downloading** or **Verifying integrity** during those phases |
| **Overall progress** | Visual completion, with files processed (e.g., "145 / 1203 files") |
| **Speed** | Current transfer speed (e.g., "125 MB/s") |
| **Speed limit** | Optional throttle (Unlimited, 1 MB/s, 5 MB/s, …) |
| **Estimated time** | Time remaining estimate |

### Conflict Resolution

When a file already exists at the destination during a copy or move operation, the **Conflict Resolution** dialog appears:

| Option | Description |
|--------|-------------|
| **Skip** | Skip this file and continue with the rest (`Escape`) |
| **Rename** | Keep both: the incoming file gets the name in **Rename incoming to:**, pre-filled with a free name you can edit (`Return`) |
| **Overwrite if Newer** | Replace the existing file only if the incoming one was modified later; otherwise skip it |
| **Overwrite** | Replace the existing file with the new one |
| **Apply to all remaining conflicts** | Checkbox: use the same answer for every later conflict in this operation |
| **Compare…** | Open the existing and incoming file side by side (files only) |

The conflict dialog shows size and modification date for both the existing and incoming file, and marks the newer one.

To stop being asked, pick a default under **Settings ▸ General ▸ Confirmations ▸ When a file already exists:** — Ask each time, Overwrite if newer, Keep both, Skip, or Always overwrite. It applies to copy, move, drag and drop, and Copy As.

---

## File Permissions

Access via **File ▸ File Permissions…** (`Opt+Cmd+I`) or the Command Palette:

- See the file's owner and group.
- View and edit POSIX file permissions (owner, group, others).
- Set read, write, execute flags individually.
- View the octal permission value (e.g., `644`).

---

## Get Info

Press `Cmd+I` (or `Opt+Return`) to open the **Get Info** panel for the cursor item:

- File name and kind
- Size (a folder's size is calculated)
- Where (the containing folder)
- Creation and modification dates
- POSIX permissions
- macOS tags
- For a symlink, the target it links to; for a hidden item, a Hidden marker

With several items marked, it shows how many files and folders there are and their total size.

---

## Cloud and Remote File Handling

When working with files on remote connections (FTP, SFTP, WebDAV, cloud storage):

- **Copy/Move operations** transfer data over the network.
- **Delete operations** are permanent (no Trash on remote filesystems). The confirmation says so.

For iCloud Drive and other macOS-integrated cloud storage:

- Files may exist in a **cloud-only** state (not downloaded locally).
- A small cloud badge on the file icon marks files that are not downloaded; the optional **Cloud status** column says "Cloud only".
- Copying or viewing (`F3`) a cloud-only file downloads it first; the progress card shows a **Downloading** phase.

---

## selectedOrCursorItems Logic

This is the fundamental pattern used by all file operations in Unifyl:

```
When a file operation is triggered:
  1. Check if any items are SELECTED (explicitly marked).
  2. If yes -> operate on ALL selected items.
  3. If no  -> operate on the CURSOR item (the single highlighted row).
```

This means:

- **For a single file**: Just move the cursor to it and press the operation key. No need to explicitly select it.
- **For multiple files**: Select them first (using `Insert`, `Space`, `Shift+Up/Down`, or `Cmd+A`), then press the operation key.
- **The `..` (parent directory) entry** is always excluded from operations, even if the cursor is on it.

> **Important:** If you have files selected and you want to operate on a different single file, either deselect everything first (**Edit ▸ Deselect All**, `Ctrl+Cmd+A`) or select only the desired file.

This pattern applies to: Copy (F5), Move (F6), Delete (F8), Compress (Opt+F5), Open (Cmd+O), Edit (F4), Get Info (Cmd+I), and all other file-targeting operations.
