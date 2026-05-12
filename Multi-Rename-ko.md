# Multi-Rename 도구

Multi-Rename 도구는 Unifyl의 가장 강력한 일괄 파일 관리 기능 중 하나입니다. 단순 찾기 및 바꾸기에서부터 파일 내용을 기반으로 한 AI 기반 지능형 이름 변경까지 풍부한 이름 변경 전략 세트를 사용하여 수십, 수백 또는 수천 개의 파일 이름을 동시에 변경할 수 있습니다.

**Multi-Rename 열기:** 임의의 패인에서 파일을 선택한 다음 **Ctrl+M**을 누르거나 메뉴 바에서 **File > Multi Rename...**을 선택합니다.

![Multi-Rename 도구](images/multi-rename.png)

---

## 목차

- [개요](#overview)
- [Multi-Rename 인터페이스](#the-multi-rename-interface)
- [이름 변경 모드](#rename-modes)
  - [찾기 및 바꾸기](#find-and-replace)
  - [정규 표현식 (Regex)](#regular-expression-regex)
  - [번호 매기기 (시퀀스)](#numbering-sequence)
  - [대소문자 변환](#case-conversion)
  - [EXIF 날짜 삽입](#exif-date-insertion)
  - [AI 리네임](#ai-rename)
- [일괄 확장자 변경](#batch-extension-change)
- [실시간 미리보기](#live-preview)
- [이름 변경 적용](#applying-the-rename)
- [이름 변경 후 실행 취소](#undo-after-rename)
- [프리셋](#presets)
  - [프리셋 저장](#saving-a-preset)
  - [프리셋 로드](#loading-a-preset)
  - [프리셋 관리](#managing-presets)
- [고급 팁](#advanced-tips)
- [키보드 단축키](#keyboard-shortcuts)

---

## 개요

Multi-Rename 도구는 활성 패인에서 현재 선택된 파일에서 작동합니다. 선택된 파일이 없으면 현재 디렉터리에서 보이는 모든 파일이 사용됩니다. 이 도구는 어떤 변경 사항이 디스크에 커밋되기 전에 모든 이름 변경 작업의 실시간 미리보기를 제공하여 적용하기 전에 결과를 확인할 수 있도록 합니다.

핵심 기능:

- 단일 작업에서 결합 가능한 **6가지 이름 변경 모드**
- "변경 전"과 "변경 후" 파일명을 나란히 보여주는 **실시간 미리보기**
- **완전한 실행 취소 지원** — 모든 이름 변경 작업은 Cmd+Z로 되돌릴 수 있습니다
- **프리셋 시스템** — 복잡한 이름 변경 구성을 재사용을 위해 저장
- **충돌 감지** — 이름이 변경된 파일이 충돌하는 경우 경고
- **CJK/Unicode 지원** — 한국어, 일본어, 중국어 및 이모지 파일명에 대한 완전한 지원

---

## Multi-Rename 인터페이스

Multi-Rename 창은 여러 섹션으로 나뉘어 있습니다.

### 상단: 모드 선택기

세그먼티드 컨트롤로 6가지 이름 변경 모드 간을 전환할 수 있습니다.

| 모드 | 설명 |
|------|-------------|
| **Find & Replace** | 파일명에서 단순 텍스트 치환 |
| **Regex** | 캡처 그룹이 있는 패턴 기반 이름 변경 |
| **Numbering** | 순차 번호 추가 또는 삽입 |
| **Case** | 글자 케이싱 변경 (대문자, 소문자, 제목, 문장) |
| **EXIF Date** | EXIF 메타데이터 날짜를 사진 파일명에 삽입 |
| **AI Rename** | 디바이스 내 AI를 사용해 설명적인 이름 생성 |

### 중간: 구성 패널

각 모드는 선택될 때 나타나는 자체 구성 필드 세트를 가집니다. 모든 모드는 공통 옵션을 공유합니다.

- **Apply to**: Name only, Extension only, 또는 Both
- **Scope**: 전체 이름 또는 특정 문자 범위 (위치 X부터 Y까지)

### 하단: 미리보기 테이블

두 열 테이블이 이름이 변경될 모든 파일을 표시합니다.

| 열 | 설명 |
|--------|-------------|
| **Original Name** | 디스크의 현재 파일명 |
| **New Name** | 이름 변경 후 제안된 파일명 |
| **Status** | 녹색 체크마크 (유효), 노란색 경고 (잘림), 또는 빨간색 X (충돌) |

충돌이 있는 파일은 빨간색으로 강조됩니다. 충돌 위로 마우스를 가져가면 어떤 다른 파일이 동일한 대상 이름을 공유하는지 표시됩니다.

### 푸터: 작업 버튼

- **Apply** (Return) — 이름 변경 작업 실행
- **Cancel** (Esc) — 변경 없이 닫기
- **Reset** — 모든 필드를 기본값으로 지우기
- **Preset** 드롭다운 — 프리셋 구성 저장/로드

---

## 이름 변경 모드

### 찾기 및 바꾸기

가장 단순한 이름 변경 모드. 각 파일명에서 텍스트 문자열을 검색하여 다른 문자열로 바꿉니다.

**필드:**

| 필드 | 설명 | 기본값 |
|-------|-------------|---------|
| **Search for** | 파일명에서 찾을 텍스트 | (빈 값) |
| **Replace with** | 대체 텍스트 | (빈 값) |
| **Case sensitive** | 매칭이 대소문자를 구분하는지 여부 | Off |
| **Replace all** | 모든 발생 위치 vs. 첫 번째만 바꾸기 | On |
| **Match whole word** | 단어 경계로 둘러싸인 경우에만 매칭 | Off |

**예제:**

| 원본 | 검색 | 바꾸기 | 결과 |
|----------|--------|---------|--------|
| `IMG_2024_vacation.jpg` | `IMG_` | `Photo_` | `Photo_2024_vacation.jpg` |
| `report-draft-final-draft.pdf` | `-draft` | `` (빈 값) | `report-final.pdf` (Replace all) |
| `report-draft-final-draft.pdf` | `-draft` | `` (빈 값) | `report-final-draft.pdf` (First only) |

**팁:**
- 일치하는 텍스트를 삭제하려면 "Replace with"를 비워 두세요
- `IMG_`, `DSC_`, `Screenshot ` 같은 일반적인 접두사를 정리하는 데 이 모드를 사용하세요
- 한국어를 포함한 유니코드 문자와 함께 작동합니다 (예: " - 사본" 복사 접미사를 제거하려면 "사본" 검색)

---

### 정규 표현식 (Regex)

패턴 기반 이름 변경이 필요한 고급 사용자용. 완전한 ICU 정규식 구문과 함께 Swift의 네이티브 정규식 엔진을 사용합니다.

**필드:**

| 필드 | 설명 | 기본값 |
|-------|-------------|---------|
| **Pattern** | 일치시킬 정규 표현식 | (빈 값) |
| **Replacement** | 캡처 그룹 참조가 있는 대체 문자열 | (빈 값) |
| **Case insensitive** | `(?i)` 플래그 추가 | Off |
| **Global** | 모든 매치 vs. 첫 번째 바꾸기 | On |

**캡처 그룹 참조:**

| 구문 | 의미 |
|--------|---------|
| `$0` | 전체 일치 |
| `$1`, `$2`, ... | 번호가 매겨진 캡처 그룹 |
| `${name}` | 이름이 지정된 캡처 그룹 |

**예제:**

| 원본 | 패턴 | 대체 | 결과 |
|----------|---------|-------------|--------|
| `photo_2024_03_15.jpg` | `(\d{4})_(\d{2})_(\d{2})` | `$1-$2-$3` | `photo_2024-03-15.jpg` |
| `John Smith - Resume.pdf` | `(\w+) (\w+)` | `$2_$1` | `Smith_John - Resume.pdf` |
| `IMG2847.CR2` | `^IMG(\d+)` | `RAW_$1` | `RAW_2847.CR2` |
| `ep01_s02_720p.mkv` | `ep(\d+)_s(\d+)` | `S$2E$1` | `S02E01_720p.mkv` |

**이름이 지정된 그룹 예제:**

```
Pattern:    (?P<year>\d{4})-(?P<month>\d{2})-(?P<day>\d{2})
Replace:    ${day}.${month}.${year}
Before:     report-2024-03-15.pdf
After:      report-15.03.2024.pdf
```

**정규식 빠른 레퍼런스 (UI에서 접을 수 있는 도움말 섹션으로 표시):**

| 패턴 | 일치 |
|---------|---------|
| `.` | 임의의 단일 문자 |
| `\d` | 임의의 숫자 (0-9) |
| `\w` | 단어 문자 (글자, 숫자, 밑줄) |
| `\s` | 공백 |
| `+` | 앞 패턴이 하나 이상 |
| `*` | 앞 패턴이 0개 이상 |
| `?` | 앞 패턴이 0개 또는 1개 |
| `[abc]` | a, b, 또는 c 중 임의 |
| `[^abc]` | a, b, c가 아님 |
| `^` | 문자열 시작 |
| `$` | 문자열 끝 |
| `(...)` | 캡처 그룹 |
| `(?:...)` | 비-캡처 그룹 |

---

### 번호 매기기 (시퀀스)

파일명에 순차 번호를 삽입합니다. 사진 촬영, 문서 시리즈 또는 순서가 있는 모든 컬렉션을 정리하는 데 필수적입니다.

**필드:**

| 필드 | 설명 | 기본값 |
|-------|-------------|---------|
| **Start at** | 시퀀스의 첫 번째 숫자 | `1` |
| **Step** | 숫자 간 증분 | `1` |
| **Padding** | 최소 자릿수 (0으로 패딩) | `3` |
| **Position** | 삽입 위치: Prefix, Suffix, 또는 At position N | Suffix |
| **Separator** | 숫자와 이름 사이의 문자 | `_` |
| **Base name** | 선택: 전체 이름을 이것 + 숫자로 바꿈 | (빈 값) |

**패딩 예제:**

| Start | Step | Padding | 시퀀스 |
|-------|------|---------|----------|
| 1 | 1 | 1 | 1, 2, 3, ... 10, 11 |
| 1 | 1 | 3 | 001, 002, 003, ... 010, 011 |
| 1 | 1 | 5 | 00001, 00002, 00003 |
| 100 | 10 | 4 | 0100, 0110, 0120 |
| 1 | 2 | 2 | 01, 03, 05, 07 |

**위치 예제:**

| 원본 | 위치 | 구분자 | Start | 결과 |
|----------|----------|-----------|-------|--------|
| `photo.jpg` | Prefix | `_` | 1 | `001_photo.jpg` |
| `photo.jpg` | Suffix | `-` | 1 | `photo-001.jpg` |
| `photo.jpg` | At position 0 | `` | 1 | `001photo.jpg` |

**Base name 모드:**

base name이 제공되면 원본 파일명이 완전히 교체됩니다.

| 원본 | Base Name | Start | Padding | 결과 |
|----------|-----------|-------|---------|--------|
| `DSC_8847.jpg` | `Vacation` | 1 | 3 | `Vacation_001.jpg` |
| `DSC_8848.jpg` | `Vacation` | 1 | 3 | `Vacation_002.jpg` |
| `DSC_8849.jpg` | `Vacation` | 1 | 3 | `Vacation_003.jpg` |

**정렬 순서가 중요합니다:** 파일은 파일 목록에 나타나는 순서대로 번호가 매겨집니다. 번호 매기기 순서를 제어하려면 Multi-Rename을 열기 전에 파일을 이름, 날짜 또는 크기로 정렬하세요.

---

### 대소문자 변환

파일명의 글자 케이싱을 변경합니다. Latin, Cyrillic, Greek 및 CJK 혼합 텍스트를 포함한 모든 스크립트에 대해 유니코드 인식 케이싱을 지원합니다.

**변환 모드:**

| 모드 | 입력 예제 | 출력 예제 |
|------|--------------|----------------|
| **UPPERCASE** | `my document.pdf` | `MY DOCUMENT.pdf` |
| **lowercase** | `My Document.PDF` | `my document.pdf` |
| **Title Case** | `my important document.pdf` | `My Important Document.pdf` |
| **Sentence case** | `my important document.pdf` | `My important document.pdf` |
| **camelCase** | `my important document.pdf` | `myImportantDocument.pdf` |
| **PascalCase** | `my important document.pdf` | `MyImportantDocument.pdf` |
| **snake_case** | `My Important Document.pdf` | `my_important_document.pdf` |
| **kebab-case** | `My Important Document.pdf` | `my-important-document.pdf` |

**옵션:**

| 옵션 | 설명 | 기본값 |
|--------|-------------|---------|
| **Apply to extension** | 확장자 케이싱도 변경 | Off |
| **Smart articles** | Title Case에서 관사를 소문자로 유지 (a, an, the, of, in 등) | On |
| **Preserve acronyms** | 2자 이상의 연속된 대문자 보존 (예: PDF, HTML) | Off |

**Smart articles 예제 (Title Case):**

| smart articles 없음 | smart articles 있음 |
|-----------------------|---------------------|
| `The Lord Of The Rings.epub` | `The Lord of the Rings.epub` |
| `War And Peace.epub` | `War and Peace.epub` |

---

### EXIF 날짜 삽입

이미지 파일 (JPEG, HEIC, TIFF, RAW 형식)에서 날짜/시간 메타데이터를 추출하여 파일명에 삽입합니다. 기본적으로 `DateTimeOriginal` EXIF 태그를 사용하며, 그 다음 `DateTimeDigitized` 및 `CreateDate`로 폴백합니다.

**필드:**

| 필드 | 설명 | 기본값 |
|-------|-------------|---------|
| **Date format** | strftime 스타일 형식 문자열 | `%Y-%m-%d` |
| **Position** | Prefix, Suffix, 또는 Replace name | Prefix |
| **Separator** | 날짜와 원본 이름 사이 | `_` |
| **Fallback** | EXIF 날짜가 없을 때 할 일 | 파일 건너뛰기 |

**형식 토큰:**

| 토큰 | 의미 | 예 |
|-------|---------|---------|
| `%Y` | 4자리 연도 | 2024 |
| `%y` | 2자리 연도 | 24 |
| `%m` | 월 (01-12) | 03 |
| `%d` | 일 (01-31) | 15 |
| `%H` | 시 (00-23) | 14 |
| `%M` | 분 (00-59) | 30 |
| `%S` | 초 (00-59) | 45 |
| `%B` | 월 이름 | March |
| `%b` | 월 축약 | Mar |
| `%A` | 요일 이름 | Friday |
| `%a` | 요일 축약 | Fri |

**예제:**

| 원본 | 형식 | 위치 | 결과 |
|----------|--------|----------|--------|
| `IMG_2847.jpg` | `%Y-%m-%d` | Prefix | `2024-03-15_IMG_2847.jpg` |
| `IMG_2847.jpg` | `%Y%m%d_%H%M%S` | Replace | `20240315_143045.jpg` |
| `IMG_2847.jpg` | `%Y/%m-%B/%d` | Prefix | `2024/03-March/15_IMG_2847.jpg` |

**EXIF 데이터가 없는 파일에 대한 폴백 옵션:**

| 옵션 | 동작 |
|--------|----------|
| **Skip file** | 파일명을 변경하지 않음 |
| **Use file creation date** | 파일 시스템 생성 날짜 사용 |
| **Use file modification date** | 파일 시스템 수정 날짜 사용 |
| **Mark with prefix** | "NO_DATE_" 접두사 추가 |

**지원되는 형식:** JPEG (.jpg, .jpeg), HEIC (.heic, .heif), TIFF (.tif, .tiff), Canon CR2/CR3, Nikon NEF, Sony ARW, Fuji RAF, DNG, PNG (제한된 메타데이터).

---

### AI 리네임

가장 혁신적인 이름 변경 모드. 디바이스 내 CoreML 모델을 사용해 파일 내용을 분석하고 설명적이고 의미 있는 파일명을 생성합니다. 모든 처리는 Apple Neural Engine을 사용해 Mac에서 로컬로 이루어집니다 — 어떤 데이터도 디바이스를 떠나지 않습니다.

**작동 방식:**

1. **이미지**의 경우: Vision Language Model (VLM)이 이미지 내용을 분석하고 설명적인 이름을 생성합니다
2. **문서** (PDF, DOCX, TXT)의 경우: NLP가 주요 주제를 추출하고 요약 기반 이름을 생성합니다
3. **코드 파일**의 경우: imports, 클래스 이름, 함수 시그니처를 분석하여 설명적인 이름을 제안합니다
4. **오디오/비디오**의 경우: 사용 가능한 경우 메타데이터 (artist, title, album)를 추출합니다

**필드:**

| 필드 | 설명 | 기본값 |
|-------|-------------|---------|
| **Naming style** | Descriptive, Compact, 또는 Technical | Descriptive |
| **Max length** | 최대 파일명 길이 | 60 |
| **Language** | 생성된 이름의 출력 언어 | 시스템 언어 |
| **Include date** | AI 생성 이름 앞에 날짜 추가 | Off |
| **Separator** | 생성된 이름의 단어 구분자 | `_` |

**Naming style 예제 (바다 위 일몰 사진):**

| 스타일 | 생성된 이름 |
|-------|---------------|
| **Descriptive** | `Golden_Sunset_Over_Pacific_Ocean_With_Sailboat.jpg` |
| **Compact** | `Sunset_Ocean_Sailboat.jpg` |
| **Technical** | `Landscape_Coastal_Sunset_16x9.jpg` |

**문서에 대한 AI 리네임:**

| 파일 유형 | 원본 | AI 생성 이름 |
|-----------|----------|-------------------|
| PDF | `scan_001.pdf` | `Tax_Return_2024_Federal_1040.pdf` |
| DOCX | `document.docx` | `Quarterly_Sales_Report_Q3_2024.pdf` |
| TXT | `notes.txt` | `Meeting_Notes_Product_Launch_Timeline.txt` |

**성능:** AI 리네임은 Apple Silicon Mac (M1 이상)에서 초당 약 5-10개 이미지를 처리합니다. 문서 분석은 일반적으로 더 빠릅니다. 진행률 표시줄이 대용량 배치에 대한 처리 상태를 보여줍니다.

**프라이버시:** 모든 AI 처리는 Mac의 Neural Engine에서 로컬로 실행되는 CoreML 모델을 사용합니다. 어떤 파일이나 파일 내용도 서버로 전송되지 않습니다.

---

## 일괄 확장자 변경

모든 모드에서 추가 옵션으로 사용할 수 있습니다. 선택된 모든 파일의 파일 확장자를 변경합니다.

**필드:**

| 필드 | 설명 |
|-------|-------------|
| **New extension** | 대상 확장자 (점 없이) |
| **Only change from** | 선택: 이 현재 확장자를 가진 파일만 변경 |

**예제:**

| 설정 | 원본 | 결과 |
|---------|----------|--------|
| New ext: `txt` | `data.csv` | `data.txt` |
| New ext: `jpg`, Only from: `jpeg` | `photo.jpeg` | `photo.jpg` |
| New ext: `jpg`, Only from: `jpeg` | `image.png` | `image.png` (변경 없음) |

**경고:** 파일 확장자 변경은 파일 형식을 변환하지 않습니다. `.png`를 `.jpg`로 이름을 바꿔도 내부적으로는 여전히 PNG 파일입니다. 잘못 레이블된 확장자를 수정하거나 확장자 케이싱을 표준화하는 데 사용하세요.

---

## 실시간 미리보기

미리보기 테이블은 이름 변경 매개변수를 수정할 때 실시간으로 업데이트됩니다. 이것이 Multi-Rename의 핵심 안전 기능입니다.

**미리보기 표시기:**

| 아이콘 | 색상 | 의미 |
|------|-------|---------|
| 체크마크 | 녹색 | 유효한 이름 변경, 충돌 없음 |
| 경고 삼각형 | 노란색 | 파일 시스템 제한에 맞추기 위해 이름이 잘림 |
| X 원 | 빨간색 | 충돌 — 다른 파일이 동일한 이름을 가지게 됨 |
| 대시 | 회색 | 파일 건너뜀 (예: EXIF 모드에서 EXIF 데이터 없음) |

**충돌 해결:**

두 개 이상의 파일이 동일한 대상 이름을 받게 되면 모든 충돌 파일이 빨간색으로 강조됩니다. 다음과 같이 충돌을 해결할 수 있습니다.

1. 이름 변경 매개변수 조정 (예: 번호 매기기 추가)
2. 이름 변경 배치에서 충돌하는 파일 선택 해제 (각 파일 옆의 체크박스 클릭)
3. 모드 결합 — 예: EXIF Date + Numbering을 사용해 고유한 이름 보장

해결되지 않은 충돌이 있으면 **Apply** 버튼이 비활성화됩니다.

---

## 이름 변경 적용

미리보기에 만족하면:

1. **Apply**를 클릭하거나 **Return**을 누릅니다
2. 확인 대화 상자가 전체 개수를 표시합니다: "Rename 47 files?"
3. 진행하려면 **Rename**을 클릭합니다

이름 변경 작업은 원자적으로 실행됩니다 — 단일 이름 변경이 실패하면 (예: 권한 거부) 전체 배치가 롤백되고 파일이 변경되지 않습니다. 요약 대화 상자가 결과를 보고합니다.

- 성공적으로 이름이 변경된 파일 수
- 건너뛴 파일 수
- 발생한 오류

---

## 이름 변경 후 실행 취소

모든 Multi-Rename 작업은 Unifyl의 실행 취소 기록에 기록됩니다. 이름 변경을 되돌리려면:

- 이름 변경 직후 **Cmd+Z**를 누르거나
- **Edit > Undo Multi-Rename**으로 이동합니다

실행 취소 작업은 모든 원래 파일명을 복원합니다. 애플리케이션을 종료하지 않는 한 다른 디렉터리로 이동한 후에도 실행 취소를 사용할 수 있습니다.

**실행 취소 제한:**
- 이름 변경 후 다른 애플리케이션에 의해 파일이 이동, 삭제 또는 수정된 경우 실행 취소가 부분적으로 실패할 수 있습니다
- 애플리케이션 종료 시 실행 취소 항목이 지워집니다
- 가장 최근의 이름 변경만 실행 취소할 수 있습니다 (실행 취소는 여러 이름 변경 작업에 대해 스택되지 않음)

---

## 프리셋

프리셋은 전체 Multi-Rename 구성 — 모드, 모든 필드 값, 옵션 — 을 저장하여 복잡한 이름 변경 규칙을 재사용할 수 있도록 합니다.

### 프리셋 저장

1. 이름 변경 작업을 구성합니다
2. 푸터의 **Preset** 드롭다운을 클릭합니다
3. **Save As New Preset...**을 선택합니다
4. 설명적인 이름을 입력합니다 (예: "Photo Date Prefix", "Clean Screenshot Names")
5. **Save**를 클릭합니다

### 프리셋 로드

1. **Preset** 드롭다운을 클릭합니다
2. 목록에서 저장된 프리셋을 선택합니다
3. 모든 필드가 저장된 구성으로 채워집니다
4. 필요하면 수정한 후 적용합니다

### 프리셋 관리

**Preset** 드롭다운을 클릭하고 **Manage Presets...**을 선택하여 다음을 수행합니다.

- 프리셋 **이름 변경**
- 프리셋 **삭제**
- 프리셋을 `.unifylrename` 파일로 **내보내기** (공유 가능)
- `.unifylrename` 파일에서 프리셋 **가져오기**
- 드래그 앤 드롭으로 프리셋 **재정렬**

**내장 프리셋 (기본 포함):**

| 프리셋 이름 | 설명 |
|-------------|-------------|
| Clean Screenshot Names | macOS 스크린샷 접두사 제거, 날짜 재포맷 |
| Photo Date Prefix | EXIF 날짜를 `YYYY-MM-DD_` 접두사로 추가 |
| Lowercase + Hyphens | 소문자 kebab-case로 변환 |
| Remove Spaces | 공백을 밑줄로 치환 |
| TV Show Format | 정규식으로 `S01E01` 형식으로 변환 |
| Music: Artist - Title | 음악 파일명을 `Artist - Title` 형식으로 재정렬 |

---

## 고급 팁

### 여러 모드 결합

UI에서는 한 번에 한 모드만 활성화되지만, 한 모드를 적용한 다음 Multi-Rename을 다시 열어 두 번째 모드를 적용하여 작업을 연결할 수 있습니다. 각 작업은 자체 실행 취소 항목을 가집니다.

### 스마트 폴더와 함께 Multi-Rename 사용

스마트 폴더는 여러 디렉터리에서 파일을 수집합니다. 스마트 폴더 내용에 Multi-Rename을 적용할 수 있습니다 — 모든 파일의 이름이 원래 위치에서 변경됩니다.

### 매우 큰 배치 처리

1,000개 이상의 파일 배치의 경우:
- 미리보기 테이블은 성능을 위해 lazy loading을 사용합니다
- AI 리네임은 예상 시간과 함께 진행률 표시줄을 표시합니다
- 언제든지 AI 분석을 취소할 수 있습니다; 이미 분석된 파일은 제안을 유지합니다

### 문자 안전성

Unifyl은 생성된 파일명을 다음과 같이 자동으로 정리합니다.
- `/`를 `-`로 치환
- `:`을 `-`로 치환 (macOS 제한)
- 앞뒤 공백과 점 자르기
- 255바이트로 자르기 (HFS+/APFS 제한)

---

## 키보드 단축키

| 단축키 | 동작 |
|----------|--------|
| **Ctrl+M** | Multi-Rename 열기 (파일 목록에서) |
| **Return** | 이름 변경 적용 |
| **Esc** | 취소 및 닫기 |
| **Cmd+Z** | 마지막 이름 변경 실행 취소 (적용 후) |
| **Tab** | 필드 간 이동 |
| **Cmd+1-6** | 이름 변경 모드 전환 (1=Find, 2=Regex, 3=Number, 4=Case, 5=EXIF, 6=AI) |
| **Cmd+S** | 현재 구성을 프리셋으로 저장 |
| **Cmd+R** | 모든 필드 재설정 |
| **Space** | 이름 변경 배치에 선택된 파일 포함 토글 |

---

*참고: macOS 태그를 기반으로 파일 이름을 변경하는 [태그](Tags.md), Multi-Rename 단축키를 사용자 지정하는 [설정 > 키보드 단축키](Settings.md#keyboard-shortcuts).*
