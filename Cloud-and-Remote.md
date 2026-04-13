# Cloud and Remote Connections

Unifyl supports a wide range of remote file system protocols, cloud storage providers, and object storage services. You can browse, copy, move, and manage remote files as if they were local, using the same dual-pane interface and keyboard shortcuts.

---

## Table of Contents

1. [Overview](#overview)
2. [Supported Protocols](#supported-protocols)
   - [FTP](#ftp)
   - [FTPS](#ftps)
   - [SFTP](#sftp)
   - [WebDAV](#webdav)
   - [SMB](#smb)
   - [AFP](#afp)
   - [NFS](#nfs)
3. [Cloud Providers](#cloud-providers)
   - [Google Drive](#google-drive)
   - [Dropbox](#dropbox)
   - [OneDrive](#onedrive)
   - [iCloud Drive](#icloud-drive)
4. [Object Storage](#object-storage)
   - [Amazon S3](#amazon-s3)
   - [Backblaze B2](#backblaze-b2)
   - [Google Cloud Storage (GCS)](#google-cloud-storage-gcs)
   - [Azure Blob Storage](#azure-blob-storage)
5. [Connection Manager](#connection-manager)
   - [Creating a Connection](#creating-a-connection)
   - [Connection List](#connection-list)
   - [Cloud Drive Auto-Detection](#cloud-drive-auto-detection)
6. [Bookmarking Remote Paths](#bookmarking-remote-paths)
7. [Drag and Drop Between Local and Remote](#drag-and-drop-between-local-and-remote)
8. [VFS Architecture](#vfs-architecture)
9. [Feature Tier](#feature-tier)
10. [Troubleshooting](#troubleshooting)

---

## Overview

Unifyl uses a Virtual File System (VFS) abstraction layer that provides a unified interface across all file system types. Whether you're browsing a local directory, an SFTP server, an S3 bucket, or Google Drive, the experience is consistent:

- Same file list columns (name, size, date, permissions)
- Same keyboard shortcuts for navigation
- Same drag and drop for copying/moving
- Same context menu operations
- Same search and filter capabilities

Remote connections appear in the Connections sidebar and can be opened in either the left or right panel.

---

## Supported Protocols

### FTP

**File Transfer Protocol** -- the classic file transfer protocol.

| Property | Details |
|----------|---------|
| Implementation | `FTPFileSystem` in UnifylFileSystem package |
| Port | 21 (default) |
| Authentication | Username/password |
| Encryption | None (use FTPS for encryption) |
| Features | Browse, upload, download, rename, delete, create directories |
| Tier | Free |

### FTPS

**FTP over TLS/SSL** -- FTP with transport layer security.

| Property | Details |
|----------|---------|
| Implementation | `FTPFileSystem` with TLS mode |
| Port | 990 (implicit) or 21 (explicit/STARTTLS) |
| Authentication | Username/password |
| Encryption | TLS 1.2/1.3 |
| Features | Same as FTP, with encrypted data channel |
| Tier | Pro |

### SFTP

**SSH File Transfer Protocol** -- secure file transfer over SSH.

| Property | Details |
|----------|---------|
| Implementation | `SFTPFileSystem` in UnifylFileSystem package |
| Port | 22 (default) |
| Authentication | Password, SSH key (RSA, Ed25519), PPK (PuTTY keys), FIDO2 hardware keys, 2FA (keyboard-interactive) |
| Encryption | SSH (AES, ChaCha20) |
| Features | Full file operations, permissions, symlinks, file attributes |
| Tier | Free (basic), Pro (key auth, FIDO, 2FA) |

SFTP is the recommended protocol for secure file transfer. It supports:
- Password authentication
- Public key authentication (RSA, Ed25519, ECDSA)
- PuTTY PPK key import
- FIDO2/U2F hardware security keys
- Two-factor authentication via keyboard-interactive

### WebDAV

**Web Distributed Authoring and Versioning** -- HTTP-based file protocol.

| Property | Details |
|----------|---------|
| Implementation | `WebDAVFileSystem` in UnifylFileSystem package |
| Port | 80 (HTTP) or 443 (HTTPS) |
| Authentication | Basic, Digest, or OAuth |
| Encryption | HTTPS |
| Features | Browse, upload, download, rename, delete, create directories, file locking |
| Tier | Pro |

### SMB

**Server Message Block** -- Windows/Samba file sharing protocol.

| Property | Details |
|----------|---------|
| Implementation | `SMBFileSystem` in UnifylFileSystem package |
| Port | 445 |
| Authentication | NTLM, Kerberos |
| Encryption | SMB3 encryption supported |
| Features | Browse, read, write, rename, delete, permissions |
| Tier | Pro |

### AFP

**Apple Filing Protocol** -- Apple's legacy network file sharing protocol.

| Property | Details |
|----------|---------|
| Port | 548 |
| Authentication | Cleartext, Kerberos |
| Notes | Deprecated by Apple in favor of SMB. Included for legacy compatibility with older macOS/Mac OS X servers. |
| Tier | Pro |

### NFS

**Network File System** -- Unix/Linux standard network file system.

| Property | Details |
|----------|---------|
| Port | 2049 |
| Authentication | AUTH_SYS (UID/GID based) |
| Features | Mount-based access, Unix permissions, high throughput for large files |
| Tier | Pro |

---

## Cloud Providers

Cloud providers use OAuth2 authentication managed by the `OAuth2Manager` in the UnifylFileSystem package. Each provider has a dedicated `CloudAPIClient` implementation.

### Google Drive

| Property | Details |
|----------|---------|
| Implementation | `GoogleDriveFileSystem` |
| Authentication | OAuth2 (Google Account) |
| API | Google Drive API v3 |
| Features | Full file operations, shared drives, file versions, Google Workspace files |
| Auto-detected | Yes (if Google Drive for Desktop is installed) |

### Dropbox

| Property | Details |
|----------|---------|
| Implementation | `DropboxFileSystem` |
| Authentication | OAuth2 (Dropbox Account) |
| API | Dropbox API v2 |
| Features | Full file operations, shared folders, file requests |
| Auto-detected | Yes (if Dropbox client is installed) |

### OneDrive

| Property | Details |
|----------|---------|
| Implementation | `OneDriveFileSystem` |
| Authentication | OAuth2 (Microsoft Account) |
| API | Microsoft Graph API |
| Features | Full file operations, SharePoint, shared libraries |
| Auto-detected | Yes (if OneDrive client is installed) |

### iCloud Drive

| Property | Details |
|----------|---------|
| Implementation | Native macOS file system (mounted at `~/Library/Mobile Documents`) |
| Authentication | Apple ID (system-level) |
| Features | Full file operations via local mount point |
| Auto-detected | Yes (always available if signed in) |

iCloud Drive is accessed through its local mount point, so it behaves like a local directory with automatic cloud sync handled by macOS.

---

## Object Storage

Object storage providers use API key authentication with custom request signing.

### Amazon S3

| Property | Details |
|----------|---------|
| Implementation | `S3FileSystem` with `S3Signer` |
| Authentication | AWS Access Key ID + Secret Access Key |
| Signing | AWS Signature V4 |
| Features | List buckets, browse objects, upload, download, delete, multipart upload |
| Tier | Pro |

The S3 implementation includes a full AWS Signature V4 signing implementation (`S3Signer`) for authenticating requests.

### Backblaze B2

| Property | Details |
|----------|---------|
| Implementation | `B2FileSystem` |
| Authentication | Application Key ID + Application Key |
| API | B2 Cloud Storage API |
| Features | List buckets, browse files, upload, download, delete |
| Tier | Pro |

### Google Cloud Storage (GCS)

| Property | Details |
|----------|---------|
| Implementation | `GCSFileSystem` |
| Authentication | Service account JSON key or OAuth2 |
| API | JSON API v1 |
| Features | List buckets, browse objects, upload, download, delete |
| Tier | Pro |

### Azure Blob Storage

| Property | Details |
|----------|---------|
| Implementation | `AzureBlobFileSystem` with `AzureSigner` |
| Authentication | Storage account name + access key |
| Signing | Azure Shared Key |
| Features | List containers, browse blobs, upload, download, delete |
| Tier | Pro |

---

## Connection Manager

### Creating a Connection

1. Open the Connections panel from the sidebar
2. Click the **+** button to open the "New Connection" sheet
3. Fill in the connection details:
   - **Protocol**: Select from FTP, FTPS, SFTP, WebDAV, SMB, S3, B2, GCS, Azure, Google Drive, Dropbox, OneDrive
   - **Hostname/Endpoint**: Server address or API endpoint
   - **Port**: Auto-filled based on protocol, customizable
   - **Username**: Login username or access key ID
   - **Password/Key**: Password, secret key, or path to SSH key file
   - **Display name**: A friendly name for the bookmark
   - **Initial path**: Starting directory after connection
4. Click **Connect** to test the connection and save it
5. The connection appears in the Connections sidebar

### Connection List

The Connections panel displays two sections:

**Cloud Drives** (auto-detected):
- Shows locally mounted cloud drives (Google Drive, Dropbox, OneDrive, iCloud Drive)
- Detected by the `CloudMountScanner` which checks for known mount points
- Click to navigate to the cloud drive in the active panel
- Right-click to open in the left or right panel specifically

**Remote Connections** (user-configured):
- Shows all saved remote connections
- Each entry displays the connection name, protocol, and hostname
- Click to connect and browse
- Context menu options: Open in Left/Right Panel, Edit, Delete
- Connection settings are persisted and restored between sessions

### Cloud Drive Auto-Detection

The `CloudMountScanner` periodically checks for mounted cloud drives:

- **Google Drive**: Checks for `/Volumes/GoogleDrive` and `~/Google Drive`
- **Dropbox**: Checks for `~/Dropbox`
- **OneDrive**: Checks for `~/Library/CloudStorage/OneDrive-*`
- **iCloud Drive**: Checks for `~/Library/Mobile Documents/com~apple~CloudDocs`

Detected drives appear automatically in the Cloud Drives section without manual configuration.

---

## Bookmarking Remote Paths

Remote paths can be bookmarked just like local paths:

1. Navigate to a remote directory
2. Use **Go > Add Bookmark** or `Cmd+D`
3. The bookmark stores the connection details and path
4. Access bookmarks from the Go menu or bookmark sidebar

Bookmarks are saved using Security-Scoped Bookmarks for local paths and connection ID + remote path for remote connections.

---

## Drag and Drop Between Local and Remote

Unifyl supports seamless drag and drop between local and remote panels:

| Source | Destination | Operation |
|--------|-------------|-----------|
| Local panel | Remote panel | Upload |
| Remote panel | Local panel | Download |
| Remote panel | Remote panel (same server) | Server-side move/copy |
| Remote panel | Remote panel (different server) | Download + Upload (via local temp) |

Transfer operations:
- Show progress in the Operation Queue bar at the bottom
- Support pause/resume for large transfers
- Can be queued and managed via the Queue Manager
- Respect the speed limit setting if configured

---

## VFS Architecture

All file system implementations conform to the `VFSProvider` protocol defined in UnifylCore:

```
VFSProvider (protocol)
├── LocalFileSystem      — macOS native file system
├── FTPFileSystem        — FTP/FTPS
├── SFTPFileSystem       — SFTP over SSH
├── WebDAVFileSystem     — WebDAV/CalDAV
├── SMBFileSystem        — Windows/Samba shares
├── S3FileSystem         — Amazon S3-compatible
├── B2FileSystem         — Backblaze B2
├── GCSFileSystem        — Google Cloud Storage
├── AzureBlobFileSystem  — Azure Blob Storage
├── GoogleDriveFileSystem — Google Drive API
├── DropboxFileSystem    — Dropbox API
├── OneDriveFileSystem   — Microsoft Graph API
└── RCloneFileSystem     — rclone backend (fallback)
```

The VFS abstraction ensures that all file operations (list, read, write, delete, rename, create directory, get attributes) work identically regardless of the underlying storage backend.

Remote connections also support:
- `FileWatcher` for local file systems (FSEvents)
- `RemotePollingWatcher` for remote file systems (periodic refresh)

---

## Feature Tier

| Feature | Tier |
|---------|------|
| FTP/SFTP (basic) | Free |
| FTPS, WebDAV, SMB, AFP, NFS | Pro |
| SSH key auth, FIDO, 2FA | Pro |
| Google Drive, Dropbox, OneDrive | Pro |
| S3, B2, GCS, Azure Blob | Pro |
| iCloud Drive (local mount) | Free |

---

## Troubleshooting

### Connection fails with "Network error"

- Verify the hostname and port are correct
- Check that the server is reachable (try `ping` or `telnet` from Terminal)
- Ensure your firewall allows outbound connections on the required port
- For SFTP, verify the SSH service is running on the server

### SFTP key authentication fails

- Ensure the private key file is readable by your user
- Check the key format (OpenSSH, PEM, or PPK supported)
- Verify the public key is in the server's `~/.ssh/authorized_keys`
- For passphrase-protected keys, Unifyl will prompt for the passphrase

### Cloud drive not appearing

- Ensure the cloud client application is installed and running
- Check that you are signed in to the cloud service
- The CloudMountScanner checks specific mount points; if your cloud client uses a non-standard location, it may not be detected
- Try the Rescan button or manually create a connection

### S3 connection returns "Access Denied"

- Verify your Access Key ID and Secret Access Key
- Check that the IAM user/role has sufficient permissions (s3:ListBucket, s3:GetObject, s3:PutObject)
- Ensure the bucket region matches the endpoint configured in the connection
- Check for bucket policies that may restrict access

### Transfers are slow

- Check your network bandwidth (speed test)
- For SFTP, enable compression if supported
- Large numbers of small files are slower than fewer large files due to per-file overhead
- Object storage (S3, B2, etc.) has higher latency than direct protocols (SFTP, SMB)
- Consider using the speed limit setting to prevent saturating your connection
