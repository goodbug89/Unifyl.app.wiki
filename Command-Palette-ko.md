# Command Palette

Command Palette는 Unifyl의 범용 명령 런처입니다 — 메뉴를 탐색하거나 단축키를 기억할 필요 없이 애플리케이션의 어떤 명령, 도구, 설정, 동작에도 액세스할 수 있는 키보드 기반 인터페이스입니다.

![Command Palette](images/command-palette.png)

---

## 목차

- [개요](#overview)
- [Command Palette 열기](#opening-the-command-palette)
- [인터페이스](#the-interface)
- [명령 검색](#searching-commands)
  - [퍼지 검색](#fuzzy-search)
  - [검색 문법](#search-syntax)
  - [카테고리 접두사](#category-prefixes)
- [명령 카테고리](#command-categories)
  - [파일 작업](#file-operations)
  - [내비게이션](#navigation)
  - [View](#view)
  - [Search](#search)
  - [Compare](#compare)
  - [Tools](#tools)
  - [Developer](#developer)
  - [Automation](#automation)
  - [설정](#settings)
  - [테마](#theme)
  - [윈도우](#window)
- [키보드 전용 워크플로](#keyboard-only-workflow)
- [최근 사용 명령](#recently-used-commands)
- [퀵 런처로 사용](#using-as-a-quick-launcher)
  - [파일 또는 폴더 열기](#open-file-or-folder)
  - [북마크로 이동](#go-to-bookmark)
  - [테마 전환](#switch-theme)
  - [도구 열기](#open-tool)
  - [매크로 실행](#run-macro)
- [AI 자연어 명령](#ai-natural-language-commands)
- [키보드 단축키](#keyboard-shortcuts)
- [팁 & 트릭](#tips-and-tricks)

---

## 개요

Command Palette는 Unifyl의 200개 이상의 명령에 즉시 액세스할 수 있게 해줍니다. 메뉴 계층을 탐색하거나 수십 개의 키보드 단축키를 외우는 대신 다음과 같이 할 수 있습니다.

1. **Cmd+Shift+P**를 눌러 팔레트 열기
2. 원하는 것의 몇 글자 입력
3. **Return**을 눌러 실행

팔레트는 퍼지 매칭을 사용합니다 — 정확한 명령 이름을 입력할 필요가 없습니다. "comp dir"을 입력하면 "Compare Directories"가, "hex"를 입력하면 "Open Hex Editor"가 일치합니다.

---

## Command Palette 열기

| 방법 | 동작 |
|--------|--------|
| **Cmd+Shift+P** | 기본 단축키(항상 사용 가능) |
| **Automation > Command Palette** | 메뉴 막대 항목 |
| **툴바 버튼** | Command Palette 버튼을 툴바에 추가한 경우 |

팔레트는 Spotlight나 VS Code의 명령 팔레트처럼 활성 창 상단 중앙의 플로팅 패널로 열립니다.

---

## 인터페이스

```
┌───────────────────────────────────────────────────────────────┐
│  🔍  Type a command...                                    ✕   │
├───────────────────────────────────────────────────────────────┤
│  ★  Compare Files                              Cmd+D          │
│  ★  Compare Directories                        Cmd+Opt+D      │
│     Compress Selected Files                    Cmd+Shift+C    │
│     Copy Files                                 F5             │
│     Copy Path to Clipboard                     Cmd+Opt+C      │
│     Create New Folder                          Cmd+Shift+N    │
│     ...                                                       │
├───────────────────────────────────────────────────────────────┤
│  120+ commands available  │  ↑↓ Navigate  │  ⏎ Execute        │
└───────────────────────────────────────────────────────────────┘
```

**인터페이스 요소:**

| 요소 | 설명 |
|---------|-------------|
| **검색 필드** | 자동 포커스가 있는 텍스트 입력; 즉시 입력 시작 |
| **명령 목록** | 일치하는 명령의 스크롤 가능한 목록 |
| **명령 이름** | 명령의 표시 이름 |
| **단축키 배지** | 키보드 단축키(할당된 경우) 오른쪽에 표시 |
| **별 아이콘** | 최근 사용한 명령을 나타냄(맨 위에 표시) |
| **카테고리 배지** | 명령의 카테고리를 표시하는 작은 색상 라벨 |
| **상태 표시줄** | 총 일치 명령 수와 내비게이션 힌트 표시 |

---

## 명령 검색

### 퍼지 검색

Command Palette는 다음과 같은 지능형 퍼지 매칭을 사용합니다.

- 순서대로 문자를 일치시키지만 반드시 연속적일 필요는 없음
- 단어 경계의 일치를 우선시
- 관련성 순위 매김(정확한 일치 > 접두사 일치 > 퍼지 일치)
- 대소문자 구분 안 함

**예시:**

| 입력 | 상위 일치 | 이유 |
|----------|-----------|-----|
| `comp dir` | Compare Directories | Compare의 "comp", Directories의 "dir" 일치 |
| `hex` | Open Hex Editor | "Hex" 일치 |
| `cpy` | Copy Files | "Copy"의 "C", "p", "y" 일치 |
| `git push` | Git: Push | "git"과 "push" 일치 |
| `theme dark` | Set Theme: Midnight | "dark"가 포함된 테마 관련 명령 일치 |
| `rnm` | Multi-Rename | "Rename"의 "R", "n", "m" 일치 |
| `new tab` | New Tab | 정확한 단어 일치 |

### 검색 문법

**특수 검색 연산자:**

| 연산자 | 예시 | 설명 |
|----------|---------|-------------|
| `>` 접두사 | `>git` | 특정 카테고리의 명령만 표시 |
| `@` 접두사 | `@bookmark` | 북마크 및 위치 검색 |
| `#` 접두사 | `#macro` | 저장된 매크로 검색 |
| `:` 접두사 | `:settings` | 설정 섹션으로 직접 이동 |
| 일반 텍스트 | `compare` | 이름으로 모든 명령 검색 |

### 카테고리 접두사

`>` 접두사를 사용하여 카테고리별로 필터링하세요.

| 접두사 | 카테고리 |
|--------|----------|
| `>file` | 파일 작업 |
| `>nav` 또는 `>go` | 내비게이션 |
| `>view` | 보기 옵션 |
| `>search` | 검색 명령 |
| `>compare` 또는 `>diff` | 비교 도구 |
| `>tools` | 유틸리티 도구 |
| `>dev` | 개발자 도구 |
| `>auto` | 자동화 |
| `>settings` 또는 `>pref` | 설정 |
| `>theme` | 테마 전환 |
| `>window` | 윈도우 관리 |

**예:** `>dev`를 입력하면 Developer 카테고리 명령(Git, Docker, SSH 등)만 표시됩니다.

---

## 명령 카테고리

### 파일 작업

| 명령 | 단축키 | 설명 |
|---------|----------|-------------|
| New Tab | Cmd+T | 새 탭 열기 |
| Close Tab | Cmd+W | 현재 탭 닫기 |
| New Folder | Cmd+Shift+N | 새 폴더 생성 |
| Copy Files | F5 | 선택한 파일을 다른 패인으로 복사 |
| Move Files | F6 | 선택한 파일을 다른 패인으로 이동 |
| Delete Files | Cmd+Delete | 휴지통으로 이동 |
| Rename | Return | 인라인 리네임 |
| Multi-Rename | Ctrl+M | Multi-Rename 도구 열기 |
| Compress | Cmd+Shift+C | 선택에서 아카이브 생성 |
| Get Info | Cmd+I | 파일 정보 |
| Duplicate | Cmd+D | 선택한 파일 복제 |
| Create Alias | Cmd+L | 심볼릭 링크 생성 |
| Copy Path | Cmd+Opt+C | 파일 경로를 클립보드로 복사 |
| Copy Name | Cmd+Shift+C | 파일명을 클립보드로 복사 |

### 내비게이션

| 명령 | 단축키 | 설명 |
|---------|----------|-------------|
| Go Back | Cmd+[ | 이전 디렉토리로 이동 |
| Go Forward | Cmd+] | 다음 디렉토리로 이동 |
| Go Up | Cmd+Up | 상위 디렉토리로 이동 |
| Go Home | Cmd+Shift+H | 홈 디렉토리로 이동 |
| Go to Folder | Cmd+G | "Go to Folder" 대화상자 열기 |
| Go to Desktop | Cmd+Shift+D | 데스크톱으로 이동 |
| Go to Downloads | Cmd+Shift+L | 다운로드로 이동 |
| Go to Documents | Cmd+Shift+O | 문서로 이동 |
| Go to Applications | Cmd+Shift+A | 응용 프로그램으로 이동 |
| Open Bookmark | — | 저장된 북마크에서 선택 |
| Switch Pane | Tab | 패인 간 포커스 이동 |
| Focus Path Bar | Cmd+Opt+P | 편집을 위해 경로 표시줄에 포커스 |

### View

| 명령 | 단축키 | 설명 |
|---------|----------|-------------|
| Toggle Hidden Files | Cmd+Shift+. | 숨김 파일 표시/숨기기 |
| Toggle Dual Pane | Cmd+Opt+2 | 싱글과 듀얼 패인 전환 |
| Toggle Preview | Cmd+Shift+I | 파일 미리보기 패널 표시/숨기기 |
| Toggle Thumbnails | — | 목록에서 이미지 썸네일 표시/숨기기 |
| Sort by Name | — | 파일 목록을 이름으로 정렬 |
| Sort by Date | — | 파일 목록을 수정 날짜로 정렬 |
| Sort by Size | — | 파일 목록을 파일 크기로 정렬 |
| Sort by Extension | — | 파일 목록을 파일 확장자로 정렬 |
| Increase Font Size | Cmd+= | 파일 목록 폰트 키우기 |
| Decrease Font Size | Cmd+- | 파일 목록 폰트 줄이기 |
| Reset Font Size | Cmd+0 | 기본 폰트 크기로 재설정 |

### Search

| 명령 | 단축키 | 설명 |
|---------|----------|-------------|
| Filter | Cmd+F | 실시간 파일명 필터 활성화 |
| Advanced Search | Cmd+Shift+F | 고급 검색 패널 열기 |
| Search File Contents | — | 전문 콘텐츠 검색 |
| AI Semantic Search | — | AI 기반 시맨틱 파일 검색 |
| Find Duplicates | — | 중복 파일 찾기 실행 |

### Compare

| 명령 | 단축키 | 설명 |
|---------|----------|-------------|
| Compare Files | Cmd+D | 파일 diff 뷰어 열기 |
| Compare Binary | Cmd+Shift+D | 헥스 비교 열기 |
| Compare Directories | Cmd+Opt+D | 디렉토리 비교 열기 |
| Compare Images | — | 이미지 오버레이 비교 열기 |
| Synchronize Folders | Cmd+Opt+S | 폴더 동기화 열기 |
| 3-Way Merge | Cmd+Opt+M | 3-Way Merge 도구 열기 |

### Tools

| 명령 | 단축키 | 설명 |
|---------|----------|-------------|
| Checksum | — | 파일 체크섬 계산 |
| Open Hex Editor | — | 헥스 에디터로 파일 열기 |
| Open Log Viewer | — | 실시간 로그 뷰어 열기 |
| Open EXIF Editor | — | 이미지 EXIF 메타데이터 편집 |
| Incremental Backup | — | 증분 백업 실행 |
| QR Code Generator | — | 텍스트/URL에서 QR 코드 생성 |
| Media Info | — | 미디어 파일 정보 표시 |

### Developer

| 명령 | 단축키 | 설명 |
|---------|----------|-------------|
| Git: Status | — | Git 상태 패널 표시 |
| Git: Commit | — | Git 커밋 대화상자 열기 |
| Git: Push | — | 원격으로 푸시 |
| Git: Pull | — | 원격에서 풀 |
| Git: Stage File | — | 선택된 파일 스테이지 |
| Git: Unstage File | — | 선택된 파일 언스테이지 |
| Docker: List Containers | — | 실행 중인 Docker 컨테이너 표시 |
| SSH: Connect | — | SSH 연결 관리자 열기 |
| SSH: Tunnel Manager | — | SSH 포트 포워딩 관리 |

### Automation

| 명령 | 단축키 | 설명 |
|---------|----------|-------------|
| Open Terminal | Cmd+Opt+T | 인라인 터미널 토글 |
| Run Macro | — | 저장된 매크로 실행 |
| Record Macro | — | 매크로 녹화 시작/중지 |
| Open Scheduler | — | 작업 스케줄러 열기 |
| Plugin Manager | — | 플러그인 관리 열기 |

### 설정

| 명령 | 단축키 | 설명 |
|---------|----------|-------------|
| Open Settings | Cmd+, | Settings 창 열기 |
| Settings: General | — | General 탭으로 이동 |
| Settings: Terminal | — | Terminal 탭으로 이동 |
| Settings: File Colors | — | File Colors 탭으로 이동 |
| Settings: AI | — | AI 탭으로 이동 |
| Settings: Keyboard Shortcuts | — | Keyboard Shortcuts 탭으로 이동 |
| Settings: Icon Themes | — | Icon Themes 탭으로 이동 |

### 테마

| 명령 | 단축키 | 설명 |
|---------|----------|-------------|
| Set Theme: Default | — | Default 테마로 전환 |
| Set Theme: Classic Navy | — | Classic Navy 테마로 전환 |
| Set Theme: Midnight | — | Midnight 테마로 전환 |
| Set Theme: Nord | — | Nord 테마로 전환 |
| Set Theme: Solarized Light | — | Solarized Light 테마로 전환 |
| Set Theme: Solarized Dark | — | Solarized Dark 테마로 전환 |
| Set Theme: Monokai | — | Monokai 테마로 전환 |
| Set Theme: Dracula | — | Dracula 테마로 전환 |
| Set Theme: One Dark | — | One Dark 테마로 전환 |
| Set Theme: Gruvbox | — | Gruvbox 테마로 전환 |
| Set Theme: Catppuccin | — | Catppuccin 테마로 전환 |
| Set Theme: Tokyo Night | — | Tokyo Night 테마로 전환 |
| Appearance: Light | — | Light 모드로 전환 |
| Appearance: Dark | — | Dark 모드로 전환 |
| Appearance: Auto | — | Auto 모드로 전환 |
| Open Theme Editor | — | 커스텀 테마 에디터 열기 |

### 윈도우

| 명령 | 단축키 | 설명 |
|---------|----------|-------------|
| Close All Viewers | Cmd+Opt+W | 모든 뷰어 창 닫기 |
| Minimize | Cmd+M | 창 최소화 |
| Zoom | — | 창 확대/축소(최대화) 토글 |
| Enter Full Screen | Cmd+Ctrl+F | 전체 화면 모드 토글 |
| Save Workspace | — | 현재 탭/패인 레이아웃 저장 |
| Load Workspace | — | 저장된 워크스페이스 레이아웃 복원 |

---

## 키보드 전용 워크플로

Command Palette는 완전한 키보드 기반 워크플로를 위해 설계되었습니다.

| 단계 | 키 | 동작 |
|------|-----|--------|
| 1 | **Cmd+Shift+P** | 팔레트 열기 |
| 2 | 문자 입력 | 명령 필터링 |
| 3 | **위/아래 화살표** | 결과 탐색 |
| 4 | **Return** | 선택한 명령 실행 |
| 5 | **Esc** | 취소하고 닫기 |

**추가 키보드 상호작용:**

| 키 | 동작 |
|-----|--------|
| **Tab** | 상위 일치로 자동 완성(검색 필드 채움) |
| **Cmd+Backspace** | 검색 필드 지우기 |
| **Cmd+Up** | 첫 번째 결과로 이동 |
| **Cmd+Down** | 마지막 결과로 이동 |
| **Page Up / Page Down** | 페이지 단위로 결과 스크롤 |

**팁:** 마우스를 사용할 필요가 없습니다. 팔레트는 모든 동작을 키보드만으로 발견하고 실행할 수 있도록 설계되어 있습니다.

---

## 최근 사용 명령

Command Palette는 최근 실행한 명령을 기억하고 목록 상단에 표시합니다.

- **빈 검색 필드:** 최근에 사용한 최대 10개 명령을 별 아이콘과 함께 표시
- **입력 중:** 최근 일치가 랭킹에서 부스팅되어 동등한 관련성을 가진 비최근 명령보다 위에 나타남
- **영속성:** 최근 명령은 애플리케이션 재시작 간에 저장됨

이는 자주 사용하는 명령이 시간이 지남에 따라 더 쉽게 액세스되도록 함을 의미합니다 — 종종 Cmd+Shift+P 후 Return만으로 마지막 명령을 반복할 수 있습니다.

---

## 퀵 런처로 사용

Command Palette는 내장 명령 실행을 넘어 다양한 리소스의 퀵 런처 역할도 합니다.

### 파일 또는 폴더 열기

`@` 뒤에 경로 세그먼트를 입력하여 파일과 폴더를 검색합니다.

| 입력 | 동작 |
|-------|----------|
| `@downloads` | ~/Downloads로 이동 |
| `@project/src` | "project/src"가 포함된 북마크 경로로 이동 |
| `@readme` | "readme"와 일치하는 모든 북마크 위치로 이동 |

### 북마크로 이동

`@`를 입력하여 모든 저장된 북마크를 나열합니다. 필터링을 위해 입력을 시작합니다.

```
@proj     →  표시: /Users/me/Projects (북마크됨)
@nas      →  표시: smb://nas.local/share (북마크된 원격)
```

### 테마 전환

`theme`을 입력하여 모든 테마 전환 명령을 봅니다. 하나를 선택하면 라이브 프리뷰로 즉시 전환됩니다 — 화살표 키로 각 옵션을 강조 표시할 때마다 테마가 변경되며, Esc를 누르면 되돌아갑니다.

### 도구 열기

도구 이름을 입력하여 실행합니다.

| 입력 | 열리는 항목 |
|-------|-------|
| `hex` | Hex Editor(선택된 파일에 대해) |
| `log` | Log Viewer |
| `exif` | EXIF Editor |
| `checksum` | Checksum Calculator |
| `git` | Git Panel |
| `terminal` | Inline Terminal |

### 매크로 실행

`#` 뒤에 매크로 이름을 입력하여 저장된 매크로를 실행합니다.

```
#cleanup   →  "cleanup" 매크로 실행
#organize  →  "organize files" 매크로 실행
```

---

## AI 자연어 명령

AI 엔진이 활성화되면 Command Palette는 자연어 입력을 지원합니다. 정확한 명령 이름을 알 필요 없이 원하는 작업을 설명할 수 있습니다.

| 자연어 입력 | 해석된 명령 |
|-----------------------|-------------------|
| "show me hidden files" | Toggle Hidden Files |
| "compare these two folders" | Compare Directories |
| "make a zip of selected files" | Compress Selected Files |
| "find large files over 1GB" | Advanced Search(크기 > 1GB로 미리 구성됨) |
| "rename photos with dates" | Multi-Rename(EXIF Date 모드) |
| "connect to my server" | SSH: Connect |
| "sort by newest first" | Sort by Date(내림차순) |

자연어 처리는 CoreML을 사용하여 로컬에서 실행됩니다. AI 해석이 활성화되면 작은 표시기가 나타납니다. AI 해석이 잘못된 경우에도 전통적인 명령 목록을 스크롤할 수 있습니다.

---

## 키보드 단축키

| 단축키 | 동작 |
|----------|--------|
| **Cmd+Shift+P** | Command Palette 열기/닫기 |
| **Return** | 선택한 명령 실행 |
| **Esc** | Command Palette 닫기 |
| **Up/Down** | 명령 목록 탐색 |
| **Tab** | 자동 완성 |
| **Cmd+Backspace** | 검색 지우기 |
| **Page Up/Down** | 페이지 단위 스크롤 |

---

## 팁 & 트릭

### 키보드 단축키 발견
Command Palette는 키보드 단축키를 발견하기에 훌륭한 방법입니다. 어떤 명령이든 검색하면 오른쪽에 할당된 단축키가 표시됩니다. 이는 Settings > Keyboard Shortcuts를 탐색하는 것보다 빠릅니다.

### 마지막 명령 반복
**Cmd+Shift+P**를 누른 후 즉시 **Return**을 누르면 가장 최근에 실행한 명령이 반복됩니다.

### 테마 프리뷰
테마 명령을 탐색할 때 화살표 키로 강조 표시한 테마가 애플리케이션에서 라이브 프리뷰됩니다. Return을 눌러 확정하거나 Esc를 눌러 이전 테마로 되돌립니다.

### 다른 도구와 체이닝
많은 팔레트 명령은 자체 키보드 워크플로가 있는 대화상자나 도구를 엽니다. 예: Cmd+Shift+P > "multi rename" > Return은 Multi-Rename을 열고, 거기서 키보드만으로 계속 작업할 수 있습니다.

### 어떤 컨텍스트에서나 Command Palette
Command Palette는 Unifyl의 모든 컨텍스트 — 메인 창, 뷰어 창, 설정, 또는 아카이브 내부 — 에서 작동합니다. 일부 명령은 컨텍스트에 따라 비활성화될 수 있습니다(예: "Compare Files"는 파일이 선택되어야 함).

---

*참고: 단축키 커스터마이즈는 [Settings > Keyboard Shortcuts](Settings-ko#keyboard-shortcuts), 테마 전환은 [테마 및 커스터마이즈](Themes-and-Customization-ko), 리네임 도구는 [Multi-Rename](Multi-Rename-ko).*
