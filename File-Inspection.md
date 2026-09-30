# File Inspection

Unifyl provides powerful file inspection tools for examining file structure, verifying integrity, and viewing detailed metadata. These tools go beyond what Finder's "Get Info" offers, giving you deep visibility into file internals.

---

## Table of Contents

1. [File X-Ray](#file-x-ray)
   - [Opening File X-Ray](#opening-file-x-ray)
   - [Structure Tab](#structure-tab)
   - [Hex Dump Tab](#hex-dump-tab)
   - [Magic Description](#magic-description)
   - [What X-Ray Analyzes](#what-x-ray-analyzes)
2. [Checksum Verification](#checksum-verification)
   - [Opening Checksum View](#opening-checksum-view)
   - [Supported Algorithms](#supported-algorithms)
   - [Computing Checksums](#computing-checksums)
   - [Verifying Against a Known Hash](#verifying-against-a-known-hash)
   - [Multiple Files](#multiple-files)
   - [Checksum Files](#checksum-files)
3. [File Info (Get Info)](#file-info-get-info)
4. [Feature Tier](#feature-tier)
5. [Screenshots](#screenshots)
6. [Troubleshooting](#troubleshooting)

---

## File X-Ray

File X-Ray is Unifyl's deep file inspection tool. It analyzes a file's internal structure and presents it as a navigable metadata tree, revealing details that are normally hidden -- Mach-O load commands and linked libraries, ZIP entries and compression ratios, EXIF and TIFF tags in images, PDF document metadata, and more.

### Opening File X-Ray

1. **Menu**: Tools ▸ File X-Ray…
2. **Command Palette**: `Cmd+Shift+P`, type "File X-Ray"
3. **Context menu**: Right-click a file > "X-Ray..."

The X-Ray view opens as a sheet with the filename in the header: "File X-Ray: example.jpg"

### Structure Tab

The default tab shows a hierarchical tree of metadata extracted from the file. Each node in the tree displays:

| Element | Description |
|---------|-------------|
| **Icon** | A system symbol icon representing the node type, with a category-specific color |
| **Label** | The metadata key name in monospaced font (e.g., "PixelWidth", "ColorModel") |
| **Value** | The metadata value in monospaced caption font, right-aligned and in secondary color |

The tree supports expand/collapse for nested metadata groups. What appears depends on the file type — see [What X-Ray Analyzes](#what-x-ray-analyzes).

### Hex Dump Tab

Switch to the "Hex Dump" tab to see a raw hex dump of the file's first 4 KB. This provides a quick look at the file header without opening the full Hex Editor. The hex dump uses the same three-column format (offset, hex bytes, ASCII) as the Hex Editor.

### Magic Description

At the top-right of the X-Ray header, a capsule badge displays the file's magic description -- an identification of the file type from its first bytes (not its extension). The recognized signatures are:

- "Mach-O (32-bit)", "Mach-O (64-bit)", "Mach-O (64-bit, LE)", "Mach-O (32-bit, LE)", "Mach-O Universal Binary"
- "ZIP Archive", "GZIP Archive", "BZ2 Archive", "7-Zip Archive"
- "PDF Document", "PNG Image", "JPEG Image", "GIF Image", "ELF Binary"

Anything else shows as "Unknown (magic: XX XX XX XX)" with the first four bytes; a folder shows "Directory" and a file under 4 bytes "Empty or too small"

### What X-Ray Analyzes

The analyzer is chosen by the file's content or extension:

| File | Tree contents |
|------|---------------|
| **Mach-O binaries** (detected by header) | For universal binaries, each architecture with its offset and size; for each slice: Architecture, File Type, number and size of Load Commands, Flags, and a list of load commands with segment names, linked library paths and versions, rpaths, UUID, minimum OS version and entry point |
| **ZIP / JAR / IPA** | Entry count, and up to 500 entries with uncompressed size and compression ratio |
| **Images** (PNG, JPEG, HEIC, TIFF, GIF, BMP, WebP) | **Image Info** (frame count, type, dimensions, DPI, bit depth, color model, alpha), **EXIF Data** and **TIFF Metadata** — every key the image carries |
| **PDF** | Page count; **Metadata** (title, author, subject, creator, producer, created, modified); **Pages** — size in points of the first 10 pages |
| **DMG / ISO** | UDIF disk image details: total file size, data and resource fork sizes (or a note when the file lacks the UDIF trailer) |
| **Everything else** | **File Attributes** (size, created, modified, type) and **Magic Bytes** — the first 256 bytes in hex |

Each result is a tree of `XRayNode` objects. Nodes have:
- A label (the key name)
- An optional value (the formatted metadata value)
- Optional children (for nested dictionaries)
- An icon and icon color based on the metadata category

---

## Checksum Verification

The Checksum Verification tool computes cryptographic hash values for one or more files and optionally verifies them against a known hash.

### Opening Checksum View

1. **Select one or more files** in the file list
2. **Menu**: Tools ▸ Checksum…
3. **Command Palette**: `Cmd+Shift+P`, type "Checksum Verification"

The checksum view opens as a sheet (minimum 600x360 points).

### Supported Algorithms

Unifyl supports 5 checksum algorithms via the `ChecksumEngine` (in the UnifylCore package):

| Algorithm | Output Length | Use Case |
|-----------|-------------|----------|
| **CRC32** | 8 hex chars | Quick error detection, not cryptographic; saved as `.sfv` |
| **MD5** | 32 hex chars | Legacy compatibility (not recommended for security) |
| **SHA-1** | 40 hex chars | Legacy compatibility (deprecated for security) |
| **SHA-256** | 64 hex chars | General-purpose integrity verification (default) |
| **SHA-512** | 128 hex chars | Higher security margin |

The algorithm is selected using a segmented picker. **SHA-256 is the default**. Switching the algorithm clears the previous results, so a hash is never shown next to the wrong algorithm.

### Computing Checksums

1. Select your desired algorithm from the segmented picker
2. Click the **Compute** button (prominent bordered style)
3. A progress bar appears during computation, showing the percentage
4. Results appear below, one per file:
   - **Filename** in medium-weight subheadline font
   - **Hash value** in monospaced font
   - A **Copy** button to copy the hash to the clipboard

The computation runs asynchronously and does not block the UI. The "Computing…" text and progress indicator appear in the toolbar during the operation. A file that cannot be read shows its error in place of a hash.

### Verifying Against a Known Hash

When only a single file is selected, an additional "Verify" section appears below the results:

1. Paste or type the expected hash value into the verification text field
2. Click **Verify** — the tool compares the computed hash with the provided value (case-insensitive)
3. Results:
   - **Match**: Green "Hashes match"
   - **Mismatch**: Red "Hashes do NOT match"

This is useful for verifying downloaded files against published checksums from software distributors.

### Multiple Files

When multiple files are selected:
- Each file's hash is computed and displayed separately
- The files are listed by filename with their individual hash values
- The verification section is hidden (it only works with single files)
- Progress reflects overall completion across all files

### Checksum Files

Two toolbar buttons work with checksum list files, as in Total Commander:

- **Save…** writes the computed hashes to a checksum file named `checksums.<ext>` by default — `.sfv` for CRC32, otherwise `.md5`, `.sha1`, `.sha256` or `.sha512`
- **Verify File…** opens an existing `.sfv` / `.md5` / `.sha256` (etc.) file and checks every file it lists, relative to the checksum file's folder. Each entry is marked **OK**, **MISMATCH**, **MISSING** or **ERROR**, with a summary such as "12/12 verified OK · against checksums.sha256". Checksum files over 16 MB are refused.

---

## File Info (Get Info)

Unifyl has its own Get Info sheet:

- **Keyboard shortcut**: `Cmd+I` (or `Opt+Return`)
- **Menu**: File ▸ Get Info
- **Context menu**: Right-click > "Get Info"

For a single item it shows:

- Kind
- Size (with the exact byte count; a folder's size is calculated)
- Where (the containing folder)
- Created and Modified dates
- Permissions
- Tags
- Links to (for a symbolic link, or "Broken link")
- Hidden (when the item is hidden)

With several items marked it shows the selection count (files and folders), the total size, and where they are.

A **Reveal in Finder** button shows the item in Finder. To change permissions or attributes, use **File ▸ File Permissions…** (`Cmd+Opt+I`) or **Change Attributes…** (`Cmd+Opt+A`).

---

## Feature Tier

| Tool | Tier |
|------|------|
| File X-Ray | Pro |
| Checksum Verification | Free |
| File Info (Cmd+I) | Free |

---

## Screenshots

### File X-Ray

![File X-Ray](images/file-xray.png)

The File X-Ray view showing a hierarchical metadata tree for a JPEG image. The tree is expanded to show Image Info (Dimensions: 4032 x 3024 px), EXIF data (ExposureTime, FNumber, ISOSpeedRatings), and TIFF metadata. The magic description "JPEG Image" appears in a capsule badge in the header. The segmented control at top switches between Structure and Hex Dump tabs.

### Checksum Verification

![Checksum](images/checksum.png)

The Checksum Verification view with the algorithm segmented picker set to SHA-256, showing the computed hash for a selected file in monospaced font. Below the result, the verification section shows a text field with a pasted hash and a green checkmark indicating a match.

---

## Troubleshooting

### File X-Ray shows "No structure data available"

- The file type may not be supported for structured analysis
- Try the Hex Dump tab to at least see the raw bytes
- Ensure the file is readable (check permissions)

### Checksum computation is slow

- Large files take longer to hash. CRC32 is the cheapest to compute if you only need to detect accidental corruption
- The computation runs off the main thread, so the UI remains responsive
- SSD vs HDD: disk I/O speed is the primary bottleneck for large files

### Verification shows mismatch but the file is correct

- Ensure you selected the same algorithm that was used to generate the reference hash
- Check for trailing whitespace in the pasted hash value
- Some publishers use uppercase hashes; Unifyl compares case-insensitively, but double-check the hash length matches the algorithm

### File X-Ray magic description says "Unknown"

- The badge recognizes only the signatures listed under [Magic Description](#magic-description); other formats show "Unknown (magic: …)" with the first four bytes
- Files under 4 bytes show "Empty or too small"
- Renamed files (e.g., a JPEG renamed to .txt) are still identified by their header bytes, but the Structure tab picks its analyzer partly by extension, so such a file gets the generic File Attributes / Magic Bytes view
