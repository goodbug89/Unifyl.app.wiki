# Multi-Rename Tool

The Multi-Rename Tool is one of Unifyl's most powerful batch file management features. It lets you rename many files at once by stacking rename rules — from simple find-and-replace to numbering, templates and on-device AI suggestions — with a live preview of every result. Multi-Rename is a Pro feature.

**Open Multi-Rename:** Select files in any pane, then press **Ctrl+M** or **Cmd+Shift+R**, or choose **File ▸ Multi-Rename…** from the menu bar.

![Multi-Rename Tool](images/multi-rename.png)

---

## Table of Contents

- [Overview](#overview)
- [The Multi-Rename Interface](#the-multi-rename-interface)
- [Rule Types](#rule-types)
  - [Find & Replace](#find--replace)
  - [Regex Replace](#regex-replace)
  - [Add Prefix / Add Suffix](#add-prefix--add-suffix)
  - [Auto Number](#auto-number)
  - [Change Case](#change-case)
  - [Remove Characters](#remove-characters)
  - [Pattern](#pattern)
  - [AI Suggest](#ai-suggest)
- [Live Preview](#live-preview)
- [Applying the Rename](#applying-the-rename)
- [Undo After Rename](#undo-after-rename)
- [Related Rename Tools](#related-rename-tools)
  - [Regex Rename](#regex-rename)
  - [Batch Change Extension](#batch-change-extension)
  - [AI Rename](#ai-rename)
- [Advanced Tips](#advanced-tips)
- [Keyboard Shortcuts](#keyboard-shortcuts)

---

## Overview

The Multi-Rename Tool operates on the files you marked in the active pane. If nothing is marked, it uses the file under the cursor — never the whole folder. The tool provides a real-time preview of every rename before any change is made on disk.

Key capabilities:

- **Nine rule types** that can be stacked and reordered in a single operation
- **Real-time preview** showing original and new filenames side by side
- **Undo support** — the whole batch can be reversed with Cmd+Z
- **Per-file results** — after applying, every file that could not be renamed is listed with the reason
- **CJK/Unicode support** — Korean, Japanese, Chinese and emoji filenames are handled as the listing shows them

Rules work on the name **without its extension**. The extension is put back unchanged afterwards (folders have no extension, so the whole folder name is used).

---

## The Multi-Rename Interface

The Multi-Rename sheet has three parts:

### Left: Rules

A list of rules, applied from top to bottom. Each rule has a checkbox to switch it on or off.

- **+** adds a rule (a new rule starts as Find & Replace)
- **−** removes the selected rule
- Drag rules to change their order

Below the list, the editor for the selected rule: a **Type** menu to pick the rule type, and that type's fields.

### Right: Preview

A two-column list shows every file:

| Column | Description |
|--------|-------------|
| **Original** | Current filename |
| **Renamed** | Filename after all enabled rules; shown in the accent color when it differs |

The header shows how many items are selected.

### Footer: Action Buttons

- **Rename N Items** (Return) — Execute the rename; N is the number of names that change. Disabled when nothing changes
- **Cancel** (Esc) — Close without changes

---

## Rule Types

### Find & Replace

Replaces every occurrence of a text in the name.

| Field | Description |
|-------|-------------|
| **Find** | The text to find (case-sensitive) |
| **Replace** | The replacement text; leave empty to delete the found text |

**Examples:**

| Original | Find | Replace | Result |
|----------|------|---------|--------|
| `IMG_2024_vacation.jpg` | `IMG_` | `Photo_` | `Photo_2024_vacation.jpg` |
| `report-draft-final-draft.pdf` | `-draft` | (empty) | `report-final.pdf` |

**Tips:**
- Use this rule to clean up common prefixes like `IMG_`, `DSC_`, `Screenshot `
- Works with Unicode characters including Korean (e.g. find " - 사본" and replace with nothing to remove copy suffixes)

---

### Regex Replace

Pattern-based renaming with regular expressions (ICU syntax, via `NSRegularExpression`). Every match is replaced.

| Field | Description | Default |
|-------|-------------|---------|
| **Pattern** | Regular expression to match | (empty) |
| **Replace** | Replacement, with capture group references `$1`, `$2`… | (empty) |
| **Case sensitive** | Match case exactly | Off |

**Capture Group References:**

| Syntax | Meaning |
|--------|---------|
| `$0` | Entire match |
| `$1`, `$2`, ... | Numbered capture groups |

**Examples:**

| Original | Pattern | Replace | Result |
|----------|---------|---------|--------|
| `photo_2024_03_15.jpg` | `(\d{4})_(\d{2})_(\d{2})` | `$1-$2-$3` | `photo_2024-03-15.jpg` |
| `IMG2847.CR2` | `^IMG(\d+)` | `RAW_$1` | `RAW_2847.CR2` |
| `ep01_s02_720p.mkv` | `ep(\d+)_s(\d+)` | `S$2E$1` | `S02E01_720p.mkv` |

An invalid pattern leaves names unchanged in the preview.

**Regex quick reference:**

| Pattern | Matches |
|---------|---------|
| `.` | Any single character |
| `\d` | Any digit (0-9) |
| `\w` | Word character (letter, digit, underscore) |
| `\s` | Whitespace |
| `+` | One or more of preceding |
| `*` | Zero or more of preceding |
| `?` | Zero or one of preceding |
| `[abc]` | Any of a, b, or c |
| `[^abc]` | Not a, b, or c |
| `^` | Start of name |
| `$` | End of name |
| `(...)` | Capture group |
| `(?:...)` | Non-capturing group |

---

### Add Prefix / Add Suffix

Adds fixed text before (**Prefix**) or after (**Suffix**) the name. The suffix goes before the extension: `photo.jpg` + suffix `_edited` → `photo_edited.jpg`.

---

### Auto Number

Adds a sequential number to each name, in the order the files appear in the list.

| Field | Description | Default |
|-------|-------------|---------|
| **Start** | First number in the sequence | `1` |
| **Step** | Increment between numbers | `1` |
| **Pad** | Minimum number of digits (zero-padded) | `2` |
| **Position** | Prefix or Suffix | Suffix |

The number is added directly, with no separator — combine with **Add Prefix** / **Add Suffix** (or use **Pattern**) if you want one.

**Padding examples:**

| Start | Step | Pad | Sequence |
|-------|------|-----|----------|
| 1 | 1 | 1 | 1, 2, 3, ... 10, 11 |
| 1 | 1 | 3 | 001, 002, 003, ... 010, 011 |
| 100 | 10 | 4 | 0100, 0110, 0120 |
| 1 | 2 | 2 | 01, 03, 05, 07 |

**Position examples:**

| Original | Position | Pad | Result |
|----------|----------|-----|--------|
| `photo.jpg` | Prefix | 3 | `001photo.jpg` |
| `photo.jpg` | Suffix | 3 | `photo001.jpg` |

**Sort order matters:** Files are numbered in the order they appear in the file list. Sort your files by name, date, or size before opening Multi-Rename to control the numbering order.

---

### Change Case

Changes the letter casing of the name. The extension keeps its case.

| Mode | Example Input | Example Output |
|------|--------------|----------------|
| **UPPERCASE** | `my document.pdf` | `MY DOCUMENT.pdf` |
| **lowercase** | `My Document.pdf` | `my document.pdf` |
| **Title Case** | `my important document.pdf` | `My Important Document.pdf` |
| **camelCase** | `my important document.pdf` | `myImportantDocument.pdf` |
| **snake_case** | `My Important Document.pdf` | `my_important_document.pdf` |

---

### Remove Characters

Deletes characters from the name.

| Field | Description |
|-------|-------------|
| **Characters** | Every character typed here is removed wherever it appears |
| **From start** | Number of characters to cut from the beginning |
| **From end** | Number of characters to cut from the end (before the extension) |

Example: `IMG_0042 (1).jpg` with Characters `()` and From end `0` → `IMG_0042 1.jpg`.

---

### Pattern

Builds the name from a template with tokens:

| Token | Replaced with |
|-------|---------------|
| `[N]` | The name as produced by the rules above this one |
| `[E]` | The extension |
| `[C]` | A counter |
| `[D]` | Today's date as `yyyyMMdd` |

| Field | Description | Default |
|-------|-------------|---------|
| **Pattern** | The template | `[N][C].[E]` |
| **Counter start** | First counter value | `1` |
| **Pad digits** | Zero-padding of the counter | `3` |

The file keeps its original extension, so a trailing `.[E]` in the template simply marks where it goes.

**Examples:**

| Original | Pattern | Result |
|----------|---------|--------|
| `DSC_8847.jpg` | `Vacation_[C].[E]` | `Vacation_001.jpg` |
| `notes.txt` | `[D]_[N].[E]` | `20260930_notes.txt` (on 30 Sep 2026) |

---

### AI Suggest

Replaces the name with a suggestion from Unifyl's on-device analysis. After adding this rule, click **Generate AI Names** at the top of the sheet; the preview then shows the suggestions.

**How it works:**

1. For **images** (JPEG, PNG, HEIC/HEIF, TIFF, BMP, GIF, WebP): Apple's Vision framework classifies the image, and up to three top labels become the name (e.g. `beach-sky-ocean`). If Vision finds no labels, a name from the EXIF date taken and GPS coordinates is used when the image has them
2. For **text files** (under 64 KB): Apple's NaturalLanguage framework picks up to three nouns from the first 4 KB of text (e.g. `invoice-payment-total`)
3. Otherwise the current name is tidied up (separators collapsed, casing fixed), or the file's modification date is appended

Files for which nothing is suggested keep their name.

**Privacy:** All analysis uses Apple frameworks running locally on your Mac. No files or file contents are transmitted to any server.

---

## Live Preview

The preview updates in real time as you change any rule. This is the core safety feature of Multi-Rename: nothing touches the disk until you click **Rename N Items**.

Names that change are shown in the accent color. Unchanged names are shown normally and are skipped when applying.

---

## Applying the Rename

Once you are satisfied with the preview:

1. Click **Rename N Items** or press **Return**
2. The files are renamed one by one

There is no extra confirmation step and no rollback: files that could be renamed are renamed even if others fail. The sheet then switches to a result view:

- **Renamed N file(s)** — the files that now carry their new names
- **N failed** — each failed file with its reason:
  - *Invalid name* (for example an empty name, or one containing `/`)
  - *Another file in this batch gets the same name*
  - *A file with the new name already exists*
  - *File could not be renamed*

Click **Close** to finish.

---

## Undo After Rename

Every Multi-Rename batch is recorded in Unifyl's undo history. To reverse it:

- Press **Cmd+Z** (**Edit ▸ Undo File Operation**), or
- Open **Edit ▸ Undo History…** and pick the entry

Undo restores the original filenames of the files that were renamed. The history keeps many operations (earlier batches can be undone in turn) and is cleared when you quit Unifyl.

**Undo limitations:**
- If a file has been moved, deleted, or renamed again after the batch, undo may partially fail

---

## Related Rename Tools

These separate tools share the same rename engine and undo support. All are Pro features.

### Regex Rename

**File ▸ Regex Rename…** opens a single-pattern regex tool with a highlighted live preview.

- **Pattern (Regex)** and **Replacement** (`$1`, `$2`…), plus **Case Insensitive** and **Replace All** toggles
- Applies to the name without its extension
- **Presets:** Remove Spaces, Date Prefix (today's date), Sequential Numbering, CamelCase to snake_case, snake_case to CamelCase, Lowercase All, Uppercase All, Remove (Parentheses)
- The footer counts files that will be renamed and conflicts; conflicting files are skipped when you click **Apply**

### Batch Change Extension

**File ▸ Batch Change Extension…** gives every selected file a new extension.

| Field | Description |
|-------|-------------|
| **New extension** | The target extension (a leading dot is ignored) |

| Setting | Original | Result |
|---------|----------|--------|
| New ext: `txt` | `data.csv` | `data.txt` |
| New ext: `jpg` | `photo.jpeg` | `photo.jpg` |

Folders are left out. **Warning:** changing an extension does not convert the file. A `.png` renamed to `.jpg` is still a PNG file inside.

### AI Rename

**Search ▸ AI Rename…** analyses the selected files and offers name suggestions per file in a **Suggested Name** menu (or **(keep original)**). **Analyse Files** starts the analysis (it runs automatically for five files or fewer), **Select All Suggestions** picks the first suggestion for every file, and **Rename** applies. Suggestions come from text content, name clean-up and the modification date, as in [AI Suggest](#ai-suggest) for non-image files.

---

## Advanced Tips

### Stacking rules

Rules run top to bottom, and each one sees the result of the previous one. For example: **Find & Replace** `IMG_` → (empty), then **Change Case** lowercase, then **Auto Number** as a suffix. Untick a rule to see the preview without it.

### Using Multi-Rename with Smart Folders

Smart Folders collect files from multiple directories. You can apply Multi-Rename to a Smart Folder's contents — every file is renamed in its original location.

### Handling large batches

The preview list loads rows lazily, so large selections stay responsive. AI Suggest analyses files one after another when you click **Generate AI Names**, which can take a while for many images.

### Name safety

Names are checked before renaming: an empty name, `.`/`..`, a name containing `/`, or one too long for the file system is refused for that file and reported in the result view. Case-only renames (`photo.JPG` → `photo.jpg`) work.

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| **Ctrl+M** / **Cmd+Shift+R** | Open Multi-Rename (from file list) |
| **Return** | Rename (apply) |
| **Esc** | Cancel and close |
| **Cmd+Z** | Undo last rename (after applying) |
| **Tab** | Move between fields |

---

*See also: [Settings > Keyboard Shortcuts](Settings#keyboard-shortcuts) for customizing Multi-Rename shortcuts, [AI Features](AI-Features) for the other AI tools.*
