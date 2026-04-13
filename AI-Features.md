# AI Features

Unifyl integrates local AI capabilities powered by Apple's CoreML and Neural Engine, providing intelligent file management features that run entirely on your device. No data is sent to external servers, no cloud API keys are required, and no telemetry is collected.

---

## Table of Contents

1. [Overview and Privacy](#overview-and-privacy)
2. [Semantic Search](#semantic-search)
   - [How It Works](#how-semantic-search-works)
   - [Using Semantic Search](#using-semantic-search)
   - [Search Blending](#search-blending)
   - [Indexing](#indexing)
3. [AI Auto-Classify](#ai-auto-classify)
   - [How Classification Works](#how-classification-works)
   - [Using AI Classify](#using-ai-classify)
   - [Organization Recommendations](#organization-recommendations)
4. [Smart Tagging](#smart-tagging)
   - [NLP Keyword Extraction](#nlp-keyword-extraction)
   - [macOS Tag Integration](#macos-tag-integration)
   - [Using Smart Tags](#using-smart-tags)
5. [AI Rename](#ai-rename)
   - [Image Recognition (VLM)](#image-recognition-vlm)
   - [Document Content Analysis](#document-content-analysis)
   - [Using AI Rename](#using-ai-rename)
6. [Duplicate Intelligence](#duplicate-intelligence)
   - [Perceptual Hashing](#perceptual-hashing)
   - [Embedding Comparison](#embedding-comparison)
   - [Multi-Signal Scoring](#multi-signal-scoring)
   - [Keep Best Advisor](#keep-best-advisor)
7. [File Summarization](#file-summarization)
   - [Text Summarization](#text-summarization)
   - [Image Summarization](#image-summarization)
   - [Batch Summarization](#batch-summarization)
8. [Natural Language Commands](#natural-language-commands)
9. [AI Settings and Model Providers](#ai-settings-and-model-providers)
10. [Feature Tier](#feature-tier)
11. [Screenshots](#screenshots)
12. [Technical Architecture](#technical-architecture)

---

## Overview and Privacy

Unifyl's AI features are fundamentally different from cloud-based AI assistants:

| Principle | Implementation |
|-----------|---------------|
| **Local-first** | All AI processing runs on your Mac using Apple Neural Engine and CoreML |
| **No cloud API** | No data is sent to OpenAI, Google, or any other cloud AI provider by default |
| **No telemetry** | Unifyl does not collect, transmit, or store analytics about your file usage |
| **On-device models** | Embedding models and LLMs run locally via CoreML and Metal Performance Shaders |
| **Your data stays yours** | File content is never uploaded; embeddings and indexes are stored locally |

The AI engine is built in the `UnifylAI` package, which contains:
- `AIEngine` -- central coordinator for all AI features
- `EmbeddingEngine` / `EmbeddingProvider` -- local text embedding
- `VectorStore` / `VectorIndex` -- SQLite-backed vector database
- `SemanticSearchEngine` -- vector similarity search
- `AIClassifier` -- file classification
- `AIRenameEngine` -- intelligent file renaming
- `SmartTagger` -- NLP keyword extraction
- `DuplicateDetector` -- multi-signal duplicate detection
- `ContentExtractor` -- text extraction from various file formats
- `SummarizationEngine` -- text and image summarization

---

## Semantic Search

Semantic search lets you find files by meaning rather than exact filename or content matches. Instead of searching for "Q4 revenue report," you can search for "financial results from last quarter" and find relevant files.

### How Semantic Search Works

1. **Content extraction**: The `ContentExtractor` reads text from documents (PDF, DOCX, TXT, Markdown, etc.)
2. **Embedding generation**: The `EmbeddingEngine` converts text into high-dimensional vectors using a local CoreML model
3. **Vector storage**: Embeddings are stored in the `VectorStore` (SQLite + custom vector index)
4. **Similarity search**: When you query, your query text is embedded and compared against stored vectors using cosine similarity
5. **Result ranking**: Files are ranked by semantic similarity to your query

### Using Semantic Search

1. **Open Semantic Search**: Search > AI Semantic Search, or `Cmd+Shift+P` > "Semantic Search"
2. **Enter a natural language query**: Type what you are looking for in plain language
3. **Review results**: Files are listed by relevance score, showing filename, path, and a preview snippet
4. **Navigate**: Click any result to navigate to the file in the active panel

### Search Blending

The `SearchBlender` combines multiple search strategies:

- **Semantic search**: Vector similarity (meaning-based)
- **Keyword search**: Traditional text matching
- **Spotlight integration**: macOS Spotlight index results

Results from all three sources are merged and deduplicated, with configurable weighting for each source.

### Indexing

The `FileIndexer` handles background indexing:

- Scans directories to extract content and generate embeddings
- Processes files incrementally (only new or modified files)
- Runs at low priority to minimize impact on system performance
- Stores index data in a local SQLite database
- The `DirectoryProfiler` analyzes directory contents to optimize indexing strategy

---

## AI Auto-Classify

AI Auto-Classify analyzes file content and suggests organizational structures -- which files should go in which folders.

### How Classification Works

The `AIClassifier` uses multiple signals:

1. **File content**: Extracted text is analyzed for topic and category
2. **File metadata**: Name, extension, size, creation date, and EXIF data
3. **Directory context**: The `DirectoryProfiler` analyzes existing folder structures and naming patterns
4. **Pattern detection**: The `NamingPatternDetector` identifies naming conventions in the current directory

Based on these signals, the classifier suggests:
- Target folder for each file
- Confidence score for the suggestion
- Reasoning for the classification

### Using AI Classify

1. **Select files** in the file list
2. **Menu**: Search > AI Classify, or right-click > "AI Classify"
3. **Review suggestions**: The `AIClassifySheet` shows each file with its suggested destination folder and confidence score
4. **Accept or reject**: Choose which suggestions to apply
5. **Execute**: Confirmed moves are performed as standard file operations (with Undo support)

### Organization Recommendations

The `OrganizationAnalyzer` and `RecommendationEngine` provide proactive suggestions:

- The `PeriodicScanScheduler` periodically scans designated directories
- Recommendations appear in the `OrganizationSheet` / `RecommendationRow` views
- Each recommendation shows the file, suggested action, and reasoning

---

## Smart Tagging

Smart Tagging uses Natural Language Processing to automatically generate relevant tags for files based on their content.

### NLP Keyword Extraction

The `SmartTagger` extracts keywords using:

1. **Natural Language framework**: Apple's built-in NLP tools for tokenization, lemmatization, and named entity recognition
2. **TF-IDF analysis**: Term frequency-inverse document frequency to identify distinctive keywords
3. **Content extraction**: Text is extracted from documents using the `ContentExtractor`

### macOS Tag Integration

Generated tags are applied as native macOS Finder tags:

- Tags appear in the Finder sidebar and can be used for Finder searches
- Colors can be assigned to tags following macOS conventions (Red, Orange, Yellow, Green, Blue, Purple, Gray)
- Tags are stored in extended attributes, so they travel with the file

### Using Smart Tags

1. **Select files** in the file list
2. **Menu**: Search > Smart Tags, or right-click > "AI Smart Tags"
3. **Review generated tags**: The `SmartTagSheet` shows suggested tags for each file
4. **Edit tags**: Add, remove, or modify suggested tags before applying
5. **Apply**: Tags are written to the files as macOS native tags

---

## AI Rename

AI Rename intelligently suggests new filenames based on file content, replacing generic names like "IMG_0001.jpg" or "Document (3).pdf" with descriptive ones.

### Image Recognition (VLM)

For image files, the `AIRenameEngine` uses a Vision Language Model (VLM) to:

1. Analyze the image content (objects, scenes, text, faces)
2. Generate a descriptive caption
3. Format the caption into a clean filename

Example: `IMG_4523.jpg` might be renamed to `Golden_Gate_Bridge_Sunset_2024.jpg`

### Document Content Analysis

For documents, the engine:

1. Extracts text content using `ContentExtractor`
2. Identifies the document's topic, title, or subject
3. Generates a descriptive filename based on the content

Example: `Untitled.pdf` might be renamed to `Quarterly_Revenue_Report_Q4_2025.pdf`

### Using AI Rename

1. **Select files** in the file list
2. **Menu**: Search > AI Rename, or right-click > "AI Rename"
3. **Review suggestions**: The `AIRenameSheet` shows each file's current name and suggested new name side by side
4. **Edit**: Modify any suggestion before applying
5. **Apply**: Files are renamed using standard file operations (with Undo support)

---

## Duplicate Intelligence

The enhanced duplicate detection goes beyond simple hash comparison to find files that are visually similar, semantically related, or near-duplicates.

### Perceptual Hashing

For images, perceptual hashing (pHash) generates a fingerprint based on visual content rather than exact bytes:

- Two photos of the same scene at different resolutions produce similar hashes
- A JPEG and PNG of the same image produce similar hashes
- Minor edits (cropping, brightness adjustment) produce similar hashes
- Completely different images produce very different hashes

### Embedding Comparison

For documents, embedding vectors capture semantic meaning:

- Two documents about the same topic produce similar embeddings
- Different drafts of the same document produce similar embeddings
- The similarity threshold is configurable

### Multi-Signal Scoring

The `MultiSignalScorer` combines multiple similarity signals:

| Signal | Weight | Description |
|--------|--------|-------------|
| Byte hash | Highest | Exact content match (SHA-256) |
| Perceptual hash | High | Visual similarity for images |
| Embedding distance | Medium | Semantic similarity for documents |
| Filename similarity | Low | Name-based matching |
| Size proximity | Low | Files of similar size |

### Keep Best Advisor

The `KeepBestAdvisor` automatically recommends which copy to keep:

- Prefers higher quality (resolution, bit depth, less compression)
- Prefers organized locations (Photos Library > Downloads)
- Prefers descriptive filenames over generic ones
- Prefers more recent modifications
- Prefers complete files over truncated ones

---

## File Summarization

The `SummarizationEngine` provides concise summaries of file contents.

### Text Summarization

The `TextSummarizer` generates summaries for text-based files:

- Extracts key sentences using extractive summarization
- Supports documents, code files, emails, and notes
- Configurable summary length (short, medium, long)
- Results are cached by the `SummaryCache`

### Image Summarization

The `ImageSummarizer` describes image contents:

- Uses VLM to generate natural language descriptions
- Identifies objects, scenes, text, and actions in images
- Results appear in the `FileSummaryPanel`

### Batch Summarization

The `BatchSummarizeSheet` allows summarizing multiple files at once:

1. Select multiple files
2. Choose summary length
3. Process all files in batch
4. Review summaries in a list view

---

## Natural Language Commands

The `NaturalLanguageCommandMatcher` and `NLCommandParser` enable natural language input in the Command Palette:

1. Open Command Palette (`Cmd+Shift+P`)
2. Type a natural language command: "move all PDFs to Documents/Reports"
3. The `NLCommandParser` parses the intent and parameters
4. A preview sheet (`NLCommandPreviewSheet`) shows the interpreted command
5. Confirm to execute

Supported command types (`NLCommandTypes`):
- File operations: "copy", "move", "delete", "rename"
- Navigation: "go to", "open", "show"
- Search: "find", "search for"
- Organization: "sort", "group", "classify"

---

## AI Settings and Model Providers

AI model configuration is managed in **Settings > AI Models** (`AIModelProviderSettingsView`):

- **LLM Model**: Select the local LLM model used by the `LLMModelManager`
- **Embedding Model**: Choose the embedding model for semantic search
- **Processing Priority**: Set CPU/GPU allocation for AI tasks
- **Index Location**: Configure where vector indexes are stored
- **Auto-indexing**: Enable/disable automatic background indexing

The settings view allows configuring the `AIEngine` parameters without requiring any cloud API keys.

---

## Feature Tier

| Feature | Tier |
|---------|------|
| Semantic Search | Pro |
| AI Auto-Classify | Pro |
| Smart Tagging | Pro |
| AI Rename | Pro |
| Duplicate Intelligence | Pro |
| File Summarization | Pro |
| Natural Language Commands | Pro |
| Organization Recommendations | Pro |

All AI features require the Pro tier.

---

## Screenshots

### AI Settings

![AI Settings](images/ai-settings.png)

The AI Model Provider settings showing the model selection dropdown, processing priority slider, index location path, and auto-indexing toggle. The settings panel is part of the main Settings window with the AI tab selected.

---

## Technical Architecture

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

All components use Swift Concurrency (async/await, actors) for thread safety and run AI inference on Apple Neural Engine via CoreML for maximum performance and energy efficiency.
