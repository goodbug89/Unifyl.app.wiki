# Archive Virtual Folders

Unifyl treats archive files as virtual folders — you can browse into an archive, copy files out of it, and (with Pro) add, delete and rename entries in place, much as if it were a regular directory. You don't need to extract an archive first just to look inside it or pull out one file.

---

## Table of Contents

- [Overview](#overview)
- [Free vs Pro](#free-vs-pro)
- [Supported Formats](#supported-formats)
- [Entering an Archive](#entering-an-archive)
- [Browsing Archive Contents](#browsing-archive-contents)
- [File Operations Inside Archives](#file-operations-inside-archives)
  - [Copying Files Out of an Archive](#copying-files-out-of-an-archive)
  - [Moving Files Out of an Archive](#moving-files-out-of-an-archive)
  - [Copying Files Into an Archive](#copying-files-into-an-archive)
  - [Deleting Files Inside an Archive](#deleting-files-inside-an-archive)
  - [Renaming Inside Archives](#renaming-inside-archives)
  - [Creating Directories in Archives](#creating-directories-in-archives)
- [Extracting and Testing Whole Archives](#extracting-and-testing-whole-archives)
- [Creating New Archives](#creating-new-archives)
- [Encrypted Archives](#encrypted-archives)
  - [Opening Encrypted Archives](#opening-encrypted-archives)
  - [Creating Encrypted Archives](#creating-encrypted-archives)
- [Korean Filename Support (EUC-KR / CP949)](#korean-filename-support-euc-kr--cp949)
- [Performance Considerations](#performance-considerations)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Troubleshooting](#troubleshooting)

---

## Overview

When you open an archive, Unifyl lists its contents in the file pane as a virtual directory. A dedicated path bar shows an archive icon, the archive's name and the folders you have opened inside it.

**Key principles:**

- Archives appear in the file list like any other file
- Double-click (or press Return) to enter an archive as a folder
- Navigate subdirectories inside the archive normally
- Use the archive path bar to jump to any level, or click the archive's name to leave it
- Copying out works everywhere; changing an archive's contents in place is a Pro feature
- Files can be dropped into an open archive (Pro). Dragging entries out of an archive to another app or pane is not supported — use F5 to copy them out

Only archives on this Mac can be entered. An archive on a remote connection must be downloaded first.

---

## Free vs Pro

| Action | Free | Pro |
|--------|------|-----|
| Browse inside any supported archive | Yes | Yes |
| Copy entries out (F5), Quick Look (Space / F3) | Yes | Yes |
| Extract Here / Extract to Folder / Test Archive Integrity | Yes | Yes |
| Create a new archive (**Compress…**) | Yes | Yes |
| Move entries out (F6), add files into an archive, delete, rename, new folder inside an archive | — | Yes |
| Open an entry (Return) or edit it (F4) and save it back into the archive | — | Yes |

---

## Supported Formats

| Format | Extensions | Browse / Extract | Modify in place | Password | Notes |
|--------|-----------|------------------|-----------------|----------|-------|
| **ZIP** | `.zip` | Yes | Yes | Yes | Read in-process; encrypted entries need the password to extract |
| **7-Zip** | `.7z` | Yes | Yes | Yes | Uses the bundled 7-Zip tool (`7zz`) |
| **TAR** | `.tar` | Yes | Yes | No | Uncompressed tape archive |
| **TAR + GZip** | `.tar.gz`, `.tgz` | Yes | Yes | No | |
| **TAR + BZip2** | `.tar.bz2`, `.tbz2` | Yes | Yes | No | |
| **TAR + XZ** | `.tar.xz`, `.txz` | Yes | Yes | No | |
| **TAR + Zstandard** | `.tar.zst` | Yes | Yes | No | |
| **RAR** | `.rar` | Yes | Only with the separate `rar` command-line tool installed | Yes | Read through the bundled 7-Zip tool |
| **ALZ** | `.alz` | Yes | No | No | Korean ALZip format, read through the bundled `unalz` tool |
| **GZip (single file)** | `.gz` | Shows the one file inside | No | No | |
| **Zstandard (single file)** | `.zst` | Shows the one file inside | No | No | |

The bundled 7-Zip and `unalz` tools ship only with the direct download. The Mac App Store edition cannot include them, so it does not open 7z, RAR or ALZ archives.

### Compound archives

Compound formats like `.tar.gz`, `.tar.bz2`, `.tar.xz` and `.tar.zst` are handled transparently. You see the final directory structure — not the intermediate `.tar` file.

**Example: inside `project-v2.1.tar.gz`, folder `src`**

The archive path bar shows:
```
[archive icon] project-v2.1.tar.gz > src
```

---

## Entering an Archive

| Method | Action |
|--------|--------|
| **Double-click** | Double-click the archive file in the file list |
| **Return key** | Put the cursor on the archive and press Return |
| **Archive path bar** | When already inside an archive, click any folder segment |

When entering an archive, Unifyl reads the archive's list of entries, builds the folder tree in memory, and shows the archive's top level in the file pane. If the archive cannot be read, the pane shows "Couldn't open archive: …" with the reason.

**Exiting an archive:** Navigate up past the archive root (press **Cmd+Up** or **Backspace**, or open the `..` row), or click the archive's name in the archive path bar.

---

## Browsing Archive Contents

Inside an archive, each entry shows its **name**, its uncompressed **size** and its stored **modification date**. Folders are listed first, then files, in natural name order (file2 before file10).

**Quick Look:** Put the cursor on a file inside an archive and press **Space** (or **F3**). Unifyl extracts the entry to a temporary location for the preview.

**Opening and editing an entry (Pro):** Press **Return** on a file inside an archive and confirm "Extract and open this file?" to open it in its default app, or press **F4** to open it in TextEdit. When you save, Unifyl writes the edited file back into the archive.

Actions that need a real file on disk (tags, Get Info details, opening with another app) explain that the item is inside an archive instead of failing silently.

---

## File Operations Inside Archives

### Copying Files Out of an Archive

To extract files from an archive to a regular directory:

1. Navigate into the archive in one pane
2. Navigate to the destination directory in the other pane
3. Select the files/folders you want to extract
4. Press **F5** (Copy)
5. Confirm the copy operation

Only the selected entries are extracted — not the entire archive. When you copy a file from a subfolder of the archive, it lands directly in the destination folder, without the archive's folder path in front of it. A folder is copied with everything inside it. Stored modification dates are preserved.

If the archive is encrypted, the password prompt appears first (see [Encrypted Archives](#encrypted-archives)).

### Dragging Out to Finder or the Desktop

Rows inside a ZIP, 7z, tar or RAR can be dragged straight to Finder, the Desktop or the other panel. Each entry is extracted where it lands, under whatever name the receiver chose. Marked items drag together; the archive is unpacked once per drag, on the first drop.

- **Encrypted archives** cannot be dragged out — use **F5** instead, which asks for the password.
- Dropping onto the archive itself, back into the same panel, onto another archive or into a Smart Folder is refused.
- The temporary copy used for the drag is removed when extraction fails, after 15 idle minutes, and at the next launch if Unifyl quit mid-drag.

### Moving Files Out of an Archive

**F6** (Move) on entries inside an archive extracts them to the other pane and then removes them from the archive. This is a Pro feature.

### Copying Files Into an Archive

To add files to an existing archive (Pro):

1. Navigate to the source files in one pane
2. Navigate into the target archive in the other pane
3. Select the files to add
4. Press **F5** (Copy), or drag the files onto the archive pane

The files are added to the folder you have open inside the archive. You can also drop files onto an archive's row in a normal folder listing to add them at the archive's top level.

An entry with the same name as an added file is replaced.

### Deleting Files Inside an Archive

Select entries inside an archive and press **F8** or **Cmd+Delete** (Pro). Unifyl always asks first — even if you turned off delete confirmation in Settings — because entries removed from an archive don't go to the macOS Trash.

Before rewriting the archive, Unifyl keeps a backup copy of it (for archives up to 1 GiB), so **Undo** can put the deleted entries back as long as the archive stays where it is.

### Renaming Inside Archives

Put the cursor on an entry inside an archive and press **F2** (or **Shift+Return**) to rename it (Pro). The name is checked the same way as a normal rename — it cannot contain `/`.

### Creating Directories in Archives

Press **F7** (or **Cmd+Shift+N**) while inside an archive to create a new folder there (Pro). Enter a single folder name; names containing `/` are rejected.

---

## Extracting and Testing Whole Archives

These work on an archive file in a normal folder listing (Free):

| Command | What it does |
|---------|--------------|
| **File ▸ Extract Here** | Extracts into the folder the archive is in. If entries would replace existing files, Unifyl asks and offers **Extract to New Folder** instead |
| **File ▸ Extract to Folder…** (**Option+F9**) | Extracts into a new folder named after the archive ("data.tar.gz" → "data"; "data 2" if "data" already exists) |
| **File ▸ Test Archive Integrity** | Checks every selected archive without extracting and reports the result |

---

## Creating New Archives

To create a new archive from selected files:

1. Select files/folders in the file list (or put the cursor on one)
2. Choose **File ▸ Compress…**, or press **Option+F5** or **Shift+F9**
3. The **Compress Files** dialog appears:

| Field | Description |
|-------|-------------|
| **Archive name** | Output filename (the extension is added for you) |
| **Destination** | Output folder, with **Browse...** |
| **Format** | ZIP, TAR.GZ or TAR |
| **Password (optional)** | ZIP only; leave empty for no encryption |
| **Move to archive (originals go to the Trash after packing)** | Moves the originals to the Trash once the archive exists |

**Default format:** ZIP.

Compression runs with a progress display and can be cancelled; a cancelled archive is removed. Creating archives in 7z, TAR.BZ2, TAR.XZ or TAR.ZST is not offered in the dialog (those formats are written only when Unifyl rewrites an existing archive of that type).

---

## Encrypted Archives

### Opening Encrypted Archives

A password-protected ZIP can be browsed without the password — ZIP stores file names unencrypted. The password is needed when you copy entries out, move them out, or extract the archive.

When a password is needed, the **Password-Protected Archive** sheet appears:

- Enter the password and click **Extract**
- If the password is wrong, Unifyl says "Incorrect password. Please try again." and shows the prompt again

Passwords are not stored.

A 7z archive whose file names are also encrypted cannot be listed without the password, so it fails to open with "Couldn't open archive".

### Creating Encrypted Archives

In the **Compress Files** dialog, choose ZIP and enter a **Password (optional)**. The direct download creates the archive with the macOS `zip` tool's standard ZIP encryption (ZipCrypto), which any unzip tool can open but which is weak by modern standards. Use it to keep casual eyes out, not to protect sensitive data.

The Mac App Store edition cannot create password-protected archives.

---

## Korean Filename Support (EUC-KR / CP949)

A common problem with ZIP files created on Korean Windows systems is filename encoding. Older Windows tools store Korean filenames in the CP949 (EUC-KR) code page without marking them, while macOS expects UTF-8. Many Mac tools then show garbled names (mojibake/깨진글자).

Unifyl reads the ZIP's list of entries itself and decodes each name:

1. If the entry is flagged as UTF-8 (bit 11 of the general purpose bit flag), the name is read as UTF-8
2. Pure ASCII names are read as-is
3. Names that are valid UTF-8 are read as UTF-8 (macOS tools often write UTF-8 without setting the flag)
4. Otherwise Unifyl decodes the name as GBK (Simplified Chinese), CP949/EUC-KR (Korean) and Shift-JIS (Japanese), scores each result for how plausible it is as real text, and keeps the best one
5. If none of these decode, the name is shown as Latin-1 so the entry is never dropped

There is no manual encoding override.

### Common Scenarios

| Scenario | Unifyl Behavior |
|----------|----------------|
| ZIP from Korean Windows (CP949) | Detects CP949, displays Korean filenames correctly |
| ZIP from Japanese Windows (Shift-JIS) | Detects Shift-JIS, displays Japanese filenames correctly |
| ZIP from Chinese Windows (GBK) | Detects GBK, displays Chinese filenames correctly |
| ZIP from macOS/Linux (UTF-8) | Reads UTF-8 directly |
| ZIP from modern Windows 10+ (UTF-8 flag) | Reads UTF-8 directly |

---

## Performance Considerations

### Reading (Browsing)

| Format | How the listing is read |
|--------|------------------------|
| ZIP | Unifyl reads the central directory at the end of the file directly |
| 7z / RAR | Listed through the bundled 7-Zip tool |
| TAR and compressed TAR | Listed with the macOS `tar` tool, which reads through the whole archive (and decompresses it for `.tar.gz` / `.tar.bz2` / `.tar.xz` / `.tar.zst`) |

Large TAR-based archives therefore take longer to open than ZIP files of the same size. While you stay inside an archive, its entry list is kept in memory, so moving between its folders is instant.

### Writing (Modification)

| Format | How changes are written |
|--------|------------------------|
| ZIP | Updated with the macOS `zip` tool |
| 7z | Updated with the bundled 7-Zip tool |
| TAR.* | The whole archive is extracted to a temporary folder, changed, and packed again |
| RAR | Needs the separately installed `rar` tool |

Changing entries in a large TAR-based archive can take a while because the whole archive is rewritten.

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| **Return** or **Double-click** | Enter archive / open folder inside it |
| **Cmd+Up** or **Backspace** | Navigate up (exit archive when at root) |
| **Space** / **F3** | Quick Look selected entry |
| **Return** on a file | Open entry; saves are written back into the archive (Pro) |
| **F4** | Edit entry in TextEdit; saves are written back into the archive (Pro) |
| **F5** | Copy selected entries out of / into archive |
| **F6** | Move selected entries out of the archive (Pro) |
| **F7** | Create folder inside archive (Pro) |
| **F8** / **Cmd+Delete** | Delete entries from archive (Pro) |
| **F2** | Rename entry (Pro) |
| **Option+F5** / **Shift+F9** | Compress selection (opens the Compress Files dialog) |
| **Option+F9** | Extract archive to a new folder |

---

## Troubleshooting

### "Couldn't open archive" error

- **Corrupted archive:** The file may be truncated or damaged. Try downloading it again, or run **File ▸ Test Archive Integrity**.
- **Unsupported format:** Only the formats listed in [Supported Formats](#supported-formats) can be entered. Standalone `.bz2` and `.xz` files (not TAR) are not supported.
- **7z, RAR or ALZ in the Mac App Store edition:** These need the bundled tools of the direct download.
- **Encrypted 7z file names:** See [Opening Encrypted Archives](#opening-encrypted-archives).

### Garbled filenames

- Automatic decoding picked the wrong code page, or the archive is not a ZIP. There is no manual override; extract the archive with another tool that lets you choose the encoding.

### Changes inside an archive open the upgrade sheet

- Moving, adding, deleting, renaming and creating folders inside an archive are Pro features. Copying entries out stays free.

### Slow browsing of large TAR archives

- TAR files must be read from start to finish to list them. For archives of several GB, opening can take a few seconds.
- Consider ZIP or 7z for archives you browse often.

---

*See also: [Pro and Licensing](Pro-and-Licensing) for what Pro unlocks, [Command Palette](Command-Palette) for quick archive operations.*
