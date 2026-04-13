# Archive Virtual Folders

Unifyl treats archive files as virtual folders — you can browse, navigate, copy, move, and manage files inside archives exactly as if they were regular directories. This seamless integration means you never need to manually extract an archive to work with its contents.

---

## Table of Contents

- [Overview](#overview)
- [Supported Formats](#supported-formats)
- [Entering an Archive](#entering-an-archive)
- [Browsing Archive Contents](#browsing-archive-contents)
- [File Operations Inside Archives](#file-operations-inside-archives)
  - [Copying Files Out of an Archive](#copying-files-out-of-an-archive)
  - [Copying Files Into an Archive](#copying-files-into-an-archive)
  - [Moving Files Within an Archive](#moving-files-within-an-archive)
  - [Deleting Files Inside an Archive](#deleting-files-inside-an-archive)
  - [Renaming Inside Archives](#renaming-inside-archives)
  - [Creating Directories in Archives](#creating-directories-in-archives)
- [Creating New Archives](#creating-new-archives)
- [Encrypted Archives](#encrypted-archives)
  - [Opening Encrypted Archives](#opening-encrypted-archives)
  - [Creating Encrypted Archives](#creating-encrypted-archives)
  - [Supported Encryption Methods](#supported-encryption-methods)
- [Korean Filename Support (EUC-KR / CP949)](#korean-filename-support-euc-kr--cp949)
- [Archive Properties and Information](#archive-properties-and-information)
- [Performance Considerations](#performance-considerations)
- [Format-Specific Notes](#format-specific-notes)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Troubleshooting](#troubleshooting)

---

## Overview

Unifyl's archive virtual folder system is built on a layered VFS (Virtual File System) abstraction. When you double-click an archive, Unifyl mounts it as a virtual directory within the file pane. The path bar reflects the archive boundary with a special icon, and all standard file operations work transparently.

**Key principles:**

- Archives appear in the file list like any other file
- Double-click (or press Return) to enter an archive as a folder
- Navigate subdirectories inside the archive normally
- Use the breadcrumb path bar to jump to any level, including back out of the archive
- All file operations (copy, move, delete, rename) work inside archives
- Drag-and-drop works between archives, directories, and across panes

---

## Supported Formats

Unifyl supports the following archive formats for both reading (browsing) and writing (modification):

| Format | Extensions | Read | Write | Password | Notes |
|--------|-----------|------|-------|----------|-------|
| **ZIP** | `.zip` | Yes | Yes | Yes | Most common format; full read/write |
| **7-Zip** | `.7z` | Yes | Yes | Yes | High compression ratio; AES-256 encryption |
| **TAR** | `.tar` | Yes | Yes | No | Uncompressed tape archive |
| **GZip** | `.gz`, `.tgz`, `.tar.gz` | Yes | Yes | No | TAR + gzip compression |
| **BZip2** | `.bz2`, `.tbz`, `.tar.bz2` | Yes | Yes | No | TAR + bzip2 compression |
| **XZ** | `.xz`, `.txz`, `.tar.xz` | Yes | Yes | No | TAR + xz/LZMA2 compression |
| **RAR** | `.rar` | Yes | No | Yes | Read-only (licensing restrictions) |
| **Zstandard** | `.zst`, `.tar.zst` | Yes | Yes | No | Modern, fast compression |

### Compound archives

Compound formats like `.tar.gz`, `.tar.bz2`, `.tar.xz`, and `.tar.zst` are handled transparently. Unifyl detects the outer compression layer and the inner TAR container automatically. You see the final directory structure — not the intermediate `.tar` file.

**Example path when inside a .tar.gz:**

```
/Users/me/Downloads/project-v2.1.tar.gz/src/main.swift
```

The path bar shows:
```
Users > me > Downloads > [archive icon] project-v2.1.tar.gz > src > main.swift
```

---

## Entering an Archive

There are multiple ways to open an archive as a virtual folder:

| Method | Action |
|--------|--------|
| **Double-click** | Double-click the archive file in the file list |
| **Return key** | Select the archive and press Return |
| **Path bar** | Type or paste a path that includes an archive (e.g., `/path/to/file.zip/inner/dir`) |
| **Go to Folder** | Use **Cmd+G** (Go to Folder) and enter a path through an archive |
| **Breadcrumb** | If already inside an archive, click any breadcrumb segment |

When entering an archive, Unifyl:

1. Reads the archive's central directory / index
2. Builds an in-memory virtual directory tree
3. Displays the root contents of the archive in the file pane
4. Shows an archive icon overlay in the path bar at the archive boundary

**Exiting an archive:** Navigate up past the archive root (press **Cmd+Up** or **Backspace**), or click a breadcrumb segment outside the archive.

---

## Browsing Archive Contents

Once inside an archive, the file list displays all entries with the same columns available for regular files:

| Column | Source |
|--------|--------|
| **Name** | Entry name from archive |
| **Size** | Uncompressed size |
| **Compressed Size** | Compressed size (shown as additional column) |
| **Date Modified** | Stored modification timestamp |
| **Permissions** | Unix permissions (for TAR-based formats) |
| **CRC** | Checksum stored in archive |
| **Compression** | Compression method used (Deflate, LZMA, Store, etc.) |
| **Ratio** | Compression ratio percentage |

**Sorting:** All columns are sortable. Click a column header to sort by that column.

**Quick Look:** Select a file inside an archive and press **Space** to preview it with Quick Look. Unifyl extracts the file to a temporary location for the preview.

**Filtering:** The real-time filter bar (Cmd+F) works inside archives, filtering the visible entries by name pattern.

---

## File Operations Inside Archives

### Copying Files Out of an Archive

To extract files from an archive to a regular directory:

1. Navigate into the archive in one pane
2. Navigate to the destination directory in the other pane
3. Select the files/folders you want to extract
4. Press **F5** (Copy) or drag the files to the other pane
5. Confirm the copy operation

Unifyl extracts the selected entries, preserving:
- Directory structure (including nested subdirectories)
- File modification timestamps
- Unix permissions (from TAR-based formats)
- Extended attributes (when stored)

**Partial extraction:** You can select individual files from deep within an archive's directory structure. Only the selected files are extracted — not the entire archive.

**Progress tracking:** A progress bar shows the extraction status with:
- Current file name
- Bytes extracted / total bytes
- Estimated time remaining
- Speed (MB/s)

### Copying Files Into an Archive

To add files to an existing archive:

1. Navigate to the source files in one pane
2. Navigate into the target archive in the other pane
3. Select the files to add
4. Press **F5** (Copy) or drag the files into the archive pane
5. Confirm the operation

The files are added to the current directory within the archive. If a file with the same name already exists, you are prompted to:
- **Overwrite** — Replace the existing entry
- **Skip** — Keep the existing entry
- **Rename** — Add a suffix to the new entry
- **Overwrite All / Skip All** — Apply choice to remaining conflicts

**Compression settings for new entries:**

When adding files to an archive, Unifyl uses the archive's existing compression method by default. You can override this in the copy confirmation dialog:

| Format | Available Methods |
|--------|-------------------|
| ZIP | Store, Deflate, Deflate64, LZMA, Zstandard |
| 7z | LZMA, LZMA2, BZip2, Deflate |
| TAR.* | Determined by outer compression layer |

### Moving Files Within an Archive

Select files inside an archive and press **F6** (Move) to move them to a different directory within the same archive. This is an in-place operation — the archive is updated without full re-creation.

**Example:** Move `archive.zip/docs/readme.txt` to `archive.zip/root/readme.txt`

### Deleting Files Inside an Archive

Select files inside an archive and press **F8** or **Cmd+Delete** to delete them. A confirmation dialog lists all entries that will be removed.

**Important:** Deleting from archives is permanent — deleted entries do not go to the macOS Trash. The confirmation dialog clearly states this.

For ZIP and 7z formats, deletion is efficient (the archive is updated in-place). For TAR-based formats, the entire archive must be rewritten, which may take longer for large archives.

### Renaming Inside Archives

Select a file inside an archive and press **Return** (or **F2**) to rename it. The inline rename editor works the same as for regular files.

You can also use the **Multi-Rename** tool on files inside an archive — select multiple entries, press **Ctrl+M**, and configure the rename operation.

### Creating Directories in Archives

Press **F7** (or **Cmd+Shift+N**) while inside an archive to create a new directory. Enter the directory name and it is added to the archive immediately.

Nested directory creation is supported — entering `src/main/resources` creates all three levels.

---

## Creating New Archives

To create a new archive from selected files:

1. Select files/folders in the file list
2. Right-click and choose **Compress...** or press **Cmd+Shift+C**
3. The archive creation dialog appears:

| Field | Description |
|-------|-------------|
| **Archive name** | Output filename |
| **Format** | ZIP, 7z, TAR, TAR.GZ, TAR.BZ2, TAR.XZ, TAR.ZST |
| **Compression level** | 1 (fastest) to 9 (smallest), or format-specific levels |
| **Password** | Optional encryption password (ZIP and 7z only) |
| **Encryption method** | AES-256 (default) or ZipCrypto (legacy, ZIP only) |
| **Split size** | Optional: split into multiple volumes (e.g., 100 MB each) |
| **Preserve permissions** | Store Unix file permissions |
| **Preserve extended attributes** | Store macOS extended attributes and resource forks |
| **Exclude hidden files** | Skip `.` prefixed files and `__MACOSX` folders |
| **Exclude .DS_Store** | Skip `.DS_Store` files |

**Default format:** ZIP with Deflate compression at level 6 (balanced).

**Compression level comparison (approximate, for a typical mixed file set):**

| Level | Speed | Ratio | Use Case |
|-------|-------|-------|----------|
| 1 | Fastest | ~40% | Quick archival, large files |
| 5-6 | Balanced | ~55% | General use (default) |
| 9 | Slowest | ~60% | Maximum compression, distribution |

---

## Encrypted Archives

### Opening Encrypted Archives

When you enter an encrypted archive, Unifyl displays a password prompt:

- Enter the password and click **Unlock** (or press Return)
- Check **Remember in Keychain** to save the password for this archive in your macOS Keychain
- If the password is already stored in the Keychain, the archive opens automatically

**Wrong password:** If the password is incorrect, Unifyl displays an error and prompts again. After 3 failed attempts, a longer cooldown message is shown to prevent brute-force attempts on accidentally clicked archives.

### Creating Encrypted Archives

When creating a new archive (see [Creating New Archives](#creating-new-archives)), enter a password in the **Password** field. You will be asked to confirm the password.

**Password strength indicator:** A bar below the password field shows the estimated strength:
- Red: Weak (< 8 characters, common patterns)
- Yellow: Moderate
- Green: Strong (12+ characters, mixed case, numbers, symbols)

### Supported Encryption Methods

| Format | Method | Key Size | Notes |
|--------|--------|----------|-------|
| **ZIP** | AES-256 | 256-bit | Recommended; modern encryption |
| **ZIP** | ZipCrypto | 96-bit | Legacy; compatible with older tools |
| **7z** | AES-256 | 256-bit | Strong encryption; also encrypts filenames |

**Important differences:**

- **ZIP with AES-256:** File contents are encrypted, but filenames are visible without the password. Someone can see what files are in the archive but cannot read their contents.
- **ZIP with ZipCrypto:** Legacy encryption with known vulnerabilities. Use only for compatibility with older software.
- **7z with AES-256:** Both file contents AND filenames are encrypted. Without the password, the archive reveals nothing about its contents. This is the most secure option.

**Command-line equivalents:**

| Unifyl Action | Equivalent Command |
|---------------|-------------------|
| ZIP + AES-256 | `zip -e -P <password> archive.zip files...` |
| ZIP + ZipCrypto | `zip --password <password> archive.zip files...` |
| 7z + AES-256 | `7z a -p<password> -mhe=on archive.7z files...` |

---

## Korean Filename Support (EUC-KR / CP949)

A common problem with archive files created on Korean Windows systems is filename encoding. Windows traditionally uses the EUC-KR (CP949) encoding for Korean filenames in ZIP archives, while macOS expects UTF-8. This mismatch causes filenames to appear as garbled characters (mojibake/깨진글자).

Unifyl solves this with automatic encoding detection and conversion:

### Automatic Detection

When opening a ZIP archive, Unifyl:

1. Checks if the archive has the UTF-8 flag set (bit 11 of the general purpose bit flag in the ZIP header)
2. If UTF-8 flag is present: filenames are read as UTF-8 (no conversion needed)
3. If UTF-8 flag is absent: Unifyl attempts to detect the encoding:
   - Tests the byte sequences against EUC-KR/CP949 encoding patterns
   - Tests against Shift-JIS (Japanese) and GBK (Chinese) patterns
   - Uses heuristic scoring to select the most likely encoding
   - Falls back to the system's locale encoding

### Manual Encoding Override

If automatic detection fails (rare), you can manually specify the encoding:

1. Right-click the archive file
2. Select **Open Archive With Encoding...**
3. Choose from:
   - **Auto-detect** (default)
   - **UTF-8**
   - **EUC-KR / CP949** (Korean)
   - **Shift-JIS / CP932** (Japanese)
   - **GBK / CP936** (Chinese Simplified)
   - **Big5 / CP950** (Chinese Traditional)
   - **Windows-1252** (Western European)

### Encoding When Creating Archives

When creating new archives, Unifyl always writes filenames in UTF-8 with the UTF-8 flag set. This ensures maximum compatibility across all platforms.

**Option:** In the archive creation dialog, you can choose **Legacy encoding (EUC-KR)** under the Advanced section. This creates archives compatible with older Korean Windows software that does not support UTF-8 filenames.

### Common Scenarios

| Scenario | Unifyl Behavior |
|----------|----------------|
| ZIP from Korean Windows (CP949) | Auto-detects CP949, displays Korean filenames correctly |
| ZIP from Japanese Windows (Shift-JIS) | Auto-detects Shift-JIS, displays Japanese filenames correctly |
| ZIP from macOS/Linux (UTF-8) | Reads UTF-8 directly |
| ZIP from modern Windows 10+ (UTF-8 flag) | Reads UTF-8 directly |
| RAR from Korean Windows | RAR format stores encoding info; filenames display correctly |
| 7z from any platform | 7z always uses UTF-16; filenames display correctly |

---

## Archive Properties and Information

Right-click an archive and select **Get Info** (or press **Cmd+I**) to see detailed archive information:

| Property | Description |
|----------|-------------|
| **Format** | Archive format and version |
| **Total entries** | Number of files and directories |
| **Uncompressed size** | Total size if extracted |
| **Compressed size** | Size of the archive file on disk |
| **Overall ratio** | Compression ratio |
| **Encryption** | Whether encrypted, and method used |
| **Comment** | Archive comment (if any) |
| **Created by** | Software that created the archive (when available) |
| **Encoding** | Detected filename encoding |

---

## Performance Considerations

### Reading (Browsing)

Archive browsing is fast because Unifyl reads only the archive's central directory (index), not the file contents. Performance characteristics:

| Format | Index Location | Browse Speed |
|--------|---------------|--------------|
| ZIP | End of file (central directory) | Instant — reads index only |
| 7z | End of file (header) | Instant — reads index only |
| TAR | Distributed (each entry has a header) | Requires scanning entire archive |
| RAR | End of file (recovery record) | Instant — reads index only |

**TAR performance note:** Plain TAR files must be scanned sequentially to build the directory listing. For large TAR files (> 1 GB), the initial listing may take a few seconds. Once scanned, the directory tree is cached in memory for fast subsequent navigation.

**Compressed TAR performance:** For `.tar.gz` / `.tar.bz2` / `.tar.xz`, the entire compressed stream must be decompressed to scan the TAR headers. Unifyl caches the directory listing after the first scan.

### Writing (Modification)

| Format | In-Place Modification | Notes |
|--------|----------------------|-------|
| ZIP | Yes | Append new entries, mark deleted entries |
| 7z | Yes (with rebuild) | Solid archives require full rebuild |
| TAR.* | No | Requires full rewrite of compressed stream |
| RAR | N/A | Read-only |

**Large archive warning:** Modifying entries in TAR-based archives over 2 GB may be slow due to the full rewrite requirement. A progress dialog is shown with estimated completion time.

### Caching

Unifyl caches extracted files in a temporary directory (`~/Library/Caches/com.unifyl.basic/archives/`). The cache is automatically cleaned when:
- The archive is closed (navigated out of)
- The application quits
- Cache size exceeds 500 MB (oldest entries evicted first)

---

## Format-Specific Notes

### ZIP

- Maximum file size per entry: 4 GB (ZIP64 extension lifts this to 16 EB)
- Unifyl creates ZIP64-compatible archives automatically when needed
- Supports Deflate, LZMA, Zstandard, and Store methods
- Central directory comment up to 65,535 bytes

### 7-Zip

- Supports solid archives (all files compressed as one stream — higher ratio, slower random access)
- Unifyl detects solid vs. non-solid archives and shows a badge in the file list
- AES-256 encryption with option to encrypt filenames
- Supports LZMA2 (default), LZMA, BZip2, Deflate

### TAR

- Preserves Unix permissions, owner/group, timestamps, symlinks
- Supports PAX extended headers for long filenames (> 100 characters) and large files (> 8 GB)
- No built-in compression — always paired with an outer compression layer

### RAR

- Read-only in Unifyl (WinRAR licensing restrictions prevent write support)
- Supports RAR4 and RAR5 formats
- Recovery records and multi-volume archives supported
- Encrypted archives (AES-128 for RAR4, AES-256 for RAR5)

### Zstandard

- Modern compression format by Facebook/Meta
- Excellent speed-to-ratio balance
- Compression levels 1-22 (default: 3)
- Dictionary support for small files

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| **Return** or **Double-click** | Enter archive / open file |
| **Cmd+Up** or **Backspace** | Navigate up (exit archive when at root) |
| **F5** | Copy selected entries out of / into archive |
| **F6** | Move selected entries |
| **F7** | Create directory inside archive |
| **F8** / **Cmd+Delete** | Delete entries from archive |
| **Cmd+Shift+C** | Create new archive from selection |
| **Cmd+I** | Show archive info |
| **Space** | Quick Look selected entry |

---

## Troubleshooting

### "Cannot open archive" error

- **Corrupted archive:** The file may be truncated or damaged. Try downloading it again.
- **Unsupported variant:** Some proprietary archive formats use non-standard extensions. Unifyl supports standard format specifications.
- **Split archive:** For multi-volume archives (.z01, .z02... or .part1.rar, .part2.rar), ensure all parts are in the same directory.

### Garbled Korean filenames

- The auto-detection picked the wrong encoding. Right-click the archive and choose **Open Archive With Encoding... > EUC-KR / CP949**.

### "Archive is read-only" message

- RAR archives are always read-only in Unifyl.
- Some archives may have filesystem-level read-only permissions. Check the file's permissions with **Cmd+I**.

### Slow browsing of large TAR archives

- TAR files require sequential scanning. For archives > 1 GB, the first browse may take several seconds.
- Consider converting to ZIP or 7z for frequently accessed archives.

### Password prompt appears repeatedly

- The archive may use per-entry encryption with different passwords for different files (rare but possible in ZIP format). Each unique password triggers a new prompt.
- Check **Remember in Keychain** to avoid re-entering the same password.

---

*See also: [Settings](Settings.md) for default compression preferences, [Command Palette](Command-Palette.md) for quick archive operations.*
