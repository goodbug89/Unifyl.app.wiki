# 테마 및 커스터마이즈

Unifyl은 종합적인 테마 및 시각 커스터마이즈 시스템을 제공합니다. 12가지 기본 내장 테마부터 풀 커스텀 테마 에디터, 파일 유형별 색상 코딩, SVG 아이콘 팩까지, 애플리케이션의 모든 시각적 측면을 취향에 맞게 조정할 수 있습니다.

![Theme Editor](images/theme-editor.png)

---

## 목차

- [개요](#개요)
- [Dark, Light, Auto 모드](#dark-light-auto-모드)
- [내장 테마](#내장-테마)
- [커스텀 테마 에디터](#커스텀-테마-에디터)
  - [테마 에디터 열기](#테마-에디터-열기)
  - [컬러 토큰](#컬러-토큰)
  - [라이브 프리뷰](#라이브-프리뷰)
  - [처음부터 테마 만들기](#처음부터-테마-만들기)
  - [기존 테마 편집](#기존-테마-편집)
- [테마 내보내기 및 가져오기 (.ultratheme)](#테마-내보내기-및-가져오기-ultratheme)
  - [테마 내보내기](#테마-내보내기)
  - [테마 가져오기](#테마-가져오기)
  - [커뮤니티 공유](#커뮤니티-공유)
- [파일 유형 색상 코딩](#파일-유형-색상-코딩)
  - [기본 색상 할당](#기본-색상-할당)
  - [파일 색상 커스터마이즈](#파일-색상-커스터마이즈)
  - [색상 코딩 규칙](#색상-코딩-규칙)
- [SVG 아이콘 팩](#svg-아이콘-팩)
  - [내장 아이콘 테마](#내장-아이콘-테마)
  - [아이콘 테마 프리셋 (100+)](#아이콘-테마-프리셋-100)
  - [GitHub에서 아이콘 테마 다운로드](#github에서-아이콘-테마-다운로드)
  - [아이콘 테마 관리](#아이콘-테마-관리)
  - [커스텀 SVG 아이콘](#커스텀-svg-아이콘)
- [폰트 커스터마이즈](#폰트-커스터마이즈)
- [툴바 커스터마이즈](#툴바-커스터마이즈)
- [키보드 단축키](#키보드-단축키)

---

## 개요

Unifyl의 시각 커스터마이즈는 여러 계층으로 구성되어 있습니다:

| 계층 | 제어 대상 | 설정 위치 |
|------|-----------|----------|
| **Appearance mode** | Light/Dark/Auto | Settings > General 또는 시스템 메뉴 바 |
| **Theme** | 전체 색상 구성(배경, 텍스트, 액센트) | Settings > Themes 또는 View 메뉴 |
| **File colors** | 파일 목록에서 파일 유형별 텍스트 색상 | Settings > File Colors |
| **Icon theme** | 파일 및 폴더 아이콘 | Settings > Icon Themes |
| **Font** | 파일 목록 및 뷰어 폰트 | Settings > General |
| **Toolbar** | 툴바에 표시될 버튼 | View > Customize Toolbar |

모든 커스터마이즈 변경 사항은 재시작 없이 즉시 적용됩니다.

---

## Dark, Light, Auto 모드

Unifyl은 세 가지 외관 모드를 지원합니다:

| 모드 | 동작 |
|------|------|
| **Light** | 시스템 설정과 무관하게 항상 라이트 외관 사용 |
| **Dark** | 시스템 설정과 무관하게 항상 다크 외관 사용 |
| **Auto** | macOS 시스템 외관을 따라감(자동 전환) |

**외관 모드 변경:**

- **Settings:** Settings > General > Appearance
- **메뉴:** View > Appearance > Light / Dark / Auto
- **Command Palette:** Cmd+Shift+P, "Appearance" 입력

각 내장 테마는 라이트와 다크 변형 모두를 제공합니다. Auto 모드에서는 시스템 외관이 변경될 때 테마가 라이트와 다크 변형 사이에서 자동으로 전환됩니다.

---

## 내장 테마

Unifyl은 12가지 정성껏 제작된 테마를 제공하며, 각각 라이트와 다크 변형이 있습니다:

| # | Theme Name | 설명 | 주 액센트 |
|---|-----------|------|-----------|
| 1 | **Default** | 시스템 색상을 사용한 깔끔한 macOS 네이티브 느낌 | System Blue |
| 2 | **Classic Navy** | 전통적인 파일 매니저 미학, 깊은 네이비 배경 | Navy Blue |
| 3 | **Midnight** | 고대비의 순수한 다크 테마 | Electric Blue |
| 4 | **Nord** | 인기 있는 Nord 팔레트 기반, 차분한 북극 톤 | Nord Frost Blue |
| 5 | **Solarized Light** | Ethan Schoonover의 Solarized 팔레트, 따뜻한 톤 | Solarized Yellow |
| 6 | **Solarized Dark** | Solarized의 다크 변형, 장시간 사용에 편안함 | Solarized Cyan |
| 7 | **Monokai** | 고전적인 Monokai 에디터 테마에서 영감 | Monokai Pink |
| 8 | **Dracula** | Dracula 색상 구성 기반, 풍부한 퍼플 | Dracula Purple |
| 9 | **One Dark** | Atom One Dark 영감, 균형 잡힌 대비 | One Dark Blue |
| 10 | **Gruvbox** | 레트로 그루브 색상 구성, 따뜻한 어스 톤 | Gruvbox Orange |
| 11 | **Catppuccin** | 파스텔 색상 팔레트, 부드럽고 모던 | Catppuccin Mauve |
| 12 | **Tokyo Night** | 도쿄 시티 라이트에서 영감, 시원한 블루와 퍼플 | Tokyo Night Blue |

**테마 전환:**

- **Settings:** Settings > Themes > 그리드에서 선택
- **메뉴:** View > Theme > (테마 이름)
- **Command Palette:** Cmd+Shift+P, 테마 이름 입력
- **키보드:** 기본 단축키 없음. Settings > Keyboard Shortcuts에서 할당 가능

설정 그리드의 각 테마에는 주요 색상을 보여주는 작은 미리보기 스와치가 표시되어, 전환 전에 시각적으로 비교할 수 있습니다.

---

## 커스텀 테마 에디터

커스텀 테마 에디터는 Unifyl 인터페이스의 모든 색상에 대해 완전한 제어를 제공합니다.

![Theme Editor](images/theme-editor.png)

### 테마 에디터 열기

- **Settings:** Settings > Themes > 임의의 테마에서 **Edit** 클릭, 또는 **Create New Theme** 클릭
- **메뉴:** View > Theme > Edit Theme...
- **Command Palette:** Cmd+Shift+P, "Theme Editor" 입력

### 컬러 토큰

테마 시스템은 인터페이스의 여러 부분을 제어하는 20개 이상의 컬러 토큰을 사용합니다. 각 토큰은 Light와 Dark 외관에 대해 독립적으로 설정할 수 있습니다.

**배경 색상:**

| Token | 제어 대상 |
|-------|-----------|
| `background.primary` | 메인 윈도우 배경 |
| `background.secondary` | 보조 패널(사이드바, 정보 바) |
| `background.tertiary` | 중첩 패널, 팝오버 |
| `background.selected` | 선택된 행/항목 배경 |
| `background.hover` | 호버 중인 행/항목 배경 |
| `background.toolbar` | 툴바 배경 |
| `background.statusBar` | 상태 표시줄 배경 |

**텍스트 색상:**

| Token | 제어 대상 |
|-------|-----------|
| `text.primary` | 메인 텍스트(파일명, 콘텐츠) |
| `text.secondary` | 보조 텍스트(파일 크기, 날짜, 메타데이터) |
| `text.disabled` | 비활성화/회색 텍스트 |
| `text.accent` | 링크, 인터랙티브 텍스트 |
| `text.selected` | 선택 시 텍스트 색상 |

**테두리 및 구분선 색상:**

| Token | 제어 대상 |
|-------|-----------|
| `border.primary` | 패널 테두리, 구분선 |
| `border.focused` | 포커스된 요소의 테두리 |
| `border.subtle` | 행 간 미세한 구분선 |

**액센트 및 시맨틱 색상:**

| Token | 제어 대상 |
|-------|-----------|
| `accent.primary` | 주 액센트 색상(버튼, 활성 표시기) |
| `accent.secondary` | 보조 액센트(배지, 카운트) |
| `semantic.success` | 성공 표시기(녹색) |
| `semantic.warning` | 경고 표시기(노란색) |
| `semantic.error` | 오류 표시기(빨간색) |
| `semantic.info` | 정보 표시기(파란색) |

**파일 목록 전용:**

| Token | 제어 대상 |
|-------|-----------|
| `fileList.alternateRow` | 교대 행 배경(지브라 스트라이프) |
| `fileList.gridLine` | 컬럼 간 그리드 선 색상 |
| `fileList.headerBackground` | 컬럼 헤더 배경 |
| `fileList.headerText` | 컬럼 헤더 텍스트 색상 |

### 라이브 프리뷰

컬러 토큰을 수정할 때마다 테마 에디터 오른쪽의 미리보기 창이 실시간으로 업데이트됩니다. 미리보기에는 다음의 축소 모형이 표시됩니다:

- 샘플 파일이 있는 파일 목록(폴더, 이미지, 코드 파일, 문서)
- 샘플 버튼이 있는 툴바
- 샘플 텍스트가 있는 상태 표시줄
- 선택 및 호버 상태
- 경로 바 / 브레드크럼

이를 통해 변경 사항을 적용하기 전에 정확히 어떻게 보일지 확인할 수 있습니다.

### 처음부터 테마 만들기

1. 테마 에디터를 엽니다
2. **Create New Theme**를 클릭합니다
3. 테마 이름을 입력합니다
4. 선택적으로 시작할 베이스 테마를 선택합니다(또는 모든 기본값으로 시작)
5. 각 토큰의 색상 선택기로 컬러 토큰을 수정합니다
6. Light와 Dark 탭을 전환하여 두 외관 모두에 색상을 설정합니다
7. **Save**를 클릭합니다

새 테마가 테마 목록에 나타나며 내장 테마처럼 선택할 수 있습니다.

### 기존 테마 편집

1. 수정할 테마를 선택합니다
2. **Edit**를 클릭합니다(또는 테마 스와치를 더블 클릭)
3. 원하는 대로 색상을 수정합니다
4. **Save**를 클릭해 테마를 업데이트하거나, **Save As**로 사본을 만듭니다

**참고:** 내장 테마는 덮어쓸 수 없습니다. 내장 테마에서 **Edit**를 클릭하면 자동으로 이름에 "(Custom)"이 추가된 사본이 만들어집니다.

---

## 테마 내보내기 및 가져오기 (.ultratheme)

### 테마 내보내기

커스텀 테마를 공유하려면:

1. Settings > Themes를 엽니다
2. 내보낼 테마를 우클릭합니다
3. **Export Theme...**를 선택합니다
4. 저장 위치를 선택합니다
5. 테마가 `.ultratheme` 파일로 저장됩니다

`.ultratheme` 파일은 JSON 기반 형식으로 다음을 포함합니다:
- 테마 이름과 메타데이터(작성자, 설명, 버전)
- Light와 Dark 외관의 모든 컬러 토큰
- 선택적 미리보기 이미지

**파일 구조 예시:**

```json
{
  "name": "My Custom Theme",
  "author": "Your Name",
  "description": "A warm, earthy theme for comfortable file browsing",
  "version": "1.0",
  "appearance": {
    "light": {
      "background.primary": "#FAFAF5",
      "background.secondary": "#F0EDE5",
      "text.primary": "#2D2A24",
      "accent.primary": "#B87333"
    },
    "dark": {
      "background.primary": "#1E1C18",
      "background.secondary": "#2A2720",
      "text.primary": "#E8E4DB",
      "accent.primary": "#D4944C"
    }
  }
}
```

### 테마 가져오기

`.ultratheme` 파일에서 테마를 설치하려면:

1. Finder 또는 Unifyl에서 `.ultratheme` 파일을 더블 클릭합니다(자동 임포트)
2. 또는: Settings > Themes > **Import Theme** 버튼 클릭 > 파일 선택

가져온 후 테마가 테마 목록에 나타나며 즉시 선택할 수 있습니다.

### 커뮤니티 공유

`.ultratheme` 형식은 공유를 위해 설계되었습니다. 다음을 할 수 있습니다:
- 이메일, 메시지, 파일 공유로 테마 공유
- 커뮤니티 포럼이나 GitHub 저장소에 테마 게시
- 커뮤니티가 만든 테마 탐색 및 다운로드

---

## 파일 유형 색상 코딩

파일 유형 색상 코딩은 파일 유형에 따라 서로 다른 텍스트 색상을 할당하여, 파일 목록에서 파일 카테고리를 한눈에 시각적으로 구분할 수 있게 합니다.

### 기본 색상 할당

| 파일 카테고리 | 기본 색상 (Dark) | 기본 색상 (Light) | 확장자 |
|--------------|------------------|------------------|--------|
| **Folders** | White (bold) | Black (bold) | (디렉터리) |
| **Executables** | Green | Dark Green | `.app`, `.exe`, `.sh`, `.command`, `.bat` |
| **Images** | Magenta | Purple | `.jpg`, `.png`, `.gif`, `.tiff`, `.heic`, `.svg`, `.webp`, `.bmp`, `.ico`, `.psd` |
| **Videos** | Pink | Dark Pink | `.mp4`, `.mov`, `.avi`, `.mkv`, `.webm`, `.flv`, `.wmv` |
| **Audio** | Cyan | Teal | `.mp3`, `.flac`, `.wav`, `.aac`, `.ogg`, `.m4a`, `.aiff`, `.wma` |
| **Archives** | Red | Dark Red | `.zip`, `.7z`, `.tar`, `.gz`, `.bz2`, `.xz`, `.rar`, `.zst`, `.dmg`, `.iso` |
| **Documents** | Blue | Dark Blue | `.pdf`, `.doc`, `.docx`, `.xls`, `.xlsx`, `.ppt`, `.pptx`, `.pages`, `.numbers`, `.key` |
| **Code** | Yellow | Dark Yellow | `.swift`, `.py`, `.js`, `.ts`, `.java`, `.c`, `.cpp`, `.rs`, `.go`, `.rb`, `.php` |
| **Data** | Orange | Dark Orange | `.json`, `.yaml`, `.xml`, `.csv`, `.sql`, `.db`, `.sqlite` |
| **Config** | Gray | Dark Gray | `.env`, `.ini`, `.conf`, `.cfg`, `.toml`, `.plist` |
| **Text** | Default | Default | `.txt`, `.md`, `.rtf`, `.log` |
| **System/Hidden** | Dim Gray | Light Gray | `.DS_Store`, `.gitignore`, dotfiles |
| **Symlinks** | Italic + Cyan | Italic + Teal | (모든 심볼릭 링크 파일) |

### 파일 색상 커스터마이즈

파일 유형 색상을 커스터마이즈하려면:

1. **Settings > File Colors**를 엽니다
2. 각 파일 카테고리가 색상 스와치와 함께 나열됩니다
3. 색상 스와치를 클릭해 macOS 색상 선택기를 엽니다
4. 새 색상을 선택합니다
5. 변경 사항이 모든 파일 목록에 즉시 적용됩니다

**카테고리별 토글:** 각 카테고리에는 켜기/끄기 토글이 있습니다. 카테고리를 끄면 해당 파일은 카테고리 색상 대신 기본 텍스트 색상을 사용합니다.

**사용자 정의 카테고리:** 사용자 정의 색상 규칙을 만들 수 있습니다:

1. File Colors 설정 하단의 **Add Rule**을 클릭합니다
2. 패턴을 입력합니다(예: `*.test.js`, `Makefile`, `*.min.*`)
3. 색상을 선택합니다
4. 우선순위를 설정합니다(사용자 정의 규칙은 기본 카테고리를 재정의)

### 색상 코딩 규칙

색상 할당은 우선순위 시스템을 따릅니다:

1. **사용자 정의 규칙** (최고 우선순위) — 사용자가 정의한 패턴
2. **macOS 태그** — 파일에 macOS 컬러 태그가 있는 경우, 그 컬러 도트가 파일 유형 색상과 함께 표시됨
3. **카테고리 색상** — 파일 확장자 매칭 기반
4. **기본 색상** — 어떤 규칙에도 일치하지 않을 때

**중요:** 파일 유형 색상은 파일 목록의 파일명 텍스트 색상에만 영향을 줍니다. 파일 아이콘에는 영향을 주지 않으며, 아이콘은 아이콘 테마 시스템이 제어합니다.

---

## SVG 아이콘 팩

Unifyl은 파일 및 폴더 아이콘에 SVG 기반 아이콘 테마를 사용해, 어떤 디스플레이 해상도에서도 선명하고 확장 가능한 아이콘을 제공합니다.

![Icon Themes](images/icon-themes.png)

### 내장 아이콘 테마

Unifyl은 5가지 내장 아이콘 테마를 제공합니다:

| # | 아이콘 테마 | 설명 | 아이콘 수 |
|---|-----------|------|-----------|
| 1 | **Unifyl Default** | macOS 미학에 어울리는 커스텀 디자인 아이콘 | 200+ 아이콘 |
| 2 | **Minimal** | 깔끔하고 단순한 아웃라인 아이콘 | 150+ 아이콘 |
| 3 | **Material** | Material Design 영감, 채워진 아이콘 | 200+ 아이콘 |
| 4 | **Seti** | VS Code의 인기 Seti UI 아이콘 세트 기반 | 180+ 아이콘 |
| 5 | **Catppuccin Icons** | Catppuccin 팔레트에 어울리는 파스텔 색상 아이콘 | 200+ 아이콘 |

각 아이콘 테마는 다음을 위한 아이콘을 포함합니다:
- 일반 파일 유형(문서, 이미지, 비디오, 오디오, 코드, 아카이브)
- 프로그래밍 언어(Swift, Python, JavaScript, TypeScript, Rust, Go, Java, C/C++, Ruby, PHP, 그 외 50+개)
- 구성 파일(Dockerfile, Makefile, .gitignore, package.json, tsconfig.json 등)
- 폴더 유형(node_modules, .git, src, build, docs, tests 등)
- 특수 파일(README, LICENSE, .env, .editorconfig 등)

### 아이콘 테마 프리셋 (100+)

5가지 내장 테마 외에도 Unifyl은 온디맨드로 다운로드 가능한 100+개의 커뮤니티 아이콘 테마 프리셋에 접근할 수 있도록 제공합니다.

**프리셋 탐색:**

1. **Settings > Icon Themes**를 엽니다
2. **Browse Presets** 탭을 클릭합니다
3. 카테고리화된 프리셋 목록을 스크롤합니다:
   - **Popular** — 가장 많이 다운로드된 프리셋
   - **Minimal** — 깔끔하고 단순한 아이콘 세트
   - **Colorful** — 생동감 있고 개성 있는 아이콘
   - **Monochrome** — 단색 아이콘 세트
   - **Language-specific** — 특정 생태계에 최적화(Web, iOS, Python 등)

각 프리셋은 다음을 표시합니다:
- 샘플 아이콘 미리보기 그리드
- 아이콘 수
- 작성자 이름
- 다운로드 크기
- 평점 / 다운로드 수

### GitHub에서 아이콘 테마 다운로드

아이콘 테마 프리셋은 GitHub에 호스팅되며 Unifyl 내에서 직접 다운로드됩니다:

1. Settings > Icon Themes > Browse Presets에서 프리셋 탐색
2. 임의의 프리셋에서 **Download**를 클릭
3. 프리셋이 다운로드됩니다(일반적으로 1-5 MB의 SVG 파일)
4. 다운로드 후 설치된 테마 목록에 프리셋이 나타남
5. 선택하면 즉시 적용

**수동 GitHub 설치:**

GitHub 저장소에서 아이콘 테마를 수동으로 설치할 수도 있습니다:

1. Settings > Icon Themes > **Install from URL...** 클릭
2. GitHub 저장소 URL을 붙여넣습니다(예: `https://github.com/user/unifyl-icons-mytheme`)
3. Unifyl이 저장소를 클론하고 아이콘 테마를 설치합니다
4. 저장소에는 `theme.json` 매니페스트와 SVG 아이콘 파일이 포함되어야 합니다

**아이콘 테마의 저장소 구조:**

```
unifyl-icons-mytheme/
├── theme.json              # Theme manifest (name, author, icon mappings)
├── icons/
│   ├── file.svg            # Default file icon
│   ├── folder.svg          # Default folder icon
│   ├── folder-open.svg     # Open folder icon
│   ├── swift.svg           # Swift file icon
│   ├── python.svg          # Python file icon
│   ├── javascript.svg      # JavaScript file icon
│   └── ...                 # Additional icons
└── README.md               # Optional description
```

**자동 업데이트:** 다운로드된 아이콘 테마는 주기적으로 업데이트를 확인합니다. 업데이트가 있으면 Settings > Icon Themes에 배지가 표시됩니다.

### 아이콘 테마 관리

**Settings > Icon Themes**는 설치된 아이콘 테마의 전체 관리를 제공합니다:

| 동작 | 설명 |
|------|------|
| **Select** | 테마를 클릭해 활성화 |
| **Preview** | 테마 위에 마우스를 올려 더 큰 미리보기 그리드 보기 |
| **Delete** | 우클릭 > Delete (내장 테마는 삭제 불가) |
| **Update** | 우클릭 > Check for Update (GitHub 출처 테마) |
| **Export** | 우클릭 > Export as .zip (공유용) |
| **Reveal** | 우클릭 > Show in Finder (아이콘 테마 디렉터리 열기) |

**아이콘 테마 디렉터리:** 커스텀 및 다운로드된 아이콘 테마는 다음에 저장됩니다:
```
~/Library/Application Support/Unifyl/IconThemes/
```

### 커스텀 SVG 아이콘

자신만의 아이콘을 만들거나 기존 아이콘을 수정할 수 있습니다:

**SVG 아이콘 요건:**
- SVG 1.1 형식
- 권장 viewBox: `0 0 24 24` (24x24 기본 크기)
- 동적 테마 색상을 지원하려면 `currentColor` 사용
- 아이콘당 파일 크기는 10 KB 이하로 유지
- 임베드된 래스터 이미지 피하기 — 순수 벡터만

**커스텀 아이콘 테마 만들기:**

1. SVG 아이콘 파일이 있는 디렉터리를 만듭니다
2. `theme.json` 매니페스트를 만듭니다:

```json
{
  "name": "My Icons",
  "author": "Your Name",
  "version": "1.0",
  "description": "My custom icon theme for Unifyl",
  "iconDefinitions": {
    "file": "icons/file.svg",
    "folder": "icons/folder.svg",
    "folder-open": "icons/folder-open.svg"
  },
  "fileExtensions": {
    "swift": "icons/swift.svg",
    "py": "icons/python.svg",
    "js": "icons/javascript.svg"
  },
  "fileNames": {
    "Dockerfile": "icons/docker.svg",
    "Makefile": "icons/makefile.svg",
    ".gitignore": "icons/git.svg"
  },
  "folderNames": {
    "node_modules": "icons/folder-node.svg",
    ".git": "icons/folder-git.svg",
    "src": "icons/folder-src.svg"
  }
}
```

3. 디렉터리를 `~/Library/Application Support/Unifyl/IconThemes/`에 배치
4. 테마가 Settings > Icon Themes에 나타남

**아이콘 해석 우선순위:**
1. `fileNames` — 정확한 파일명 일치(최고 우선순위)
2. `fileExtensions` — 확장자 일치
3. `folderNames` — 정확한 폴더명 일치
4. `iconDefinitions.file` / `iconDefinitions.folder` — 기본 폴백

---

## 폰트 커스터마이즈

Unifyl은 파일 목록과 뷰어에서 사용되는 폰트의 커스터마이즈를 허용합니다:

**Settings > General > Fonts:**

| 설정 | 설명 | 기본값 |
|------|------|--------|
| **File list font** | 파일명 및 메타데이터 컬럼에 사용되는 폰트 | System (SF Pro) |
| **File list font size** | 포인트 단위 크기 | 13 pt |
| **Viewer font** | 텍스트/코드 뷰어에 사용되는 폰트 | SF Mono |
| **Viewer font size** | 포인트 단위 크기 | 13 pt |
| **Terminal font** | 인라인 터미널에 사용되는 폰트 | SF Mono |
| **Terminal font size** | 포인트 단위 크기 | 12 pt |

**빠른 폰트 크기 조정:**

- 파일 목록에서: 키우기는 **Cmd+=**, 줄이기는 **Cmd+-**
- 뷰어에서: 동일한 단축키
- **Cmd+0**으로 기본 크기로 재설정

**모노스페이스 요건:** 뷰어와 터미널 폰트는 모노스페이스여야 합니다. 폰트 선택기는 이러한 설정에 대해 모노스페이스 폰트만 표시하도록 필터링합니다.

---

## 툴바 커스터마이즈

메인 윈도우 상단에 표시되는 툴바 버튼을 커스터마이즈합니다:

1. 툴바 영역을 우클릭합니다
2. **Customize Toolbar...**를 선택합니다
3. 추가하려면 팔레트에서 버튼을 드래그하고, 제거하려면 툴바 밖으로 버튼을 드래그합니다
4. 툴바 내에서 드래그하여 버튼을 재정렬합니다
5. **Done**을 클릭합니다

**사용 가능한 툴바 항목:**

| 항목 | 설명 |
|------|------|
| Back / Forward | 탐색 히스토리 |
| Path Bar | 브레드크럼 경로 표시 |
| View Mode | 리스트, 컬럼, 아이콘 보기 간 전환 |
| Sort | 정렬 순서 드롭다운 |
| Search | 필터 바 토글 |
| New Folder | 새 폴더 생성 |
| Terminal | 인라인 터미널 토글 |
| Compare | 비교 도구 열기 |
| Sync | 폴더 동기화 열기 |
| Archive | 선택한 파일 압축 |
| Spacer | 고정 너비 공간 |
| Flexible Space | 확장 가능한 공간 |

---

## 키보드 단축키

| Shortcut | 동작 |
|----------|------|
| **Cmd+=** | 폰트 크기 키우기 |
| **Cmd+-** | 폰트 크기 줄이기 |
| **Cmd+0** | 폰트 크기 재설정 |
| **Cmd+Shift+P** | Command Palette (테마/외관 명령 검색) |

---

*참고: 모든 커스터마이즈 환경설정은 [Settings](Settings-ko), 빠른 테마 전환은 [Command Palette](Command-Palette-ko), 파일 목록의 macOS 태그 컬러 도트는 [Tags](Tags-ko).*
