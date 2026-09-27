# 키보드 단축키

Unifyl의 모든 키보드 단축키를 카테고리별로 정리한 전체 레퍼런스입니다. 여기 나열된 모든 단축키는 **기본 바인딩**이며, **Settings** > **Keyboard Shortcuts**를 통해 임의로 사용자 지정할 수 있습니다.

> **9개 메뉴 카테고리(File / Edit / View / Go / Search / Compare / Tools / Developer / Automation)에 걸친 120+ 리매핑 가능 명령.** 리매핑은 Keychain 기반 환경설정에 저장되며 충돌 감지가 실시간으로 기존 바인딩과의 충돌을 표시합니다.
>
> **라이브 동기화 (v1.0.6+):** Settings에서 단축키를 리매핑하면 명령 자체와 macOS 메뉴 바의 메뉴 항목 옆에 표시되는 표시기가 모두 업데이트됩니다 — 종료 및 재실행이 필요 없습니다. 바인딩을 비우면(키 미할당) 메뉴 바에서 표시기가 즉시 제거됩니다.

![키보드 단축키 설정](images/keyboard-shortcuts.png)

---

## 목차

- [파일 작업](#파일-작업)
- [편집](#편집)
- [보기](#보기)
- [탐색](#탐색)
- [검색](#검색)
- [비교](#비교)
- [도구](#도구)
- [개발자](#개발자)
- [자동화](#자동화)
- [선택 및 태그](#선택-및-태그)
- [펑션 키](#펑션-키)
- [분석](#분석)
- [macOS 시스템 단축키](#macos-시스템-단축키)
- [키보드 단축키 사용자 지정](#키보드-단축키-사용자-지정)

---

## 파일 작업

파일과 탭 관리 작업을 제어하는 단축키입니다.

| 단축키 | 명령 | 설명 |
|----------|---------|-------------|
| `Cmd+T` | New Tab | 활성 패널에 새 탭 열기 |
| `Cmd+W` | Close Tab | 활성 탭 닫기 |
| `Cmd+Shift+N` | New Folder | 현재 디렉터리에 새 폴더 만들기 |
| `Cmd+O` | Open Selected | 선택/커서 항목을 기본 애플리케이션으로 열기 |
| `Opt+Cmd+O` | Open in Opposite Panel | 반대 패널에서 선택 항목의 디렉터리 열기 |
| `Shift+Return` | Rename | 커서 항목을 인라인으로 이름 변경 |
| `Opt+Cmd+R` | Multi-Rename | 일괄 이름 변경을 위한 Multi-Rename 도구 열기 |
| `F5` | Copy | 선택/커서 항목을 반대 패널 디렉터리로 복사 |
| `Cmd+D` | Copy to Opposite Panel | 반대 패널로 복사하는 대체 단축키 |
| `F6` | Move | 선택/커서 항목을 반대 패널 디렉터리로 이동 |
| `Cmd+Shift+D` | Move to Opposite Panel | 반대 패널로 이동하는 대체 단축키 |
| `F8` | Delete | 선택/커서 항목을 휴지통으로 이동 |
| `Cmd+Delete` | Delete Selected | 선택 항목 삭제 대체 단축키 |
| `Shift+F5` | Duplicate in Same Folder | 현재 폴더에서 커서 항목 복제 |
| `Opt+F5` | Compress | 압축 대화 상자 열기 (zip/7z/tar) |
| `Opt+F9` | Extract to Folder | 아카이브를 명명된 폴더로 추출 |
| `Shift+F4` | New Text File + Edit | 빈 텍스트 파일을 만들고 편집을 위해 열기 |
| `Cmd+I` | Get Info | 자세한 파일 정보 표시 (크기, 날짜, 권한). 정보 창을 엽니다. v1.6.6 이전에는 Finder에서 보기가 실행됐습니다 |
| `Ctrl+Cmd+R` | Reveal in Finder | 선택 항목을 Finder에서 표시 (v1.6.6부터 별도 항목) |
| `Ctrl+Opt+O` | Reveal in Opposite Panel | 반대 패널을 커서 항목으로 이동 — 커서가 폴더에 있으면 그 폴더 안으로, 파일이면 그 파일이 있는 폴더로 |
| `Opt+Cmd+I` | File Permissions | POSIX 파일 권한 편집 (v1.2.0에 추가) |
| `Opt+Cmd+J` | File History | 파일 작업 기록 표시 (v1.2.0에 추가) |
| *(미할당)* | Regex Rename | 정규식 이름 변경 도구 열기 |
| *(미할당)* | Batch Change Extension | 파일 확장자 일괄 변경 |
| *(미할당)* | Extract Here | 아카이브 내용을 현재 디렉터리로 추출 |

---

## 편집

클립보드 및 편집 작업.

| 단축키 | 명령 | 설명 |
|----------|---------|-------------|
| `Cmd+Z` | Undo File Operation | 마지막 파일 작업 실행 취소 (복사, 이동, 삭제) |
| `Cmd+C` | Copy Files | 선택한 파일을 클립보드에 복사 |
| `Cmd+X` | Cut Files | 선택한 파일 잘라내기 (붙여넣기 이동용) |
| `Cmd+V` | Paste Files | 클립보드의 파일을 현재 디렉터리에 붙여넣기 |
| `Cmd+A` | Select All | 모든 항목 선택 / 모두 선택된 경우 해제 |
| `Cmd+Shift+A` | Invert Selection | 현재 선택 반전 |
| `Ctrl+H` | Clipboard History | 클립보드 기록 패널 표시 |
| *(미할당)* | Text Tools | Text Tools 유틸리티 열기 |
| *(미할당)* | File Split / Merge | 대용량 파일 분할 또는 분할 파트 병합 |

---

## 보기

파일 표시 방식을 제어합니다.

| 단축키 | 명령 | 설명 |
|----------|---------|-------------|
| `Cmd+Shift+.` | Toggle Hidden Files | 점 파일 및 숨김 시스템 파일 표시/숨김 |
| `Cmd+R` | Refresh | 디스크에서 현재 디렉터리 다시 로드 (1.1.0 이전에는 `F2`였으며 F2는 이제 Total Commander 표준에 따라 인라인 이름 변경) |
| `Ctrl+Q` | Preview Panel | 인라인 미리보기 패널 토글 |
| `Ctrl+G` | Thumbnail Grid | 썸네일 그리드 모드 토글 |
| `Ctrl+T` | Folder Tree | 폴더 트리 사이드바 토글 |
| `Cmd+=` | Increase Font Size | 파일 목록 글꼴 크게 (최대 24pt) |
| `Cmd+-` | Decrease Font Size | 파일 목록 글꼴 작게 (최소 9pt) |
| `Ctrl+Opt+N` | Sort by Name | 파일명으로 파일 목록 정렬 (v1.2.0에 추가) |
| `Ctrl+Opt+S` | Sort by Size | 파일 크기로 파일 목록 정렬 (v1.2.0에 추가) |
| `Ctrl+Opt+D` | Sort by Date | 수정 날짜로 파일 목록 정렬 (v1.2.0에 추가) |
| `Ctrl+Opt+K` | Sort by Kind | 파일 유형/확장자로 파일 목록 정렬 (v1.2.0에 추가) |
| `Opt+Shift+Cmd+T` | Theme Editor | 테마 사용자 지정 에디터 열기 (v1.2.0에 추가) |
| `Cmd+?` | Help | 인앱 도움말 열기 (v1.2.0에 추가; 툴바 `?` 버튼이 이를 미러링) |

> **참고:** 열별 정렬은 열 헤더를 직접 클릭하여 트리거할 수도 있습니다.

---

## 탐색

디렉터리, 패널, 기록 간 이동.

| 단축키 | 명령 | 설명 |
|----------|---------|-------------|
| `Cmd+[` | Back | 기록에서 이전 디렉터리로 이동 |
| `Cmd+]` | Forward | 기록에서 다음 디렉터리로 이동 |
| `Cmd+Up` | Up | 상위 디렉터리로 이동 |
| `Cmd+Shift+H` | Home | 홈 디렉터리로 점프 |
| `Cmd+Shift+G` | Go to Folder | 경로 입력 대화 상자 열기 |
| `Cmd+B` | Bookmarks | 북마크 패널 열기 (v1.2.0에서 드래그 또는 우클릭으로 행 재정렬 가능) |
| `Cmd+K` | Connect to Server… | 신규 연결 시트 열기 (SFTP/FTP/WebDAV/S3/클라우드) — v1.2.0에 추가; ForkLift / Cyberduck / Finder 컨벤션 미러링 |
| *(툴바 / 메뉴)* | Recent Folders | 툴바 드롭다운 (시계-화살 아이콘, v1.2.0에 추가)과 `Go > Recent Folders` 메뉴 — 최근 방문 디렉터리 40개의 frecency 순위 목록 |
| `Cmd+Shift+Down` | Download from Remote | 원격 패널에서 선택 파일을 로컬로 가져오기 (v1.2.0에 추가) |
| `Cmd+Shift+Up` | Upload to Remote | 로컬에서 선택 파일을 원격 패널로 푸시 (v1.2.0에 추가) |
| `Tab` | Switch Panel Focus | 좌우 패널 간 키보드 포커스 토글 |
| `Cmd+Shift+S` | Smart Folder Cart | 스마트 폴더 카트 패널 열기 |
| *(미할당)* | Save Layout | 현재 패널/탭 레이아웃 저장 |
| *(미할당)* | Restore Layout | 이전에 저장한 레이아웃 복원 |

### 목록 내 탐색 (리매핑 불가)

파일 목록 내장 탐색 키입니다.

| 키 | 동작 |
|-----|--------|
| `Up` / `Down` | 커서를 한 항목 위/아래로 이동 |
| `Home` | 커서를 첫 번째 항목으로 점프 |
| `End` | 커서를 마지막 항목으로 점프 |
| `Page Up` | 커서를 한 페이지 위로 이동 |
| `Page Down` | 커서를 한 페이지 아래로 이동 |
| `Return` | 디렉터리 진입 / 파일 열기 |
| `Backspace` | 상위 디렉터리로 이동 |
| `Left` / `Right` | 트리 보기에서 축소/확장, 목록 보기에서는 동작 없음 |

---

## 검색

다양한 검색 방법으로 파일을 찾습니다.

| 단축키 | 명령 | 설명 |
|----------|---------|-------------|
| `Cmd+F` | Filter Current Directory | 보이는 파일을 이름으로 필터링하는 실시간 필터 바 열기 |
| `Cmd+Shift+F` | Advanced Search | 다기준 고급 검색 창 열기 |
| `Opt+Cmd+F` | Search File Contents | 파일 내용 검색 (grep 유사) |
| `Opt+Cmd+S` | AI Semantic Search | 자연어와 AI 임베딩을 사용해 파일 검색 |
| `Cmd+Shift+U` | Find Duplicate Files | 콘텐츠 해시로 중복 파일 찾기 |
| `Ctrl+S` | Smart Folders | 커서/선택 항목을 스마트 폴더 카트에 추가 |
| *(미할당)* | Find Large Files | 디렉터리 트리에서 가장 큰 파일 찾기 |

---

## 비교

파일 및 디렉터리 비교 도구.

| 단축키 | 명령 | 설명 |
|----------|---------|-------------|
| `Opt+Cmd+C` | Compare Files | 선택한 두 파일을 나란히 비교 (텍스트 diff) |
| *(미할당)* | Compare Directories | 좌우 패널의 디렉터리 비교 |
| *(미할당)* | 3-Way Merge | 3-way 파일 병합 도구 열기 |
| *(미할당)* | Diff Heatmap | 차이를 히트맵으로 시각화 |
| *(미할당)* | Folder Sync | 패널 간 디렉터리 동기화 |

---

## 도구

파일 분석 및 변환을 위한 전문 유틸리티.

| 단축키 | 명령 | 설명 |
|----------|---------|-------------|
| *(미할당)* | Checksum Verification | CRC32, MD5, SHA-1/256/512, SHA3, Blake3 체크섬 계산 |
| *(미할당)* | Media Info | 미디어 파일 메타데이터 보기 (해상도, 코덱, 길이) |
| *(미할당)* | Media Converter | 미디어 파일 포맷 간 변환 |
| *(미할당)* | Audio Converter | 오디오 파일 포맷 간 변환 |
| *(미할당)* | Audio Metadata Editor | 오디오 파일 태그 및 메타데이터 편집 |
| *(미할당)* | PDF Merge / Split | 여러 PDF 병합 또는 PDF를 페이지로 분할 |
| *(미할당)* | Hex Editor | 바이너리 파일 검사를 위한 인라인 헥스 에디터 열기 |
| *(미할당)* | Log Viewer | 실시간 로그 뷰어 열기 (tail -f 동등물) |
| *(미할당)* | EXIF / Metadata Editor | EXIF, GPS 및 기타 이미지 메타데이터 보기 및 편집 |
| *(미할당)* | Incremental Backup | 델타 기반 증분 백업 실행 |
| *(미할당)* | App Uninstaller | 관련 파일까지 포함해 macOS 애플리케이션 완전 제거 |
| *(미할당)* | Folder Report Export | 디렉터리 분석을 보고서로 내보내기 |
| *(미할당)* | Subtitle Preview | 비디오에 동기화된 자막 파일 미리보기 |

> **팁:** 미할당 단축키는 **Settings** > **Keyboard Shortcuts**에서 할당할 수 있습니다. 명령 팔레트(`Cmd+Shift+P`)에서도 모든 도구를 이름으로 접근할 수 있습니다.

---

## 개발자

개발자 지향 도구 및 통합.

| 단축키 | 명령 | 설명 |
|----------|---------|-------------|
| `Opt+Cmd+G` | Git Panel | Git 통합 패널 열기 (상태, 스테이지, 커밋, 푸시/풀) |
| *(미할당)* | Git History | 현재 저장소의 Git 커밋 기록 보기 |
| *(미할당)* | Docker Explorer | Docker 컨테이너 내부 파일 탐색 |
| *(미할당)* | Process File Map | 어떤 프로세스가 파일을 열고 있는지 확인 |
| *(미할당)* | Port / Socket Viewer | 열린 네트워크 포트 및 소켓 보기 |
| *(미할당)* | SSH Tunnel Manager | SSH 터널 프로파일 관리 (포트 포워딩) |

---

## 자동화

명령 팔레트, 터미널, 매크로, 플러그인 관리.

| 단축키 | 명령 | 설명 |
|----------|---------|-------------|
| `Cmd+Shift+P` | Command Palette | 검색 가능한 명령 팔레트 열기 (이름으로 모든 명령 접근) |
| `Opt+Cmd+T` | Terminal Panel | 하단 터미널 패널 토글 |
| `` ` `` (백틱) | Quick Terminal | 빠른 터미널 오버레이 열기 |
| `Opt+Cmd+P` | Manage Plugins | 플러그인 관리자 열기 |
| *(미할당)* | Macro Recorder | 파일 작업 매크로 녹화 시작/중지 |
| *(미할당)* | Scheduled Tasks | 예약된 자동화 작업 보기 및 관리 |
| *(미할당)* | Manage Automations | 자동화 규칙 구성 |
| *(미할당)* | Reload All Plugins | 설치된 모든 플러그인 강제 다시 로드 |

---

## 선택 및 태그

선택 조작 및 macOS 태그 할당.

| 단축키 | 명령 | 설명 |
|----------|---------|-------------|
| `Cmd+A` | Select All | 현재 디렉터리의 모든 항목 선택 (모두 선택된 경우 해제) |
| `Cmd+Shift+A` | Invert Selection | 토글: 선택된 항목은 해제되고 그 반대도 동일 |
| `Ctrl+1` | Tag: Red | 선택/커서 항목에 빨강 macOS 태그 적용 |
| `Ctrl+2` | Tag: Orange | 주황 macOS 태그 적용 |
| `Ctrl+3` | Tag: Yellow | 노랑 macOS 태그 적용 |
| `Ctrl+4` | Tag: Green | 초록 macOS 태그 적용 |
| `Ctrl+5` | Tag: Blue | 파랑 macOS 태그 적용 |
| `Ctrl+6` | Tag: Purple | 보라 macOS 태그 적용 |
| `Ctrl+7` | Tag: Gray | 회색 macOS 태그 적용 |
| `Ctrl+0` | Clear Tags | 선택/커서 항목의 모든 macOS 태그 제거 |

### 선택 키 (리매핑 불가)

| 키 | 동작 |
|-----|--------|
| `Insert` | 커서 항목 선택 토글 후 다음 항목으로 커서 이동 |
| `Space` | 커서 항목 선택 토글 (커서 유지) |
| `Shift+Up` | 선택을 위로 확장 (위 항목 선택) |
| `Shift+Down` | 선택을 아래로 확장 (아래 항목 선택) |

---

## 펑션 키

클래식 파일 매니저 펑션 키 매핑 (F1-F8).

| 단축키 | 명령 | 설명 |
|----------|---------|-------------|
| `F1` | Help | 컨텍스트 도움말 열기 |
| `F2` | Inline Rename | 커서 행의 파일명을 제자리에서 편집 (Total Commander 표준). Shift+Arrow로 필드 내 선택 확장, ⌘A로 모두 선택, Esc로 취소. **새로 고침은 1.1.0에서 `⌘R`로 이동됨.** |
| `F3` | Viewer Window | 앱 전환에도 살아남는 독립 뷰어 창에서 커서 항목 열기 (Preview 앱 스타일). 인라인 Quick Look은 `Space`를 사용. |
| `F4` | Edit | 커서 항목을 기본 텍스트 에디터로 열기 |
| `F5` | Copy | 선택/커서 항목을 반대 패널로 복사 (충돌 시 덮어쓰기/건너뛰기/이름 변경 대화 상자) |
| `F6` | Move | 선택/커서 항목을 반대 패널로 이동 |
| `F7` | New Folder | 새 폴더 생성; 커서가 새 폴더에 위치해 Enter / F2 / ⌘↓이 즉시 작용 |
| `F8` | Delete | 선택/커서 항목을 휴지통으로 이동 (`⌘⌫`도 동등) |

> **참고:** Touch Bar가 있는 MacBook이나 펑션 키 접근에 `Fn`이 필요한 키보드의 경우, **System Settings** > **Keyboard** > **Keyboard Shortcuts** > **Function Keys** > "Use F1, F2, etc. keys as standard function keys"를 활성화하여 펑션 키를 표준 키로 사용하도록 macOS를 구성할 수 있습니다.

---

## Total Commander 호환성 (v1.0.3에 추가)

Total Commander 사용자에게 익숙한 단축키가 기본으로 바인딩되어 있습니다. 모두 리매핑 가능합니다.

| 단축키 | 명령 | 설명 |
|----------|---------|-------------|
| `Shift+F5` | Duplicate in Same Folder | 커서 항목의 사본을 옆에 생성 |
| `Alt+F5` | Pack Files | 선택/커서 항목으로 새 아카이브 생성 |
| `Shift+F9` | Pack Files (alt) | 대체 압축 바인딩 |
| `Alt+F9` | Unpack Archive | 커서 아카이브를 명명된 폴더로 추출 |
| `Shift+F4` | New Text File + Edit | 빈 텍스트 파일을 생성하고 기본 에디터에서 열기 |
| `Shift+F6` | Rename (alt) | 대체 이름 변경 바인딩 |
| `Ctrl+U` | Swap Left / Right Panels | 좌우 패널의 내용 교체 |
| `Opt+←` | Copy Path to Opposite Panel (left → right) | 활성 패널의 경로를 반대 패널로 전송 |
| `Opt+→` | Copy Path to Opposite Panel (right → left) | 동일, 반대 방향 |
| `Alt+Shift+Enter` | Compute All Folder Sizes | 보이는 모든 하위 폴더의 크기 계산 |
| `Ctrl+\` | Go to Volume Root | 활성 패널을 현재 볼륨의 루트로 점프 |
| `Ctrl+B` | Branch View | 하위 디렉터리를 단일 목록으로 평면화 |
| `Ctrl+M` | Multi-Rename (alias) | Multi-Rename 열기 (Opt+Cmd+R과 동일) |
| `Insert` | Toggle Select + Advance Cursor | 클래식 TC 동작 — 커서 유지 없는 스페이스 |

> **참고:** `Opt+←` / `Opt+→`는 원래 `Ctrl+←` / `Ctrl+→`로 바인딩되었지만 (Total Commander 그대로 따름), macOS가 `Ctrl+←` / `Ctrl+→`를 Mission Control 워크스페이스 전환용으로 예약하여 원래 바인딩이 충돌했기 때문에 v1.0.3 리스핀에서 다시 바인딩되었습니다. 자세한 내용은 [Changelog](Changelog)를 참조하세요.

### v1.8.0에 추가

1.8.0이 더한 Total Commander 습관입니다. 각각 무엇을 하는지는 [Total Commander 습관](Total-Commander-Habits-ko)에 있습니다.

| 단축키 | 명령 | 설명 |
|----------|---------|-------------|
| `Ctrl+D` | 디렉터리 핫리스트 | 즐겨찾기를 커서 행 아래 팝업으로 |
| `Opt+↓` | 폴더 히스토리 | 탭의 뒤로/앞으로 기록을 목록으로 |
| `Opt+Cmd+L` | 연동 탐색 | 같은 이름의 폴더로 양쪽 패널이 함께 이동 |
| `Opt+F1` / `Opt+F2` | 왼쪽 / 오른쪽 패널 볼륨 | 그 패널의 커서 행 아래에 마운트된 볼륨 |
| `Ctrl+Opt+→` | 커서 폴더를 반대 패널에서 열기 | TC의 Ctrl+→ |
| `Ctrl+Page Up` / `Ctrl+Page Down` | 상위 폴더 / 커서 항목 열기(별칭) | TC의 Ctrl+PageUp / Ctrl+PageDown |
| `Shift+Cmd+T` | 닫은 탭 다시 열기 | 패널별 |
| `Ctrl+F5` / `Ctrl+F6` | 다른 이름으로 복사… / 다른 이름으로 이동… | 대상을 고칠 수 있는 F5/F6 |
| `Shift+F10` | 컨텍스트 메뉴 표시 | 커서 행의 우클릭 메뉴 |
| `Ctrl+Cmd+A` | 전체 해제 | 마크만 지우고 커서는 유지 |
| `Ctrl+Opt+/` | 선택 복원 | 마지막으로 지워진 마크를 되살림 |
| `Ctrl+Opt+B` | 간략 보기 | 아이콘과 이름만, 열 배치 |
| `Ctrl+Opt+E` | 확장자순 정렬 |  |
| `Ctrl+Opt+R` | 정렬 방향 반전 | 폴더는 계속 위 |
| `Ctrl+L` | 점유 공간 계산 | 마크한 항목의 크기, 디스크 점유, 개수 |
| `Opt+Return` | 정보 가져오기(별칭) | TC의 Alt+Enter |
| `Opt+Cmd+A` | 속성 변경… | 날짜, 잠금, 숨김 |
| `Ctrl+Z` | 코멘트 편집… | Finder 코멘트 |
| `Ctrl+Opt+C` | 비교 대상으로 선택 | 두 번째 파일에서 “파일”과(와) 비교 |

---

## 분석

파일 시스템 분석 및 모니터링 도구.

| 단축키 | 명령 | 설명 |
|----------|---------|-------------|
| *(미할당)* | Folder Size Heatmap | 폴더 크기를 트리맵/히트맵으로 시각화 |
| *(미할당)* | File X-Ray | 심층 파일 분석 (구조, 메타데이터, 바이너리 검사) |
| *(미할당)* | File Monitor | 실시간 파일 시스템 이벤트 모니터링 (FSEvents) |

---

## macOS 시스템 단축키

다음 단축키는 macOS에 의해 예약되어 있으며 Unifyl에서 **재할당할 수 없습니다**. 단축키 사용자 지정 도구에서 이를 할당하려고 하면 충돌 경고가 발생합니다.

| 단축키 | 시스템 기능 |
|----------|----------------|
| `Cmd+Q` | 애플리케이션 종료 |
| `Cmd+H` | 애플리케이션 숨김 |
| `Opt+Cmd+H` | 다른 애플리케이션 숨김 |
| `Cmd+M` | 창 최소화 |
| `Cmd+Z` | 시스템 실행 취소 (텍스트 필드에서) |
| `Cmd+Shift+Z` | 시스템 다시 실행 (텍스트 필드에서) |
| `Cmd+C` | 시스템 복사 |
| `Cmd+V` | 시스템 붙여넣기 |
| `Cmd+X` | 시스템 잘라내기 |
| `Cmd+P` | 인쇄 |
| `Cmd+Shift+3` | 스크린샷 (전체 화면) |
| `Cmd+Shift+4` | 스크린샷 (영역) |
| `Cmd+Shift+5` | 스크린샷 (옵션) |
| `Cmd+Space` | Spotlight 검색 |
| `Cmd+Tab` | 애플리케이션 전환기 |

> **참고:** 이러한 단축키 중 일부(`Cmd+C`, `Cmd+V`, `Cmd+Z` 등)는 Unifyl 내에서 파일 작업(파일 복사, 파일 붙여넣기, 파일 작업 실행 취소)에 재활용되지만 텍스트 입력 컨텍스트(예: 파일 이름 변경, 필터 바 입력)에서는 표준 기능도 수행합니다.

---

## 키보드 단축키 사용자 지정

Unifyl을 사용하면 **Settings** > **Keyboard Shortcuts**(또는 `Cmd+,`를 누르고 Keyboard Shortcuts 탭 선택)를 통해 **모든** 키보드 단축키를 사용자 지정할 수 있습니다.

### 단축키 에디터

키보드 단축키 설정 패널은 다음을 보여줍니다.

1. **카테고리 목록**: 모든 명령은 카테고리(File, Edit, View, Navigation, Search, Compare, Tools, Developer, Automation, Selection, Function Keys, Analysis)로 정리되어 있습니다.
2. **명령 테이블**: 각 행은 다음을 표시합니다.
   - **명령 이름**: 동작의 사람이 읽기 쉬운 이름.
   - **현재 단축키**: 현재 할당된 키 조합.
   - **기본 단축키**: 내장 기본값 (사용자 지정 시 표시).
   - **사용자 지정 표시기**: 단축키가 기본값에서 변경된 경우 시각적 표시.

### 새 단축키 할당

1. 변경하려는 명령의 단축키 필드를 클릭합니다.
2. 키보드에서 원하는 키 조합을 누릅니다.
3. 새 단축키가 즉시 적용됩니다.

### 충돌 감지

단축키를 할당하면 Unifyl이 충돌을 확인합니다.

- **앱 충돌**: 다른 명령이 이미 해당 단축키를 사용하는 경우, 어떤 명령이 단축키를 잃게 되는지를 보여주는 경고가 나타납니다. 진행(다른 명령에서 단축키 할당 해제)하거나 취소할 수 있습니다.
- **시스템 충돌**: 단축키가 macOS에 의해 예약된 경우(위 목록 참조), 경고가 나타나고 할당이 차단됩니다.

### 단축키 재설정

| 동작 | 범위 |
|--------|-------|
| **단일 명령 재설정** | 특정 명령 옆의 재설정 버튼을 클릭하여 기본 단축키 복원 |
| **카테고리 재설정** | 카테고리의 모든 명령(예: 모든 File 단축키)을 기본값으로 재설정 |
| **모두 재설정** | 애플리케이션의 모든 단축키를 공장 기본값으로 재설정 |

### 단축키 할당 해제

명령에서 단축키를 제거하려면(키 바인딩 없음 상태로 두기):

1. 단축키 필드를 클릭합니다.
2. `Delete` 또는 `Backspace`를 눌러 할당을 지웁니다.
3. 명령은 명령 팔레트(`Cmd+Shift+P`) 및 메뉴 바를 통해 계속 접근할 수 있습니다.

### 저장소

커스텀 키보드 단축키는 `com.unifyl.customKeyBindings` 키 아래의 macOS UserDefaults에 저장됩니다. 수정된 바인딩만 저장되며 -- 수정되지 않은 명령은 내장 기본값을 사용합니다. 이는 다음을 의미합니다.

- 기본값으로 재설정하면 저장된 사용자 지정이 지워집니다.
- 앱 업데이트에서 추가된 새 명령은 기존 사용자 지정과 충돌하지 않고 자동으로 기본 단축키를 받습니다.

> **팁:** 다른 파일 매니저에서 마이그레이션하는 경우 단축키 에디터를 사용해 손에 익은 단축키와 일치시키세요. 예를 들어 다른 복사 단축키에 익숙하다면 `F5`를 다른 것으로 리매핑할 수 있습니다.
