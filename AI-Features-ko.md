# AI 기능

Unifyl은 Apple의 CoreML과 Neural Engine으로 구동되는 로컬 AI 기능을 통합하여, 디바이스에서 완전히 실행되는 지능형 파일 관리 기능을 제공합니다. 외부 서버로 데이터가 전송되지 않으며, 클라우드 API 키가 필요하지 않고, 텔레메트리도 수집하지 않습니다.

---

## 목차

1. [개요 및 프라이버시](#overview-and-privacy)
2. [시맨틱 검색](#semantic-search)
   - [작동 방식](#how-semantic-search-works)
   - [시맨틱 검색 사용하기](#using-semantic-search)
   - [검색 블렌딩](#search-blending)
   - [인덱싱](#indexing)
3. [AI 자동 분류](#ai-auto-classify)
   - [분류 작동 방식](#how-classification-works)
   - [AI 분류 사용하기](#using-ai-classify)
   - [정리 추천](#organization-recommendations)
4. [스마트 태그](#smart-tagging)
   - [NLP 키워드 추출](#nlp-keyword-extraction)
   - [macOS 태그 통합](#macos-tag-integration)
   - [스마트 태그 사용하기](#using-smart-tags)
5. [AI 리네임](#ai-rename)
   - [이미지 인식 (VLM)](#image-recognition-vlm)
   - [문서 내용 분석](#document-content-analysis)
   - [AI 리네임 사용하기](#using-ai-rename)
6. [중복 인텔리전스](#duplicate-intelligence)
   - [지각 해싱](#perceptual-hashing)
   - [임베딩 비교](#embedding-comparison)
   - [다중 신호 점수](#multi-signal-scoring)
   - [Keep Best 어드바이저](#keep-best-advisor)
7. [파일 요약](#file-summarization)
   - [텍스트 요약](#text-summarization)
   - [이미지 요약](#image-summarization)
   - [일괄 요약](#batch-summarization)
8. [자연어 명령](#natural-language-commands)
9. [AI 설정 및 모델 프로바이더](#ai-settings-and-model-providers)
10. [기능 등급](#feature-tier)
11. [스크린샷](#screenshots)
12. [기술 아키텍처](#technical-architecture)

---

## 개요 및 프라이버시

Unifyl의 AI 기능은 클라우드 기반 AI 어시스턴트와 근본적으로 다릅니다.

| 원칙 | 구현 방식 |
|-----------|---------------|
| **로컬 우선** | 모든 AI 처리는 Apple Neural Engine과 CoreML을 사용하여 사용자의 Mac에서 실행됩니다 |
| **클라우드 API 미사용** | 기본적으로 OpenAI, Google, 기타 어떤 클라우드 AI 프로바이더로도 데이터를 전송하지 않습니다 |
| **텔레메트리 미수집** | Unifyl은 사용자의 파일 사용에 대한 분석 데이터를 수집·전송·저장하지 않습니다 |
| **온디바이스 모델** | 임베딩 모델과 LLM은 CoreML 및 Metal Performance Shaders를 통해 로컬에서 실행됩니다 |
| **사용자의 데이터는 사용자의 것** | 파일 내용은 절대 업로드되지 않으며, 임베딩과 인덱스는 로컬에 저장됩니다 |

AI 엔진은 `UnifylAI` 패키지에 구축되어 있으며 다음을 포함합니다.
- `AIEngine` -- 모든 AI 기능을 위한 중앙 코디네이터
- `EmbeddingEngine` / `EmbeddingProvider` -- 로컬 텍스트 임베딩
- `VectorStore` / `VectorIndex` -- SQLite 기반 벡터 데이터베이스
- `SemanticSearchEngine` -- 벡터 유사도 검색
- `AIClassifier` -- 파일 분류
- `AIRenameEngine` -- 지능형 파일 리네임
- `SmartTagger` -- NLP 키워드 추출
- `DuplicateDetector` -- 다중 신호 중복 탐지
- `ContentExtractor` -- 다양한 파일 형식에서 텍스트 추출
- `SummarizationEngine` -- 텍스트 및 이미지 요약

---

## 시맨틱 검색

시맨틱 검색을 사용하면 정확한 파일명이나 내용 일치 대신 의미를 기반으로 파일을 찾을 수 있습니다. "Q4 revenue report" 대신 "지난 분기 재무 결과"로 검색해도 관련 파일을 찾을 수 있습니다.

### 작동 방식

1. **콘텐츠 추출**: `ContentExtractor`가 문서(PDF, DOCX, TXT, Markdown 등)에서 텍스트를 읽습니다
2. **임베딩 생성**: `EmbeddingEngine`이 로컬 CoreML 모델을 사용하여 텍스트를 고차원 벡터로 변환합니다
3. **벡터 저장**: 임베딩이 `VectorStore`(SQLite + 커스텀 벡터 인덱스)에 저장됩니다
4. **유사도 검색**: 쿼리를 입력하면, 쿼리 텍스트가 임베딩되어 저장된 벡터와 코사인 유사도로 비교됩니다
5. **결과 랭킹**: 파일이 쿼리에 대한 시맨틱 유사도 순으로 정렬됩니다

### 시맨틱 검색 사용하기

1. **시맨틱 검색 열기**: Search > AI Semantic Search 메뉴, 또는 `Cmd+Shift+P` > "Semantic Search"
2. **자연어 쿼리 입력**: 일반 언어로 찾고자 하는 내용을 입력합니다
3. **결과 확인**: 파일이 관련도 점수 순으로 나열되며, 파일명, 경로, 미리보기 스니펫이 표시됩니다
4. **이동**: 결과를 클릭하면 활성 패인에서 해당 파일로 이동합니다

### 검색 블렌딩

`SearchBlender`는 여러 검색 전략을 결합합니다.

- **시맨틱 검색**: 벡터 유사도(의미 기반)
- **키워드 검색**: 전통적인 텍스트 매칭
- **Spotlight 통합**: macOS Spotlight 인덱스 결과

세 가지 소스의 결과가 병합 및 중복 제거되며, 소스별 가중치를 조정할 수 있습니다.

### 인덱싱

`FileIndexer`가 백그라운드 인덱싱을 처리합니다.

- 디렉토리를 스캔하여 콘텐츠를 추출하고 임베딩을 생성합니다
- 파일을 점진적으로 처리합니다(신규 또는 수정된 파일만)
- 시스템 성능 영향을 최소화하기 위해 낮은 우선순위로 실행됩니다
- 인덱스 데이터를 로컬 SQLite 데이터베이스에 저장합니다
- `DirectoryProfiler`가 디렉토리 콘텐츠를 분석하여 인덱싱 전략을 최적화합니다

---

## AI 자동 분류

AI 자동 분류는 파일 콘텐츠를 분석하여 어떤 파일이 어떤 폴더에 가야 하는지 정리 구조를 제안합니다.

### 분류 작동 방식

`AIClassifier`는 여러 신호를 활용합니다.

1. **파일 콘텐츠**: 추출된 텍스트를 주제와 카테고리별로 분석합니다
2. **파일 메타데이터**: 이름, 확장자, 크기, 생성 날짜, EXIF 데이터
3. **디렉토리 컨텍스트**: `DirectoryProfiler`가 기존 폴더 구조와 명명 패턴을 분석합니다
4. **패턴 감지**: `NamingPatternDetector`가 현재 디렉토리의 명명 규칙을 식별합니다

이러한 신호를 바탕으로 분류기는 다음을 제안합니다.
- 각 파일의 대상 폴더
- 제안에 대한 신뢰도 점수
- 분류에 대한 근거

### AI 분류 사용하기

1. 파일 목록에서 **파일을 선택합니다**
2. **메뉴**: Search > AI Classify, 또는 우클릭 > "AI Classify"
3. **제안 확인**: `AIClassifySheet`이 각 파일과 제안된 대상 폴더, 신뢰도 점수를 표시합니다
4. **수락 또는 거부**: 적용할 제안을 선택합니다
5. **실행**: 확정된 이동은 표준 파일 작업으로 수행됩니다(Undo 지원)

### 정리 추천

`OrganizationAnalyzer`와 `RecommendationEngine`이 능동적인 제안을 제공합니다.

- `PeriodicScanScheduler`가 지정된 디렉토리를 주기적으로 스캔합니다
- 추천이 `OrganizationSheet` / `RecommendationRow` 뷰에 표시됩니다
- 각 추천은 파일, 제안된 작업, 근거를 보여줍니다

---

## 스마트 태그

스마트 태그는 자연어 처리를 사용하여 파일 콘텐츠를 기반으로 관련 태그를 자동 생성합니다.

### NLP 키워드 추출

`SmartTagger`는 다음을 사용하여 키워드를 추출합니다.

1. **Natural Language 프레임워크**: 토큰화, 어휘 정규화, 개체명 인식을 위한 Apple 내장 NLP 도구
2. **TF-IDF 분석**: 단어 빈도-역문서 빈도로 특징적인 키워드를 식별합니다
3. **콘텐츠 추출**: `ContentExtractor`를 사용하여 문서에서 텍스트를 추출합니다

### macOS 태그 통합

생성된 태그는 네이티브 macOS Finder 태그로 적용됩니다.

- 태그는 Finder 사이드바에 표시되며 Finder 검색에 사용할 수 있습니다
- macOS 규칙(Red, Orange, Yellow, Green, Blue, Purple, Gray)에 따라 태그에 색상을 지정할 수 있습니다
- 태그는 확장 속성에 저장되어 파일과 함께 이동합니다

### 스마트 태그 사용하기

1. 파일 목록에서 **파일을 선택합니다**
2. **메뉴**: Search > Smart Tags, 또는 우클릭 > "AI Smart Tags"
3. **생성된 태그 확인**: `SmartTagSheet`이 각 파일에 제안된 태그를 표시합니다
4. **태그 편집**: 적용 전에 제안된 태그를 추가, 제거, 수정할 수 있습니다
5. **적용**: 태그가 macOS 네이티브 태그로 파일에 기록됩니다

---

## AI 리네임

AI 리네임은 파일 콘텐츠를 기반으로 새 파일명을 지능적으로 제안하여, "IMG_0001.jpg"나 "Document (3).pdf"와 같은 일반적인 이름을 설명적인 이름으로 교체합니다.

### 이미지 인식 (VLM)

이미지 파일의 경우, `AIRenameEngine`은 Vision Language Model(VLM)을 사용하여 다음을 수행합니다.

1. 이미지 콘텐츠를 분석합니다(객체, 장면, 텍스트, 얼굴)
2. 설명적인 캡션을 생성합니다
3. 캡션을 정돈된 파일명으로 포맷팅합니다

예: `IMG_4523.jpg`는 `Golden_Gate_Bridge_Sunset_2024.jpg`로 리네임될 수 있습니다

### 문서 내용 분석

문서의 경우, 엔진은 다음을 수행합니다.

1. `ContentExtractor`를 사용하여 텍스트 콘텐츠를 추출합니다
2. 문서의 주제, 제목, 또는 본질을 식별합니다
3. 콘텐츠를 기반으로 설명적인 파일명을 생성합니다

예: `Untitled.pdf`는 `Quarterly_Revenue_Report_Q4_2025.pdf`로 리네임될 수 있습니다

### AI 리네임 사용하기

1. 파일 목록에서 **파일을 선택합니다**
2. **메뉴**: Search > AI Rename, 또는 우클릭 > "AI Rename"
3. **제안 확인**: `AIRenameSheet`이 각 파일의 현재 이름과 제안된 새 이름을 나란히 표시합니다
4. **편집**: 적용 전에 제안을 수정할 수 있습니다
5. **적용**: 표준 파일 작업으로 파일이 리네임됩니다(Undo 지원)

---

## 중복 인텔리전스

향상된 중복 탐지는 단순 해시 비교를 넘어 시각적으로 유사하거나, 시맨틱적으로 관련되거나, 거의 중복된 파일을 찾아냅니다.

### 지각 해싱

이미지의 경우, 지각 해싱(pHash)은 정확한 바이트가 아닌 시각적 콘텐츠를 기반으로 지문을 생성합니다.

- 동일 장면의 다른 해상도 사진 두 장은 유사한 해시를 생성합니다
- 동일 이미지의 JPEG와 PNG는 유사한 해시를 생성합니다
- 작은 편집(크롭, 밝기 조정)은 유사한 해시를 생성합니다
- 완전히 다른 이미지는 매우 다른 해시를 생성합니다

### 임베딩 비교

문서의 경우, 임베딩 벡터가 시맨틱 의미를 포착합니다.

- 동일 주제의 두 문서는 유사한 임베딩을 생성합니다
- 동일 문서의 다른 초안은 유사한 임베딩을 생성합니다
- 유사도 임계값은 설정 가능합니다

### 다중 신호 점수

`MultiSignalScorer`는 여러 유사도 신호를 결합합니다.

| 신호 | 가중치 | 설명 |
|--------|--------|-------------|
| Byte hash | 최고 | 정확한 콘텐츠 일치(SHA-256) |
| Perceptual hash | 높음 | 이미지의 시각적 유사도 |
| Embedding distance | 중간 | 문서의 시맨틱 유사도 |
| Filename similarity | 낮음 | 이름 기반 매칭 |
| Size proximity | 낮음 | 유사한 크기의 파일 |

### Keep Best 어드바이저

`KeepBestAdvisor`는 어떤 사본을 보존할지 자동으로 추천합니다.

- 더 높은 품질(해상도, 비트 심도, 적은 압축)을 선호합니다
- 잘 정리된 위치(Photos Library > Downloads)를 선호합니다
- 일반 파일명보다 설명적 파일명을 선호합니다
- 더 최근에 수정된 파일을 선호합니다
- 잘린 파일보다 완전한 파일을 선호합니다

---

## 파일 요약

`SummarizationEngine`은 파일 콘텐츠의 간결한 요약을 제공합니다.

### 텍스트 요약

`TextSummarizer`는 텍스트 기반 파일에 대한 요약을 생성합니다.

- 추출적 요약을 사용하여 핵심 문장을 추출합니다
- 문서, 코드 파일, 이메일, 노트를 지원합니다
- 요약 길이 설정 가능(짧음, 중간, 김)
- 결과는 `SummaryCache`에 의해 캐시됩니다

### 이미지 요약

`ImageSummarizer`는 이미지 콘텐츠를 설명합니다.

- VLM을 사용하여 자연어 설명을 생성합니다
- 이미지의 객체, 장면, 텍스트, 동작을 식별합니다
- 결과는 `FileSummaryPanel`에 표시됩니다

### 일괄 요약

`BatchSummarizeSheet`을 사용하면 여러 파일을 한 번에 요약할 수 있습니다.

1. 여러 파일 선택
2. 요약 길이 선택
3. 모든 파일을 일괄 처리
4. 리스트 뷰에서 요약 검토

---

## 자연어 명령

`NaturalLanguageCommandMatcher`와 `NLCommandParser`는 Command Palette에서 자연어 입력을 가능하게 합니다.

1. Command Palette 열기(`Cmd+Shift+P`)
2. 자연어 명령 입력: "move all PDFs to Documents/Reports"
3. `NLCommandParser`가 의도와 파라미터를 파싱합니다
4. 프리뷰 시트(`NLCommandPreviewSheet`)가 해석된 명령을 표시합니다
5. 실행 확인

지원되는 명령 유형(`NLCommandTypes`):
- 파일 작업: "copy", "move", "delete", "rename"
- 내비게이션: "go to", "open", "show"
- 검색: "find", "search for"
- 정리: "sort", "group", "classify"

---

## AI 설정 및 모델 프로바이더

AI 모델 설정은 **Settings > AI Models**(`AIModelProviderSettingsView`)에서 관리됩니다.

- **LLM Model**: `LLMModelManager`가 사용하는 로컬 LLM 모델을 선택합니다
- **Embedding Model**: 시맨틱 검색용 임베딩 모델을 선택합니다
- **Processing Priority**: AI 작업의 CPU/GPU 할당을 설정합니다
- **Index Location**: 벡터 인덱스가 저장될 위치를 설정합니다
- **Auto-indexing**: 자동 백그라운드 인덱싱을 활성화/비활성화합니다

설정 뷰에서는 클라우드 API 키 없이 `AIEngine` 파라미터를 설정할 수 있습니다.

---

## 기능 등급

| 기능 | 등급 |
|---------|------|
| 시맨틱 검색 | Pro |
| AI 자동 분류 | Pro |
| 스마트 태그 | Pro |
| AI 리네임 | Pro |
| 중복 인텔리전스 | Pro |
| 파일 요약 | Pro |
| 자연어 명령 | Pro |
| 정리 추천 | Pro |

모든 AI 기능은 Pro 등급이 필요합니다.

---

## 스크린샷

### AI 설정

![AI 설정](images/ai-settings.png)

모델 선택 드롭다운, 처리 우선순위 슬라이더, 인덱스 위치 경로, 자동 인덱싱 토글을 보여주는 AI Model Provider 설정. 설정 패널은 AI 탭이 선택된 메인 Settings 창의 일부입니다.

---

## 기술 아키텍처

```
UnifylAI Package
├── AIEngine                        — Central coordinator
├── Embedding
│   ├── EmbeddingEngine            — CoreML model wrapper
│   ├── EmbeddingProvider          — Protocol for embedding backends
│   ├── VectorStore                — SQLite storage for vectors
│   └── VectorIndex                — HNSW approximate nearest neighbor
├── Search
│   ├── SemanticSearchEngine       — Vector similarity search
│   └── SearchBlender              — Multi-source result merging
├── Classification
│   ├── AIClassifier               — File category prediction
│   ├── DirectoryProfiler          — Directory analysis
│   └── NamingPatternDetector      — Pattern recognition
├── Rename
│   └── AIRenameEngine             — Content-based name generation
├── Tagging
│   └── SmartTagger                — NLP keyword extraction
├── Duplicates
│   ├── DuplicateDetector          — Multi-signal detection
│   ├── DuplicateClusterer         — Group related files
│   ├── MultiSignalScorer          — Combined similarity scoring
│   ├── KeepBestAdvisor            — Recommendation engine
│   └── SpaceSavingsCalculator     — Savings estimation
├── Summarization
│   ├── SummarizationEngine        — Coordinator
│   ├── TextSummarizer             — Document summaries
│   ├── ImageSummarizer            — VLM image descriptions
│   ├── SummaryCache               — Result caching
│   └── LLMModelManager            — Local model management
├── Organization
│   ├── OrganizationAnalyzer       — Proactive analysis
│   ├── RecommendationEngine       — Suggestion generation
│   └── PeriodicScanScheduler      — Background scanning
├── NL Commands
│   ├── NLCommandParser            — Natural language parsing
│   ├── NLCommandTypes             — Command type definitions
│   └── NaturalLanguageCommandMatcher — Intent matching
├── ContentExtractor               — Text extraction from files
└── FileIndexer                    — Background indexing
```

모든 컴포넌트는 스레드 안전성을 위해 Swift Concurrency(async/await, actor)를 사용하며, 최대 성능 및 에너지 효율성을 위해 CoreML을 통해 Apple Neural Engine에서 AI 추론을 실행합니다.
