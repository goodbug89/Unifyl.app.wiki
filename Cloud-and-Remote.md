# Cloud and Remote Connections

Unifyl connects to file servers (FTP, FTPS, SFTP, WebDAV, SMB), object storage (Amazon S3 and S3-compatible services, Backblaze B2, Google Cloud Storage, Azure Blob Storage) and, in the Direct edition, Google Drive, Dropbox and OneDrive through rclone. A remote folder opens in a normal panel, so you browse it with the same keyboard navigation you use for local folders.

---

## Table of Contents

1. [Overview](#overview)
2. [Supported Protocols](#supported-protocols)
   - [FTP](#ftp)
   - [FTPS](#ftps)
   - [SFTP](#sftp)
   - [WebDAV](#webdav)
   - [SMB](#smb)
3. [Cloud Providers](#cloud-providers)
   - [Google Drive, Dropbox, OneDrive (rclone)](#google-drive-dropbox-onedrive-rclone)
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
6. [Copying Between Local and Remote](#copying-between-local-and-remote)
7. [VFS Architecture](#vfs-architecture)
8. [Feature Tier](#feature-tier)
9. [Troubleshooting](#troubleshooting)

---

## Overview

Unifyl uses a Virtual File System (VFS) abstraction layer that gives every backend the same interface. Whether a panel shows a local directory, an SFTP server or an S3 bucket:

- The same panel, file list and keyboard navigation
- The same basic file operations: browse, rename, delete, create folders
- Copy (F5) between a remote panel and a local panel uploads or downloads

Saved connections appear in the Connections sidebar (toggle it with the server icon on the left of the toolbar) and can be opened in either the left or right panel.

---

## Supported Protocols

### FTP

**File Transfer Protocol** -- the classic file transfer protocol.

| Property | Details |
|----------|---------|
| Implementation | `FTPFileSystem` in UnifylFileSystem package (uses `/usr/bin/curl`) |
| Port | 21 (default) |
| Authentication | Username/password, or Anonymous |
| Encryption | None (use FTPS for encryption) |
| Features | Browse, upload, download, rename, delete, create directories |
| Tier | Free |

### FTPS

**FTP over TLS** -- FTP with transport layer security.

| Property | Details |
|----------|---------|
| Implementation | `FTPFileSystem` with an `ftps://` URL |
| Port | 990 (default, implicit TLS) |
| Authentication | Username/password, or Anonymous |
| Encryption | TLS is required; the connection is not made in the clear |
| Features | Same as FTP |
| Tier | Free |

### SFTP

**SSH File Transfer Protocol** -- secure file transfer over SSH.

| Property | Details |
|----------|---------|
| Implementation | `SFTPFileSystem` in UnifylFileSystem package (uses the system `/usr/bin/ssh` and `scp`) |
| Port | 22 (default) |
| Authentication | Password or SSH key file |
| Encryption | SSH |
| Features | Browse, upload, download, rename, delete, create directories; transfers keep modification times |
| Tier | Free |

For key authentication, choose **SSH Key** under Auth and enter the path to your private key in **Key file** (or click **Browse**). A new server's host key is accepted automatically on the first connection. In the Mac App Store edition, pick the key with **Browse** — that edition can only read a file you choose there, and the choice is remembered across relaunches.

If a server's key later changes (after a reinstall, for instance), the connection is refused and the panel says so. If you expected the change, right-click the saved connection, choose **Forget Host Key** and connect again; if you did not, do not connect.

### WebDAV

**Web Distributed Authoring and Versioning** -- HTTP-based file protocol.

| Property | Details |
|----------|---------|
| Implementation | `WebDAVFileSystem` in UnifylFileSystem package (uses `/usr/bin/curl`) |
| Port | 443 with **Use TLS (https)** on, 80 with it off — it follows the checkbox until you type your own |
| Authentication | Username/password, or Anonymous |
| Encryption | **Use TLS (https)** checkbox, on by default. When it is off, the sheet warns "Password sent unencrypted" |
| Features | Browse, upload, download, rename, delete, create directories |
| Tier | Pro, direct download only. The Mac App Store edition cannot run `smbclient` (the sandbox blocks Homebrew's folder); there, connect in Finder (Go ▸ Connect to Server…, `smb://server/share`) and open the share under `/Volumes` |

### SMB

**Server Message Block** -- Windows/Samba file sharing protocol.

| Property | Details |
|----------|---------|
| Implementation | `SMBFileSystem` in UnifylFileSystem package (uses the `smbclient` command-line tool) |
| Port | 445 |
| Authentication | Username/password, or Anonymous |
| Requirement | `smbclient` is not part of macOS. Install Samba with Homebrew (`brew install samba`); without it the connection fails with "SMB needs the smbclient tool, which macOS doesn't include." |
| Features | Browse, upload, download, rename, delete, create directories |
| Tier | Pro |

---

## Cloud Providers

### Google Drive, Dropbox, OneDrive (rclone)

The **Google Drive**, **Dropbox** and **OneDrive** connection types are backed by [rclone](https://rclone.org) (`RCloneFileSystem`). Unifyl does not sign in to these services itself; rclone holds the authorization.

| Property | Details |
|----------|---------|
| Implementation | `RCloneFileSystem` (runs the `rclone` command-line tool) |
| Requirement | rclone installed with Homebrew (`brew install rclone`) and a remote set up with `rclone config` |
| Fields | **Remote**: the rclone remote name you configured (e.g. `gdrive`); **Path**: the folder inside the remote |
| Edition | Direct only -- these types are not offered in the Mac App Store edition |
| Tier | Pro |

The New Connection sheet shows a "Requires rclone" note with these steps when you pick one of these types.

### iCloud Drive

iCloud Drive is not a connection type. It is a local folder synced by macOS (`~/Library/Mobile Documents/com~apple~CloudDocs`), so you browse it like any other local folder. It is free.

---

## Object Storage

Object storage connections use native HTTPS requests with request signing -- no AWS CLI or other tool is needed.

### Amazon S3

| Property | Details |
|----------|---------|
| Implementation | `S3FileSystem` with `S3Signer` |
| Fields | **Bucket**, **Region** (default `us-east-1`), **Prefix** (starting folder), **Endpoint** (optional) |
| Authentication | **Access Keys**: Access Key + Secret Key |
| Signing | AWS Signature V4 |
| S3-compatible services | Pick one from **Service**, or choose Other and enter its URL in **Endpoint** (see below) |
| Features | Browse objects, upload, download, rename, delete, create folders |
| Tier | Pro |

#### S3-compatible services

The S3 connection sheet has a **Service** menu that fills in the region and endpoint for S3-compatible providers:

| Service | Region filled in |
|---|---|
| Amazon S3 | `us-east-1` (change as needed) |
| NAVER Cloud Object Storage | `kr-standard` |
| KakaoCloud Object Storage | `kr-central-2` |
| Cloudflare R2 | `auto` (endpoint needs your account ID) |
| Wasabi | `us-east-1` |
| DigitalOcean Spaces | `us-east-1` (endpoint per data centre) |
| Other (S3-compatible) | enter region and endpoint by hand |

Unifyl addresses buckets path-style (`endpoint/bucket/key`), so services that accept only virtual-hosted requests — Alibaba OSS, Tencent COS, Baidu BOS — are not listed. An endpoint that is not a full `https://` address is refused when you save, with the reason.

### Backblaze B2

| Property | Details |
|----------|---------|
| Implementation | `B2FileSystem` (B2's S3-compatible API, through `S3FileSystem`) |
| Fields | **Bucket**, **Region** (default `us-west-004` — use the region in your bucket's endpoint, e.g. `eu-central-003`), **Prefix**; **Access Key**: Application Key ID; **Secret Key**: Application Key |
| Features | Browse, upload, download, rename, delete, create folders |
| Tier | Pro |

### Google Cloud Storage (GCS)

| Property | Details |
|----------|---------|
| Implementation | `GCSFileSystem` (Cloud Storage's S3-compatible interoperability API at `storage.googleapis.com`) |
| Fields | **Bucket**, **Prefix**; **Access Key**: HMAC access ID; **Secret Key**: HMAC secret |
| Authentication | HMAC keys (GCP Console > Cloud Storage > Settings > Interoperability) -- not service-account JSON or OAuth |
| Features | Browse, upload, download, rename, delete, create folders |
| Tier | Pro |

### Azure Blob Storage

| Property | Details |
|----------|---------|
| Implementation | `AzureBlobFileSystem` with `AzureSigner` |
| Fields | **Host**: container name; **Username**: storage account name; **Password**: account access key |
| Signing | Azure Shared Key |
| Features | Browse blobs, upload, download, rename, delete, create folders |
| Tier | Pro |

---

## Connection Manager

### Creating a Connection

1. Choose **Go > Connect to Server…** (`Cmd+K`), or click **+** at the top of the Connections sidebar
2. The **New Remote Connection** sheet opens
3. Fill in the connection details:
   - **Name**: Optional display name
   - **Protocol**: SFTP, FTP, FTPS, WebDAV, SMB, S3, B2, GCS, AzureBlob, Google Drive, Dropbox, OneDrive. Pro protocols are marked "(PRO)" in the list, and picking one on the Free tier shows the upgrade prompt right away
   - **Host** and **Port**: Server address; the port is filled in from the protocol and can be changed (S3 shows Bucket / Region / Prefix / Endpoint instead; rclone types show Remote / Path)
   - **Path**: Starting directory after connecting
   - **Auth**: Password, SSH Key (SFTP only) or Anonymous, with **Username** and **Password** or **Key file**
4. Optionally click **Test Connection** (SFTP, FTP and FTPS only; not available in the Mac App Store edition)
5. Click **Connect** -- the connection is saved and opened in the active panel
6. The connection appears in the Connections sidebar

Passwords are stored in the macOS Keychain, not in the saved connection list.

### Connection List

The Connections sidebar has two sections:

**Cloud Drives** (auto-detected, Direct edition):
- Shows locally synced cloud folders (see below)
- Click a row (or select it and press Return) to open it in the active panel
- Right-click for **Open in Left Panel** / **Open in Right Panel**

**Remote Connections** (user-configured):
- Shows all saved remote connections
- Each entry displays the connection name, protocol, and host (with port)
- Click a row (or select it and press Return) to connect in the active panel
- Context menu: **Connect in Left Panel**, **Connect in Right Panel**, **Edit**, **Delete** (asks for confirmation)
- While the active panel is connected, a **Disconnect** button appears at the bottom of the sidebar
- Connections are saved and restored between sessions

### Cloud Drive Auto-Detection

When Unifyl launches, it looks for cloud folders synced by their desktop clients:

- Every folder in `~/Library/CloudStorage` (Google Drive, OneDrive, Dropbox, Box and other File Provider clients)
- `~/Dropbox`, `~/Google Drive` and `~/OneDrive` (older client locations)

Detected folders appear in the Cloud Drives section without manual configuration. The Mac App Store edition does not scan, so this section does not appear there.

---

## Copying Between Local and Remote

| Source | Destination | Operation |
|--------|-------------|-----------|
| Local panel (or Finder) | Remote panel | Drag and drop or Copy (F5) uploads |
| Remote panel | Local panel | Copy (F5) downloads |
| Remote panel | Remote panel | Not supported -- download to a local folder first, then upload |

Notes:
- Items on a remote connection can't be dragged out of the panel; use Copy (F5) to download them
- Move (F6) across a remote boundary copies the files; delete the originals yourself once you've checked they arrived
- Transfers show progress and can be cancelled

---

## VFS Architecture

All file system implementations conform to the `VFSProvider` protocol defined in UnifylCore:

```
VFSProvider (protocol)
├── LocalFileSystem       — macOS native file system
├── FTPFileSystem         — FTP/FTPS (curl)
├── SFTPFileSystem        — SFTP over SSH (ssh/scp)
├── WebDAVFileSystem      — WebDAV (curl)
├── SMBFileSystem         — Windows/Samba shares (smbclient)
├── S3FileSystem          — Amazon S3 and S3-compatible
├── B2FileSystem          — Backblaze B2 (S3-compatible API)
├── GCSFileSystem         — Google Cloud Storage (S3-compatible API)
├── AzureBlobFileSystem   — Azure Blob Storage
└── RCloneFileSystem      — Google Drive / Dropbox / OneDrive via rclone
```

The VFS abstraction ensures that file operations (list, copy, move, delete, rename, create directory, upload, download) go through the same interface regardless of the underlying storage backend.

---

## Feature Tier

| Feature | Tier |
|---------|------|
| FTP, FTPS, SFTP (including SSH key auth) | Free |
| WebDAV, SMB | Pro |
| Google Drive, Dropbox, OneDrive (rclone, Direct only) | Pro |
| S3, B2, GCS, Azure Blob | Pro |
| iCloud Drive (local folder) | Free |

**Mac App Store edition:** the rclone-based Google Drive, Dropbox and OneDrive types, the Cloud Drives section and Test Connection are not available.

---

## Troubleshooting

### Connection fails

- Verify the hostname and port are correct
- Check that the server is reachable (try `ping` or `nc -z <host> <port>` from Terminal)
- Ensure your firewall allows outbound connections on the required port
- For SFTP, verify the SSH service is running on the server

### SFTP key authentication fails

- Ensure the private key file is readable by your user
- Check that the key works with `ssh -i <key> user@host` in Terminal -- Unifyl uses the same `/usr/bin/ssh`
- Verify the public key is in the server's `~/.ssh/authorized_keys`
- Unifyl does not prompt for a key passphrase

### SMB connection fails immediately

- Install Samba with Homebrew (`brew install samba`) so `smbclient` is available, then reconnect
- Finder's Go > Connect to Server (`smb://`) works without it

### Google Drive / Dropbox / OneDrive won't connect

- Install rclone (`brew install rclone`) and run `rclone config` to authorize the remote
- Enter the remote name exactly as configured in rclone in the **Remote** field

### Cloud drive not appearing

- Ensure the cloud client application is installed and signed in
- The Cloud Drives section is built when Unifyl launches; quit and reopen Unifyl after installing a client
- Folders outside the locations listed above are not detected -- open them as local folders instead

### S3 connection returns "Access Denied"

- Verify your Access Key and Secret Key
- Check that the IAM user/role has sufficient permissions (s3:ListBucket, s3:GetObject, s3:PutObject)
- Ensure the Region field matches the bucket's region
- Check for bucket policies that may restrict access

### Transfers are slow

- Check your network bandwidth (speed test)
- Large numbers of small files are slower than fewer large files due to per-file overhead
- Object storage (S3, B2, etc.) has higher latency than direct protocols (SFTP, SMB)
