# AI Features

Unifyl's AI features run on your Mac using Apple's built-in NaturalLanguage and Vision frameworks. They need no account and no API key, and they do not send file contents to any AI service. All AI features are part of Pro.

---

> **New in 2.0:** [Auto-pilot](Auto-Pilot) uses the classifier below to propose a folder for every new download — nothing moves until you approve it.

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
   - [Image Recognition](#image-recognition)
   - [Document Content Analysis](#document-content-analysis)
   - [Using AI Rename](#using-ai-rename)
6. [Duplicate Intelligence](#duplicate-intelligence)
   - [Find Duplicate Files](#find-duplicate-files)
   - [Enhanced Duplicate Scan](#enhanced-duplicate-scan)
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

| Principle | Implementation |
|-----------|---------------|
| **Local-first** | Text analysis uses Apple's NaturalLanguage framework; image analysis uses Apple's Vision framework. Both run on your Mac |
| **No cloud AI** | No file content is sent to OpenAI, Google, Apple Intelligence or any other AI service, and there is no setting that turns one on |
| **No model downloads** | Nothing is downloaded before the AI features work; they use frameworks that ship with macOS |
| **Your data stays yours** | The search index and cached summaries are stored in a local SQLite database |

Photo locations stay on the Mac too: **AI Summarize** shows a GPS-tagged photo's coordinates as written in its EXIF. (Before 2.0 it looked the place name up through Apple's geocoding service, which sent the coordinates to Apple.)

The AI engine is built in the `UnifylAI` package, which contains:
- `AIEngine` -- central coordinator
- `EmbeddingEngine` / `EmbeddingProvider` -- local text embedding
- `VectorStore` / `VectorIndex` -- SQLite-backed vector database
- `SemanticSearchEngine` -- semantic search front end
- `AIClassifier` -- file classification and topic tags
- `AIRenameEngine` -- file name suggestions
- `SmartTagger` -- NLP keyword extraction
- `DuplicateDetector` -- multi-signal duplicate detection
- `ContentExtractor` -- text extraction from various file formats
- `SummarizationEngine` -- text and image summaries

---

## Semantic Search

Semantic search finds files in folders you have indexed by what they contain, not only by exact filename. Its results combine meaning-based matching with keyword matching.

### How Semantic Search Works

1. **Content extraction**: `ContentExtractor` reads text from plain-text and source-code files, PDFs and Office documents (Word, Excel, PowerPoint, RTF, OpenDocument). Images and other files are indexed by their file name
2. **Embedding generation**: `EmbeddingEngine` turns the file name plus the start of its text into a 300-dimension vector by averaging Apple's built-in English word vectors (`NLEmbedding`)
3. **Vector storage**: Vectors, keywords and a short preview are stored in a local SQLite database (`~/Library/Application Support/Unifyl/ai_index.sqlite`)
4. **Similarity search**: Your query is embedded the same way and compared with stored vectors by cosine similarity
5. **Result ranking**: Scores are blended with keyword, recency and name matches (see [Search Blending](#search-blending))

Because the word vectors are English, the meaning-based part works for English words. Queries in other languages, such as Korean, are matched through the keyword part.

### Using Semantic Search

1. **Open Semantic Search**: **Search ▸ AI Semantic Search…** (`Option+Cmd+S`), or `Cmd+Shift+P` > "AI Semantic Search"
2. **First use**: If nothing has been indexed yet, an **Enable AI Semantic Search** card offers **Index Home Folder**, **Choose Folder…** or **Skip for now**
3. **Enter a query** on the **Semantic** tab: type what you are looking for and press Return (typing two or more characters also searches)
4. **Review results**: Files are listed with a relevance score
5. **Open**: Double-click a result to open it. Right-click for **Show in Panel**, **Open** and **Reveal in Finder**

### Search Blending

`SearchBlender` combines four signals into one ranking:

| Signal | Weight |
|--------|--------|
| Semantic similarity (vectors) | 60% |
| Keyword match in name, keywords and preview | 25% |
| Recency | 10% |
| Name match | 5% |

Results below a minimum score are dropped, and at most 30 are shown. Spotlight is not used.

### Indexing

Indexing is started by you, from the **Index** tab of the AI Search window:

- **Index Active Panel** indexes the folder shown in the active pane (including subfolders); **Choose Directory…** picks another folder
- Files are processed four at a time, with a progress bar and a **Stop** button; files already indexed are kept when you stop
- Indexing is incremental: a file whose content has not changed since it was last indexed is skipped
- Hidden files, package contents and files larger than 50 MB are skipped
- **Clear Index** deletes all stored vectors (after confirmation)

There is no automatic background indexing. If the index cannot be saved to its normal location, the Index tab shows a warning that it is using temporary storage.

---

## AI Auto-Classify

AI Auto-Classify looks at the files you marked (or the file under the cursor), assigns each a category and suggests topic tags for it.

### How Classification Works

`AIClassifier` uses:

1. **File extension**: gives the base category (document, image, code, and so on)
2. **File content**: for files under 256 KB, the file name and the first 2 KB of text are analysed with Apple's NaturalLanguage framework — names of people, organizations and places plus frequent nouns become up to five topic tags
3. **Code files**: get a language tag (Swift, Python, JavaScript, …)

Each result shows the category, the suggested tags and a confidence (80% for files with readable text, 50% otherwise).

### Using AI Classify

1. **Select files** in the file list
2. **Menu**: **Search ▸ AI Auto-Classify…**
3. Click **Start Analysis**; results appear file by file
4. **Choose**: files above 60% confidence are pre-selected; use **Select All** / **Deselect All** or the checkboxes
5. **Apply Tags** writes the suggested tags to the selected files as macOS Finder tags, replacing their existing tags

The **Classify** tab of the AI Search window offers the same analysis (**Classify Selected**, then **Apply Tags** per file).

AI Auto-Classify does not move files. For folder restructuring, see Organization Recommendations below.

### Organization Recommendations

**Search ▸ AI Organize…** analyses the folder shown in the active pane and lists suggestions, most important first:

- Group a crowded flat folder into subfolders by file type
- Move misplaced files to a better folder
- Standardize names that don't follow the folder's dominant naming pattern
- Remove empty subfolders, merge folders with overlapping content, flatten deep nesting

Each suggestion shows its proposed actions with **Apply** and **Dismiss**; **Apply All** and **Re-analyze** act on the whole list. Applying creates the listed folders and moves or renames the listed files, and is recorded for Undo. Suggestions without concrete actions (empty folders, merging, deep nesting) are advice only. The analysis runs when you open the sheet; there is no periodic background scan.

---

## Smart Tagging

Smart Tagging generates tags from file contents and writes them as macOS Finder tags.

### NLP Keyword Extraction

Tags come from the same analysis as AI Auto-Classify:

1. **Natural Language framework**: Apple's tagger finds names of people, organizations and places, then frequent nouns, in the file name and the first 2 KB of text
2. **Code files**: a language tag is added
3. Files without readable text (images, most binary documents, text files of 256 KB or more) get no suggestions

### macOS Tag Integration

Generated tags are applied as native macOS Finder tags:

- Tags appear in Finder and can be used for Finder and Spotlight searches
- Tags are stored in extended attributes, so they travel with the file
- Generated tags are named tags; they carry no color

### Using Smart Tags

1. **Select files** in the file list
2. **Menu**: **Search ▸ AI Smart Tagging…**
3. **Review generated tags**: the **Smart Tags** sheet analyses the files as soon as it opens and lists each file with its tags
4. **Edit tags**: click a file, remove a tag with its ✕, or type in **Add tag…** to add your own
5. **Apply to Files** writes the tags shown for each file, replacing the tags it had before

See [Tags](Tags) for more on how Unifyl shows and searches tags.

---

## AI Rename

AI Rename suggests new filenames based on file content or metadata, to replace generic names like "IMG_0001.jpg" or "Document (3).pdf". It is available in two places:

- The **AI Suggest** rule in [Multi-Rename](Multi-Rename#ai-suggest), which also recognizes images
- **Search ▸ AI Rename…**, a sheet that suggests names from text content, name clean-up and dates

### Image Recognition

In Multi-Rename's AI Suggest rule, images (JPEG, PNG, HEIC/HEIF, TIFF, BMP, GIF, WebP) are classified with Apple's Vision framework (`VNClassifyImageRequest`). Up to three of the most confident labels become the name:

Example: `IMG_4523.jpg` → `outdoor-sky-bridge.jpg`

If Vision finds no labels, a name is built from the EXIF date taken and GPS coordinates when the photo has them (e.g. `2024-05-01_37.77--122.42.jpg`). There is no caption-generating language model.

### Document Content Analysis

For text files under 64 KB, the engine:

1. Reads the first 4 KB of text
2. Picks up to three nouns with Apple's NaturalLanguage framework
3. Joins them into a name, keeping the extension

Example: `notes.txt` → `invoice-payment-total.txt`

It also offers a cleaned-up version of the current name (separators collapsed, all-lowercase or all-uppercase names title-cased) and a version with the file's modification date appended.

### Using AI Rename

1. **Select files** in the file list (folders are skipped)
2. **Menu**: **Search ▸ AI Rename…**
3. Click **Analyse Files** (analysis starts by itself for five files or fewer)
4. **Review suggestions**: each file shows its **Current Name** and a **Suggested Name** menu with the suggestions and **(keep original)**
5. **Select All Suggestions** picks the first suggestion for every file
6. **Rename** applies the chosen names as one batch, which **Cmd+Z** can undo

---

## Duplicate Intelligence

Two tools find duplicates beyond simple byte comparison. Both compare only files of **exactly the same size**, and neither follows hidden files.

### Find Duplicate Files

**Search ▸ Find Duplicate Files…** scans the active folder and groups files as:

| Group | Meaning |
|-------|---------|
| **Exact** | Identical SHA-256 |
| **Visual** | Images whose 64-bit perceptual hash (dHash) differs by 4 bits or less |
| **Content** | Text with very similar embeddings (0.97 or higher) |
| **Near** | Text with similar embeddings (0.90–0.97) |

Mark files and **Delete Selected**, or use **Keep Newest, Delete Others**; removed files go to the Trash.

### Enhanced Duplicate Scan

**Search ▸ Enhanced Duplicate Scan…** scores every same-size pair in the active folder (see [Multi-Signal Scoring](#multi-signal-scoring)) and groups pairs into clusters:

- **Filter** by **Exact Hash**, **Visual**, **Content** or **Mixed**
- **Min Confidence** slider (50–100%)
- **Keep Best** on a cluster keeps the recommended file and moves the others to the Trash; **Apply All "Keep Best"** does this for every cluster

### Multi-Signal Scoring

The `MultiSignalScorer` combines these signals:

| Signal | Weight | Description |
|--------|--------|-------------|
| Byte hash | 35% | Exact content match (SHA-256) |
| Embedding similarity | 30% | Cosine similarity of the two files' vectors — only when both are in the semantic index |
| Perceptual hash | 25% | Images only: dHash distance, or Vision feature-print distance if the hash can't be computed |
| Metadata | 10% | File size, name similarity and date proximity |

Signals that don't apply are left out of the calculation, so two byte-identical files still score 100%. Pairs need at least 70% combined confidence to form a cluster.

### Keep Best Advisor

The `KeepBestAdvisor` recommends which copy to keep by scoring each file on:

- Higher image resolution
- Larger file size
- Metadata: Finder tags and EXIF data present
- More recent modification
- Shorter path (less deeply nested)

---

## File Summarization

The `SummarizationEngine` produces short summaries of file contents. Summaries are cached in the local index database and reused until the file's content changes.

### Text Summarization

For text and source-code files, PDFs and Office documents, the summary is the **first sentences** of the file's text (taken from its first 3,000 characters) — 1, 2 or 3 sentences as you choose. No language model is involved.

### Image Summarization

For images, a one-line description is composed from Vision classification labels (up to three), the coordinates of GPS-tagged photos and the EXIF date taken — e.g. "Image showing beach, sky, ocean; 38.7223°N, 9.1393°W; taken on 2024:05:01 14:22:10." The description is in the app's language; the Vision labels themselves are English.

### Batch Summarization

**Search ▸ AI Summarize…** opens **Batch Summarize** for the folder shown in the active pane:

1. Choose **Include subfolders** and **Sentences per summary** (1–3)
2. Click **Start** (**Stop** to cancel); progress shows done, succeeded and failed counts
3. Review the results table (File, Summary, Status)
4. **Export Report…** saves the summaries as a Markdown file

---

## Natural Language Commands

**Search ▸ AI Natural Language Command…** (also in the Command Palette as "AI Natural Language Command") opens the **Natural Language Command Preview** sheet. The parser behind it recognizes move, copy, delete, rename, find, tag, compress and extract intents from English and Korean keywords, and the sheet can list the target files and **Execute** them (deletions go to the Trash and can be undone).

In 1.8.0, however, the sheet has no field for typing a command: it opens with an empty input and stays at "Analyzing command…", with **Execute** disabled. Natural language commands therefore cannot be used in this version. The Command Palette does not interpret natural language either.

---

## AI Settings and Model Providers

**Settings ▸ AI** (titled **AI Model Provider**) lists five capabilities, each with a provider menu:

| Capability | Description |
|------------|-------------|
| **Embedding** | Generate vector embeddings of file contents |
| **Classification** | Auto-classify file types and categories |
| **Renaming** | Suggest names based on file contents |
| **Summarization** | Generate file content summaries |
| **Imagedescription** | Generate image content descriptions |

Each menu offers **Built-in (CoreML)** plus any installed AI plugin that declares that capability. The choice is saved, but in 1.8.0 every AI feature uses the built-in engine regardless of it.

**Test Selected Model** runs the built-in embedding on a sample text and reports the result (e.g. "Model responded — 300-dimension embedding.").

There are no fields for API keys, model downloads, processing priority, index location or background indexing.

---

## Feature Tier

| Feature | Tier |
|---------|------|
| Semantic Search | Pro |
| AI Auto-Classify | Pro |
| Smart Tagging | Pro |
| AI Rename | Pro |
| Find Duplicate Files / Enhanced Duplicate Scan | Pro |
| File Summarization | Pro |
| Natural Language Commands | Pro |
| Organization Recommendations | Pro |

All AI features require the Pro tier. On the free tier, their menu items open the upgrade sheet.

---

## Screenshots

### AI Settings

![AI Settings](images/ai-settings.png)

The AI Model Provider settings: one provider menu per capability (all set to **Built-in (CoreML)**) and the **Test Selected Model** button. The settings panel is part of the main Settings window with the AI tab selected.

---

## Technical Architecture

```
UnifylAI Package
├── AIEngine                        — Central coordinator
├── Embedding
│   ├── EmbeddingEngine            — Averaged NLEmbedding English word vectors (300-d)
│   ├── EmbeddingProvider          — Protocol for embedding backends
│   ├── VectorStore                — Cached vectors and similarity search
│   └── VectorIndex                — SQLite storage for vectors, keywords and summaries
├── Search
│   ├── SemanticSearchEngine       — Semantic search front end
│   └── SearchBlender              — Semantic / keyword / recency / name blending
├── Classification
│   ├── AIClassifier               — Category and topic tags
│   ├── DirectoryProfiler          — Directory analysis
│   └── NamingPatternDetector      — Naming pattern recognition
├── Rename
│   └── AIRenameEngine             — Vision labels, NLP keywords, name clean-up
├── Tagging
│   └── SmartTagger                — NLP keyword extraction
├── Duplicates
│   ├── DuplicateDetector          — Exact / visual / content / near groups
│   ├── DuplicateClusterer         — Group related files
│   ├── MultiSignalScorer          — Combined similarity scoring
│   ├── KeepBestAdvisor            — Which copy to keep
│   └── SpaceSavingsCalculator     — Savings estimation
├── Summarization
│   ├── SummarizationEngine        — Coordinator and cache
│   ├── TextSummarizer             — Lead-sentence summaries
│   ├── ImageSummarizer            — Vision labels + EXIF caption
│   ├── SummaryCache               — Result caching
│   └── LLMModelManager            — Picks the text summarizer
├── Organization
│   ├── OrganizationAnalyzer       — Folder analysis
│   ├── RecommendationEngine       — Suggestion generation
│   └── PeriodicScanScheduler      — (not used by the app in 1.8.0)
├── NL Commands
│   ├── NLCommandParser            — Natural language parsing
│   ├── NLCommandTypes             — Command type definitions
│   └── NaturalLanguageCommandMatcher — Intent matching
├── ContentExtractor               — Text extraction from files
└── FileIndexer                    — Folder indexing
```

All components use Swift Concurrency (async/await, actors) for thread safety. Analysis runs through Apple's NaturalLanguage and Vision frameworks; no Core ML model is bundled with the app.
