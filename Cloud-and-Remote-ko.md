# 클라우드 및 원격 연결

Unifyl은 다양한 원격 파일 시스템 프로토콜, 클라우드 스토리지 프로바이더, 객체 스토리지 서비스를 지원합니다. 동일한 듀얼 패인 인터페이스와 키보드 단축키를 사용하여 원격 파일을 마치 로컬 파일처럼 탐색, 복사, 이동 및 관리할 수 있습니다.

---

## 목차

1. [개요](#overview)
2. [지원되는 프로토콜](#supported-protocols)
   - [FTP](#ftp)
   - [FTPS](#ftps)
   - [SFTP](#sftp)
   - [WebDAV](#webdav)
   - [SMB](#smb)
   - [AFP](#afp)
   - [NFS](#nfs)
3. [클라우드 프로바이더](#cloud-providers)
   - [Google Drive](#google-drive)
   - [Dropbox](#dropbox)
   - [OneDrive](#onedrive)
   - [iCloud Drive](#icloud-drive)
4. [객체 스토리지](#object-storage)
   - [Amazon S3](#amazon-s3)
   - [Backblaze B2](#backblaze-b2)
   - [Google Cloud Storage (GCS)](#google-cloud-storage-gcs)
   - [Azure Blob Storage](#azure-blob-storage)
5. [연결 관리자](#connection-manager)
   - [연결 생성하기](#creating-a-connection)
   - [연결 목록](#connection-list)
   - [클라우드 드라이브 자동 감지](#cloud-drive-auto-detection)
6. [원격 경로 북마크](#bookmarking-remote-paths)
7. [로컬과 원격 간 드래그 앤 드롭](#drag-and-drop-between-local-and-remote)
8. [VFS 아키텍처](#vfs-architecture)
9. [기능 등급](#feature-tier)
10. [문제 해결](#troubleshooting)

---

## 개요

Unifyl은 모든 파일 시스템 유형에 통합된 인터페이스를 제공하는 Virtual File System(VFS) 추상화 레이어를 사용합니다. 로컬 디렉토리, SFTP 서버, S3 버킷, 또는 Google Drive 어느 것을 탐색하더라도 경험이 일관됩니다.

- 동일한 파일 목록 컬럼(이름, 크기, 날짜, 권한)
- 동일한 내비게이션 키보드 단축키
- 복사/이동을 위한 동일한 드래그 앤 드롭
- 동일한 컨텍스트 메뉴 작업
- 동일한 검색 및 필터 기능

원격 연결은 Connections 사이드바에 표시되며 왼쪽 또는 오른쪽 패널에서 열 수 있습니다.

---

## 지원되는 프로토콜

### FTP

**File Transfer Protocol** -- 고전적인 파일 전송 프로토콜.

| 속성 | 세부사항 |
|----------|---------|
| 구현 | UnifylFileSystem 패키지의 `FTPFileSystem` |
| 포트 | 21(기본) |
| 인증 | 사용자명/비밀번호 |
| 암호화 | 없음(암호화는 FTPS 사용) |
| 기능 | 탐색, 업로드, 다운로드, 리네임, 삭제, 디렉토리 생성 |
| 등급 | Free |

### FTPS

**FTP over TLS/SSL** -- 전송 계층 보안이 있는 FTP.

| 속성 | 세부사항 |
|----------|---------|
| 구현 | TLS 모드의 `FTPFileSystem` |
| 포트 | 990(implicit) 또는 21(explicit/STARTTLS) |
| 인증 | 사용자명/비밀번호 |
| 암호화 | TLS 1.2/1.3 |
| 기능 | FTP와 동일, 암호화된 데이터 채널 |
| 등급 | Pro |

### SFTP

**SSH File Transfer Protocol** -- SSH를 통한 안전한 파일 전송.

| 속성 | 세부사항 |
|----------|---------|
| 구현 | UnifylFileSystem 패키지의 `SFTPFileSystem` |
| 포트 | 22(기본) |
| 인증 | 비밀번호, SSH 키(RSA, Ed25519), PPK(PuTTY 키), FIDO2 하드웨어 키, 2FA(keyboard-interactive) |
| 암호화 | SSH(AES, ChaCha20) |
| 기능 | 전체 파일 작업, 권한, 심볼릭 링크, 파일 속성 |
| 등급 | Free(기본), Pro(키 인증, FIDO, 2FA) |

SFTP는 안전한 파일 전송에 권장되는 프로토콜입니다. 다음을 지원합니다.
- 비밀번호 인증
- 공개 키 인증(RSA, Ed25519, ECDSA)
- PuTTY PPK 키 가져오기
- FIDO2/U2F 하드웨어 보안 키
- keyboard-interactive를 통한 2단계 인증

### WebDAV

**Web Distributed Authoring and Versioning** -- HTTP 기반 파일 프로토콜.

| 속성 | 세부사항 |
|----------|---------|
| 구현 | UnifylFileSystem 패키지의 `WebDAVFileSystem` |
| 포트 | 80(HTTP) 또는 443(HTTPS) |
| 인증 | Basic, Digest, 또는 OAuth |
| 암호화 | HTTPS |
| 기능 | 탐색, 업로드, 다운로드, 리네임, 삭제, 디렉토리 생성, 파일 잠금 |
| 등급 | Pro |

### SMB

**Server Message Block** -- Windows/Samba 파일 공유 프로토콜.

| 속성 | 세부사항 |
|----------|---------|
| 구현 | UnifylFileSystem 패키지의 `SMBFileSystem` |
| 포트 | 445 |
| 인증 | NTLM, Kerberos |
| 암호화 | SMB3 암호화 지원 |
| 기능 | 탐색, 읽기, 쓰기, 리네임, 삭제, 권한 |
| 등급 | Pro |

### AFP

**Apple Filing Protocol** -- Apple의 레거시 네트워크 파일 공유 프로토콜.

| 속성 | 세부사항 |
|----------|---------|
| 포트 | 548 |
| 인증 | Cleartext, Kerberos |
| 참고 | Apple이 SMB를 선호하여 폐기 예정. 구형 macOS/Mac OS X 서버와의 레거시 호환성을 위해 포함. |
| 등급 | Pro |

### NFS

**Network File System** -- Unix/Linux 표준 네트워크 파일 시스템.

| 속성 | 세부사항 |
|----------|---------|
| 포트 | 2049 |
| 인증 | AUTH_SYS(UID/GID 기반) |
| 기능 | 마운트 기반 액세스, Unix 권한, 대용량 파일에 대한 높은 처리량 |
| 등급 | Pro |

---

## 클라우드 프로바이더

클라우드 프로바이더는 UnifylFileSystem 패키지의 `OAuth2Manager`가 관리하는 OAuth2 인증을 사용합니다. 각 프로바이더에는 전용 `CloudAPIClient` 구현이 있습니다.

### Google Drive

| 속성 | 세부사항 |
|----------|---------|
| 구현 | `GoogleDriveFileSystem` |
| 인증 | OAuth2(Google 계정) |
| API | Google Drive API v3 |
| 기능 | 전체 파일 작업, 공유 드라이브, 파일 버전, Google Workspace 파일 |
| 자동 감지 | 예(Google Drive for Desktop이 설치된 경우) |

### Dropbox

| 속성 | 세부사항 |
|----------|---------|
| 구현 | `DropboxFileSystem` |
| 인증 | OAuth2(Dropbox 계정) |
| API | Dropbox API v2 |
| 기능 | 전체 파일 작업, 공유 폴더, 파일 요청 |
| 자동 감지 | 예(Dropbox 클라이언트가 설치된 경우) |

### OneDrive

| 속성 | 세부사항 |
|----------|---------|
| 구현 | `OneDriveFileSystem` |
| 인증 | OAuth2(Microsoft 계정) |
| API | Microsoft Graph API |
| 기능 | 전체 파일 작업, SharePoint, 공유 라이브러리 |
| 자동 감지 | 예(OneDrive 클라이언트가 설치된 경우) |

### iCloud Drive

| 속성 | 세부사항 |
|----------|---------|
| 구현 | 네이티브 macOS 파일 시스템(`~/Library/Mobile Documents`에 마운트) |
| 인증 | Apple ID(시스템 레벨) |
| 기능 | 로컬 마운트 포인트를 통한 전체 파일 작업 |
| 자동 감지 | 예(로그인되어 있으면 항상 사용 가능) |

iCloud Drive는 로컬 마운트 포인트를 통해 액세스되므로 macOS가 처리하는 자동 클라우드 동기화와 함께 로컬 디렉토리처럼 동작합니다.

---

## 객체 스토리지

객체 스토리지 프로바이더는 커스텀 요청 서명이 있는 API 키 인증을 사용합니다.

### Amazon S3

| 속성 | 세부사항 |
|----------|---------|
| 구현 | `S3Signer`가 있는 `S3FileSystem` |
| 인증 | AWS Access Key ID + Secret Access Key |
| 서명 | AWS Signature V4 |
| 기능 | 버킷 목록, 객체 탐색, 업로드, 다운로드, 삭제, 멀티파트 업로드 |
| 등급 | Pro |

S3 구현은 요청 인증을 위한 완전한 AWS Signature V4 서명 구현(`S3Signer`)을 포함합니다.

### Backblaze B2

| 속성 | 세부사항 |
|----------|---------|
| 구현 | `B2FileSystem` |
| 인증 | Application Key ID + Application Key |
| API | B2 Cloud Storage API |
| 기능 | 버킷 목록, 파일 탐색, 업로드, 다운로드, 삭제 |
| 등급 | Pro |

### Google Cloud Storage (GCS)

| 속성 | 세부사항 |
|----------|---------|
| 구현 | `GCSFileSystem` |
| 인증 | 서비스 계정 JSON 키 또는 OAuth2 |
| API | JSON API v1 |
| 기능 | 버킷 목록, 객체 탐색, 업로드, 다운로드, 삭제 |
| 등급 | Pro |

### Azure Blob Storage

| 속성 | 세부사항 |
|----------|---------|
| 구현 | `AzureSigner`가 있는 `AzureBlobFileSystem` |
| 인증 | 스토리지 계정 이름 + 액세스 키 |
| 서명 | Azure Shared Key |
| 기능 | 컨테이너 목록, 블롭 탐색, 업로드, 다운로드, 삭제 |
| 등급 | Pro |

---

## 연결 관리자

### 연결 생성하기

1. 사이드바에서 Connections 패널 열기
2. **+** 버튼을 클릭하여 "New Connection" 시트 열기
3. 연결 세부사항 입력:
   - **Protocol**: FTP, FTPS, SFTP, WebDAV, SMB, S3, B2, GCS, Azure, Google Drive, Dropbox, OneDrive에서 선택
   - **Hostname/Endpoint**: 서버 주소 또는 API 엔드포인트
   - **Port**: 프로토콜에 따라 자동 입력, 커스터마이즈 가능
   - **Username**: 로그인 사용자명 또는 액세스 키 ID
   - **Password/Key**: 비밀번호, 비밀 키, 또는 SSH 키 파일 경로
   - **Display name**: 북마크용 친근한 이름
   - **Initial path**: 연결 후 시작 디렉토리
4. **Connect**를 클릭하여 연결을 테스트하고 저장
5. 연결이 Connections 사이드바에 나타남

### 연결 목록

Connections 패널은 두 섹션을 표시합니다.

**Cloud Drives**(자동 감지):
- 로컬에 마운트된 클라우드 드라이브를 표시(Google Drive, Dropbox, OneDrive, iCloud Drive)
- 알려진 마운트 포인트를 확인하는 `CloudMountScanner`가 감지
- 클릭하면 활성 패널에서 클라우드 드라이브로 이동
- 우클릭하면 왼쪽 또는 오른쪽 패널에서 명시적으로 열기

**Remote Connections**(사용자 구성):
- 저장된 모든 원격 연결을 표시
- 각 항목에 연결 이름, 프로토콜, 호스트명 표시
- 클릭하면 연결하고 탐색
- 컨텍스트 메뉴 옵션: Open in Left/Right Panel, Edit, Delete
- 연결 설정은 영속되며 세션 간에 복원됨

### 클라우드 드라이브 자동 감지

`CloudMountScanner`는 마운트된 클라우드 드라이브를 주기적으로 확인합니다.

- **Google Drive**: `/Volumes/GoogleDrive` 및 `~/Google Drive` 확인
- **Dropbox**: `~/Dropbox` 확인
- **OneDrive**: `~/Library/CloudStorage/OneDrive-*` 확인
- **iCloud Drive**: `~/Library/Mobile Documents/com~apple~CloudDocs` 확인

감지된 드라이브는 수동 구성 없이 Cloud Drives 섹션에 자동으로 나타납니다.

---

## 원격 경로 북마크

원격 경로는 로컬 경로와 마찬가지로 북마크할 수 있습니다.

1. 원격 디렉토리로 이동
2. **Go > Add Bookmark** 또는 `Cmd+D` 사용
3. 북마크는 연결 세부사항과 경로를 저장
4. Go 메뉴 또는 북마크 사이드바에서 북마크 액세스

북마크는 로컬 경로의 경우 Security-Scoped Bookmark, 원격 연결의 경우 연결 ID + 원격 경로를 사용하여 저장됩니다.

---

## 로컬과 원격 간 드래그 앤 드롭

Unifyl은 로컬과 원격 패널 간의 매끄러운 드래그 앤 드롭을 지원합니다.

| 소스 | 대상 | 작업 |
|--------|-------------|-----------|
| 로컬 패널 | 원격 패널 | 업로드 |
| 원격 패널 | 로컬 패널 | 다운로드 |
| 원격 패널 | 원격 패널(동일 서버) | 서버 측 이동/복사 |
| 원격 패널 | 원격 패널(다른 서버) | 다운로드 + 업로드(로컬 임시 경유) |

전송 작업:
- 하단의 Operation Queue 바에 진행률 표시
- 대용량 전송에 대한 일시 정지/재개 지원
- Queue Manager를 통해 큐에 추가 및 관리 가능
- 구성된 경우 속도 제한 설정 준수

---

## VFS 아키텍처

모든 파일 시스템 구현은 UnifylCore에 정의된 `VFSProvider` 프로토콜을 따릅니다.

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

VFS 추상화는 기본 스토리지 백엔드에 관계없이 모든 파일 작업(목록, 읽기, 쓰기, 삭제, 리네임, 디렉토리 생성, 속성 가져오기)이 동일하게 동작하도록 보장합니다.

원격 연결도 다음을 지원합니다.
- 로컬 파일 시스템용 `FileWatcher`(FSEvents)
- 원격 파일 시스템용 `RemotePollingWatcher`(주기적 새로 고침)

---

## 기능 등급

| 기능 | 등급 |
|---------|------|
| FTP/SFTP(기본) | Free |
| FTPS, WebDAV, SMB, AFP, NFS | Pro |
| SSH 키 인증, FIDO, 2FA | Pro |
| Google Drive, Dropbox, OneDrive | Pro |
| S3, B2, GCS, Azure Blob | Pro |
| iCloud Drive(로컬 마운트) | Free |

---

## 문제 해결

### "Network error"로 연결 실패

- 호스트명과 포트가 올바른지 확인
- 서버에 도달 가능한지 확인(터미널에서 `ping` 또는 `telnet` 시도)
- 방화벽이 필요한 포트의 아웃바운드 연결을 허용하는지 확인
- SFTP의 경우 서버에서 SSH 서비스가 실행 중인지 확인

### SFTP 키 인증 실패

- 개인 키 파일이 사용자가 읽을 수 있는지 확인
- 키 형식 확인(OpenSSH, PEM, 또는 PPK 지원)
- 공개 키가 서버의 `~/.ssh/authorized_keys`에 있는지 확인
- 암호 보호된 키의 경우 Unifyl이 암호를 묻습니다

### 클라우드 드라이브가 나타나지 않음

- 클라우드 클라이언트 애플리케이션이 설치되어 실행 중인지 확인
- 클라우드 서비스에 로그인되어 있는지 확인
- CloudMountScanner는 특정 마운트 포인트를 확인합니다. 클라우드 클라이언트가 비표준 위치를 사용하면 감지되지 않을 수 있습니다
- Rescan 버튼을 시도하거나 수동으로 연결을 생성하세요

### S3 연결이 "Access Denied" 반환

- Access Key ID와 Secret Access Key 확인
- IAM 사용자/역할이 충분한 권한을 갖는지 확인(s3:ListBucket, s3:GetObject, s3:PutObject)
- 버킷 리전이 연결에 구성된 엔드포인트와 일치하는지 확인
- 액세스를 제한할 수 있는 버킷 정책 확인

### 전송 속도가 느림

- 네트워크 대역폭 확인(속도 테스트)
- SFTP의 경우 지원되는 경우 압축 활성화
- 적은 수의 대용량 파일보다 많은 수의 작은 파일이 파일별 오버헤드 때문에 더 느림
- 객체 스토리지(S3, B2 등)는 직접 프로토콜(SFTP, SMB)보다 지연 시간이 높음
- 연결을 포화시키지 않으려면 속도 제한 설정 사용 고려
