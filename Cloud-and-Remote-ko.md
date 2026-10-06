# 클라우드 및 원격 연결

Unifyl은 파일 서버(FTP, FTPS, SFTP, WebDAV, SMB), 객체 스토리지(Amazon S3 및 S3 호환 서비스, Backblaze B2, Google Cloud Storage, Azure Blob Storage), 그리고 Direct 에디션에서는 rclone을 통한 Google Drive, Dropbox, OneDrive에 연결합니다. 원격 폴더는 일반 패널에 열리므로 로컬 폴더와 같은 키보드 내비게이션으로 탐색할 수 있습니다.

---

## 목차

1. [개요](#개요)
2. [지원되는 프로토콜](#지원되는-프로토콜)
   - [FTP](#ftp)
   - [FTPS](#ftps)
   - [SFTP](#sftp)
   - [WebDAV](#webdav)
   - [SMB](#smb)
3. [클라우드 프로바이더](#클라우드-프로바이더)
   - [Google Drive, Dropbox, OneDrive (rclone)](#google-drive-dropbox-onedrive-rclone)
   - [iCloud Drive](#icloud-drive)
4. [객체 스토리지](#객체-스토리지)
   - [Amazon S3](#amazon-s3)
   - [Backblaze B2](#backblaze-b2)
   - [Google Cloud Storage (GCS)](#google-cloud-storage-gcs)
   - [Azure Blob Storage](#azure-blob-storage)
5. [연결 관리자](#연결-관리자)
   - [연결 생성하기](#연결-생성하기)
   - [연결 목록](#연결-목록)
   - [클라우드 드라이브 자동 감지](#클라우드-드라이브-자동-감지)
6. [로컬과 원격 간 복사](#로컬과-원격-간-복사)
7. [VFS 아키텍처](#vfs-아키텍처)
8. [기능 등급](#기능-등급)
9. [문제 해결](#문제-해결)

---

## 개요

Unifyl은 모든 백엔드에 같은 인터페이스를 제공하는 Virtual File System(VFS) 추상화 레이어를 사용합니다. 패널이 로컬 디렉터리, SFTP 서버, S3 버킷 중 무엇을 보여 주든:

- 같은 패널, 파일 목록, 키보드 내비게이션
- 같은 기본 파일 작업: 탐색, 이름 변경, 삭제, 폴더 생성
- 원격 패널과 로컬 패널 사이의 복사(F5)는 업로드 또는 다운로드로 처리

저장된 연결은 연결 사이드바(툴바 왼쪽의 서버 아이콘 "원격 연결 사이드바"로 켜고 끔)에 표시되며 왼쪽 또는 오른쪽 패널에서 열 수 있습니다.

---

## 지원되는 프로토콜

### FTP

**File Transfer Protocol** -- 고전적인 파일 전송 프로토콜.

| 속성 | 세부사항 |
|----------|---------|
| 구현 | UnifylFileSystem 패키지의 `FTPFileSystem` (`/usr/bin/curl` 사용) |
| 포트 | 21(기본) |
| 인증 | 사용자 이름/암호 또는 익명 |
| 암호화 | 없음(암호화는 FTPS 사용) |
| 기능 | 탐색, 업로드, 다운로드, 이름 변경, 삭제, 디렉터리 생성 |
| 등급 | Free |

### FTPS

**FTP over TLS** -- 전송 계층 보안이 있는 FTP.

| 속성 | 세부사항 |
|----------|---------|
| 구현 | `ftps://` URL을 쓰는 `FTPFileSystem` |
| 포트 | 990(기본, implicit TLS) |
| 인증 | 사용자 이름/암호 또는 익명 |
| 암호화 | TLS 필수 — 평문으로 연결하지 않음 |
| 기능 | FTP와 동일 |
| 등급 | Free |

### SFTP

**SSH File Transfer Protocol** -- SSH를 통한 안전한 파일 전송.

| 속성 | 세부사항 |
|----------|---------|
| 구현 | UnifylFileSystem 패키지의 `SFTPFileSystem` (시스템 `/usr/bin/ssh`와 `scp` 사용) |
| 포트 | 22(기본) |
| 인증 | 암호 또는 SSH 키 파일 |
| 암호화 | SSH |
| 기능 | 탐색, 업로드, 다운로드, 이름 변경, 삭제, 디렉터리 생성. 전송 시 수정 시각 유지 |
| 등급 | Free |

키 인증을 쓰려면 인증에서 **SSH 키**를 고르고 **키 파일**에 개인 키 경로를 입력합니다(또는 **찾아보기**). 처음 연결하는 서버의 호스트 키는 자동으로 수락됩니다. Mac App Store 버전에서는 키를 **찾아보기**로 고르세요. 이 버전은 거기서 고른 파일만 읽을 수 있고, 한 번 고르면 재실행 후에도 기억합니다.

나중에 서버의 키가 바뀌면(예: 서버 재설치) 연결이 거부되고 패널이 그 사실을 알려 줍니다. 예상한 변경이면 저장된 연결을 오른쪽 클릭해 **호스트 키 지우기**를 고른 뒤 다시 연결하고, 예상하지 못한 변경이면 연결하지 마세요.

### WebDAV

**Web Distributed Authoring and Versioning** -- HTTP 기반 파일 프로토콜.

| 속성 | 세부사항 |
|----------|---------|
| 구현 | UnifylFileSystem 패키지의 `WebDAVFileSystem` (`/usr/bin/curl` 사용) |
| 포트 | **TLS(https) 사용**을 켜면 443, 끄면 80 — 직접 입력하기 전까지 체크박스를 따라갑니다 |
| 인증 | 사용자 이름/암호 또는 익명 |
| 암호화 | **TLS(https) 사용** 체크박스, 기본값 켬. 끄면 시트에 "비밀번호가 암호화되지 않고 전송됩니다" 경고 표시 |
| 기능 | 탐색, 업로드, 다운로드, 이름 변경, 삭제, 디렉터리 생성 |
| 등급 | Pro, 직접 다운로드판 전용. Mac App Store판은 `smbclient`를 실행할 수 없습니다(샌드박스가 Homebrew 폴더를 막습니다). 대신 Finder에서 연결한 뒤(이동 ▸ 서버에 연결…, `smb://서버/공유`) `/Volumes` 아래의 공유를 여세요 |

### SMB

**Server Message Block** -- Windows/Samba 파일 공유 프로토콜.

| 속성 | 세부사항 |
|----------|---------|
| 구현 | UnifylFileSystem 패키지의 `SMBFileSystem` (`smbclient` 명령줄 도구 사용) |
| 포트 | 445 |
| 인증 | 사용자 이름/암호 또는 익명 |
| 요구사항 | `smbclient`는 macOS에 포함돼 있지 않습니다. Homebrew로 Samba를 설치하세요(`brew install samba`). 없으면 "SMB에는 smbclient 도구가 필요한데 macOS에는 포함돼 있지 않습니다." 오류로 연결이 실패합니다 |
| 기능 | 탐색, 업로드, 다운로드, 이름 변경, 삭제, 디렉터리 생성 |
| 등급 | Pro |

---

## 클라우드 프로바이더

### Google Drive, Dropbox, OneDrive (rclone)

**Google Drive**, **Dropbox**, **OneDrive** 연결 유형은 [rclone](https://rclone.org)(`RCloneFileSystem`)을 사용합니다. Unifyl이 직접 이 서비스에 로그인하지 않으며, 인증 정보는 rclone이 보관합니다.

| 속성 | 세부사항 |
|----------|---------|
| 구현 | `RCloneFileSystem` (`rclone` 명령줄 도구 실행) |
| 요구사항 | Homebrew로 설치한 rclone(`brew install rclone`)과 `rclone config`로 설정한 원격 |
| 필드 | **원격**: rclone에서 설정한 원격 이름(예: `gdrive`), **경로**: 원격 안의 폴더 |
| 에디션 | Direct 전용 — Mac App Store 에디션에서는 이 유형이 제공되지 않음 |
| 등급 | Pro |

이 유형을 고르면 새 연결 시트에 이 단계를 안내하는 "rclone 필요" 안내가 표시됩니다.

### iCloud Drive

iCloud Drive는 연결 유형이 아닙니다. macOS가 동기화하는 로컬 폴더(`~/Library/Mobile Documents/com~apple~CloudDocs`)이므로 다른 로컬 폴더처럼 탐색합니다. 무료입니다.

---

## 객체 스토리지

객체 스토리지 연결은 요청 서명을 포함한 네이티브 HTTPS 요청을 사용하므로 AWS CLI 같은 별도 도구가 필요 없습니다.

### Amazon S3

| 속성 | 세부사항 |
|----------|---------|
| 구현 | `S3Signer`가 있는 `S3FileSystem` |
| 필드 | **버킷**, **리전**(기본 `us-east-1`), **접두사**(시작 폴더), **엔드포인트**(선택) |
| 인증 | **액세스 키**: 액세스 키 + 시크릿 키 |
| 서명 | AWS Signature V4 |
| S3 호환 서비스 | **서비스**에서 고르거나, 기타를 고르고 **엔드포인트**에 URL 입력(아래 참고) |
| 기능 | 객체 탐색, 업로드, 다운로드, 이름 변경, 삭제, 폴더 생성 |
| 등급 | Pro |

#### S3 호환 서비스

S3 연결 시트의 **서비스** 메뉴에서 고르면 S3 호환 서비스의 리전과 엔드포인트를 채워 줍니다.

| 서비스 | 채워지는 리전 |
|---|---|
| Amazon S3 | `us-east-1` (필요하면 변경) |
| NAVER Cloud Object Storage | `kr-standard` |
| KakaoCloud Object Storage | `kr-central-2` |
| Cloudflare R2 | `auto` (엔드포인트에 계정 ID 필요) |
| Wasabi | `us-east-1` |
| DigitalOcean Spaces | `us-east-1` (데이터센터별 엔드포인트) |
| 기타 (S3 호환) | 리전과 엔드포인트를 직접 입력 |

Unifyl은 버킷을 path-style(`endpoint/bucket/key`)로 요청하므로, virtual-hosted 방식만 받는 서비스(Alibaba OSS, Tencent COS, Baidu BOS)는 목록에 없습니다. 엔드포인트가 완전한 `https://` 주소가 아니면 저장할 때 이유와 함께 거부합니다.

### Backblaze B2

| 속성 | 세부사항 |
|----------|---------|
| 구현 | `B2FileSystem` (`S3FileSystem`을 통한 B2의 S3 호환 API) |
| 필드 | **버킷**, **리전**(기본 `us-west-004` — 버킷 엔드포인트에 있는 리전을 입력, 예: `eu-central-003`), **접두사**, **액세스 키**: Application Key ID, **시크릿 키**: Application Key |
| 기능 | 탐색, 업로드, 다운로드, 이름 변경, 삭제, 폴더 생성 |
| 등급 | Pro |

### Google Cloud Storage (GCS)

| 속성 | 세부사항 |
|----------|---------|
| 구현 | `GCSFileSystem` (`storage.googleapis.com`의 Cloud Storage S3 호환 상호 운용 API) |
| 필드 | **버킷**, **접두사**, **액세스 키**: HMAC 액세스 ID, **시크릿 키**: HMAC 시크릿 |
| 인증 | HMAC 키(GCP Console > Cloud Storage > Settings > Interoperability) — 서비스 계정 JSON이나 OAuth가 아님 |
| 기능 | 탐색, 업로드, 다운로드, 이름 변경, 삭제, 폴더 생성 |
| 등급 | Pro |

### Azure Blob Storage

| 속성 | 세부사항 |
|----------|---------|
| 구현 | `AzureSigner`가 있는 `AzureBlobFileSystem` |
| 필드 | **호스트**: 컨테이너 이름, **사용자 이름**: 스토리지 계정 이름, **암호**: 계정 액세스 키 |
| 서명 | Azure Shared Key |
| 기능 | 블롭 탐색, 업로드, 다운로드, 이름 변경, 삭제, 폴더 생성 |
| 등급 | Pro |

---

## 연결 관리자

### 연결 생성하기

1. **이동 > 서버에 연결…**(`Cmd+K`)을 선택하거나 연결 사이드바 위쪽의 **+**를 클릭
2. **New Remote Connection** 시트가 열림
3. 연결 세부사항 입력:
   - **이름**: 표시 이름(선택)
   - **프로토콜**: SFTP, FTP, FTPS, WebDAV, SMB, S3, B2, GCS, AzureBlob, Google Drive, Dropbox, OneDrive. Pro 프로토콜은 목록에 "(PRO)"로 표시되며, Free 등급에서 고르면 곧바로 업그레이드 안내가 표시됨
   - **호스트**와 **포트**: 서버 주소. 포트는 프로토콜에 맞춰 채워지며 바꿀 수 있음(S3는 대신 버킷 / 리전 / 접두사 / 엔드포인트, rclone 유형은 원격 / 경로 표시)
   - **경로**: 연결 후 시작 디렉터리
   - **인증**: 암호, SSH 키(SFTP만), 익명 중 선택하고 **사용자 이름**과 **암호** 또는 **키 파일** 입력
4. 필요하면 **연결 테스트** 클릭(SFTP, FTP, FTPS만 지원. Mac App Store 에디션에서는 사용 불가)
5. **Connect** 클릭 — 연결이 저장되고 활성 패널에서 열림
6. 연결이 연결 사이드바에 나타남

암호는 저장된 연결 목록이 아니라 macOS 키체인에 저장됩니다.

### 연결 목록

연결 사이드바에는 두 섹션이 있습니다.

**클라우드 드라이브**(자동 감지, Direct 에디션):
- 로컬에 동기화된 클라우드 폴더 표시(아래 참고)
- 행을 클릭(또는 선택 후 Return)하면 활성 패널에서 열림
- 우클릭하면 **왼쪽 패널에서 열기** / **오른쪽 패널에서 열기**

**원격 연결**(사용자 구성):
- 저장된 모든 원격 연결 표시
- 각 항목에 연결 이름, 프로토콜, 호스트(포트 포함) 표시
- 행을 클릭(또는 선택 후 Return)하면 활성 패널에서 연결
- 컨텍스트 메뉴: **왼쪽 패널에서 연결**, **오른쪽 패널에서 연결**, **편집**, **삭제**(확인을 거침)
- 활성 패널이 연결된 동안 사이드바 아래쪽에 **연결 끊기** 버튼 표시
- 연결은 저장되어 세션 간에 복원됨

### 클라우드 드라이브 자동 감지

Unifyl은 실행될 때 데스크톱 클라이언트가 동기화하는 클라우드 폴더를 찾습니다.

- `~/Library/CloudStorage` 안의 모든 폴더(Google Drive, OneDrive, Dropbox, Box 및 기타 File Provider 클라이언트)
- `~/Dropbox`, `~/Google Drive`, `~/OneDrive`(이전 클라이언트 위치)

감지된 폴더는 수동 구성 없이 클라우드 드라이브 섹션에 나타납니다. Mac App Store 에디션은 검사하지 않으므로 이 섹션이 나타나지 않습니다.

---

## 로컬과 원격 간 복사

| 소스 | 대상 | 작업 |
|--------|-------------|-----------|
| 로컬 패널(또는 Finder) | 원격 패널 | 드래그 앤 드롭 또는 복사(F5)로 업로드 |
| 원격 패널 | 로컬 패널 | 복사(F5)로 다운로드 |
| 원격 패널 | 원격 패널 | 지원하지 않음 — 로컬 폴더로 내려받은 뒤 올리기 |

참고:
- 원격 연결의 항목은 패널 밖으로 끌어낼 수 없습니다. 복사(F5)로 내려받으세요
- 원격 경계를 넘는 이동(F6)은 복사로 처리됩니다. 도착을 확인한 뒤 원본은 직접 삭제하세요
- 전송은 진행률을 표시하며 취소할 수 있습니다

---

## VFS 아키텍처

모든 파일 시스템 구현은 UnifylCore에 정의된 `VFSProvider` 프로토콜을 따릅니다.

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

VFS 추상화는 기본 스토리지 백엔드에 관계없이 파일 작업(목록, 복사, 이동, 삭제, 이름 변경, 디렉터리 생성, 업로드, 다운로드)이 같은 인터페이스를 거치도록 보장합니다.

---

## 기능 등급

| 기능 | 등급 |
|---------|------|
| FTP, FTPS, SFTP(SSH 키 인증 포함) | Free |
| WebDAV, SMB | Pro |
| Google Drive, Dropbox, OneDrive(rclone, Direct 전용) | Pro |
| S3, B2, GCS, Azure Blob | Pro |
| iCloud Drive(로컬 폴더) | Free |

**Mac App Store 에디션:** rclone 기반 Google Drive, Dropbox, OneDrive 유형, 클라우드 드라이브 섹션, 연결 테스트를 사용할 수 없습니다.

---

## 문제 해결

### 연결 실패

- 호스트 이름과 포트가 올바른지 확인
- 서버에 도달 가능한지 확인(터미널에서 `ping` 또는 `nc -z <host> <port>` 시도)
- 방화벽이 필요한 포트의 아웃바운드 연결을 허용하는지 확인
- SFTP의 경우 서버에서 SSH 서비스가 실행 중인지 확인

### SFTP 키 인증 실패

- 개인 키 파일을 사용자가 읽을 수 있는지 확인
- 터미널에서 `ssh -i <key> user@host`로 키가 동작하는지 확인 — Unifyl도 같은 `/usr/bin/ssh`를 사용
- 공개 키가 서버의 `~/.ssh/authorized_keys`에 있는지 확인
- Unifyl은 키 암호(passphrase)를 묻지 않습니다

### SMB 연결이 바로 실패함

- Homebrew로 Samba를 설치해(`brew install samba`) `smbclient`를 쓸 수 있게 한 뒤 다시 연결
- Finder의 이동 ▸ 서버에 연결(`smb://`)은 설치 없이도 동작

### Google Drive / Dropbox / OneDrive에 연결되지 않음

- rclone을 설치하고(`brew install rclone`) `rclone config`로 원격을 인증
- **원격** 필드에 rclone에서 설정한 원격 이름을 정확히 입력

### 클라우드 드라이브가 나타나지 않음

- 클라우드 클라이언트 애플리케이션이 설치되어 로그인되어 있는지 확인
- 클라우드 드라이브 섹션은 Unifyl이 실행될 때 만들어집니다. 클라이언트를 설치한 뒤 Unifyl을 종료했다가 다시 여세요
- 위에 나열한 위치 밖의 폴더는 감지되지 않습니다. 로컬 폴더로 직접 여세요

### S3 연결이 "Access Denied" 반환

- 액세스 키와 시크릿 키 확인
- IAM 사용자/역할이 충분한 권한을 갖는지 확인(s3:ListBucket, s3:GetObject, s3:PutObject)
- 리전 필드가 버킷의 리전과 일치하는지 확인
- 액세스를 제한할 수 있는 버킷 정책 확인

### 전송 속도가 느림

- 네트워크 대역폭 확인(속도 테스트)
- 적은 수의 대용량 파일보다 많은 수의 작은 파일이 파일별 오버헤드 때문에 더 느림
- 객체 스토리지(S3, B2 등)는 직접 프로토콜(SFTP, SMB)보다 지연 시간이 높음
