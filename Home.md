# Unifyl - macOS AI-Powered Dual-Pane File Manager

> 🇰🇷 [한국어로 보기 (Read in Korean)](Home-ko)

![Unifyl Dual Pane Interface](images/hero-dual-pane.png)

**Unifyl** is a next-generation, AI-powered dual-pane file manager built natively for macOS. It combines the power-user functionality of Total Commander, the design elegance of ForkLift, and the intelligence of local AI processing into a single, premium file management experience.

> **Latest release:** v2.0.7 (2026-12-06) — copying and moving you can trust: a file you overwrite goes to the Trash and ⌘Z brings it back (F5, F6, ⌘D, drag, paste, downloads, Folder Sync), a failed or cancelled copy leaves no cut-off file, and the "already exists" dialog has Cancel. New: copy only files matching a mask in the F5/F6 sheet, Add to Queue, and View ▸ Show Only Marked. Archives: a folder with one file no longer comes out as a file, and names with `[`, `*` or `?` no longer take other entries with them. **2.0.6 (2026-11-28):** HTML and SVG previews run no scripts and load nothing from the internet; "1 files" reads "1 file" in all 15 languages. **2.0.5 (2026-11-23):** the last places where Unifyl could quit on macOS 14 and 15 are fixed. **2.0.4 (2026-11-22):** fixes Unifyl quitting on macOS 14 and 15 a few seconds into browsing, and adds [Document Versions](Changelog): the newest copy of a document gets a green tick, free for everyone. **2.0.3 (2026-11-20):** Hancom `.hwp` and `.hwpx` documents preview as laid-out pages. **2.0.2 (2026-11-17):** SFTP downloads and uploads work. **2.0 (2026-10-31):** **[Auto-pilot](Auto-Pilot): Downloads tidies itself, with your approval.** Unifyl watches Downloads (and any folder you add), proposes a folder for each new file using the on-device AI, and moves nothing until you approve it in the Auto-pilot Inbox — every move is one ⌘Z away. Also new: a quieter, editorial look (the folder you are in is the path bar's title, size and date in monospace), drag files straight out of a ZIP/7z/tar/RAR to Finder, S3 presets for NAVER Cloud, KakaoCloud, Cloudflare R2, Wasabi and DigitalOcean, Help and recent folders in the command palette, and a Help manual rewritten in all 15 languages. Pro is **$24.99** one-time. See [Changelog](Changelog) for the full list.

---

## Table of Contents

### Getting Started
- **[Getting Started](Getting-Started)** -- First launch, basic concepts, your first file operations
- **[Dual-Pane Navigation](Dual-Pane-Navigation)** -- Panels, tabs, path bar, bookmarks, preview, thumbnails

### Core Reference
- **[Keyboard Shortcuts](Keyboard-Shortcuts)** -- Complete shortcut reference organized by category
- **[File Operations](File-Operations)** -- Copy, move, delete, rename, batch operations, undo
- **[Selection](Selection)** -- How selection works: cursor, toggle, extend, select all

### Search & Organization
- **[Search and Filter](Search-and-Filter)** -- Real-time filter, Advanced Search, content search
- **[Smart Folders](Smart-Folders)** -- Virtual file cart for collecting files across directories

---

## Quick Overview

| Feature | Description |
|---------|-------------|
| **Dual-Pane Layout** | Side-by-side panels with independent tabs, navigation history, and sort orders |
| **Tabbed Browsing** | Multiple tabs per panel, workspace save/restore across sessions |
| **Function Key Bar** | F1-F8 classic file manager commands shown at the bottom (ON by default — toggle via View → Show Function Key Bar or Settings → General) |
| **Advanced Search** | Multi-criteria boolean search with filename, extension, size, date, content, tags, and regex |
| **Smart Folders** | Virtual file cart -- collect files from any directory and operate on them as a batch |
| **[Auto-pilot](Auto-Pilot)** | Proposes a folder for each new download; nothing moves until you approve, ⌘Z undoes (Pro) |
| **Preview Mode** | Inline preview panel for images, text, PDFs, and media files |
| **Thumbnail Grid** | Visual grid mode for image-heavy directories |
| **Command Palette** | `Cmd+Shift+P` to access any command by name |
| **AI Features** | Semantic search, auto-classification, smart tagging, AI rename — processed on your Mac (Pro) |
| **Archive Support** | Browse ZIP, TAR (incl. .tar.gz / .tar.bz2 / .tar.xz / .tar.zst), GZ, 7z, RAR, ZSTD and ALZ archives as virtual folders (7z, RAR, ALZ and standalone .zst: direct download only) |
| **Remote Connections** | FTP and SFTP (free); FTPS, WebDAV, SMB, S3, Backblaze B2, Google Cloud Storage, Azure Blob (Pro); Google Drive, Dropbox, OneDrive through a local rclone setup (Pro, direct download only). SMB needs Samba (`brew install samba`) |
| **Developer Tools** | Git panel, SSH tunnel manager, Docker container file editing (Pro, direct download only) |
| **Custom Shortcuts** | Remap 170+ commands in Settings → Keyboard Shortcuts, with conflict detection |
| **Theme Engine** | 12 built-in themes, custom theme editor (independent window, Apply button + Live Apply toggle), `.ultratheme` import / export, distinct cursor / selection colors |
| **Viewer Windows** | Log Viewer, Git Panel, Hex Editor, 3-Way Merge, EXIF Editor, File Diff, Directory Diff, Media Info — each as independent NSPanel (multi-instance, ESC to close) |
| **Terminal pin / follow** | Every integrated terminal session starts 🔒 pinned to its cwd; click the lock to switch to ⇆ follow mode where the terminal's cwd tracks the active panel (direct download only) |
| **Total Commander key compatibility** | F2 rename, Shift+F5 duplicate, Opt+F5 compress to ZIP, Opt+F9 extract to folder, Insert toggle-select, Ctrl+U swap panels, Opt+← / Opt+→ copy path to opposite panel, right-click / right-drag selection with the cursor following, Shift / ⌘ / ⌃ + click selection modifiers |
| **HWP → PDF** | Convert Korean Hangul Word Processor files (HWP / HWPX) to PDF through LibreOffice, which you install separately (direct download only). HWPX gets an automatic retry; if conversion still fails and Hancom Office, Hancom Viewer or Polaris Office is installed, Unifyl offers to open the file there. |
| **Bundled 7zz** | Universal Mach-O (x86_64 + arm64, LGPL-2.1), included in the direct download. Password-protected / WinZip AES / LZMA / PKZIP 5.1+ zips open out of the box — no `brew install p7zip` required. |
| **Recent Folders** | `Go > Recent Folders` lists the 12 top-ranked directories by visit count × 7-day half-life decay. Up to 40 entries stored; folders that no longer exist are skipped. |
| **AI Search onboarding** | First-time users who invoke AI semantic search while the index is empty see a focused pitch card with one-click `Index Home Folder`. |

---

## System Requirements

| Requirement | Details |
|-------------|---------|
| **macOS Version** | macOS 14 Sonoma or later |
| **Processor** | Apple Silicon or Intel (Universal app) |

> **Note:** Unifyl is a Universal app for Apple Silicon and Intel Macs. AI features run on-device through Apple's Vision and Natural Language frameworks; your files are not uploaded.

---

## Installation

### From DMG (Direct Download)

1. Download the latest `.dmg` file from the official website or GitHub Releases page.
2. Double-click the downloaded `.dmg` file to mount the disk image.
3. Drag **Unifyl.app** onto the **Applications** folder shortcut in the disk image window.
4. Eject the disk image.
5. Launch Unifyl from Applications or Spotlight (`Cmd+Space`, type "Unifyl").

### First Launch Security

The direct download is signed with Apple Developer ID and notarized by Apple, so Gatekeeper lets it open. On first launch macOS asks you to confirm opening an app downloaded from the internet — click **Open**.

### Updates (Sparkle)

The direct download updates through the Sparkle framework:

- Unifyl checks for a new version once a day. **Unifyl > Check for Updates…** (or **Check for Updates** in About Unifyl) checks right away. Versions before 2.0 only check when you ask, so an older install needs one manual check to reach 2.0.
- When an update is available, Sparkle shows the release notes; click **Install Update** to download and apply it.
- Every update is verified against Unifyl's EdDSA signing key before it installs.
- The Mac App Store edition updates through the App Store instead.

### Granting Permissions

Unifyl may request the following permissions:

| Permission | Purpose | How to Grant |
|------------|---------|--------------|
| **Desktop, Documents, Downloads** | Show those folders in the panels | macOS asks the first time Unifyl opens each one — click **Allow**. To change it later: System Settings > Privacy & Security > Files and Folders |
| **Full Disk Access** (optional) | Browse folders macOS keeps from apps by default | System Settings > Privacy & Security > Full Disk Access > add Unifyl. When a folder can't be read, the **Open Settings** button on the panel's banner takes you there |

> **Mac App Store edition:** Full Disk Access does not apply. When a folder can't be read, click **Grant Access…** on the panel's banner and choose the folder; Unifyl remembers the grant.

---

## Editions and Pricing

| Edition | Price | Key Features |
|---------|-------|--------------|
| **Free** | $0 | Dual-pane browsing with tabs, basic search, FTP/SFTP, ZIP browsing, bookmarks, command palette, themes, checksums. No cloud services |
| **Pro** | $24.99 (one-time) | Everything else, including AI features, all remote protocols and cloud services, multi-rename, directory compare and folder sync, content search, archive editing, developer tools. A direct-download license activates on up to 3 Macs; an App Store purchase follows your Apple ID (Restore Purchases). |

---

## Getting Help

- **Command Palette:** Press `Cmd+Shift+P` to search for any command by name.
- **Function Key Bar:** The bottom bar shows F1-F8 actions for the most common operations (on by default).
- **F1 -- Help:** Press `F1` at any time to open the Unifyl Help window.
- **Keyboard Shortcuts:** See the [complete shortcut reference](Keyboard-Shortcuts) or open Settings > Keyboard Shortcuts to view and customize all bindings.

---

## Architecture Note

Unifyl is built with:

- **Swift 6.0** with strict concurrency
- **SwiftUI + AppKit** hybrid UI
- **VFS (Virtual File System)** abstraction for unified local/remote file access
- **Apple Vision + Natural Language frameworks** for on-device AI processing
- **Actor-based** concurrency for thread-safe file operations

The built-in AI runs locally on your Mac -- nothing is uploaded. Settings > AI can hand a capability to an AI plugin you install instead.
