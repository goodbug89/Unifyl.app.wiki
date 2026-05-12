# 앱 언인스톨러

Unifyl의 App Uninstaller는 단순히 앱을 휴지통으로 드래그하는 것을 넘어선 완전한 앱 제거 도구입니다. 연관된 모든 지원 파일 — 캐시, 환경 설정, 컨테이너, 애플리케이션 지원 디렉토리 등 — 을 스캔하여 디스크 공간을 최대한 확보하는 철저한 언인스톨을 보장합니다.

---

## 목차

1. [개요](#overview)
2. [앱 언인스톨러 열기](#opening-the-app-uninstaller)
3. [앱 스캔](#app-scanning)
   - [스캔 소스](#scan-sources)
   - [스캔 성능](#scan-performance)
4. [앱 목록](#app-list)
   - [정렬](#sorting)
   - [검색](#searching)
   - [앱 아이콘](#app-icons)
5. [앱 상세 뷰](#app-detail-view)
   - [앱 헤더](#app-header)
   - [지원 파일 탐지](#support-file-detection)
   - [동작 버튼](#action-buttons)
6. [지원 파일 위치](#support-file-locations)
7. [완전한 언인스톨 과정](#complete-uninstall-process)
   - [확인 대화상자](#confirmation-dialog)
   - [제거되는 항목](#what-gets-removed)
   - [안전 장치](#safety-measures)
8. [Finder에서 보기](#reveal-in-finder)
9. [기능 등급](#feature-tier)
10. [스크린샷](#screenshots)
11. [문제 해결](#troubleshooting)

---

## 개요

macOS 애플리케이션을 설치하면 일반적으로 `/Applications` 디렉토리 외 여러 위치에 파일이 생성됩니다.

- 데이터베이스 및 설정용 Application Support 디렉토리
- 임시 데이터용 Caches
- 설정용 Preferences(plist 파일)
- 샌드박스 앱용 Container 디렉토리
- 앱 그룹 공유 데이터용 Group Container
- 로그인 항목 및 launch agent
- 저장된 애플리케이션 상태

단순히 앱을 휴지통으로 드래그하면 이 모든 파일이 남아 디스크 공간을 낭비합니다. Unifyl의 App Uninstaller는 이를 모두 탐지하고 제거합니다.

---

## 앱 언인스톨러 열기

1. **메뉴**: Tools > App Uninstaller
2. **Command Palette**: `Cmd+Shift+P`, "App Uninstaller" 입력

App Uninstaller는 독립적인 플로팅 패널(최소 780x500 픽셀)로 열립니다. 즉시 설치된 애플리케이션 스캔을 시작합니다.

---

## 앱 스캔

### 스캔 소스

`AppScanner`는 다음 위치에서 애플리케이션을 검색합니다.

| 위치 | 설명 |
|----------|-------------|
| `/Applications` | 시스템 전역 애플리케이션 |
| `~/Applications` | 사용자 설치 애플리케이션 |

발견된 각 `.app` 번들에 대해 스캐너는 다음을 수행합니다.

1. `Info.plist`를 읽어 번들 식별자, 버전, 표시 이름을 추출합니다
2. 번들 식별자를 키로 사용하여 연관된 지원 파일을 검색합니다
3. 총 디스크 사용량(앱 번들 + 모든 지원 파일)을 계산합니다

### 스캔 성능

- 스캔은 `.userInitiated` 우선순위의 분리된 태스크에서 실행됩니다
- 스캔 중 툴바에 진행률 표시기와 "Scanning..." 텍스트가 표시됩니다
- 앱 아이콘은 스캔 완료 후 메인 스레드에서 로드됩니다(`NSWorkspace.shared.icon(forFile:)` 사용)
- 앱 개수가 툴바에 표시됩니다(예: "142 apps")

**Rescan** 버튼을 클릭하여 언제든지 다시 스캔할 수 있습니다.

---

## 앱 목록

왼쪽 사이드바(280pt 너비)는 발견된 모든 애플리케이션을 스크롤 가능한 목록으로 표시합니다.

### 정렬

애플리케이션은 **총 디스크 사용량 내림차순**으로 정렬됩니다 — 가장 많은 공간을 차지하는 앱이 맨 위에 나타납니다. 이를 통해 가장 큰 공간 점유자를 쉽게 식별할 수 있습니다.

### 검색

툴바에는 앱 목록을 이름으로 필터링하는 검색 필드("Search apps...")가 포함되어 있습니다. 필터는 대소문자를 구분하지 않으며 앱 이름 어디에서나 일치하는 부분을 찾습니다.

### 앱 아이콘

각 앱 행은 다음을 표시합니다.

- 애플리케이션 아이콘(NSWorkspace에서 로드)
- 애플리케이션 이름
- 총 사용 용량

앱이 발견되지 않은 경우(예: 결과가 없는 새 스캔), "No Apps Found"가 표시된 `ContentUnavailableView`가 나타납니다.

---

## 앱 상세 뷰

목록에서 앱을 선택하면 오른쪽에 상세 패인이 표시됩니다.

### 앱 헤더

헤더 섹션은 다음을 포함합니다.

| 요소 | 설명 |
|---------|-------------|
| **앱 아이콘** | 64x64 픽셀 애플리케이션 아이콘 |
| **앱 이름** | title2 semibold 폰트 |
| **버전** | "Version X.Y.Z"(Info.plist에서 사용 가능한 경우) |
| **번들 ID** | CFBundleIdentifier(선택 가능한 텍스트, caption 폰트) |
| **설치 위치** | .app 번들의 상위 디렉토리 경로 |
| **총 사용 용량** | 앱 번들 + 모든 지원 파일의 합, title3 medium 폰트 |

헤더는 시스템 컨트롤 배경색의 라운드 사각형 카드로 표시됩니다.

### 지원 파일 탐지

헤더 아래의 "Files & Directories" 섹션은 애플리케이션과 연관된 모든 파일과 디렉토리를 나열합니다.

1. **앱 번들**(가장 먼저 표시): `.app` 디렉토리 자체, 파란색 앱 아이콘
2. **지원 파일**: 탐지된 모든 지원 디렉토리, 회색 폴더 아이콘

각 항목은 다음을 표시합니다.
- 아이콘(메인 번들은 파란색 app.fill, 지원 파일은 회색 폴더)
- monospaced caption 폰트로 표시된 전체 파일 경로(한 줄, 잘림, 선택 가능)
- 파일이 선택된 상태로 Finder를 여는 **Reveal in Finder** 버튼(arrow.up.forward.square 아이콘)

### 동작 버튼

상세 패인 하단에는 다음이 있습니다.

| 버튼 | 동작 |
|--------|--------|
| **Launch** | `NSWorkspace.shared.open()`을 사용하여 애플리케이션을 엽니다 |
| **Uninstall** | 완전한 언인스톨 과정을 시작합니다(빨간색 파괴적 버튼) |

---

## 지원 파일 위치

App Uninstaller는 앱의 번들 식별자를 조회 키로 사용하여 다음 표준 macOS 위치에서 지원 파일을 검색합니다.

| 위치 | 경로 패턴 | 콘텐츠 유형 |
|----------|-------------|--------------|
| **Application Support** | `~/Library/Application Support/<BundleID>/` | 데이터베이스, 설정, 플러그인 |
| **Caches** | `~/Library/Caches/<BundleID>/` | 임시 캐시 데이터 |
| **Preferences** | `~/Library/Preferences/<BundleID>.plist` | 사용자 환경 설정 |
| **Containers** | `~/Library/Containers/<BundleID>/` | 샌드박스 앱 데이터(전체 컨테이너) |
| **Group Containers** | `~/Library/Group Containers/*<BundleID>*/` | 관련 앱 간 공유 데이터 |
| **Saved Application State** | `~/Library/Saved Application State/<BundleID>.savedState/` | 창 위치, 마지막 상태 |
| **HTTPStorages** | `~/Library/HTTPStorages/<BundleID>/` | HTTP 쿠키 및 저장소 |
| **WebKit** | `~/Library/WebKit/<BundleID>/` | WebKit 캐시 및 데이터 |
| **Logs** | `~/Library/Logs/<BundleID>/` | 애플리케이션 로그 파일 |

스캐너는 번들 식별자로 매칭하며, 번들 ID 대신 표시 이름을 사용하는 디렉토리를 위해 앱 이름도 확인할 수 있습니다.

---

## 완전한 언인스톨 과정

### 확인 대화상자

**Uninstall** 버튼을 클릭하면 확인 대화상자가 나타납니다.

```
Uninstall "<App Name>"?
The app and its support files will be moved to the Trash.
[Cancel]  [Move to Trash]
```

이는 "Move to Trash" 버튼이 파괴적 동작으로 스타일링된 표준 macOS 확인 대화상자입니다.

### 제거되는 항목

확인 시 Unifyl은 각 파일과 디렉토리를 순서대로 처리합니다.

1. 메인 `.app` 번들
2. 탐지된 모든 지원 파일 및 디렉토리

각 항목은 `FileManager.trashItem(at:resultingItemURL:)`를 사용하여 휴지통으로 이동합니다. 이는 다음을 의미합니다.

- **파일은 복구 가능**하며 휴지통을 비울 때까지 유지됩니다
- 작업은 macOS 파일 권한을 존중합니다
- System Integrity Protection(SIP)이 시스템 앱 제거를 방지합니다

### 안전 장치

- **삭제가 아닌 휴지통 이동**: 모든 파일은 영구 삭제가 아닌 휴지통으로 이동됩니다
- **순차 처리**: 각 파일은 하나씩 처리되며, 제거 실패 시 나머지 파일은 그대로 둡니다
- **에러 보고**: 파일을 제거할 수 없는 경우(예: 권한 거부), 어떤 파일이 실패했는지와 구체적인 에러 메시지를 표시하는 에러 알림이 나타납니다
- **앱 목록 업데이트**: 언인스톨 성공 시 앱이 목록에서 제거됩니다
- **시스템 앱 제외**: 스캐너는 시스템 디렉토리가 아닌 `/Applications`와 `~/Applications`만 확인합니다

---

## Finder에서 보기

각 지원 파일 항목에는 다음을 호출하는 작은 보기 버튼(화살표 아이콘)이 있습니다.

```swift
NSWorkspace.shared.activateFileViewerSelecting([url])
```

이는 특정 파일이나 디렉토리가 선택된 Finder 창을 열어, 언인스톨 결정 전에 검사할 수 있게 합니다.

---

## 기능 등급

App Uninstaller는 **Pro** 기능입니다. Free 등급 사용자에게는 기능 잠금 오버레이가 표시됩니다.

---

## 스크린샷

### 앱 언인스톨러

![앱 언인스톨러](images/app-uninstaller.png)

총 사용 용량(가장 큰 것부터)으로 정렬된 왼쪽 앱 목록과 선택된 앱의 상세 뷰가 오른쪽에 표시된 App Uninstaller. 상세 뷰는 앱 아이콘, 이름, 버전, 번들 ID, 총 사용 용량, 연관된 모든 파일 및 디렉토리 목록을 표시합니다. 하단에 "Uninstall" 버튼(빨간색, 파괴적)과 "Launch" 버튼이 보입니다. 각 지원 파일에는 "Reveal in Finder" 버튼이 있습니다.

---

## 문제 해결

### 일부 앱이 목록에 표시되지 않음

- 스캐너는 `/Applications`와 `~/Applications`만 확인합니다
- 비표준 위치의 Homebrew로 설치된 앱은 나타나지 않을 수 있습니다
- 실행 중인 앱도 목록에 표시되고 언인스톨할 수 있지만, 먼저 종료하는 것이 좋습니다

### "Permission denied"로 언인스톨 실패

- 일부 파일은 root 소유이거나 SIP로 보호될 수 있습니다
- macOS가 직접 설치한 앱(Safari, Mail 등)은 제거할 수 없습니다
- 언인스톨 전에 앱을 종료해 보세요
- `/Applications`의 관리자 설치 앱은 인증이 필요할 수 있습니다

### 총 사용 용량이 너무 작아 보임

- 앱이 비표준 번들 식별자를 사용하거나 다른 이름으로 데이터를 저장하는 경우 스캐너가 모든 지원 파일을 찾지 못할 수 있습니다
- 일부 앱은 스캐너가 다루지 않는 위치(예: `~/Documents`의 커스텀 디렉토리)에 파일을 생성합니다
- 번들 내부의 앱 확장(.appex)은 번들 크기에 포함되지만 메인 앱의 일부로 계산됩니다

### 언인스톨 후 앱이 다시 나타남

- 앱이 Mac App Store를 통해 설치된 경우, macOS가 소프트웨어 업데이트 중에 다시 다운로드할 수 있습니다
- 재설치를 트리거할 수 있는 로그인 항목이나 launch agent를 확인하세요
- 휴지통이 복원되지 않았는지 확인하세요

### 실수로 앱을 언인스톨함

- 휴지통을 확인하세요 — 모든 파일은 영구 삭제가 아닌 휴지통으로 이동됩니다
- `.app` 번들을 다시 `/Applications`로 드래그하세요
- 지원 파일도 휴지통에서 원래 위치로 복원할 수 있습니다
- 참고: 일부 앱은 지원 파일 복원 후 다시 설정해야 할 수 있습니다
