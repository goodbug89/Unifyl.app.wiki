# Changelog

All notable changes to Unifyl are documented in this file.

---

## v1.0.0 — Post-Launch Fixes (2026-04-14)

### Security
- Feature gates added to all 47+ Command Palette Pro commands
- Feature gates added to 9 right-click context menu Pro actions
- Feature gates added to Ctrl+S, Ctrl+H, Ctrl+P keyboard shortcuts
- Developer menu Git Panel, Git History, Log Viewer properly gated
- Trial timestamp moved from UserDefaults to Keychain (tamper-resistant)
- Trial expired ratchet prevents clock manipulation bypass

### Stability
- AdvancedSearch: file enumeration moved to Task.detached (no UI freeze)
- FolderHeatmap: file limit applied during enumeration (memory fix)
- SmartFolder: async file attribute loading
- ThumbnailGrid: LRU cache + async image loading
- FileMonitor: weak wrapper prevents use-after-free crash
- LogViewer: cancel DispatchSource before closing FileHandle
- IncrementalBackup: atomic file replacement
- DockerExplorer: 1-second debounce on edit sync

### UX
- Delete confirmation dialogs for AdvancedSearch and Connections
- File operation error handling (copy/move/delete report failures)
- Paste and batchRename now register undo history
- Cursor position preserved per tab
- NotificationCenter observers registered once
- Duplicate PRO badge removed from Command Palette
- Smart Folder X button properly exits mode
- Ctrl+S adds file to cart + opens Smart Folder panel
- Docker Explorer opens as independent window
- Git History, Port Viewer, Process Map as independent windows
- Menu items disabled when no files selected
- About view links point to correct URLs
- Check for Updates uses shared Sparkle instance
- Writing Tools and AutoFill removed from Edit menu
- System window tabs disabled

### Landing Page
- Cloud provider claims updated (removed unimplemented OAuth providers)
- Shortcut count corrected (110+)

---

## v1.0.0 — Initial Release

**Release Date:** 2026-04-13

Unifyl Basic v1.0.0 is the first public release of the macOS AI-powered dual-pane file manager. This release delivers a comprehensive file management experience combining the power of Total Commander, the design quality of ForkLift, and AI-driven innovation -- all in a native macOS application.

---

### Core File Management

- **Dual-pane file browser** with single, dual, triple, and free-split layout modes
- **Tab support** with Cmd+T/Cmd+W and tab groups
- **Workspace manager** for saving and restoring panel layouts
- **Path bar** with breadcrumb navigation, click-to-navigate, and Git branch display
- **File list** with configurable columns (name, size, date, kind, permissions), sortable headers, and file type color coding
- **Thumbnail grid view** as an alternative to the list view
- **Hidden files toggle** (Cmd+Shift+.) following macOS convention
- **Quick Look** integration (Space bar)
- **Drag and drop** for copy/move between panels and to/from external apps
- **File operations engine** with copy, move, delete, rename, and compress
- **Operation queue** with pause/resume, speed limiting, and progress display
- **Undo/Redo** for file operations (Cmd+Z: copy reversal, move reversal, trash restore)
- **Conflict resolution dialog** for handling name collisions during copy/move
- **File permissions editor** with Unix permission bit display and editing
- **Bookmarks** for quick access to frequently used directories

### Search and Filtering

- **Real-time filter** (Cmd+F) for instant filename filtering in the current directory
- **Advanced Search** with multi-criteria conditions (name, size, date, type, content)
- **Content Search** for searching inside file contents (text, PDF, Office documents)
- **Spotlight integration** for leveraging macOS Spotlight indexes
- **Smart Folder** (file cart) for collecting files from multiple directories for batch operations

### Archives

- **Archive browsing** -- enter ZIP, 7-Zip, TAR, GZ, BZ2, XZ, RAR, ZSTD archives as virtual folders
- **Archive creation** -- compress files to ZIP, 7-Zip, TAR, GZ, BZ2, XZ, ZSTD
- **Password-protected archives** -- create and extract encrypted ZIP (-e -P) and 7z (-p) archives
- **Archive preview** for viewing archive contents without extraction

### Comparison and Synchronization

- **File diff** -- text diff with syntax highlighting, side-by-side and unified views
- **Binary diff** -- hex-level comparison for binary files
- **Image diff** -- overlay comparison for image files
- **Directory diff** -- recursive directory comparison with status indicators
- **3-Way Merge** -- diff3-based merge with per-conflict Accept Left/Right/Both
- **Folder sync** -- bidirectional and unidirectional synchronization, local and remote
- **Diff heatmap** -- treemap visualization of directory comparison results

### Multi-Rename

- **Regex rename** -- search/replace with regular expressions and capture groups
- **Numbering** -- sequential numbering with configurable start, step, and padding
- **Case conversion** -- uppercase, lowercase, title case, sentence case
- **EXIF-based rename** -- use camera date, model, or other EXIF fields in filenames
- **AI rename** -- content-aware rename suggestions using local AI models
- **Preset management** -- save and load rename rule sets
- **Preview** -- real-time preview of rename results before applying
- **Undo** -- revert all renames in a batch

### Git Integration

- **Git status badges** in the file list (modified, added, deleted, untracked, conflict)
- **Branch display** in the path bar for directories inside Git repositories
- **Git Panel** -- full staging, committing, push/pull interface with inline diff viewer
- **Git History** -- per-file commit log with diff viewer and version restore
- **Repository initialization** -- create a new Git repo from the Git Panel

### Developer Tools

- **Inline Terminal** with variable insertion ($F, $D, $S, $f, $e, $n)
- **Log Viewer** -- real-time file tailing with color-coded log levels and keyword filtering
- **Process File Map** -- view open file handles by process or by file using lsof
- **Port / Socket Viewer** -- list listening TCP ports with process identification and kill capability
- **SSH Tunnel Manager** -- create, save, and manage SSH port forwarding profiles
- **Docker Container Explorer** -- browse and edit files inside Docker containers
- **File Monitor** -- real-time FSEvents monitoring with event type filtering

### Inspection and Analysis Tools

- **File X-Ray** -- deep metadata inspection with hierarchical tree and hex dump
- **Checksum verification** -- CRC32, MD5, SHA-1, SHA-256, SHA-512, SHA3, Blake3 with verify-against-hash
- **Folder Size Heatmap** -- treemap visualization of directory contents by file size
- **Large File Finder** -- scan for the biggest files in a directory tree
- **Duplicate File Finder** -- hash-based and AI-enhanced duplicate detection
- **Hex Editor** -- binary file editor with pattern search, Go to Offset, and save
- **File split/merge** -- split large files and reassemble them
- **Batch extension change** -- change file extensions in bulk

### Media Tools

- **Media Converter** -- video conversion with presets (YouTube 1080p/4K, Instagram, TikTok, ProRes)
- **Audio Converter** -- audio conversion with presets (CD Quality, Hi-Res, MP3, AAC, ALAC, FLAC)
- **EXIF Batch Editor** -- edit date, author, copyright, camera, GPS for multiple images
- **PDF Tools** -- merge multiple PDFs, split by page range with thumbnail preview
- **Media Info** -- detailed codec and format information for media files
- **Audio Player** -- built-in audio playback with metadata display
- **Video Preview** -- built-in video playback

### File Viewers and Previews

- **Text preview** with syntax highlighting for 50+ languages
- **Markdown preview** with rendered formatting
- **JSON preview** with collapsible tree view
- **Plist preview** with property list browser
- **CSV preview** with column-aligned table display
- **HTML preview** with rendered web view
- **SVG preview** with vector rendering
- **Office document preview** (Word, Excel, PowerPoint via QuickLook)
- **Font preview** with sample text rendering
- **3D Scene preview** (USDZ, OBJ, STL)
- **Subtitle preview** for SRT and VTT files
- **SQLite preview** with table browser

### AI Features

- **Semantic Search** -- natural language file search using local embeddings and vector database
- **AI Auto-Classify** -- content-aware file classification with folder suggestions
- **Smart Tagging** -- NLP keyword extraction with macOS native tag integration
- **AI Rename** -- intelligent file renaming based on image recognition and document content
- **Duplicate Intelligence** -- perceptual hashing + embedding comparison for near-duplicate detection
- **File Summarization** -- AI-generated text and image summaries
- **Natural Language Commands** -- plain English commands in the Command Palette
- **Organization Recommendations** -- proactive suggestions for file organization
- **All AI processing is local** -- Apple Neural Engine / CoreML, no cloud APIs

### Remote and Cloud Connections

- **FTP** and **FTPS** (FTP over TLS)
- **SFTP** with password, SSH key (RSA, Ed25519), PPK, FIDO2, and 2FA support
- **WebDAV** and **WebDAVS**
- **SMB** (Windows/Samba file sharing)
- **AFP** (Apple Filing Protocol, legacy)
- **NFS** (Network File System)
- **Google Drive** via OAuth2 and Drive API
- **Dropbox** via OAuth2 and Dropbox API
- **OneDrive** via OAuth2 and Microsoft Graph API
- **iCloud Drive** via local mount point
- **Amazon S3** with Signature V4 authentication
- **Backblaze B2** via B2 Cloud Storage API
- **Google Cloud Storage** via JSON API
- **Azure Blob Storage** with Shared Key authentication
- **Connection Manager** with saved connections and cloud drive auto-detection
- **Drag and drop** between local and remote panels

### Automation

- **Command Palette** (Cmd+Shift+P) with fuzzy search across 120+ commands
- **Macro Recorder** -- record, save, and replay file operation sequences with variable substitution
- **Scheduled Tasks** -- cron-based task scheduler integrated with AutomationManager
- **Script Runner** -- execute JavaScript, AppleScript, and shell scripts
- **Automation Manager** with trigger-based automation

### App Management

- **App Uninstaller** -- complete application removal with support file detection (Application Support, Caches, Containers, Preferences, Group Containers)
- **Incremental Backup** -- delta-based backup with change detection (new, modified, unchanged)

### Customization

- **Theme system** with light/dark auto-switching
- **12 built-in theme presets** (Classic Navy, Midnight, Nord, Solarized, and more)
- **Custom Theme Editor** with 20+ color elements
- **Theme sharing** via .ultratheme files
- **File type color coding** with customizable colors per file category
- **Icon theme selection** with multiple icon sets
- **Custom keyboard shortcuts** for 120+ commands with conflict detection
- **Configurable terminal** (shell, font, colors)

### Viewer Window System

- **Independent floating windows** for all viewer tools (NSPanel-based)
- **Multi-instance support** -- open multiple viewers simultaneously
- **ESC to close** all viewer windows
- **ViewerWindowManager** for centralized window lifecycle management

### Plugin System

- **6 plugin types**: Viewer, Packer, Content, FileSystem, Action, AI
- **Plugin SDK** (UnifylPluginSDK package) with manifest, permissions, and XPC isolation
- **Plugin Manager** for installing, enabling/disabling, and configuring plugins
- **Plugin consent system** for security permissions
- **FSEvents-based plugin watcher** for hot-reload during development

### Licensing and Distribution

- **Free tier** with core features (dual pane, basic search, FTP/SFTP, ZIP, terminal, checksum, bookmarks)
- **Pro tier** ($39.99 one-time) with all features including AI, developer tools, media tools, and team management
- **3-day free trial** of Pro features
- **LemonSqueezy** integration for license activation and validation
- **Keychain-based** license storage
- **3-device activation limit** with deactivation support
- **30-day offline grace period**
- **Sparkle auto-updater** for seamless updates

### Companion Features

- **iOS Companion** protocol with WebSocket server for mobile device connection
- **Bonjour advertising** for local network device discovery
- **File transfer** between Mac and iOS devices
- **Clipboard sharing** between devices
- **Pairing with encryption** for secure connections

### Team and Enterprise

- **Team management** with SSO authentication
- **Policy engine** for enforcing organizational rules
- **Audit logging** for tracking file operations
- **Shared bookmarks and themes** across team members
- **MDM configuration** support

### Accessibility

- **VoiceOver support** throughout the interface
- **Keyboard navigation** for all features
- **High contrast** support via system accessibility settings
- **Reduced motion** support

### Localization

- **English** (primary)
- **Korean/CJK** character support throughout (path handling, search, rename)
- Infrastructure for additional languages

---

### Known Issues

- Hex Editor file size limit is 10 MB; larger files are truncated
- MP3 encoding via afconvert may not be available on all systems; install FFmpeg for full support
- Docker Explorer requires Docker Desktop to be installed and running
- SSH Tunnel Manager profiles are stored in UserDefaults (will be migrated to Keychain in a future update)

---

### System Requirements

| Requirement | Specification |
|-------------|---------------|
| Operating System | macOS 14 Sonoma or later |
| Processor | Apple Silicon (recommended) or Intel |
| Memory | 4 GB minimum, 8 GB recommended |
| Disk Space | 150 MB for app, 200-500 MB for AI models |
| Network | Required for license validation and remote connections |
