# Smart Folders

Unifyl Basic의 Smart Folders는 **가상 파일 카트**입니다 -- 파일시스템 곳곳의 서로 다른 디렉터리에서 파일을 모아 하나의 그룹으로 작업할 수 있는 방법입니다. macOS Spotlight의 Smart Folders (저장된 검색)와 달리, Unifyl의 Smart Folders는 위치와 상관없이 사용자가 직접 골라 수동으로 큐레이팅한 파일 컬렉션입니다.

![Smart Folder Panel](images/smart-folder.png)

---

## 목차

- [개념과 사용 사례](#concept-and-use-cases)
- [Smart Folder 카트에 파일 추가](#adding-files-to-the-smart-folder-cart)
  - [파일 목록에서 (Ctrl+S)](#from-the-file-list-ctrls)
  - [Advanced Search 결과에서](#from-advanced-search-results)
  - [컨텍스트 메뉴에서](#from-the-context-menu)
- [Smart Folder 카트 보기](#viewing-the-smart-folder-cart)
  - [Smart Folder 패널 열기](#opening-the-smart-folder-panel)
  - [패널 모드 표시](#panel-mode-display)
  - [Path 컬럼](#the-path-column)
- [Smart Folder 항목 작업](#operations-on-smart-folder-items)
  - [복사](#copy)
  - [이동](#move)
  - [삭제](#delete)
  - [열기 / 편집](#open--edit)
  - [기타 작업](#other-operations)
- [카트 관리](#managing-the-cart)
  - [카트에서 항목 제거](#removing-items-from-the-cart)
  - [카트 비우기](#clearing-the-cart)
  - [카트 유지 기간](#cart-persistence)
- [Smart Folder 프리셋](#smart-folder-presets)
  - [내장 프리셋](#built-in-presets)
  - [커스텀 Smart Folder 조건](#custom-smart-folder-criteria)
- [Smart Folder vs. 선택](#smart-folder-vs-selection)
- [워크플로와 예시](#workflows-and-examples)
- [키보드 단축키 요약](#keyboard-shortcut-summary)
- [중요한 동작 참고 사항](#important-behavior-notes)

---

## 개념과 사용 사례

Smart Folder 카트는 흔한 파일 관리 문제를 해결합니다: **서로 다른 디렉터리에 있는 파일들에 대한 작업.**

전통적인 파일 매니저에서는 5개의 서로 다른 디렉터리에 있는 5개의 파일을 하나의 목적지로 복사하려면 다음과 같이 해야 합니다.
1. 디렉터리 A로 이동, 파일 1 복사.
2. 디렉터리 B로 이동, 파일 2 복사.
3. 3번 더 반복.

Smart Folders를 사용하면:
1. 각 디렉터리로 이동해 파일을 카트에 추가 (`Ctrl+S`).
2. Smart Folder 카트를 엽니다.
3. 5개 파일을 한 번에 복사합니다.

**일반적인 사용 사례:**

| 사용 사례 | 설명 |
|----------|-------------|
| **납품물 모으기** | 여러 프로젝트 디렉터리에서 파일을 카트로 모은 다음 납품 폴더로 한꺼번에 복사 |
| **일괄 정리** | 디렉터리를 둘러보며 삭제하고 싶은 파일을 카트에 추가한 다음 한꺼번에 삭제 |
| **검색 결과 준비** | 여러 Advanced Search를 실행해 결과를 카트에 추가한 다음 함께 처리 |
| **디렉터리 간 정리** | 파일시스템 곳곳의 사진, 문서, 에셋을 모아 정리된 폴더로 이동 |
| **선택적 백업** | 다양한 위치의 중요 파일을 카트에 추가한 다음 백업 드라이브로 복사 |

---

## Smart Folder 카트에 파일 추가

Smart Folder 카트에 파일을 추가하는 방법은 세 가지입니다.

### 파일 목록에서 (Ctrl+S)

Smart Folder 카트에 가장 빠르게 파일을 추가하는 방법:

1. 임의의 패인에서 파일에 커서를 위치시키거나 (또는 여러 파일을 선택).
2. `Ctrl+S`를 누릅니다.
3. 파일이 Smart Folder 카트에 추가됩니다.
4. 시각적 확인 표시가 나타납니다 (예: 짧은 플래시 또는 배지 업데이트).

`Ctrl+S` 단축키는 **selectedOrCursorItems** 패턴을 따릅니다.
- 항목이 선택되어 있다면 선택된 모든 항목이 추가됩니다.
- 선택된 항목이 없다면 커서 항목이 추가됩니다.

> **참고:** `..` (상위 디렉터리) 항목은 카트에 추가되지 않습니다.

### Advanced Search 결과에서

[Advanced Search](Search-and-Filter-ko)를 실행한 후:

1. 체크박스 또는 `Cmd+A`로 원하는 결과를 선택합니다.
2. 검색 윈도우 하단의 액션 바에서 **"Add to Smart Folder"** 버튼을 클릭합니다.
3. 선택된 검색 결과가 Smart Folder 카트에 추가됩니다.
4. Advanced Search 윈도우가 닫히고 Smart Folder 카트가 자동으로 열립니다.

이는 카트를 채우는 가장 강력한 방법입니다 -- 서로 다른 조건으로 여러 검색을 실행하면서 결과를 카트에 누적할 수 있습니다.

### 컨텍스트 메뉴에서

파일 목록의 파일 또는 선택 항목을 우클릭합니다.

1. 우클릭으로 컨텍스트 메뉴를 엽니다.
2. 메뉴에서 **"Add to Smart Folder"**를 선택합니다.
3. 항목이 카트에 추가됩니다.

---

## Smart Folder 카트 보기

### Smart Folder 패널 열기

Smart Folder 카트를 여는 방법은 여러 가지입니다.

| 방법 | 설명 |
|--------|-------------|
| `Cmd+Shift+S` | Smart Folder 카트를 여는 키보드 단축키 |
| `Ctrl+S` | 항목 추가 후 카트가 열림 (아직 열려 있지 않은 경우) |
| **Search** 메뉴 > **Smart Folders** | 메뉴 바 접근 |
| Command Palette | `Cmd+Shift+P` 후 "Smart Folder" 입력 |

### 패널 모드 표시

Smart Folder 카트가 열리면 **비활성 패인**에 실제 **FileTableView** -- 일반 디렉터리 탐색에 사용되는 동일한 파일 목록 컴포넌트 -- 를 사용해 표시됩니다. 이는 다음을 의미합니다.

- Smart Folder 패널은 일반 파일 목록처럼 보이고 동작합니다.
- 일반 디렉터리에서처럼 항목을 정렬하고, 선택하고, 스크롤하고, 작업할 수 있습니다.
- 패널이 카트 모드임을 나타내기 위해 경로 바에 "Smart Folder"가 표시됩니다.
- Smart Folder 패널에는 특별한 **Path** 컬럼이 있습니다 (아래 참조).

활성 패인은 변경되지 않으므로 계속 탐색하면서 카트에 더 많은 파일을 추가할 수 있습니다.

> **중요:** Smart Folder 패널 모드는 비활성 패인을 사용합니다. 현재 Smart Folder를 표시 중인 패인에서 탐색해야 한다면 Smart Folder를 먼저 닫으세요.

### Path 컬럼

Smart Folder 항목은 파일시스템 곳곳의 서로 다른 디렉터리에서 올 수 있으므로 파일 목록에는 추가 **Path** 컬럼이 포함됩니다.

```
Name                Size        Modified            Path
────────────────────────────────────────────────────────────────
report.pdf          2.1 MB      2024-03-15 10:30    ~/Documents/Work
photo.jpg           4.5 MB      2024-03-10 14:22    ~/Pictures/2024
notes.txt           12 KB       2024-03-14 09:15    ~/Desktop
data.csv            890 KB      2024-03-12 16:45    ~/Projects/Analysis
backup.zip          150 MB      2024-03-01 08:00    ~/Downloads
```

Path 컬럼은 각 파일의 **상위 디렉터리**를 표시해 각 항목의 출처를 쉽게 식별할 수 있게 해줍니다.

---

## Smart Folder 항목 작업

모든 표준 파일 작업이 Smart Folder 항목에서 동작합니다. **selectedOrCursorItems** 패턴은 일반 모드와 동일하게 적용됩니다.

### 복사

1. Smart Folder 패널에서 복사할 항목을 선택합니다 (또는 단일 항목에 커서 위치).
2. `F5` (Copy) 또는 `Cmd+D`를 누릅니다.
3. 항목이 반대편 패인의 현재 디렉터리로 복사됩니다.

Smart Folder 항목은 서로 다른 원본 디렉터리에서 오므로 복사 작업은 각 파일을 원래 위치에서 가져옵니다.

### 이동

1. Smart Folder 패널에서 항목을 선택합니다.
2. `F6` (Move) 또는 `Cmd+Shift+D`를 누릅니다.
3. 항목이 원래 위치에서 반대편 패인의 디렉터리로 이동됩니다.

> **경고:** Smart Folder에서 파일을 이동하면 원래 위치에서 제거됩니다. 카트 항목은 새 경로를 반영하도록 업데이트되거나 이동이 성공하면 제거됩니다.

### 삭제

1. Smart Folder 패널에서 항목을 선택합니다.
2. `F8` (Delete) 또는 `Cmd+Delete`를 누릅니다.
3. 항목이 원래 위치에서 휴지통으로 이동됩니다.
4. 삭제된 항목은 Smart Folder 카트에서 제거됩니다.

### 열기 / 편집

- `Cmd+O` 또는 `Return`을 눌러 카트 항목을 기본 애플리케이션으로 엽니다.
- `F4`를 눌러 항목을 텍스트 편집기로 편집합니다.
- 더블 클릭으로 항목을 엽니다.

카트는 디스크의 실제 파일에 대한 참조를 저장하므로 이러한 작업은 정상적으로 작동합니다.

### 기타 작업

| 작업 | 동작 |
|-----------|----------|
| **Get Info** (`Cmd+I`) | 선택된 카트 항목의 실제 경로에서 정보 표시 |
| **Quick Look** (`F3`) | macOS Quick Look으로 항목 미리보기 |
| **Compress** (`Shift+F5`) | 선택된 카트 항목을 포함하는 아카이브 생성 |
| **Tags** (`Ctrl+1` - `Ctrl+7`) | 선택된 항목의 실제 경로에 macOS 태그 적용 |

---

## 카트 관리

### 카트에서 항목 제거

실제 파일을 삭제하지 않고 Smart Folder 카트에서 특정 항목만 제거하려면:

- 카트에서 제거할 항목을 선택합니다.
- `Delete`를 누르거나 컨텍스트 메뉴 > "Remove from Smart Folder"를 사용합니다.
- 항목이 카트에서 제거되지만 디스크에는 그대로 남아 있습니다.

### 카트 비우기

Smart Folder 카트의 모든 항목을 제거하려면:

- Smart Folder 패널 헤더에서 **"Clear All"** 버튼을 클릭합니다.
- 또는 컨텍스트 메뉴 > "Clear Smart Folder"를 사용합니다.

> **중요:** Smart Folder 카트는 **비어 있을 때 자동으로 닫히지 않습니다**. 모든 항목을 제거하거나 비우더라도 빈 카트 패널이 그대로 표시됩니다. 이는 의도된 설계입니다 -- Smart Folder 패널을 명시적으로 닫아야 합니다. 작업 후 패널이 갑자기 사라지는 혼란을 방지합니다.

### 카트 유지 기간

- Smart Folder 카트는 **세션 단위**입니다: 애플리케이션이 실행되는 동안 유지됩니다.
- Unifyl을 종료하고 재실행하면 **카트가 비워집니다**. 카트는 세션 간에 저장되지 않습니다.
- 카트에 항목을 추가하는 것은 누적입니다 -- 항목은 기존 카트 내용에 추가됩니다.
- **중복 감지**: 이미 카트에 있는 파일 (동일한 URL)을 추가하려고 하면 다시 추가되지 않습니다. 중복 항목은 생성되지 않습니다.

---

## Smart Folder 프리셋

수동 파일 카트와 더불어 Unifyl은 Smart Folder **프리셋** -- 일치하는 파일을 자동으로 찾는 미리 정의된 검색 조건 -- 을 제공합니다.

### 내장 프리셋

| 프리셋 | 아이콘 | 찾는 내용 |
|--------|------|---------------|
| **Recent 7 Days** | Clock | 최근 7일 내에 수정된 파일 |
| **Large Files (>100MB)** | Drive | 100 MB보다 큰 파일 |
| **Images** | Photo | 이미지 파일 (jpg, jpeg, png, gif, bmp, tiff, heic, webp, svg, raw, cr2, nef) |
| **Documents** | Document | 문서 파일 (pdf, doc, docx, xls, xlsx, ppt, pptx, txt, rtf, pages, numbers, key, odt, ods, csv, md) |
| **Downloads Today** | Download | 오늘 수정된 Downloads 폴더의 파일 |

프리셋 사용 방법:

1. Smart Folder 윈도우 (카트 패널과 별개)를 엽니다.
2. 사이드바에서 프리셋을 클릭합니다.
3. 활성 패인의 현재 디렉터리에서 검색이 실행됩니다.
4. 결과가 우측 결과 목록에 나타납니다.
5. 결과를 더블 클릭해 이동하거나 "Open in Panel"을 클릭해 첫 번째 결과의 디렉터리로 이동합니다.

### 커스텀 Smart Folder 조건

Smart Folder 사이드바의 **"Custom..."**을 클릭해 자신만의 조건을 정의합니다.

| 조건 | 옵션 |
|-----------|---------|
| **File Extension** | 쉼표로 구분된 확장자 입력 (예: `jpg,png,pdf`) |
| **Name Pattern** | 파일명 매칭을 위한 정규식 패턴 입력 |
| **File Size** | Greater than, Less than, Between -- MB 단위 크기 값과 함께 |
| **Modified Date** | 최근 N일 내, 특정 날짜 이전, 또는 특정 날짜 이후 |

조건 설정 후 **"Search"**를 클릭해 커스텀 검색을 실행합니다. 결과는 5,000개로 제한됩니다.

---

## Smart Folder vs. 선택

Smart Folder 카트와 일반 선택의 차이를 이해하는 것이 중요합니다.

| 기능 | 선택 | Smart Folder 카트 |
|---------|-----------|-------------------|
| **범위** | 단일 디렉터리 (단일 탭) | 디렉터리 횡단 (어디서든 파일 가능) |
| **유지** | 디렉터리 변경 시 초기화 | 명시적으로 비울 때까지 유지 |
| **용량** | 현재 디렉터리의 모든 항목 | 임의 디렉터리의 임의 개수 파일 |
| **시각** | 파일 목록에서 강조된 항목 | Path 컬럼이 있는 별도 패널 |
| **작업** | 표준 파일 작업 | 표준 파일 작업 (원본 경로에서) |
| **생성** | `Insert`, `Space`, `Shift+Arrow`, `Cmd+A` | `Ctrl+S`, Advanced Search, 컨텍스트 메뉴 |

**선택을 사용해야 할 때:** 동일 디렉터리 내 파일에 대한 작업 (일반적인 경우).

**Smart Folder를 사용해야 할 때:** 여러 디렉터리에 걸친 작업 -- 일괄 작업 전에 다양한 위치에서 파일을 모을 때.

---

## 워크플로와 예시

### 워크플로 1: 프로젝트 납품물 모아서 복사

**목표:** 여러 프로젝트 디렉터리에서 최종 납품물을 모아 납품 폴더로 복사.

1. `~/Projects/Design/`으로 이동 -- `logo-final.png` 선택 -- `Ctrl+S` 누름.
2. `~/Projects/Copy/`로 이동 -- `website-copy.docx` 선택 -- `Ctrl+S` 누름.
3. `~/Projects/Dev/`로 이동 -- `app-v2.0.zip` 선택 -- `Ctrl+S` 누름.
4. 반대편 패인에서 `~/Deliverables/Client-XYZ/`로 이동.
5. 이제 비활성 패인에 3개의 파일이 담긴 Smart Folder 카트가 열려 있습니다.
6. Smart Folder 패널로 전환 (`Tab`).
7. `Cmd+A`로 모두 선택한 다음 `F5`로 복사.
8. 3개 파일이 모두 납품 폴더로 복사됩니다.

### 워크플로 2: 오래된 대용량 파일 검색 및 일괄 삭제

**목표:** 1년 이상 된 대용량 파일을 찾아 삭제.

1. `Cmd+Shift+F`로 Advanced Search를 엽니다.
2. 조건 추가: `[Size] [>] [500MB]`.
3. 조건 추가: `[Modified Date] [before] [2023-01-01]`.
4. 범위를 홈 디렉터리로 설정. Search 클릭.
5. 결과 검토. 삭제하고 싶은 항목 체크.
6. **"Add to Smart Folder"** 클릭 -- 검토를 위해 카트에 추가됩니다.
7. Smart Folder 패널에서 수집된 파일을 경로와 함께 검토.
8. 전체 선택 (`Cmd+A`) 후 `F8`로 삭제.

### 워크플로 3: 여러 검색에 걸친 결과 모으기

**목표:** 프로젝트 디렉터리에서 모든 PDF와 스프레드시트 수집.

1. Advanced Search 열기 (`Cmd+Shift+F`).
2. `~/Projects/`에서 `[Extension] [equals] [pdf]` 검색. 결과 전체 선택. "Add to Smart Folder" 클릭.
3. 다시 Advanced Search 열기.
4. `~/Projects/`에서 `[Extension] [equals] [xlsx]` 검색. 결과 전체 선택. "Add to Smart Folder" 클릭.
5. 이제 Smart Folder 카트에 프로젝트의 모든 PDF와 XLSX 파일이 담겨 있습니다.
6. `F5`로 모두를 공유 폴더로 복사합니다.

### 워크플로 4: 정리를 위한 태그 수집

**목표:** 흩어진 파일에 macOS 태그 추가.

1. 디렉터리를 둘러보며 `Ctrl+S`로 파일을 Smart Folder 카트에 추가합니다.
2. Smart Folder 패널을 엽니다.
3. 전체 선택 (`Cmd+A`).
4. `Ctrl+4`를 눌러 수집된 모든 파일에 초록 태그를 적용합니다.

---

## 키보드 단축키 요약

| 단축키 | 동작 |
|----------|--------|
| `Ctrl+S` | 커서/선택 항목을 Smart Folder 카트에 추가 |
| `Cmd+Shift+S` | Smart Folder 카트 패널 열기/토글 |
| `Cmd+A` | Smart Folder 패널의 모든 항목 선택 |
| `F5` | 선택된 Smart Folder 항목을 반대편 패인으로 복사 |
| `F6` | 선택된 Smart Folder 항목을 반대편 패인으로 이동 |
| `F8` | 선택된 Smart Folder 항목 삭제 (원래 위치에서) |
| `Escape` | Smart Folder 패널 닫기 |

---

## 중요한 동작 참고 사항

1. **Smart Folder 카트는 결코 자동으로 닫히지 않습니다.** 모든 항목을 제거하거나 비우더라도 빈 카트 패널이 그대로 열려 있습니다. 명시적으로 닫아야 합니다. 패널이 예기치 않게 사라지는 혼란스러운 경험을 막기 위함입니다.

2. **파일은 URL로 참조됩니다.** Smart Folder 카트는 사본이 아닌 파일에 대한 참조 (URL)를 저장합니다. 파일이 카트에 있는 동안 Unifyl 외부에서 이동, 이름 변경, 삭제되면 카트 항목이 오래된 상태가 될 수 있습니다. 오래된 항목에 작업을 시도하면 오류가 표시됩니다.

3. **중복 방지.** 이미 카트에 있는 파일 (동일한 파일 URL)을 추가하는 것은 아무 동작도 하지 않습니다. 카트에는 동일 파일에 대한 중복 항목이 포함되지 않습니다.

4. **볼륨 간 지원.** 서로 다른 볼륨 (예: 내장 SSD, 외장 드라이브, 네트워크 마운트)의 파일을 동일한 Smart Folder 카트에 추가할 수 있습니다. 작업은 소스와 대상 볼륨을 존중합니다.

5. **Smart Folder 모드 표시.** 패인이 Smart Folder 카트를 표시 중일 때 `isSmartFolderMode` 플래그가 true가 됩니다. 경로 바에는 디렉터리 경로 대신 "Smart Folder"가 표시됩니다. Smart Folder 패널은 실제 디렉터리를 나타내지 않으므로 파일 감시 (FSEvents)는 비활성화됩니다.

6. **Smart Folder는 실제 FileTableView를 사용합니다.** Smart Folder 패널은 단순화된 리스트가 아닙니다 -- 일반 디렉터리 탐색과 동일한 FileTableView 컴포넌트를 사용하므로 정렬, 컬럼 크기 조정, 선택, 모든 파일 작업을 완전히 지원합니다.
