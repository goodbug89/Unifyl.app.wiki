# 설정

Unifyl의 Settings 윈도우는 애플리케이션의 모든 측면에 대한 중앙 집중식 설정을 제공합니다. 7개 탭으로 구성되어 있으며 각 탭은 별개의 커스터마이즈 영역을 다룹니다.

**Settings 열기:** **Cmd+,**를 누르거나 앱 메뉴 > **Settings...**를 선택합니다.

![Keyboard Shortcuts](images/keyboard-shortcuts.png)

---

## 목차

- [개요](#overview)
- [General](#general)
  - [언어](#language)
  - [모양](#appearance)
  - [파일 목록 옵션](#file-list-options)
  - [기본 정렬](#default-sort)
  - [숨김 파일](#hidden-files)
  - [시작 동작](#startup-behavior)
  - [업데이트](#updates)
- [Terminal](#terminal)
  - [셸 선택](#shell-selection)
  - [폰트와 크기](#font-and-size)
  - [색상](#colors)
  - [동작](#behavior)
  - [변수 삽입](#variable-insertion)
- [File Colors](#file-colors)
  - [카테고리 색상](#category-colors)
  - [커스텀 색상 규칙](#custom-color-rules)
  - [색상 토글](#color-toggle)
- [AI](#ai)
  - [AI 모델 제공자](#ai-model-provider)
  - [AI 기능 토글](#ai-features-toggle)
  - [프라이버시 설정](#privacy-settings)
  - [성능](#performance)
- [Companion](#companion)
  - [iOS Companion 앱](#ios-companion-app)
  - [페어링](#pairing)
  - [동기화 설정](#sync-settings)
- [Keyboard Shortcuts](#keyboard-shortcuts)
  - [단축키 목록](#the-shortcut-list)
  - [단축키 재매핑](#remapping-a-shortcut)
  - [새 단축키 기록](#recording-a-new-shortcut)
  - [충돌 감지](#conflict-detection)
  - [단축키 리셋](#resetting-shortcuts)
  - [단축키 검색](#searching-shortcuts)
  - [명령 카테고리](#command-categories)
- [Icon Themes](#icon-themes)
  - [아이콘 테마 선택](#selecting-an-icon-theme)
  - [내장 테마](#built-in-themes)
  - [프리셋 다운로드](#preset-downloads)
  - [커스텀 SVG 테마](#custom-svg-themes)
  - [아이콘 테마 관리](#icon-theme-management)

---

## 개요

Settings 윈도우는 상단에 7개 탭을 가진 탭 바를 사용합니다.

```
┌─────────────────────────────────────────────────────────────────────┐
│  [General] [Terminal] [File Colors] [AI] [Companion] [Shortcuts] [Icons]  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│                    (tab content area)                                 │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

모든 설정 변경은 즉시 적용됩니다 — "Apply"나 "Save" 버튼은 없습니다. 변경 사항은 자동으로 저장됩니다.

**빠른 접근:** Command Palette (Cmd+Shift+P)를 사용해 설정 이름을 입력하면 해당 탭과 섹션으로 바로 이동할 수 있습니다.

---

## General

General 탭은 언어, 모양, 파일 목록 동작, 정렬, 시작 옵션 등 애플리케이션 전반의 환경설정을 다룹니다.

### 언어

| 설정 | 옵션 | 기본값 |
|---------|---------|---------|
| **애플리케이션 언어** | English, Korean (한국어), Japanese (日本語), Chinese Simplified (简体中文), Chinese Traditional (繁體中文), German, French, Spanish | 시스템 언어 |

언어를 변경하면 모든 메뉴, 라벨, 다이얼로그, 메시지가 갱신됩니다. 완전한 적용을 위해서는 재시작을 권장하지만 대부분의 UI 요소는 즉시 갱신됩니다.

### 모양

| 설정 | 옵션 | 기본값 |
|---------|---------|---------|
| **모양 모드** | Light, Dark, Auto (시스템 따라가기) | Auto |
| **테마** | 12개 내장 + 커스텀 테마 | Default |
| **윈도우 불투명도** | 50% - 100% 슬라이더 | 100% |
| **사이드바 투명도** | On/Off | Off |

자세한 테마 정보는 [Themes and Customization](Themes-and-Customization-ko.md)을 참조하세요.

### 파일 목록 옵션

| 설정 | 설명 | 기본값 |
|---------|-------------|---------|
| **파일 확장자 표시** | 이름 컬럼에 파일 확장자 표시 | On |
| **파일 크기 표시** | 크기 컬럼 표시 | On |
| **수정 날짜 표시** | 날짜 컬럼 표시 | On |
| **권한 표시** | Unix 권한 컬럼 표시 | Off |
| **소유자 표시** | 파일 소유자 컬럼 표시 | Off |
| **아이콘 표시** | 파일 타입 아이콘 표시 | On |
| **썸네일 표시** | 일반 아이콘 대신 이미지 썸네일 표시 | Off |
| **썸네일 크기** | Small (16px), Medium (24px), Large (32px), Extra Large (48px) | Medium |
| **행 색상 교대** | 파일 목록의 줄무늬 효과 | On |
| **그리드 라인** | 가로/세로 그리드 라인 표시 | 가로만 |
| **날짜 형식** | Relative ("2 hours ago"), Short ("03/15"), Medium ("Mar 15, 2024"), Long ("March 15, 2024 2:30 PM") | Medium |
| **크기 형식** | Decimal (1000 기반: KB, MB, GB) 또는 Binary (1024 기반: KiB, MiB, GiB) | Decimal |
| **싱글 클릭 동작** | Select (기본) 또는 Open | Select |
| **더블 클릭 동작** | Open (기본) 또는 Enter folder/run | Open |

### 기본 정렬

| 설정 | 옵션 | 기본값 |
|---------|---------|---------|
| **정렬 기준** | Name, Date Modified, Date Created, Size, Extension, Kind | Name |
| **정렬 방향** | Ascending, Descending | Ascending |
| **폴더 우선** | 항상 폴더를 파일 앞에 표시 | On |
| **자연 정렬** | 숫자를 자연스럽게 정렬 (1, 2, 10 vs. 1, 10, 2) | On |
| **대소문자 구분** | 대소문자 구분 또는 무관한 이름 정렬 | Case-insensitive |

### 숨김 파일

| 설정 | 설명 | 기본값 |
|---------|-------------|---------|
| **숨김 파일 표시** | `.`로 시작하는 파일 및 시스템 숨김 파일 표시 | Off |
| **시스템 파일 표시** | macOS 시스템 파일 표시 (.DS_Store, .Spotlight-V100 등) | Off |
| **커스텀 숨김 패턴** | 추가로 숨길 패턴 (glob 문법) | `.git`, `node_modules` |

숨김 파일 토글은 파일 목록에서 **Cmd+Shift+.**로도 빠르게 전환할 수 있습니다.

### 시작 동작

| 설정 | 옵션 | 기본값 |
|---------|---------|---------|
| **시작 시** | 홈 디렉터리 열기, 마지막 사용 디렉터리 열기, 특정 디렉터리 열기, 마지막 세션 복원 (모든 탭) | 마지막 세션 복원 |
| **기본 시작 경로** | "특정 디렉터리 열기" 선택 시 열 경로 | ~ (Home) |
| **패인 레이아웃** | 싱글 패인, 듀얼 패인 | 듀얼 패인 |
| **윈도우 위치 복원** | 윈도우 위치와 크기 기억 | On |
| **로그인 시 열기** | macOS 시작 시 Unifyl 실행 | Off |

### 업데이트

| 설정 | 설명 | 기본값 |
|---------|-------------|---------|
| **업데이트 확인** | 자동으로 업데이트 확인 (Sparkle 프레임워크) | On |
| **업데이트 주기** | Daily, Weekly, Monthly | Weekly |
| **베타 버전 포함** | 사전 릴리스 업데이트 받기 | Off |

---

## Terminal

Terminal 탭은 메인 윈도우 하단에 나타나는 인라인 터미널 패널을 설정합니다.

### 셸 선택

| 설정 | 옵션 | 기본값 |
|---------|---------|---------|
| **셸** | zsh, bash, fish, sh, Custom | zsh (시스템 기본값) |
| **커스텀 셸 경로** | 커스텀 셸 바이너리 경로 | — |
| **로그인 셸** | 셸을 로그인 셸로 사용 (-l 플래그) | On |

### 폰트와 크기

| 설정 | 옵션 | 기본값 |
|---------|---------|---------|
| **폰트** | 설치된 모든 고정폭 폰트 | SF Mono |
| **폰트 크기** | 8pt - 24pt | 12pt |
| **줄 간격** | 1.0 - 2.0 | 1.2 |
| **커서 스타일** | Block, Underline, Bar | Block |
| **커서 깜박임** | On/Off | On |

### 색상

터미널은 16개 ANSI 색상으로 구성된 커스텀 색상 스킴을 지원합니다.

| 색상 인덱스 | 이름 | 기본 (Dark) | 기본 (Light) |
|-------------|------|----------------|-----------------|
| 0 | Black | `#1E1E1E` | `#000000` |
| 1 | Red | `#FF6B6B` | `#CC0000` |
| 2 | Green | `#69DB7C` | `#00730A` |
| 3 | Yellow | `#FFD43B` | `#856600` |
| 4 | Blue | `#74C0FC` | `#0055CC` |
| 5 | Magenta | `#DA77F2` | `#8800AA` |
| 6 | Cyan | `#66D9E8` | `#007070` |
| 7 | White | `#E9ECEF` | `#CCCCCC` |
| 8 | Bright Black | `#495057` | `#666666` |
| 9 | Bright Red | `#FF8787` | `#FF0000` |
| 10 | Bright Green | `#8CE99A` | `#00CC00` |
| 11 | Bright Yellow | `#FFE066` | `#CCCC00` |
| 12 | Bright Blue | `#91D5FF` | `#0088FF` |
| 13 | Bright Magenta | `#E599F7` | `#CC00CC` |
| 14 | Bright Cyan | `#99E9F2` | `#00CCCC` |
| 15 | Bright White | `#F8F9FA` | `#FFFFFF` |

추가 색상 설정:

| 설정 | 설명 | 기본값 |
|---------|-------------|---------|
| **배경** | 터미널 배경색 | 테마에 따라 다름 |
| **전경** | 기본 텍스트 색상 | 테마에 따라 다름 |
| **선택** | 선택된 텍스트 배경 | 반투명 파랑 |
| **커서** | 커서 색상 | 액센트 색상 |

**프리셋:** 내장 색상 프리셋 (Solarized, Monokai, Dracula, Nord, One Dark, Gruvbox) 중에서 선택하거나 자신의 프리셋을 저장할 수 있습니다.

### 동작

| 설정 | 설명 | 기본값 |
|---------|-------------|---------|
| **스크롤백 라인** | 스크롤 히스토리에 유지할 라인 수 | 10,000 |
| **벨** | 시각적 벨 (플래시), 오디오 벨, 또는 없음 | Visual |
| **선택 시 복사** | 선택된 텍스트를 자동으로 클립보드에 복사 | Off |
| **Cmd+V로 붙여넣기** | 터미널에 Cmd+V 붙여넣기 허용 | On |
| **Option을 Meta로** | 터미널에서 Option 키를 Meta/Alt로 사용 | Off |
| **초기 디렉터리** | 현재 파일 목록 디렉터리, Home, 또는 Custom | 현재 디렉터리 |

### 변수 삽입

인라인 터미널은 명령 실행 시 치환되는 특수 변수를 지원합니다.

| 변수 | 치환 결과 | 예시 |
|----------|-----------|---------|
| `$F` | 포커스된 파일의 전체 경로 | `/Users/me/docs/report.pdf` |
| `$D` | 현재 디렉터리 경로 | `/Users/me/docs` |
| `$S` | 선택된 모든 파일의 공백 구분 경로 | `/Users/me/docs/a.txt /Users/me/docs/b.txt` |
| `$f` | 확장자 포함 파일명 | `report.pdf` |
| `$n` | 확장자 제외 파일명 | `report` |
| `$e` | 파일 확장자만 | `pdf` |
| `$O` | 반대편 패인의 현재 디렉터리 | `/Users/me/backup` |

**사용 예시:** 터미널에 `cp $F $O/`를 입력하면 포커스된 파일이 반대편 패인의 디렉터리로 복사됩니다.

---

## File Colors

File Colors 탭은 파일 타입에 따라 파일 목록의 파일명 텍스트 색상을 제어합니다.

### 카테고리 색상

각 파일 카테고리에는 색상 선택기와 활성/비활성 토글이 있습니다.

| 카테고리 | 기본 (Dark) | 기본 (Light) | 토글 |
|----------|---------------|-----------------|--------|
| **Folders** | White (bold) | Black (bold) | 항상 켜짐 |
| **Executables** | `#69DB7C` | `#1A7A1A` | On |
| **Images** | `#DA77F2` | `#8800AA` | On |
| **Videos** | `#F783AC` | `#CC3366` | On |
| **Audio** | `#66D9E8` | `#007070` | On |
| **Archives** | `#FF6B6B` | `#CC0000` | On |
| **Documents** | `#74C0FC` | `#0055CC` | On |
| **Code** | `#FFD43B` | `#856600` | On |
| **Data** | `#FFA94D` | `#CC6600` | On |
| **Config** | `#868E96` | `#555555` | On |
| **Text** | Default | Default | Off |
| **System/Hidden** | `#495057` | `#AAAAAA` | On |
| **Symlinks** | Italic + `#66D9E8` | Italic + `#007070` | On |

### 커스텀 색상 규칙

카테고리 기본값을 재정의하는 커스텀 색상 규칙을 만들 수 있습니다.

1. **Add Rule** 클릭
2. 규칙 설정:

| 필드 | 설명 | 예시 |
|-------|-------------|---------|
| **Pattern** | 매칭을 위한 glob 패턴 | `*.test.js` |
| **Color** | 텍스트 색상 | Blue |
| **Bold** | 굵은 글씨 | Off |
| **Italic** | 기울임 글씨 | On |
| **Priority** | 숫자 우선순위 (높을수록 우선) | 100 |

**예시 규칙:**

| 패턴 | 색상 | 사용 사례 |
|---------|-------|----------|
| `*.min.js` | Gray | 압축된 파일 구분 |
| `*.test.*` | Green | 테스트 파일 강조 |
| `Makefile` | Yellow | 빌드 파일 표시 |
| `*.lock` | Dim gray | 락 파일 약화 |
| `TODO*` | Red bold | TODO 파일 강조 |

### 색상 토글

File Colors 탭 상단의 마스터 토글은 모든 파일 색상 코딩을 한 번에 활성화/비활성화합니다. 비활성화하면 모든 파일이 기본 텍스트 색상을 사용합니다.

---

## AI

AI 탭은 Unifyl의 AI 기반 기능을 설정합니다. 모든 AI 처리는 Mac에서 로컬로 실행됩니다.

![AI Settings](images/ai-settings.png)

### AI 모델 제공자

| 설정 | 설명 | 기본값 |
|---------|-------------|---------|
| **제공자** | CoreML (로컬 전용) | CoreML |
| **비전 모델** | 이미지 분석용 모델 (AI 리네임, 이미지 검색) | MobileVLM v2 |
| **텍스트 모델** | 문서 분석 및 NLP용 모델 | DistilBERT |
| **임베딩 모델** | 시맨틱 검색 임베딩용 모델 | MiniLM-L6-v2 |

**모델 관리:**

| 동작 | 설명 |
|--------|-------------|
| **모델 다운로드** | 아직 설치되지 않은 모델 다운로드 |
| **모델 업데이트** | 새 모델 버전 확인 |
| **모델 삭제** | 디스크 공간 확보를 위해 다운로드된 모델 제거 |
| **모델 정보** | 모델 세부 정보 보기: 크기, 버전, 기능, 벤치마크 점수 |

**사용 가능한 모델:**

| 카테고리 | 모델 | 크기 | 속도 | 품질 |
|----------|-------|------|-------|---------|
| Vision (small) | MobileVLM v2 | 500 MB | Fast | Good |
| Vision (large) | LLaVA 1.6 7B | 4.2 GB | Moderate | Excellent |
| Text (small) | DistilBERT | 260 MB | Fast | Good |
| Text (large) | Phi-3 Mini | 2.3 GB | Moderate | Excellent |
| Embedding | MiniLM-L6-v2 | 90 MB | Very fast | Good |
| Embedding | BGE-M3 | 680 MB | Fast | Excellent |

### AI 기능 토글

각 AI 기능별 개별 토글:

| 기능 | 설명 | 기본값 |
|---------|-------------|---------|
| **AI Rename** | 콘텐츠로부터 설명적인 파일명 생성 | On |
| **Semantic Search** | 키워드가 아닌 의미로 파일 검색 | On |
| **Auto-Classification** | 파일 정리 카테고리 제안 | On |
| **Smart Tagging** | NLP 기반 키워드 추출로 태그 제안 | On |
| **Duplicate Intelligence** | 지각 해싱을 통한 유사 중복 감지 | On |
| **Natural Language Commands** | Command Palette에서 자연어 해석 | On |

개별 기능을 비활성화하면 처리 능력과 메모리를 절약할 수 있습니다.

### 프라이버시 설정

| 설정 | 설명 | 기본값 |
|---------|-------------|---------|
| **처리 위치** | 로컬 전용 (클라우드 없음) | Local only |
| **인덱스 위치** | 벡터 데이터베이스 저장 위치 | ~/Library/Application Support/Unifyl/VectorDB/ |
| **제외 디렉터리** | AI 인덱싱에서 제외할 디렉터리 | ~/Library, /System, /Applications |
| **인덱스 삭제** | AI가 생성한 모든 데이터 삭제 (임베딩, 분류) | — |

**프라이버시 보장:** Unifyl의 모든 AI 처리는 Apple Neural Engine (Apple Silicon) 또는 CPU (Intel)를 사용해 Mac에서 완전히 실행됩니다. 파일 콘텐츠, 파일명, 메타데이터는 어떤 서버로도 전송되지 않습니다. AI 설정 페이지는 이를 확인하는 영구적인 프라이버시 배지를 표시합니다.

### 성능

| 설정 | 설명 | 기본값 |
|---------|-------------|---------|
| **백그라운드 인덱싱** | 백그라운드에서 AI 검색을 위한 파일 인덱싱 | On |
| **인덱싱 우선순위** | CPU 우선순위: Low (백그라운드), Medium, High | Low |
| **AI 최대 메모리** | AI 모델의 최대 RAM | 1 GB |
| **GPU 가속** | 추론에 Metal GPU 사용 (Apple Silicon) | On |
| **동시 작업** | 동시에 처리할 파일 수 | 4 |

---

## Companion

Companion 탭은 iPhone 또는 iPad에서 원격 파일 접근을 위한 iOS Companion 앱을 설정합니다.

### iOS Companion 앱

Unifyl Companion 앱 (App Store에서 별도 제공)을 사용하면 다음이 가능합니다.

- iPhone/iPad에서 Mac의 파일시스템 탐색
- Mac과 iOS 기기 간 파일 전송
- Mac의 파일 작업 원격 트리거
- 북마크 및 최근 위치 접근
- 모바일에서 파일 미리보기 확인

### 페어링

| 단계 | 동작 |
|------|--------|
| 1 | iOS 기기에 Unifyl Companion 설치 |
| 2 | 두 기기가 동일한 Wi-Fi 네트워크에 있는지 확인 |
| 3 | Unifyl Settings > Companion에서 **Enable Companion** 클릭 |
| 4 | 6자리 페어링 코드 표시 |
| 5 | iOS 앱에 코드 입력으로 페어링 |
| 6 | 선택적으로 Settings에 표시된 QR 코드를 스캔해 즉시 페어링 |

**보안:**
- 모든 통신은 TLS 1.3으로 암호화됩니다
- 페어링 시 Keychain에 저장되는 고유한 기기 인증서가 생성됩니다
- 페어링된 각 기기는 Settings > Companion > Paired Devices에서 해지할 수 있습니다

### 동기화 설정

| 설정 | 설명 | 기본값 |
|---------|-------------|---------|
| **Enable Companion** | Companion 앱 연결 허용 | Off |
| **Port** | Companion 연결용 네트워크 포트 | 52736 |
| **인증 요구** | 연결 전 iOS에서 Touch ID / Face ID 요청 | On |
| **파일 전송 제한** | 무선 전송 최대 파일 크기 | 500 MB |
| **자동 검색** | 로컬 네트워크에서 Bonjour 검색 허용 | On |

---

## Keyboard Shortcuts

Keyboard Shortcuts 탭에서는 Unifyl의 모든 키보드 단축키를 보고, 검색하고, 재매핑할 수 있습니다.

![Keyboard Shortcuts](images/keyboard-shortcuts.png)

### 단축키 목록

단축키 목록은 120개 이상의 재매핑 가능한 명령을 표시합니다.

```
┌─────────────────────────────────────────────────────────────────────┐
│  🔍 Search shortcuts...                                             │
├─────────────────────────────────────────────────────────────────────┤
│  Category    │ Command                  │ Shortcut          │ Status │
│──────────────┼──────────────────────────┼───────────────────┼────────│
│  File        │ New Tab                  │ Cmd+T             │        │
│  File        │ Close Tab                │ Cmd+W             │        │
│  File        │ Copy Files               │ F5                │        │
│  File        │ Move Files               │ F6                │        │
│  File        │ Delete                   │ Cmd+Delete        │        │
│  File        │ Rename                   │ Return            │        │
│  File        │ Multi-Rename             │ Ctrl+M            │        │
│  Navigation  │ Go Back                  │ Cmd+[             │        │
│  Navigation  │ Go Forward               │ Cmd+]             │        │
│  Navigation  │ Go Up                    │ Cmd+Up            │        │
│  View        │ Toggle Hidden Files      │ Cmd+Shift+.       │        │
│  Compare     │ Compare Files            │ Cmd+D             │ ⚠      │
│  ...                                                                 │
├─────────────────────────────────────────────────────────────────────┤
│  Double-click a shortcut to change  │  120 commands  │  1 conflict  │
└─────────────────────────────────────────────────────────────────────┘
```

**컬럼:**

| 컬럼 | 설명 |
|--------|-------------|
| **Category** | 명령 카테고리 (File, Navigation, View, Search, Compare, Tools, Developer, Automation) |
| **Command** | 명령 이름 |
| **Shortcut** | 현재 할당된 단축키 |
| **Status** | 충돌 시 경고 아이콘 |

### 단축키 재매핑

키보드 단축키를 변경하려면:

1. 목록에서 명령을 찾습니다 (스크롤 또는 검색)
2. 해당 명령의 **Shortcut** 컬럼을 더블 클릭합니다
3. 셀이 기록 모드로 들어갑니다 ("Press shortcut..." 표시)
4. 원하는 키 조합을 누릅니다
5. 새 단축키가 즉시 저장됩니다

**또는:**

1. 명령을 선택합니다
2. 하단의 **Record Shortcut** 버튼을 클릭합니다
3. 원하는 키 조합을 누릅니다
4. **Accept**를 클릭하거나 Return을 눌러 확정합니다

### 새 단축키 기록

기록 모드 중:

- 임의의 키 조합 (수정자 키 + 글자/숫자/기능 키)을 누릅니다
- 지원되는 수정자: Cmd, Opt (Alt), Ctrl, Shift
- 기능 키: F1-F19
- 특수 키: Return, Delete, Backspace, Tab, Space, 화살표 키, Home, End, Page Up/Down
- Escape는 단축키를 변경하지 않고 기록을 취소합니다

**유효한 단축키 예시:**

| 단축키 | 키 |
|----------|------|
| `Cmd+N` | Command + N |
| `Cmd+Shift+F` | Command + Shift + F |
| `Ctrl+Opt+D` | Control + Option + D |
| `F5` | F5 (수정자 없음) |
| `Cmd+F5` | Command + F5 |
| `Cmd+Opt+Shift+T` | Command + Option + Shift + T |

### 충돌 감지

Unifyl은 새로 할당된 단축키가 기존 명령과 충돌할 때 이를 자동으로 감지합니다.

**충돌이 감지되면:**

1. 경고 다이얼로그가 나타납니다: "Cmd+D is already assigned to 'Duplicate File'. Reassign?"
2. 옵션:
   - **Reassign** — 새 명령에 단축키 할당; 기존 명령은 할당 해제됨
   - **Cancel** — 원래 할당을 변경 없이 유지
   - **Assign Both** — 두 명령이 동일한 단축키를 갖도록 허용 (활성 명령은 컨텍스트에 따라 다름)

**충돌 표시:**

- 충돌하는 명령의 **Status** 컬럼에 노란 경고 아이콘이 나타납니다
- 상태 바에 총 충돌 수가 표시됩니다
- 충돌 위에 마우스를 올리면 단축키를 공유하는 다른 명령이 표시됩니다

**시스템 단축키 보호:** 특정 macOS 시스템 단축키는 재정의할 수 없습니다.

| 보호된 단축키 | 시스템 기능 |
|-------------------|-----------------|
| Cmd+Q | 애플리케이션 종료 |
| Cmd+H | 애플리케이션 숨기기 |
| Cmd+M | 윈도우 최소화 |
| Cmd+Tab | 앱 전환기 |
| Cmd+Space | Spotlight |
| Cmd+, | Settings 열기 |

보호된 단축키를 할당하려고 하면 해당 키가 macOS에 예약되어 있음을 안내하는 메시지가 표시됩니다.

### 단축키 리셋

| 동작 | 설명 |
|--------|-------------|
| **개별 리셋** | 명령 우클릭 > "Reset to Default" |
| **카테고리 리셋** | 카테고리 헤더 우클릭 > "Reset Category to Defaults" |
| **전체 리셋** | 하단의 "Reset All to Defaults" 버튼 클릭 |

커스텀 단축키의 우발적 손실을 방지하기 위해 리셋 전 확인 다이얼로그가 표시됩니다.

### 단축키 검색

단축키 목록 상단의 검색 필드는 다음으로 필터링합니다.

- **명령 이름:** "rename"을 입력해 모든 리네임 관련 명령 찾기
- **단축키:** "Cmd+D"를 입력해 해당 단축키를 사용하는 명령 찾기
- **카테고리:** "Developer"를 입력해 개발자 명령만 표시

### 명령 카테고리

120개 이상의 모든 명령은 다음 카테고리로 구성됩니다.

| 카테고리 | 개수 | 예시 |
|----------|-------|---------|
| **File** | 25+ | New Tab, Copy, Move, Delete, Rename, Compress, Get Info |
| **Edit** | 10+ | Undo, Redo, Cut, Copy, Paste, Select All |
| **Navigation** | 15+ | Back, Forward, Up, Home, Go to Folder, Bookmarks |
| **View** | 15+ | Hidden Files, Sort, Preview, Thumbnails, Font Size |
| **Search** | 8+ | Filter, Advanced Search, Content Search, AI Search |
| **Compare** | 8+ | File Diff, Binary Diff, Image Compare, Directory Compare, Sync, 3-Way Merge |
| **Tools** | 12+ | Checksum, Hex Editor, Log Viewer, EXIF, Backup |
| **Developer** | 10+ | Git Status, Git Commit, Git Push, Docker, SSH |
| **Automation** | 8+ | Terminal, Command Palette, Macro Record, Scheduler |
| **Window** | 5+ | Close Viewers, Minimize, Full Screen, Workspace |

---

## Icon Themes

Icon Themes 탭은 파일 목록에 표시되는 파일 및 폴더 아이콘 테마를 관리합니다.

![Icon Themes](images/icon-themes.png)

### 아이콘 테마 선택

탭은 설치된 아이콘 테마를 그리드로 표시합니다. 각 테마는 샘플 아이콘 미리보기를 보여줍니다. 테마를 클릭하면 즉시 활성화됩니다.

### 내장 테마

Unifyl에는 5개의 아이콘 테마가 포함되어 있습니다.

| 테마 | 스타일 | 아이콘 개수 |
|-------|-------|------------|
| **Unifyl Default** | macOS-네이티브, 둥근 형태 | 200+ |
| **Minimal** | 얇은 외곽선 | 150+ |
| **Material** | 채워진 형태, Material Design | 200+ |
| **Seti** | VS Code Seti UI 스타일 | 180+ |
| **Catppuccin Icons** | 파스텔 색상 | 200+ |

### 프리셋 다운로드

**Browse Presets** 버튼을 클릭하면 100개 이상의 다운로드 가능한 아이콘 테마 프리셋에 접근할 수 있습니다.

| 컬럼 | 설명 |
|--------|-------------|
| **Preview** | 테마의 샘플 아이콘 |
| **Name** | 테마 이름 |
| **Author** | 제작자 이름 |
| **Icons** | 포함된 아이콘 개수 |
| **Size** | 다운로드 크기 |
| **Status** | 설치되지 않음 / 설치됨 / 업데이트 가능 |

**Download**를 클릭해 프리셋을 설치합니다. 다운로드된 테마는 내장 테마와 함께 메인 그리드에 표시됩니다.

### 커스텀 SVG 테마

커스텀 SVG 아이콘 테마를 설치하려면:

1. **Install Custom Theme...** 클릭
2. SVG 파일과 `theme.json` 매니페스트를 포함하는 디렉터리를 선택
3. 테마가 검증되고 설치됩니다
4. 아이콘 테마 그리드에 나타납니다

또는 테마 디렉터리를 `~/Library/Application Support/Unifyl/IconThemes/`에 두고 Unifyl을 재시작합니다.

`theme.json` 매니페스트 형식과 SVG 요구 사항은 [Themes and Customization > Custom SVG Icons](Themes-and-Customization-ko.md#custom-svg-icons)을 참조하세요.

### 아이콘 테마 관리

설치된 임의의 테마를 우클릭하면 옵션이 표시됩니다.

| 옵션 | 설명 |
|--------|-------------|
| **Set as Active** | 이 테마 활성화 |
| **Update** | 업데이트 확인 (다운로드된 테마) |
| **Show in Finder** | 테마 디렉터리 열기 |
| **Export** | 공유용 .zip으로 내보내기 |
| **Delete** | 테마 제거 (내장 테마는 삭제할 수 없음) |

---

*참고: [Themes and Customization](Themes-and-Customization-ko.md) -- 테마 에디터 및 파일 색상 세부 사항, [Command Palette](Command-Palette-ko.md) -- 설정에 대한 빠른 접근, [Multi-Rename](Multi-Rename-ko.md) -- AI 리네임 설정, [Tags](Tags-ko.md) -- 태그 설정.*
