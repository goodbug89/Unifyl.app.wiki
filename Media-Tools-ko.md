# 미디어 도구

Unifyl은 비디오 변환, 오디오 변환, EXIF 메타데이터 편집 및 PDF 조작을 위한 미디어 처리 도구 모음을 제공합니다. 이러한 도구는 일반적인 미디어 워크플로 -- 소셜 미디어용 비디오 변환, 사진 메타데이터 일괄 편집, PDF 문서 분할 또는 병합 -- 를 위해 설계되었습니다.

---

## 목차

1. [미디어 컨버터 (비디오)](#media-converter-video)
   - [미디어 컨버터 열기](#opening-the-media-converter)
   - [변환 프리셋](#conversion-presets)
   - [커스텀 출력 형식](#custom-output-format)
   - [출력 디렉터리](#output-directory)
   - [변환 프로세스](#conversion-process)
   - [FFmpeg 감지](#ffmpeg-detection)
2. [오디오 컨버터](#audio-converter)
   - [오디오 프리셋](#audio-presets)
   - [오디오 출력 형식](#audio-output-formats)
   - [커스텀 오디오 설정](#custom-audio-settings)
3. [EXIF 일괄 에디터](#exif-batch-editor)
   - [에디터 열기](#opening-the-editor)
   - [편집 가능 필드](#editable-fields)
   - [일괄 편집 워크플로](#bulk-editing-workflow)
   - [지원되는 이미지 형식](#supported-image-formats)
4. [PDF 도구](#pdf-tools)
   - [PDF 병합](#merge-pdfs)
   - [PDF 분할](#split-pdf)
   - [페이지 썸네일](#page-thumbnails)
5. [기능 등급](#feature-tier)
6. [스크린샷](#screenshots)
7. [문제 해결](#troubleshooting)

---

## 미디어 컨버터 (비디오)

미디어 컨버터는 FFmpeg(설치된 경우) 또는 Apple의 AVFoundation 프레임워크를 대체 수단으로 사용하여 비디오(및 오디오) 파일을 형식 간에 변환합니다.

### 미디어 컨버터 열기

1. 파일 목록에서 **미디어 파일 하나 이상 선택**
2. **메뉴**: Tools > Media Converter
3. **명령 팔레트**: `Cmd+Shift+P`, "Media Converter" 입력
4. **컨텍스트 메뉴**: 선택한 파일 마우스 오른쪽 클릭 > "Convert Media"

컨버터는 플로팅 패널(최소 550x450 픽셀)로 열리며 선택된 파일이 비디오인지 오디오인지 자동으로 감지합니다.

### 변환 프리셋

Unifyl은 일반적인 플랫폼 및 형식에 최적화된 7개의 내장 프리셋을 제공합니다.

| 프리셋 | 코덱 | 해상도 | 오디오 | 최적 용도 |
|--------|-------|------------|-------|----------|
| **YouTube 1080p** | H.264 | 1920x1080 | AAC 192kbps | 표준 YouTube 업로드 |
| **YouTube 4K** | H.264 | 3840x2160 | AAC 320kbps | 고품질 YouTube 업로드 |
| **Instagram** | H.264 | 1080x1080 (정사각형) | AAC 128kbps | Instagram 피드 게시물 |
| **TikTok / Shorts** | H.264 | 1080x1920 (9:16 세로) | AAC 128kbps | TikTok, YouTube Shorts, Instagram Reels |
| **Audio MP3** | - | - | MP3 320kbps | MP3로 오디오 추출 |
| **Audio AAC** | - | - | AAC 256kbps | AAC로 오디오 추출 |
| **Apple ProRes** | ProRes 422 | 원본 해상도 | 원본 | 전문 편집 워크플로 |

"Use Preset Profile"이 켜져 있으면 라디오 버튼 목록에서 프리셋을 선택합니다. 각 프리셋 아래에는 기술 사양에 대한 간단한 설명이 표시됩니다.

### 커스텀 출력 형식

"Use Preset Profile"을 끄면 커스텀 형식 옵션에 접근할 수 있습니다. 형식 선택기는 두 섹션으로 구성됩니다.

**비디오 형식:**
- MP4 (H.264)
- MP4 (H.265/HEVC)
- MOV (H.264)
- MOV (ProRes)
- WebM (VP9)
- AVI

**오디오 형식:**
- MP3
- AAC (M4A)
- WAV
- FLAC
- AIFF
- OGG

### 출력 디렉터리

- 기본적으로 출력 디렉터리는 첫 번째 소스 파일과 동일한 디렉터리로 설정됩니다
- "Choose..."를 클릭하여 표준 macOS 열기 패널을 통해 다른 출력 디렉터리를 선택합니다
- 현재 출력 경로는 잘린 텍스트 레이블로 표시됩니다

### 변환 프로세스

1. 소스 파일, 프리셋 또는 커스텀 형식, 출력 디렉터리를 선택합니다
2. **Convert**를 클릭합니다 (또는 기본 동작으로 Return을 누름)
3. 진행률 표시줄이 다음을 보여줍니다:
   - 전체 진행률 (백분율)
   - 현재 작업을 설명하는 상태 텍스트
   - 완료된 파일 수
4. 오류는 수집되어 출력 디렉터리 아래의 빨간색 "Errors" 섹션에 표시됩니다
5. 중단하려면 **Cancel**을 클릭하거나 Escape를 누릅니다

### FFmpeg 감지

실행 시 컨버터는 `which ffmpeg`를 실행하여 FFmpeg 사용 가능성을 확인합니다.

- **FFmpeg 사용 가능**: 헤더에 녹색 체크마크 배지 "ffmpeg available"이 표시됩니다. 모든 형식과 프리셋이 지원됩니다.
- **FFmpeg 사용 불가**: 주황색 정보 배지 "Using AVFoundation (limited formats)"이 표시됩니다. Apple의 AVFoundation이 지원하는 형식만 사용 가능합니다 (MP4 H.264, MOV, M4A, WAV, AIFF).

FFmpeg 설치: `brew install ffmpeg`

---

## 오디오 컨버터

오디오 컨버터는 샘플 레이트, 비트 깊이, 비트레이트에 대한 정밀한 제어와 함께 오디오 파일을 형식 간에 변환하기 위한 전용 도구입니다.

### 오디오 프리셋

9개의 내장 프리셋이 일반적인 오디오 변환 필요를 다룹니다.

| 프리셋 | 형식 | 샘플 레이트 | 비트 깊이 | 비트레이트 |
|--------|--------|-------------|-----------|---------|
| **CD Quality (44.1kHz/16bit WAV)** | WAV | 44,100 Hz | 16-bit | 무손실 |
| **Hi-Res (96kHz/24bit WAV)** | WAV | 96,000 Hz | 24-bit | 무손실 |
| **MP3 320kbps** | MP3 | 44,100 Hz | 16-bit | 320 kbps |
| **MP3 192kbps** | MP3 | 44,100 Hz | 16-bit | 192 kbps |
| **AAC 256kbps** | AAC | 44,100 Hz | 16-bit | 256 kbps |
| **AAC 128kbps** | AAC | 44,100 Hz | 16-bit | 128 kbps |
| **ALAC Lossless** | ALAC | 44,100 Hz | 16-bit | 무손실 |
| **FLAC Lossless** | FLAC | 44,100 Hz | 16-bit | 무손실 |
| **AIFF CD Quality** | AIFF | 44,100 Hz | 16-bit | 무손실 |

### 오디오 출력 형식

오디오 컨버터는 6개의 출력 형식을 지원합니다.

| 형식 | 확장자 | 유형 | 비트레이트 지원 | 비고 |
|--------|-----------|------|-------------------|-------|
| **WAV** | .wav | 무손실 | 아니오 | 리틀 엔디안 16-bit 정수 |
| **AIFF** | .aiff | 무손실 | 아니오 | 빅 엔디안 16-bit 정수 |
| **FLAC** | .flac | 무손실 압축 | 아니오 | Free Lossless Audio Codec |
| **MP3** | .mp3 | 손실 | 예 | 인코딩에 FFmpeg가 필요할 수 있음 |
| **AAC** | .m4a | 손실 | 예 | M4A 컨테이너의 Apple Audio Codec |
| **ALAC** | .m4a | 무손실 압축 | 아니오 | M4A 컨테이너의 Apple Lossless |

컨버터는 각 출력 유형에 대한 적절한 형식 및 데이터 형식 식별자와 함께 macOS 내장 `afconvert` 도구를 사용합니다.

### 커스텀 오디오 설정

프리셋을 사용하지 않을 때 다음을 구성할 수 있습니다:
- **출력 형식**: 6개의 지원되는 형식 중 선택
- **샘플 레이트**: 표준 레이트 중 선택 (22050, 44100, 48000, 88200, 96000, 176400, 192000 Hz)
- **비트 깊이**: 16-bit 또는 24-bit
- **비트레이트**: 손실 형식 (MP3, AAC)에 대해 대상 비트레이트를 kbps로 선택

---

## EXIF 일괄 에디터

EXIF 일괄 에디터를 사용하면 여러 이미지 파일의 EXIF 메타데이터를 동시에 보고 수정할 수 있습니다. 메타데이터 읽기 및 쓰기에 Apple의 `CGImageSource` API를 사용합니다.

### 에디터 열기

1. 파일 목록에서 **이미지 파일 하나 이상 선택**
2. **메뉴**: Tools > EXIF Editor
3. **컨텍스트 메뉴**: 선택한 이미지 마우스 오른쪽 클릭 > "Edit EXIF Metadata"

에디터는 편집 가능한 메타데이터 필드와 함께 모든 선택된 이미지의 테이블을 보여주는 플로팅 패널로 열립니다.

### 편집 가능 필드

메타데이터 테이블에는 다음 열이 있습니다.

| 열 | 설명 | 편집 가능 | 플레이스홀더 |
|--------|-------------|----------|-------------|
| **File** | 파일명 (표시 전용) | 아니오 | - |
| **Date Taken** | 원본 캡처 날짜/시간 | 예 | `YYYY-MM-DD HH:mm` |
| **Author** | 작성자/아티스트 이름 | 예 | `Author` |
| **Copyright** | 저작권 표시 | 예 | `Copyright` |
| **Camera** | 카메라 모델 (표시 전용) | 아니오 | - |
| **GPS Lat** | GPS 위도 좌표 | 예 | `Latitude` |
| **GPS Lon** | GPS 경도 좌표 | 예 | `Longitude` |

### 일괄 편집 워크플로

1. 여러 이미지를 선택한 상태로 EXIF 에디터를 엽니다
2. 테이블에 현재 메타데이터 값과 함께 이미지당 한 행이 표시됩니다
3. 편집 가능한 셀을 클릭하여 값을 수정합니다
4. 표준 선택 메커니즘을 사용해 여러 행을 선택합니다 (범위는 Shift+클릭, 개별은 Cmd+클릭)
5. 변경 사항을 적용하여 수정된 메타데이터를 이미지 파일에 다시 기록합니다
6. 상태 메시지가 성공을 확인하거나 오류를 보고합니다

### 지원되는 이미지 형식

EXIF 에디터는 `CGImageSource`가 지원하는 모든 이미지 형식과 함께 작동합니다.

- JPEG (.jpg, .jpeg)
- HEIC (.heic)
- TIFF (.tiff, .tif)
- PNG (.png) -- 제한된 EXIF 지원
- DNG (.dng) -- raw 파일
- CR2, NEF, ARW, RAF -- 다양한 카메라 raw 형식

---

## PDF 도구

PDF 도구 패널은 두 가지 핵심 작업을 제공합니다: 여러 PDF를 하나로 병합하고 단일 PDF를 여러 부분으로 분할하는 것. Apple의 PDFKit 프레임워크를 사용합니다.

### PDF 도구 열기

1. **메뉴**: Tools > PDF Tools
2. **명령 팔레트**: `Cmd+Shift+P`, "PDF Tools" 입력
3. **PDF 파일의 컨텍스트 메뉴**: 마우스 오른쪽 클릭 > "PDF Tools"

패널은 Merge와 Split 모드 사이를 전환하는 세그먼티드 컨트롤로 열립니다 (최소 700x500 픽셀).

### PDF 병합

Merge 탭에서는 여러 PDF 파일을 단일 문서로 결합할 수 있습니다.

1. **PDF 추가**: "Add PDFs..."를 클릭하여 파일 선택기를 열거나 PDF 파일을 드롭 영역으로 드래그 앤 드롭합니다
2. **재정렬**: 목록에서 파일 순서를 재정렬합니다 (최종 PDF는 이 순서를 따름)
3. **미리보기**: 각 파일은 첫 페이지의 썸네일 미리보기를 보여줍니다
4. **지우기**: "Clear All"을 클릭하여 모든 파일을 제거하고 다시 시작합니다
5. **병합**: 병합 버튼을 클릭하여 모든 파일을 결합합니다
6. **저장**: 병합된 PDF의 출력 위치를 선택합니다

파일 개수는 헤더에 표시됩니다 (예: "3 file(s)"). 추가된 파일이 없으면 "Drop PDF Files Here" 메시지와 함께 드롭 영역이 표시됩니다.

### PDF 분할

Split 탭에서는 PDF에서 특정 페이지를 추출할 수 있습니다.

1. **PDF 선택**: 분할할 PDF 파일을 선택합니다
2. **페이지 썸네일**: 시각적 선택을 위해 페이지 썸네일 그리드가 생성됩니다
3. **페이지 선택**: 페이지를 클릭하여 선택/선택 해제합니다. 범위 선택에는 Shift+클릭을 사용합니다.
4. **페이지 범위 입력**: 텍스트 필드에 페이지 범위를 입력합니다 (예: "1-3, 5, 8-12")
5. **분할**: 분할 버튼을 클릭하여 선택된 페이지를 새 PDF로 추출합니다
6. **저장**: 출력 위치를 선택합니다

분할 보기에는 다음이 표시됩니다.
- 전체 페이지 수
- 선택된 페이지 수
- 선택 강조가 있는 시각적 썸네일

### 페이지 썸네일

병합 및 분할 모드 모두 페이지 썸네일을 생성합니다.
- 썸네일은 PDFKit의 `PDFPage.thumbnail(of:for:)` 메서드로 렌더링됩니다
- 병합 모드: 각 파일의 첫 페이지가 미리보기로 표시됩니다
- 분할 모드: 소스 PDF의 모든 페이지가 스크롤 가능한 그리드로 표시됩니다
- 썸네일은 메모리의 `NSImage` 객체로 저장됩니다

---

## 기능 등급

| 도구 | 등급 |
|------|------|
| Media Converter | Pro |
| Audio Converter | Pro |
| EXIF Batch Editor | Pro |
| PDF Tools | Pro |

---

## 스크린샷

### 미디어 컨버터

![미디어 컨버터](images/media-converter.png)

상단의 소스 파일, 라디오 버튼이 있는 프리셋 선택 (YouTube 1080p, YouTube 4K, Instagram, TikTok/Shorts, Audio MP3, Audio AAC, Apple ProRes), 출력 디렉터리 선택기, Convert 버튼을 보여주는 미디어 컨버터. 헤더에 "ffmpeg available" 녹색 체크마크 배지가 표시됩니다.

### EXIF 일괄 에디터

![EXIF 에디터](images/exif-editor.png)

Date Taken, Author, Copyright, Camera 모델, GPS Latitude 및 GPS Longitude에 대한 편집 가능한 열과 함께 여러 이미지 파일의 테이블을 표시하는 EXIF 일괄 에디터. Author 필드에 대한 인라인 편집이 표시됩니다.

### PDF 도구

![PDF 도구](images/pdf-tools.png)

분할 모드의 PDF 도구 패널은 선택된 페이지가 강조된 페이지 썸네일 그리드를 보여줍니다. 페이지 범위 입력 필드에 "1-3, 5"가 표시되고 상단의 세그먼티드 컨트롤로 Merge와 Split 탭 간 전환이 가능합니다.

---

## 문제 해결

### 미디어 컨버터에 "Using AVFoundation (limited formats)"이 표시됩니다

FFmpeg가 설치되어 있지 않거나 PATH에 없습니다. 다음과 같이 설치하세요.

```bash
brew install ffmpeg
```

그런 다음 Unifyl을 다시 시작하세요. 컨버터는 열릴 때마다 FFmpeg를 확인합니다.

### MP3 형식에서 오디오 변환이 실패합니다

macOS의 내장 `afconvert` 도구는 MP3 인코딩을 지원하지 않을 수 있습니다. 완전한 MP3 인코딩 지원을 위해 FFmpeg를 설치하세요. 또는 출력 형식으로 AAC 또는 ALAC을 사용하세요.

### EXIF 에디터에 "No Image Files"가 표시됩니다

이미지 파일(폴더, PDF 또는 다른 파일 유형이 아닌)을 선택했는지 확인하세요. 에디터는 `CGImageSource`가 읽을 수 있는 파일만 처리합니다.

### PDF 병합이 빈 페이지를 생성합니다

모든 소스 PDF 파일이 유효하고 비밀번호로 보호되어 있지 않은지 확인하세요. 손상된 PDF는 문제를 일으킬 수 있습니다. 각 파일을 Preview에서 개별적으로 열어 확인해 보세요.

### GPS 좌표가 저장되지 않습니다

GPS 좌표는 십진수 도(decimal degrees) 형식으로 입력해야 합니다 (예: 위도 `37.7749`, 경도 `-122.4194`). 도-분-초 형식을 사용하지 마세요.
