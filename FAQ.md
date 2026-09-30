# Frequently Asked Questions

> 🇯🇵 日本語での質問は [note のコメント](https://note.com/goodbug/n/n2b6f37575eb5) か GitHub の Issue へどうぞ。日本語ファイル（Shift-JIS の文字化け、ローマ字検索、アーカイブ操作）について特に歓迎します。
>
> 🇨🇳 中文提问请到 GitHub Issue。特别欢迎关于中文文件的问题（GBK 乱码、拼音搜索、压缩包操作）。


This page covers the most common questions about Unifyl, organized by category. If your question is not answered here, check the specific feature wiki pages for detailed documentation.

---

## Table of Contents

1. [Installation and System Requirements](#installation-and-system-requirements)
2. [Getting Started](#getting-started)
3. [Free vs Pro](#free-vs-pro)
4. [Keyboard Shortcuts](#keyboard-shortcuts)
5. [File Operations](#file-operations)
6. [Search and Filtering](#search-and-filtering)
7. [Cloud and Remote Connections](#cloud-and-remote-connections)
8. [AI Features](#ai-features)
9. [Performance](#performance)
10. [Updating](#updating)
11. [Licensing](#licensing)
12. [Privacy and Security](#privacy-and-security)
13. [Developer Tools](#developer-tools)
14. [Customization](#customization)

---

## Installation and System Requirements

### Q: What are the minimum system requirements for Unifyl?

**A:** Unifyl requires:
- **macOS 14 Sonoma** or later
- **Apple Silicon** (M1, M2, M3, M4 series) is recommended and optimized for, but Intel Macs are also supported

### Q: Does Unifyl run on Intel Macs?

**A:** Yes. Unifyl supports Intel Macs running macOS 14 Sonoma or later. However, Apple Silicon Macs provide significantly better performance for AI features (which leverage the Neural Engine) and general file operations.

### Q: How do I install Unifyl?

**A:** Download the latest .dmg file from the official website, or get Unifyl from the Mac App Store (free to download; Pro is an in-app purchase). For the direct download version:
1. Open the .dmg file
2. Drag Unifyl to your Applications folder
3. Launch Unifyl
4. On first launch, macOS may ask you to confirm opening an app from an identified developer -- click Open

### Q: Unifyl says "damaged and can't be opened"

**A:** This usually means macOS Gatekeeper is blocking the app. Right-click the app in Finder and select "Open" to bypass the initial Gatekeeper check. If that does not work, try:
```bash
xattr -cr /Applications/Unifyl.app
```
This removes extended attributes that Gatekeeper uses.

---

## Getting Started

### Q: Can I switch to a single pane, or stack the panels?

**A:** Unifyl always shows two panels; there is no single-pane mode. **View > Panels Above Each Other** stacks the two panels vertically instead of side by side. (`Cmd+1`…`Cmd+9` jump to tab 1–9, not to a layout.)

### Q: How do I create a new tab?

**A:** Press `Cmd+T` to create a new tab in the active panel. Close a tab with `Cmd+W`.

### Q: How do I access the Command Palette?

**A:** Press `Cmd+Shift+P` to open the Command Palette. Type any command name or action to quickly access it.

### Q: What does the function key bar at the bottom do?

**A:** The function key bar mirrors the Total Commander convention:
- **F1**: Help
- **F2**: Rename
- **F3**: View
- **F4**: Edit
- **F5**: Copy
- **F6**: Move
- **F7**: New Dir
- **F8**: Delete
These can be customized in **Settings > Keyboard Shortcuts** (Function Keys category).

---

## Free vs Pro

### Q: What features are available in the Free tier?

**A:** The Free tier includes: the dual-pane layout, basic search and filter, FTP, FTPS and SFTP, ZIP browsing, creating archives, bookmarks, Command Palette, inline terminal, file history, checksum verification, file permissions editor, and Git status badges. (The inline terminal and Git status badges are in the direct-download build only.)

### Q: How much does Unifyl Pro cost?

**A:** Unifyl Pro is a one-time purchase of **$24.99**. There is no subscription.

### Q: Is there a free trial?

**A:** Yes. New users receive a **14-day free trial** of all Pro features. No credit card required.

### Q: Can I try Pro features before buying?

**A:** Yes, the 14-day trial gives you full access to all Pro features. After the trial ends, using a Pro-only feature opens the upgrade sheet.

### Q: How many devices can I use Pro on?

**A:** Up to **3 Macs** per license key (direct-download build). There is no in-app Deactivate button; to free a slot for a new machine, contact support with your order ID. The App Store purchase follows your Apple Account instead.

---

## Keyboard Shortcuts

### Q: Keyboard shortcuts are not working when I type in Korean (Hangul)

**A:** Unifyl matches shortcuts by the physical key, not by the character the input method produces, so shortcuts such as `Cmd+C` work the same with the Korean IME on. Type-to-jump in the file list, on the other hand, uses the characters you type, so Hangul input finds Hangul file names. If a particular shortcut still does not respond, check its current key in **Settings > Keyboard Shortcuts**.

### Q: How do I customize keyboard shortcuts?

**A:** Go to **Settings > Keyboard Shortcuts**. You can remap any of the 175 commands in the catalogue. The `KeyBindingManager` includes conflict detection: if the key is already in use, you are asked whether to reassign it, and keys reserved by macOS are refused.

### Q: How do I rename a file?

**A:** Press `Shift+Return` or `F2`. In Unifyl, `Return` opens a file or enters a folder (the Total Commander convention), unlike Finder where `Return` starts a rename.

### Q: How do I delete files?

**A:** Press `Cmd+Delete` to move selected files to the Trash (macOS standard). Press `F8` for the Total Commander-style delete.

### Q: How do I Quick Look a file?

**A:** Press `Space` on a file: it opens Quick Look (and, Total Commander style, also marks the file and moves the cursor down). `F3` opens the file in Unifyl's own viewer window; PDF and Office documents go to Quick Look.

---

## File Operations

### Q: Can I undo file operations?

**A:** Yes. Press `Cmd+Z` (Undo File Operation) to undo the last file operation. There is no redo. Unifyl tracks:
- Copy: Undo removes the copied files
- Move: Undo moves files back to their original location
- Delete (to Trash): Undo restores files from the Trash
- Rename: Undo reverts to the original name

### Q: Can I copy files to/from cloud storage?

**A:** Yes. Cloud drives that are mounted locally (Google Drive, Dropbox, OneDrive, iCloud Drive) work like regular directories. For remote connections (S3, SFTP, etc.), drag and drop between the local and remote panels to upload/download.

### Q: How does the Smart Folder (file cart) work?

**A:** Smart Folder lets you collect files from multiple directories into a virtual folder for batch operations:
1. Browse to any directory and add files to the Smart Folder cart
2. Repeat for files in other directories
3. Open the Smart Folder panel to see all collected files
4. Perform batch operations (copy, move, rename, etc.) on all collected files at once

### Q: Can I pause and resume file copy/move operations?

**A:** Yes. Active file operations appear in the Operation Queue bar at the bottom. Click the pause button to pause, and the resume button to continue. The copy progress window also has a speed-limit picker.

### Q: How do I extract a password-protected zip?

**A:** Just extract it normally (**File > Extract Here**, **File > Extract to Folder…** (`Option+F9`), or navigate into the archive and press F5 on selected files). Unifyl checks whether the archive needs a password and shows a password prompt before extracting. In the direct-download build this uses the bundled 7zz binary — no need to install `p7zip` via Homebrew.

If you enter the wrong password, the prompt re-opens with "Incorrect password. Please try again." so you can retry without navigating back.

### Q: Can I add files to an existing archive without extracting it first?

**A:** Yes. Drag the files from one panel and drop them onto the archive file (.zip, .7z, .tar.*) in the other panel. The archive row highlights during the drag, and the dropped files are added at the archive root. Works for external drags from Finder too.

### Q: Why did my extracted HWP file come out as a folder?

**A:** Some archive tools package HWP / Numbers / Keynote / Pages documents as a same-named folder (e.g. `X.hwp/X.hwp`) inside the zip. Unifyl's wrapper-folder unwrap detects this pattern on extraction and flattens it automatically so you get a single file at the destination. If the wrapper folder contains multiple real user files, Unifyl leaves it intact to avoid data loss.

For HWPX files (2010+ XML-based Hancom format), LibreOffice cannot natively convert to PDF. If Hancom Office, Hancom Viewer or Polaris Office is installed, the conversion error dialog offers an **"Open in `<app>`"** button that opens the HWPX in that app where you can use File → Export as PDF directly.

### Q: How do I create an archive?

**A:** Select files, then use **File > Compress…** (`Option+F5`). The dialog creates ZIP, TAR.GZ or TAR archives, with an optional password for ZIP (direct-download build only). Creating archives is free; editing inside an existing archive is Pro.

### Q: Can I browse inside archives without extracting?

**A:** Yes. Double-click an archive file to enter it as if it were a folder. You can browse, copy files out, and navigate the archive structure. Supported formats: ZIP, 7-Zip, TAR, GZ, BZ2, XZ, RAR, ZSTD.

---

## Search and Filtering

### Q: What is the difference between Filter, Advanced Search, and Content Search?

**A:** 
- **Filter** (`Cmd+F`): Filters the current file list by name in real-time (only shows matching files in the current directory)
- **Advanced Search** (`Cmd+Shift+F`): Searches for files across subdirectories with multiple criteria
- **Content Search** (`Option+Cmd+F`, Pro): Searches inside file contents

### Q: How does AI Semantic Search differ from regular search?

**A:** Regular search matches exact text in filenames or content. Semantic Search understands meaning -- searching for "vacation photos" can find files named "Hawaii_Trip_2024" even though the words do not match. This requires the AI index to be built (Pro feature).

---

## Cloud and Remote Connections

### Q: Which protocols are supported in the Free tier?

**A:** FTP, FTPS and SFTP (with a password or an SSH key) are available in the Free tier. WebDAV, SMB and the cloud providers require Pro.

### Q: How do I connect to an SFTP server with an SSH key?

**A:** Choose **Go > Connect to Server…** (`Cmd+K`), select SFTP, set **Auth** to **SSH Key**, and choose your private key in **Key file** (e.g., `~/.ssh/id_rsa`). Key authentication is available in the Free tier.

### Q: Is iCloud Drive supported?

**A:** Yes. iCloud Drive is a local folder (`~/Library/Mobile Documents/com~apple~CloudDocs`), so you browse it like any other folder in the Free tier. The direct-download build also detects it and offers it as a one-click bookmark.

---

## AI Features

### Q: Does Unifyl send my files to the cloud for AI processing?

**A:** **No.** All AI processing runs locally on your Mac using Apple's CoreML and Neural Engine. No file content, metadata, or usage data is transmitted to any server. See the [AI Features](AI-Features) page for details.

### Q: Do I need an API key for AI features?

**A:** No. The built-in AI provider runs on-device through Apple's frameworks (Core ML / Natural Language). No cloud API keys (OpenAI, Google, etc.) are needed.

### Q: AI features are slow on my Mac

**A:** AI performance depends on your hardware:
- **Apple Silicon M1+**: Best performance via Neural Engine
- **Intel Macs**: Slower, uses CPU fallback
- First-time indexing may take a while; subsequent searches use cached indexes

---

## Performance

### Q: Unifyl is slow when opening a folder with many files

**A:** Unifyl's design target is loading a 100,000-file folder in under 0.5 seconds. If you experience slowness:
- Check if the folder is on a network drive (network latency adds overhead)
- Hidden files and Git status dots add slight overhead; turn off **Settings > General > Show git status dots** if you do not need it
- For very large folders, use the list instead of the Thumbnail Grid (`Ctrl+G`)
- Ensure your Mac has sufficient free RAM

### Q: Memory usage seems high

**A:** Unifyl targets under 150 MB for base memory usage. Memory may increase with:
- Multiple open tabs and panels
- Thumbnail caching for large directories
- AI vector indexes loaded in memory
- Active file operations
Close unused tabs and panels to reduce memory usage.

### Q: Large file copies are slower than Finder

**A:** Unifyl targets 95%+ of native file copy speed. If copies seem slow:
- Check whether a speed limit is set in the copy progress window
- Ensure the operation queue is not overloaded with many concurrent operations
- For network transfers, bandwidth is typically the bottleneck

---

## Updating

### Q: How does Unifyl update itself?

**A:** The direct-download build uses the **Sparkle** framework:
- Unifyl checks for a new version once a day; **Unifyl > Check for Updates…** (or the button in the About window) checks right away
- If an update is available, Sparkle shows it and offers to download and install it
- The app restarts after updating
- Versions before 2.0 only checked when asked, so an older install needs one manual **Check for Updates…** to reach 2.0

### Q: Can I disable automatic update checks?

**A:** Settings has no update options. To stop the daily check, run `defaults write com.unifyl.app SUEnableAutomaticChecks -bool false` in Terminal and relaunch Unifyl; **Check for Updates…** keeps working.

### Q: I am on the Mac App Store version. How do I update?

**A:** Mac App Store updates are handled by macOS automatically. Open the App Store and check the Updates tab.

### Q: "Check for Updates" fails with "An error occurred while launching the installer"

**A:** This typically means macOS is blocking Sparkle's installer helper under the **App Management** permission introduced in macOS Sonoma.

1. Open **System Settings → Privacy & Security → App Management**.
2. Turn ON the toggle next to **Unifyl** (if absent, click **+** and add `/Applications/Unifyl.app`).
3. Quit Unifyl completely (Cmd+Q).
4. Relaunch and try **Check for Updates** again.

Starting with v1.0.3, Unifyl displays a dedicated dialog with a one-click **Open Settings** button whenever this specific Sparkle error occurs.

### Q: "Check for Updates…" menu item is greyed out and unclickable

**A:** This was a specific bug in **v1.0.4 (build 5)** where the menu item's enabled state was never published correctly after the initial KVO read. Users on build 5 need to download **v1.0.4 build 6 or newer** manually from [the releases page](https://github.com/goodbug89/Unifyl.app/releases) because the broken button blocks Sparkle from reaching the fix. Fixed permanently in all subsequent builds.

### Q: I'm still on v1.0.4 — are there known issues I should update away from?

**A:** Yes, **update to v1.0.5 immediately**. v1.0.4 shipped with LemonSqueezy Test-store credentials, so clicking "Upgrade to Pro" showed a checkout page with an orange "Test mode is currently enabled" banner, and **no real card could complete the purchase**. v1.0.5 corrects this — purchases now process normally. If you attempted to buy on v1.0.4, no charge was made on your card.

---

## Licensing

### Q: Where is my license key stored?

**A:** Your license key is stored securely in the macOS Keychain, encrypted at rest. It is not stored in a plain text file or in UserDefaults.

### Q: Can I use my license on multiple Macs?

**A:** Yes. Each license supports up to **3 simultaneous activations**. There is no in-app Deactivate button, so if all three are in use and you move to a new Mac, contact support with your order ID to release the old activation.

### Q: What happens if I reinstall macOS?

**A:** If the Keychain was migrated (e.g., via Time Machine), your license is preserved. If not, simply re-enter your license key. This counts as a new activation.

### Q: What happens if I am offline for a long time?

**A:** Unifyl validates your license on each launch. If you are offline, a **30-day grace period** applies from the last successful validation. After 30 days, Pro features are locked until you can connect to the internet.

### Q: Can I try Pro features before buying?

**A:** Yes. Unifyl offers a **14-day Pro trial** — every Pro feature is fully unlocked, no credit card required. The trial starts automatically on first launch; there is nothing to click. The first-launch timestamp is stored in the macOS Keychain, and a permanent expired flag stops the trial from coming back if the system clock is rolled backward.

---

## Privacy and Security

### Q: Does Unifyl collect any user data?

**A:** No. Unifyl does not collect analytics, usage telemetry, crash reports, or any personal data. (The optional usage statistics in **Settings > General > Fun** stay on your Mac.) The network communication is:
- License activation and validation with LemonSqueezy (the license key; on activation also your Mac's name as the activation's instance name)
- Update checks with the Sparkle update server, only when you choose Check for Updates…
- A static pricing file fetched when the direct build's upgrade sheet opens (no identifiers sent)
- Icon files downloaded when you install a Popular Icon Theme
- Cloud/remote connections that you explicitly configure

### Q: Is my license key transmitted securely?

**A:** Yes. All communication with the LemonSqueezy API uses HTTPS (TLS 1.2+). Your license key is stored in the macOS Keychain, which is encrypted.

### Q: Does Unifyl require Full Disk Access?

**A:** Full Disk Access is not required for basic operations. macOS may ask for permission the first time Unifyl opens a protected folder, and folders macOS restricts without Full Disk Access stay unreadable until you grant it. The Mac App Store edition is sandboxed and works on the folders you give it access to.

---

## Developer Tools

### Q: Where is the terminal variable reference?

**A:** The terminal panel (direct-download build) expands these variables in the commands you type:
- `$F` = Full file path
- `$D` = Current directory
- `$S` = All selected file paths
- `$f` = Filename with extension
- `$n` = Filename without extension
- `$e` = File extension

### Q: Can I use a different shell in the terminal?

**A:** No. The terminal panel runs commands through `/bin/zsh`, and there is no shell setting.

### Q: How do I monitor a log file in real time?

**A:** Put the cursor on the log file and choose **Tools > Developer > Log Viewer…** (Pro). The viewer tails the file in real time (like `tail -f`) with keyword highlighting and filters.

---

## Customization

### Q: How do I change the theme?

**A:** Open the toolbar's **⋯** (More) menu and choose **Theme**, or use **View > Theme Editor…**. Unifyl includes 12 built-in presets (macOS (Automatic), Midnight, Nord, Solarized Dark, Solarized Light, Dracula, One Dark, Gruvbox, Rosé Pine, GitHub Light, High Contrast, Unifyl Dark Pro) and supports custom themes via the Theme Editor.

### Q: Can I share custom themes?

**A:** Yes. In the Theme Editor, **Export** saves a custom theme as an `.ultratheme` file and **Import...** loads one from another Unifyl user.

### Q: How do I change the font size in the file list?

**A:** Use **View > Increase Font Size** / **Decrease Font Size** (`Cmd+=` / `Cmd+-`), or the **Row font size** slider in **Settings > General**.

### Q: Can I change the icon theme?

**A:** Yes. Go to **Settings > Icon Themes** to choose one of the 5 built-in icon themes, an external theme from the IconThemes folder, or one of the Popular Icon Themes.

### Q: How do I set up workspaces?

**A:** Your panels, tabs and paths are saved automatically and restored on the next launch. To keep named layouts, use **View > Save Layout…** and **View > Restore Layout…** (Pro).
