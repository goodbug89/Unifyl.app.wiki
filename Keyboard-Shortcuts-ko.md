# 키보드 단축키

Unifyl의 키보드 단축키를 카테고리별로 정리한 레퍼런스입니다. 여기 나열된 모든 단축키는 **기본 바인딩**입니다. 아래 표의 명령은 *리매핑 불가*로 표시된 키를 제외하고 모두 **설정** > **단축키 안내**에서 바꿀 수 있습니다. (이 설정 화면의 명령 이름과 카테고리는 영어로 표시되므로 아래 표도 영어 이름을 씁니다.)

> **15개 카테고리에 걸친 약 175개의 리매핑 가능 명령.** 바꾼 단축키는 앱 환경설정(UserDefaults)에 저장되며, 다른 명령이나 macOS, 또는 앱의 고정 키가 이미 쓰는 키는 기록할 때 바로 알려줍니다.
>
> **라이브 동기화:** 설정에서 단축키를 리매핑하면 명령 자체와 macOS 메뉴 바의 메뉴 항목 옆에 표시되는 표시기가 모두 업데이트됩니다 — 종료 및 재실행이 필요 없습니다. 바인딩을 비우면(키 미할당) 메뉴 바에서 표시기가 즉시 제거됩니다.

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
| `Opt+Cmd+O` | Open in Opposite Panel | 활성 패널의 현재 폴더를 반대 패널에 표시 |
| `F2` | Rename | 커서 항목을 인라인으로 이름 변경 (`Shift+Return`도 동작; 리매핑 불가) |
| `Cmd+Shift+R` | Multi-Rename | 일괄 이름 변경을 위한 Multi-Rename 도구 열기 |
| `F5` | Copy | 선택/커서 항목을 반대 패널 디렉터리로 복사 |
| `Cmd+D` | Copy to Opposite Panel | 반대 패널로 복사하는 대체 단축키 |
| `F6` | Move | 선택/커서 항목을 반대 패널 디렉터리로 이동 |
| `Cmd+Shift+D` | Move to Opposite Panel | 반대 패널로 이동하는 대체 단축키 |
| `F8` | Delete | 선택/커서 항목을 휴지통으로 이동 (`Shift+F8`은 영구 삭제, 기본적으로 확인 후 실행; 리매핑 불가) |
| `Cmd+Delete` | Delete Selected | 선택 항목 삭제 대체 단축키 |
| `Shift+F5` | Duplicate in Same Folder | 현재 폴더에서 커서 항목 복제 |
| `Opt+F5` | Compress to ZIP | 압축 대화 상자 열기 (ZIP, TAR.GZ, TAR) |
| `Opt+F9` | Extract to Folder | 아카이브를 명명된 폴더로 추출 |
| `Shift+F4` | New Text File + Edit | 빈 텍스트 파일을 만들고 TextEdit에서 열기 |
| `Cmd+I` | Get Info | 자세한 파일 정보를 정보 창에 표시 (크기, 날짜, 권한) |
| `Ctrl+Cmd+R` | Reveal in Finder | 선택 항목을 Finder에서 표시 |
| `Ctrl+Opt+O` | Reveal in Opposite Panel | 반대 패널을 커서 항목으로 이동 — 커서가 폴더에 있으면 그 폴더 안으로, 파일이면 그 파일이 있는 폴더로 |
| `Opt+Cmd+I` | File Permissions | POSIX 파일 권한 편집 (v1.2.0에 추가) |
| `Opt+Cmd+J` | File History | 최근 열거나 복사·이동·이름 변경·삭제한 파일 목록 (단축키는 v1.2.0에 추가) |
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
| `Ctrl+X` / `Ctrl+V` | Cut / Paste Files (별칭) | `Cmd+X` / `Cmd+V`와 동일 (리매핑 불가) |
| `Ctrl+C` | Copy Paths | 선택 항목의 경로를 텍스트로 복사 (리매핑 불가) |
| `Cmd+A` | Select All | 현재 폴더의 모든 항목 표시 (다시 눌러도 해제되지 않음) |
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
| `Ctrl+Q` | Preview Panel | 파일 미리보기 패널 토글 |
| `Ctrl+G` | Thumbnail Grid | 썸네일 그리드 모드 토글 |
| `Ctrl+T` | Folder Tree | 폴더 트리 사이드바 토글 |
| `Cmd+=` | Increase Font Size | 파일 목록 글꼴 크게 (최대 24pt) |
| `Cmd+-` | Decrease Font Size | 파일 목록 글꼴 작게 (최소 9pt) |
| `Ctrl+Opt+N` | Sort by Name | 파일명으로 파일 목록 정렬 (v1.2.0에 추가) |
| `Ctrl+Opt+S` | Sort by Size | 파일 크기로 파일 목록 정렬 (v1.2.0에 추가) |
| `Ctrl+Opt+D` | Sort by Date | 수정 날짜로 파일 목록 정렬 (v1.2.0에 추가) |
| `Ctrl+Opt+K` | Sort by Kind | 종류로 파일 목록 정렬 (v1.2.0에 추가) |
| `Opt+Shift+Cmd+T` | Theme Editor | 테마 사용자 지정 에디터 열기 (v1.2.0에 추가) |
| `Cmd+?` | Unifyl 도움말 | 인앱 도움말 열기 (v1.2.0에 추가; 툴바 `?` 버튼이 이를 미러링; 리매핑 불가) |
| `Opt+Cmd+R` | Restart Unifyl | 워크스페이스를 저장하고 앱을 다시 실행 (Direct 에디션 전용; 설정에서는 General 카테고리) |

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
| *(툴바 / 메뉴)* | 최근 폴더 | 툴바 드롭다운 (시계-화살 아이콘, v1.2.0에 추가)과 `이동 > 최근 폴더` 메뉴 — 방문한 폴더의 frecency 순위 목록 (최대 40개를 기억하며 툴바는 10개, 메뉴는 12개를 표시) |
| `Cmd+Shift+Down` | Download from Remote | 원격 패널에서 선택 파일을 로컬로 가져오기 (v1.2.0에 추가) |
| `Cmd+Shift+Up` | Upload to Remote | 로컬에서 선택 파일을 원격 패널로 푸시 (v1.2.0에 추가) |
| `Tab` | Switch Panel Focus | 좌우 패널 간 키보드 포커스 토글 |
| `Cmd+G` | 경로로 이동 | 이동할 경로 입력 (리매핑 불가; `Cmd+Shift+G`도 같은 대화 상자를 엶) |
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
| 문자 / 숫자 | 타입어헤드: 입력한 글자로 시작하는 첫 이름으로 이동 |
| `Ctrl+Tab` / `Ctrl+Shift+Tab` | 다음 / 이전 탭 |
| `Cmd+1` … `Cmd+9` | 활성 패널의 1–9번째 탭으로 이동 |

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
| `Ctrl+S` | Add to Smart Folder Cart | 커서/선택 항목을 스마트 폴더 카트에 추가 |
| `Ctrl+F7` | Advanced Search (별칭) | `Cmd+Shift+F`와 동일 (리매핑 불가) |
| *(미할당)* | Find Large Files | 디렉터리 트리에서 가장 큰 파일 찾기 |
| *(미할당)* | Smart Folders | 스마트 폴더 열기 |

---

## 비교

파일 및 디렉터리 비교 도구.

| 단축키 | 명령 | 설명 |
|----------|---------|-------------|
| `Opt+Cmd+C` | Compare Files | 선택한 두 파일을 나란히 비교 (텍스트 diff) |
| *(미할당)* | Compare with Selected | 커서 파일을 Select for Compare로 고른 파일과 비교 |
| *(미할당)* | Compare Directories | 좌우 패널의 디렉터리 비교 |
| *(미할당)* | Compare Directories (Mark Newer) | 각 패널에서 그쪽에만 있거나 반대편 같은 이름 파일보다 새로운 파일을 표시 |
| *(미할당)* | Compare Directories (Mark Different by Content) | 양쪽에서 내용이 다른 같은 이름 파일과 한쪽에만 있는 파일을 표시 |
| *(미할당)* | 3-Way Merge | 3-way 파일 병합 도구 열기 |
| *(미할당)* | Diff Heatmap | 차이를 히트맵으로 시각화 |
| *(미할당)* | Folder Sync | 패널 간 디렉터리 동기화 |

---

## 도구

파일 분석 및 변환을 위한 전문 유틸리티.

| 단축키 | 명령 | 설명 |
|----------|---------|-------------|
| *(미할당)* | Checksum | CRC32, MD5, SHA-1, SHA-256, SHA-512 체크섬 계산 |
| *(미할당)* | Media Info | 미디어 파일 메타데이터 보기 (해상도, 코덱, 길이) |
| *(미할당)* | Media Converter | 미디어 파일 포맷 간 변환 |
| *(미할당)* | Audio Converter | 오디오 파일 포맷 간 변환 |
| *(미할당)* | Audio Metadata Editor | 오디오 파일 태그 및 메타데이터 편집 |
| *(미할당)* | PDF Tools | 여러 PDF 병합 또는 PDF를 페이지로 분할 |
| *(미할당)* | Hex Editor | 바이너리 파일 검사를 위한 헥스 에디터 열기 |
| *(미할당)* | Log Viewer | 실시간 로그 뷰어 열기 (tail -f 동등물) |
| *(미할당)* | EXIF Editor | EXIF, GPS 및 기타 이미지 메타데이터 보기 및 편집 |
| *(미할당)* | Incremental Backup | 델타 기반 증분 백업 실행 |
| *(미할당)* | App Uninstaller | 관련 파일까지 포함해 macOS 애플리케이션 완전 제거 |
| *(미할당)* | Folder Report Export | 디렉터리 분석을 보고서로 내보내기 |
| *(미할당)* | Subtitle Preview | 비디오에 동기화된 자막 파일 미리보기 |
| *(미할당)* | Statistics… | 이 Mac에만 저장되는 월별 사용 통계 |
| *(미할당)* | Reclaim Space… | 확보할 수 있는 공간 찾기 |
| `Ctrl+P` | PDF로 변환 | 커서 파일을 PDF로 변환 (Pro; 리매핑 불가) |

Media Info, Media Converter, Audio Converter, Audio Metadata Editor, Subtitle Preview는 Direct 에디션 전용입니다.

> **팁:** 미할당 단축키는 **설정** > **단축키 안내**에서 할당할 수 있습니다. 명령 팔레트(`Cmd+Shift+P`)에서도 대부분의 도구를 이름으로 찾을 수 있습니다.

---

## 개발자

개발자 지향 도구 및 통합. Direct 에디션 전용이며 Mac App Store 에디션에는 포함되지 않습니다.

| 단축키 | 명령 | 설명 |
|----------|---------|-------------|
| `Opt+Cmd+G` | Git Panel | Git 통합 패널 열기 (상태, 스테이지, 커밋, 푸시/풀) |
| *(미할당)* | Git History | 현재 저장소의 Git 커밋 기록 보기 |
| *(미할당)* | Docker Container Explorer | Docker 컨테이너 내부 파일 탐색 |
| *(미할당)* | Process Map | 어떤 프로세스가 파일을 열고 있는지 확인 |
| *(미할당)* | Port Viewer | 열린 네트워크 포트 및 소켓 보기 |
| *(미할당)* | SSH Tunnel Manager | SSH 터널 프로파일 관리 (포트 포워딩) |

---

## 자동화

명령 팔레트, 터미널, 매크로, 플러그인 관리.

| 단축키 | 명령 | 설명 |
|----------|---------|-------------|
| `Cmd+Shift+P` | Command Palette | 검색 가능한 명령 팔레트 열기 (이름으로 모든 명령 접근) |
| `Opt+Cmd+T` | Terminal Panel | 하단 터미널 패널 토글 (Direct 에디션 전용) |
| `` ` `` (백틱) | Quick Terminal | 빠른 터미널 오버레이 열기 (Direct 에디션 전용) |
| `Ctrl+Return` | 파일 이름 삽입 | 커서 항목의 이름을 터미널에 입력 (리매핑 불가) |
| `Opt+Cmd+P` | Manage Plugins | 플러그인 관리자 열기 |
| *(미할당)* | Macro Recorder | 매크로 레코더 열기 |
| *(미할당)* | Scheduled Tasks | 예약된 자동화 작업 보기 및 관리 (Direct 에디션 전용) |
| *(미할당)* | Manage Automations | 자동화 규칙 구성 (Direct 에디션 전용) |
| *(미할당)* | Reload All Plugins | 설치된 모든 플러그인 강제 다시 로드 |

---

## 선택 및 태그

macOS 태그 할당. 태그 단축키는 표시한 항목이 아니라 커서 항목에만 적용되며, 색상을 적용하면 기존 태그를 그 태그 하나로 바꿉니다. (Select All과 Invert Selection은 [편집](#편집) 표에 있습니다.)

| 단축키 | 명령 | 설명 |
|----------|---------|-------------|
| `Ctrl+1` | Tag: Red | 커서 항목에 빨강 macOS 태그 적용 |
| `Ctrl+2` | Tag: Orange | 주황 macOS 태그 적용 |
| `Ctrl+3` | Tag: Yellow | 노랑 macOS 태그 적용 |
| `Ctrl+4` | Tag: Green | 초록 macOS 태그 적용 |
| `Ctrl+5` | Tag: Blue | 파랑 macOS 태그 적용 |
| `Ctrl+6` | Tag: Purple | 보라 macOS 태그 적용 |
| `Ctrl+7` | Tag: Gray | 회색 macOS 태그 적용 |
| `Ctrl+0` | Clear Tags | 커서 항목의 모든 macOS 태그 제거 |

### 선택 키 (리매핑 불가)

| 키 | 동작 |
|-----|--------|
| `Insert` | 커서 항목 선택 토글 후 다음 항목으로 커서 이동 |
| `Space` | 커서 항목 선택 토글 후 커서를 다음으로 이동; 파일이면 Quick Look도 열리고 폴더면 크기를 계산 |
| `Shift+Up` / `Shift+Down` | 커서 항목 선택을 토글하고 커서를 위 / 아래로 이동 |
| `Shift+Page Up` / `Shift+Page Down` / `Shift+Home` / `Shift+End` | 커서부터 한 페이지 위 / 아래, 또는 첫 / 마지막 항목까지 모든 행의 선택을 토글 |
| 키패드 `+` / 키패드 `-` | 패턴으로 선택 / 패턴으로 선택 해제 |
| 키패드 `*` | 선택 반전 |
| `Ctrl+A` | 전체 선택 (별칭) |

---

## 펑션 키

클래식 파일 매니저 펑션 키 매핑 (F1-F8).

| 단축키 | 명령 | 설명 |
|----------|---------|-------------|
| `F1` | Help | 인앱 도움말 열기 |
| `F2` | Inline Rename | 커서 행의 파일명을 제자리에서 편집 (Total Commander 표준). Shift+Arrow로 필드 내 선택 확장, ⌘A로 모두 선택, Esc로 취소. **새로 고침은 1.1.0에서 `⌘R`로 이동됨.** |
| `F3` | Quick Look | 앱 전환에도 살아남는 독립 뷰어 창에서 커서 항목 열기 (Preview 앱 스타일). PDF·Office·iWork 문서와 여러 개를 표시한 경우에는 Quick Look으로 열림. 인라인 Quick Look은 `Space`를 사용. |
| `F4` | Edit | 커서 항목을 TextEdit에서 열기 |
| `F5` | Copy | 선택/커서 항목을 반대 패널로 복사 (충돌 시 덮어쓰기/건너뛰기/이름 변경 대화 상자) |
| `F6` | Move | 선택/커서 항목을 반대 패널로 이동 |
| `F7` | New Folder | 새 폴더 생성; 커서가 새 폴더에 위치해 Return / F2가 즉시 작용 |
| `F8` | Delete | 선택/커서 항목을 휴지통으로 이동 (`⌘⌫`와 Forward Delete `⌦`도 동등) |

> **참고:** Touch Bar가 있는 MacBook이나 펑션 키 접근에 `Fn`이 필요한 키보드의 경우, **System Settings** > **Keyboard** > **Keyboard Shortcuts** > **Function Keys** > "Use F1, F2, etc. keys as standard function keys"를 활성화하여 펑션 키를 표준 키로 사용하도록 macOS를 구성할 수 있습니다.

---

## Total Commander 호환성 (v1.0.3에 추가)

Total Commander 사용자에게 익숙한 단축키가 기본으로 바인딩되어 있습니다. *리매핑 불가*로 표시된 키를 제외하고 모두 리매핑 가능합니다.

| 단축키 | 명령 | 설명 |
|----------|---------|-------------|
| `Shift+F5` | Duplicate in Same Folder | 커서 항목의 사본을 옆에 생성 |
| `Alt+F5` | Compress to ZIP | 선택/커서 항목의 압축 대화 상자 열기 |
| `Shift+F9` | Pack (alt) | 대체 압축 바인딩 |
| `Alt+F9` | Extract to Folder | 선택/커서 아카이브를 폴더로 추출 |
| `Shift+F4` | New Text File + Edit | 빈 텍스트 파일을 생성하고 TextEdit에서 열기 |
| `Shift+F6` | Rename (alt) | 대체 이름 변경 바인딩 |
| `Ctrl+U` | Swap Panels | 좌우 패널의 내용 교체 |
| `Opt+←` | Copy Path to Opposite Panel | 활성 패널의 경로를 반대 패널로 전송 |
| `Opt+→` | Copy Path to Opposite Panel (미러) | `Opt+←`와 같은 동작 (리매핑 불가) |
| `Alt+Shift+Enter` | Compute All Folder Sizes | 보이는 모든 하위 폴더의 크기 계산 |
| `Ctrl+\` | Go to Volume Root | 활성 패널을 현재 볼륨의 루트로 점프 |
| `Ctrl+B` | Branch View | 하위 디렉터리를 단일 목록으로 평면화 |
| `Ctrl+M` | Multi-Rename (alias) | Multi-Rename 열기 (Cmd+Shift+R과 동일; 리매핑 불가) |
| `Insert` | Toggle Select + Advance Cursor | 클래식 TC 표시 키 (리매핑 불가) |

> **참고:** `Opt+←` / `Opt+→`는 원래 `Ctrl+←` / `Ctrl+→`로 바인딩되었지만 (Total Commander 그대로 따름), macOS가 `Ctrl+←` / `Ctrl+→`를 Mission Control 워크스페이스 전환용으로 예약하여 원래 바인딩이 충돌했기 때문에 v1.0.4에서 다시 바인딩되었습니다. 자세한 내용은 [Changelog](Changelog)를 참조하세요.

### v1.8.0에 추가

1.8.0이 더한 Total Commander 습관입니다. 각각 무엇을 하는지는 [Total Commander 습관](Total-Commander-Habits-ko)에 있습니다.

| 단축키 | 명령 | 설명 |
|----------|---------|-------------|
| `Ctrl+D` | 디렉터리 핫리스트 | 북마크를 커서 행 아래 팝업으로 |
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
| `Ctrl+L` | 점유 공간 계산 | 표시한 항목의 크기, 디스크 점유, 개수 |
| `Opt+Return` | 정보 가져오기(별칭) | TC의 Alt+Enter |
| `Opt+Cmd+A` | 속성 변경… | 날짜, 잠금, 숨김 |
| `Ctrl+Z` | 코멘트 편집… | Finder 코멘트 |
| `Ctrl+Opt+C` | 비교 대상으로 선택 | 두 번째 파일에서 “파일”와(과) 비교 |

---

## 분석

파일 시스템 분석 및 모니터링 도구.

| 단축키 | 명령 | 설명 |
|----------|---------|-------------|
| *(미할당)* | Folder Heatmap | 폴더 크기를 트리맵/히트맵으로 시각화 |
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

> **참고:** 이러한 단축키 중 일부(`Cmd+C`, `Cmd+V`, `Cmd+Z` 등)는 Unifyl 자체 파일 명령의 기본값으로, Unifyl 내에서 파일 작업(파일 복사, 파일 붙여넣기, 파일 작업 실행 취소)에 재활용되지만 텍스트 입력 컨텍스트(예: 파일 이름 변경, 필터 바 입력)에서는 표준 기능도 수행합니다.

---

## 키보드 단축키 사용자 지정

Unifyl에서는 **설정** > **단축키 안내**(또는 `Cmd+,`를 누르고 단축키 안내 탭 선택)에서 카탈로그에 있는 모든 명령의 단축키를 사용자 지정할 수 있습니다.

### 단축키 에디터

단축키 설정 패널은 다음을 보여줍니다.

1. **검색 필드**: 이름으로 명령을 필터링합니다.
2. **카테고리 목록**: 모든 명령은 카테고리(File, Edit, Navigate, AI, Tools, View, General, Navigation, Search, Compare, Developer, Automation, Selection, Function Keys, Analysis)로 정리되어 있습니다.
3. **명령 테이블**: 각 행은 다음을 표시합니다.
   - **명령**: 명령 이름.
   - **단축키**: 현재 할당된 키 조합, 또는 **없음**.
   - **기록**: 새 단축키를 입력받는 버튼.
   - **기본값으로 되돌리기**: 변경한 행에만 나타나는 버튼; 변경한 행은 배경색도 다르게 표시됩니다.

### 새 단축키 할당

1. 명령 행의 **기록**을 클릭합니다.
2. 키보드에서 원하는 키 조합을 누릅니다(`Esc`는 취소).
3. 새 단축키가 즉시 적용됩니다.

보조 키 없는 문자나 숫자 하나는 거부되며(이 키는 이름으로 파일을 찾아가는 데 쓰입니다), 앱이 바인딩할 수 없는 키도 거부됩니다.

### 충돌 감지

단축키를 할당하면 Unifyl이 충돌을 확인합니다.

- **앱 충돌**: 다른 명령이 이미 해당 단축키를 사용하면 **단축키 충돌** 알림이 그 명령을 알려줍니다. **다시 지정**을 누르면 단축키가 옮겨지고(다른 명령은 단축키 없음 상태가 됨), **취소**하면 그대로 유지됩니다.
- **시스템 충돌**: 단축키가 macOS에 의해 예약된 경우(위 목록 참조), 경고가 나타나고 할당이 차단됩니다.
- **고정 키**: 파일 패널이 직접 처리하며 바꿀 수 없는 키(예: `Ctrl+C`, `Cmd+G`, `Insert`, `Cmd+1`…`Cmd+9`)도 같은 방식으로 차단됩니다.

### 단축키 재설정

| 동작 | 범위 |
|--------|-------|
| **기본값으로 되돌리기** | 변경한 행의 버튼으로 그 명령의 기본 단축키 복원 |
| **"*카테고리*"을(를) 기본값으로 되돌리기** | 선택한 카테고리의 모든 명령을 확인 후 기본값으로 재설정 |
| **전체를 기본값으로 되돌리기** | 모든 단축키를 확인 후 공장 기본값으로 재설정 |

### 단축키 할당 해제

명령에서 단축키를 제거하려면(키 바인딩 없음 상태로 두기):

1. 명령 행의 **기록**을 클릭합니다.
2. `Delete`(Backspace)를 눌러 할당을 지웁니다.
3. 명령은 메뉴 항목이나 명령 팔레트(`Cmd+Shift+P`)에 있는 경우 그곳에서 계속 사용할 수 있습니다.

### 저장소

커스텀 키보드 단축키는 `com.unifyl.customKeyBindings` 키 아래의 macOS UserDefaults에 저장됩니다. 수정된 바인딩만 저장되며 -- 수정되지 않은 명령은 내장 기본값을 사용합니다. 이는 다음을 의미합니다.

- 기본값으로 재설정하면 저장된 사용자 지정이 지워집니다.
- 앱 업데이트에서 추가된 명령은 기본 단축키와 함께 들어오며, 저장된 사용자 지정은 그대로 유지됩니다.

> **팁:** 다른 파일 매니저에서 마이그레이션하는 경우 단축키 에디터를 사용해 손에 익은 단축키와 일치시키세요. 예를 들어 다른 복사 단축키에 익숙하다면 `F5`를 다른 것으로 리매핑할 수 있습니다.
