# Unifyl Basic - macOS AI 듀얼패인 파일 매니저

> 🇬🇧 [View in English](Home)

![Unifyl 듀얼 패인 인터페이스](images/hero-dual-pane.png)

**Unifyl Basic**은 macOS를 위해 네이티브로 제작된 차세대 AI 기반 듀얼패인 파일 매니저입니다. Total Commander의 파워 유저 기능성, ForkLift의 디자인 품격, 그리고 로컬 AI 처리의 지능을 하나의 프리미엄 파일 관리 경험으로 결합했습니다.

> **최신 릴리스:** v1.3.1 (2026-05-26). CJK 파워 유저 집중 + MAS-Lite 인프라. **CJK wedge F4–F7 출하**: 메신저 / 클라우드 폴더 자동 북마크 (KakaoTalk · LINE · WeChat · iCloud Drive — 12개 경로), 全角 ↔ 半角 검색 폴딩 (`Ｕｎｉｆｙｌ`로도 `Unifyl` 매칭), EUC-KR / Shift-JIS / GBK → UTF-8 인코딩 변환 + 범용 Undo (`.unifyl-bak.<unixtime>` sidecar), 한국 정부서식 휴리스틱 검출 (31개 시그니처 phrase, threshold 3, 1MB 문서 ≤100ms) + HWPX 미리보기에 배지 표시. **MAS-Lite Xcode 타겟**이 Direct 배포와 나란히 sandboxed로 출하 — `com.unifyl.app.maslite` bundle ID, Sparkle / 7zz / unalz 모두 부재, 9 / 9 `[drop]` Process() 사이트 `#if MAS_LITE` wrap, 첫 번째 진짜 `[lib]` 마이그레이션 완료 (PDFConvertSheet textutil → NSAttributedString 인-프로세스). 성능: Hangul → Hanja 검색 expansion **15.6배 가속** (10K items에서 563ms → 36ms). 1.3.0 (CJK wedge F1–F3: ALZ 아카이브 추출, HWPX 인라인 미리보기, Pinyin / Romaji / 한글-한자 파일명 검색)는 2026-05-17 출하. 전체 목록은 [변경 로그](Changelog-ko)를 참조하세요.

---

## 목차

### 시작하기
- **[시작하기](Getting-Started-ko)** -- 첫 실행, 기본 개념, 첫 파일 작업
- **[듀얼패인 탐색](Dual-Pane-Navigation-ko)** -- 패널, 탭, 경로 바, 북마크, 미리보기, 썸네일

### 핵심 레퍼런스
- **[키보드 단축키](Keyboard-Shortcuts-ko)** -- 카테고리별로 정리된 전체 단축키 레퍼런스
- **[파일 작업](File-Operations-ko)** -- 복사, 이동, 삭제, 이름 변경, 일괄 작업, 실행 취소/다시 실행
- **[선택](Selection-ko)** -- 선택 작동 방식: 커서, 토글, 확장, 모두 선택

### 검색 및 정리
- **[검색 및 필터](Search-and-Filter-ko)** -- 실시간 필터, 고급 검색, 콘텐츠 검색
- **[스마트 폴더](Smart-Folders-ko)** -- 디렉터리 전반에서 파일을 수집하는 가상 파일 카트

---

## 빠른 개요

| 기능 | 설명 |
|---------|-------------|
| **듀얼패인 레이아웃** | 독립적인 탭, 탐색 기록, 정렬 순서를 가진 좌우 패널 |
| **탭 브라우징** | 패널당 다중 탭, 세션 간 워크스페이스 저장/복원 |
| **펑션키 바** | 하단에 항상 표시되는 F1-F8 클래식 파일 매니저 명령 |
| **고급 검색** | 파일명, 확장자, 크기, 날짜, 콘텐츠, 태그, 정규식을 포함한 다기준 부울 검색 |
| **스마트 폴더** | 가상 파일 카트 -- 임의의 디렉터리에서 파일을 수집하여 일괄 작업 |
| **미리보기 모드** | 이미지, 텍스트, PDF, 미디어 파일을 위한 인라인 미리보기 패널 |
| **썸네일 그리드** | 이미지가 많은 디렉터리를 위한 비주얼 그리드 모드 |
| **명령 팔레트** | `Cmd+Shift+P`로 이름으로 모든 명령에 접근 |
| **AI 기능** | 시맨틱 검색, 자동 분류, 스마트 태깅, AI 리네임 (모두 로컬 우선) |
| **아카이브 지원** | ZIP, 7z, TAR, GZ, BZ2, XZ, RAR, ZSTD 아카이브를 가상 폴더로 탐색 |
| **원격 연결** | FTP, FTPS, SFTP, WebDAV, SMB, AFP, NFS, 클라우드 스토리지 |
| **개발자 도구** | Git 패널, SSH 터널 관리자, Docker 컨테이너 파일 편집 |
| **커스텀 단축키** | 설정에서 120+ 명령 리매핑, 충돌 감지 |
| **테마 엔진** | 12개의 내장 테마, 커스텀 테마 에디터 (독립 창, Apply 버튼 + Live Apply 토글), 커뮤니티 `.ultratheme` 공유, 별개의 커서/선택 색상 |
| **뷰어 창** | Log Viewer, Git Panel, Hex Editor, 3-Way Merge, EXIF Editor, File Diff, Directory Diff, Media Info — 각각 독립적인 NSPanel (다중 인스턴스, ESC로 닫기) |
| **터미널 핀/팔로우** | 모든 통합 터미널 세션은 자신의 cwd에 🔒 핀 고정 상태로 시작; 잠금을 클릭하면 ⇆ 팔로우 모드로 전환되어 터미널 cwd가 활성 패널을 추적 |
| **Total Commander 키 호환** | F2 이름 변경, Shift+F5 복제, Alt+F5 압축, Alt+F9 압축 해제, Insert 토글 선택, Ctrl+U 패널 교체, Opt+← / Opt+→ 반대 패널로 경로 복사, 우클릭 드래그 커서 추적 (1.0.7+), Shift/⌘/⌃ + 클릭 선택 수정자 (1.0.7+) |
| **HWP → PDF** | 한국어 한글 워드 프로세서 파일을 번들 LibreOffice로 PDF 변환. HWPX (2010+)는 자동 재시도로 처리되며, 실패 시 해당 앱이 설치되어 있다면 **한컴/폴라리스 오피스에서 열기** 패스스루로 전달됩니다. |
| **번들 7zz** | 유니버설 Mach-O (x86_64 + arm64, LGPL-2.1). 비밀번호 보호 / WinZip AES / LZMA / PKZIP 5.1+ zip을 별도 설치 없이 열 수 있음 — `brew install p7zip` 필요 없음 (1.0.7+). |
| **최근 폴더** | `Go > Recent Folders`에서 방문 횟수 × 7일 반감기 기준으로 가장 최근에 자주 방문한 디렉터리 12개를 표시 (1.0.7+). 최대 40개 항목 저장; 표시 전 죽은 경로 필터링. |
| **AI 검색 온보딩** | 인덱스가 비어 있는 상태에서 AI 시맨틱 검색을 처음 호출한 사용자에게 원클릭 `Index Home Folder` 버튼이 있는 포커스 카드 표시 (1.0.7+). |

---

## 시스템 요구사항

| 요구사항 | 최소 | 권장 |
|-------------|---------|-------------|
| **macOS 버전** | macOS 14 Sonoma | macOS 15 Sequoia 이상 |
| **프로세서** | Intel Core i5 또는 Apple M1 | Apple M1 Pro 이상 |
| **메모리** | 4GB RAM | 8GB RAM 이상 |
| **디스크 공간** | 앱용 150MB | AI 모델 포함 500MB |
| **디스플레이** | 1280 x 800 | 1440 x 900 이상 |

> **참고:** Unifyl Basic은 Apple Silicon에 최적화되어 있으며 Intel Mac도 완벽하게 지원합니다. 시맨틱 검색 및 자동 분류와 같은 AI 기능은 M 시리즈 칩에서 Apple Neural Engine을 활용하여 최대 성능과 프라이버시를 제공합니다.

---

## 설치

### DMG에서 설치 (직접 다운로드)

1. 공식 웹사이트 또는 GitHub Releases 페이지에서 최신 `.dmg` 파일을 다운로드합니다.
2. 다운로드한 `.dmg` 파일을 더블 클릭하여 디스크 이미지를 마운트합니다.
3. **Unifyl Basic.app**을 **Applications** 폴더로 드래그합니다.
4. 디스크 이미지를 추출합니다.
5. Applications 또는 Spotlight(`Cmd+Space`, "Unifyl" 입력)에서 Unifyl Basic을 실행합니다.

### 첫 실행 보안

첫 실행 시 macOS Gatekeeper가 앱이 인터넷에서 다운로드되었기 때문에 경고를 표시할 수 있습니다.

1. "Unifyl Basic can't be opened because it is from an unidentified developer" 메시지가 표시되는 경우:
   - **System Settings** > **Privacy & Security**를 엽니다.
   - 보안 섹션으로 스크롤합니다.
   - Unifyl Basic 메시지 옆의 **Open Anyway**를 클릭합니다.
2. 또는 Finder에서 앱을 우클릭(또는 Control-클릭)하고 컨텍스트 메뉴에서 **Open**을 선택한 다음 대화 상자에서 **Open**을 클릭합니다.

### 자동 업데이트 (Sparkle)

Unifyl Basic은 자동 업데이트를 위해 Sparkle 프레임워크를 사용합니다.

- 실행 시 앱이 백그라운드에서 업데이트를 확인합니다.
- 업데이트가 가능하면 릴리스 노트와 함께 알림이 나타납니다.
- **Install Update**를 클릭하여 자동으로 업데이트를 다운로드하고 적용합니다.
- **Settings** > **General**에서 업데이트 확인 빈도를 구성할 수 있습니다.

### 권한 부여

Unifyl Basic은 다음 권한을 요청할 수 있습니다.

| 권한 | 목적 | 부여 방법 |
|------------|---------|--------------|
| **전체 디스크 접근** | 보호된 디렉터리(~/Library, Time Machine 백업) 탐색 | System Settings > Privacy & Security > Full Disk Access > Unifyl Basic 추가 |
| **다운로드 폴더** | 스마트 폴더 프리셋용 Downloads 폴더 접근 | 첫 접근 시 자동 부여 |
| **이동식 볼륨** | 외장 드라이브 및 USB 장치 탐색 | System Settings > Privacy & Security > Files and Folders |
| **네트워크** | 원격 연결 (FTP, SFTP, WebDAV, 클라우드) | 자동 부여 |

> **팁:** 최상의 경험을 위해 전체 디스크 접근 권한을 부여하여 Unifyl이 제한 없이 모든 디렉터리를 탐색할 수 있도록 하세요.

---

## 에디션 및 가격

| 에디션 | 가격 | 핵심 기능 |
|---------|-------|--------------|
| **Free** | $0 | 싱글/듀얼 패인, 기본 검색, FTP/SFTP, 클라우드 2개, ZIP 아카이브 |
| **Pro** | $39.99 (일회성) | AI를 포함한 모든 기능, 모든 클라우드/프로토콜, 멀티 리네임, 비교/동기화, 고급 검색. 라이선스당 최대 3대 디바이스. |

---

## 성능 목표

Unifyl Basic은 속도를 위해 설계되었습니다.

| 지표 | 목표 |
|--------|--------|
| 앱 실행 (콜드 스타트) | < 1초 |
| 10만 파일 폴더 로딩 | < 0.5초 |
| 파일 복사 (10GB) | 네이티브 Finder 속도의 95%+ |
| 로컬 검색 응답 | < 100ms |
| AI 시맨틱 검색 | < 500ms |
| 기본 메모리 사용량 | < 150MB |

---

## 도움말 받기

- **명령 팔레트:** `Cmd+Shift+P`를 눌러 이름으로 모든 명령을 검색합니다.
- **펑션키 바:** 하단 바에 가장 일반적인 작업을 위한 F1-F8 동작이 항상 표시됩니다.
- **F1 -- 도움말:** 언제든지 `F1`을 눌러 컨텍스트 도움말을 엽니다.
- **키보드 단축키:** [전체 단축키 레퍼런스](Keyboard-Shortcuts-ko)를 참조하거나 Settings > Keyboard Shortcuts를 열어 모든 바인딩을 보고 사용자 지정하세요.

---

## 아키텍처 참고

Unifyl Basic은 다음으로 제작되었습니다.

- **Swift 6.0** strict concurrency 적용
- **SwiftUI + AppKit** 하이브리드 UI
- 통합 로컬/원격 파일 접근을 위한 **VFS (Virtual File System)** 추상화
- 로컬 AI 처리를 위한 **CoreML + Metal**
- 스레드 안전한 파일 작업을 위한 **액터 기반** 동시성

모든 AI 처리는 Mac에서 로컬로 수행됩니다 -- 사용자가 명시적으로 클라우드 AI 제공자를 구성하지 않는 한 어떤 데이터도 디바이스를 떠나지 않습니다.
