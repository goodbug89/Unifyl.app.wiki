# Tags

Unifyl reads and writes macOS native Finder tags. Tags show in the file list, can be set from the keyboard or the Command Palette, can be searched in Advanced Search, and can be generated from file content by the AI tagging tools.

---

## Table of Contents

- [Overview](#overview)
- [macOS Native Tags](#macos-native-tags)
- [Viewing Tags in the File List](#viewing-tags-in-the-file-list)
  - [Color Dot Display](#color-dot-display)
  - [Tag Column](#tag-column)
  - [Get Info](#get-info)
- [Assigning Tags](#assigning-tags)
  - [Keyboard Shortcut](#keyboard-shortcut)
  - [Command Palette](#command-palette)
  - [Named Tags](#named-tags)
- [Removing Tags](#removing-tags)
- [Searching by Tag](#searching-by-tag)
  - [Advanced Search Tag Criterion](#advanced-search-tag-criterion)
  - [Combining Tag Search with Other Criteria](#combining-tag-search-with-other-criteria)
- [Smart Folder Integration](#smart-folder-integration)
- [AI Smart Tagging](#ai-smart-tagging)
  - [How AI Tagging Works](#how-ai-tagging-works)
  - [Reviewing and Applying Tags](#reviewing-and-applying-tags)
  - [AI Category Tags](#ai-category-tags)
- [Tag Sync and Compatibility](#tag-sync-and-compatibility)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Tips and Best Practices](#tips-and-best-practices)

---

## Overview

Tags in macOS are extended attributes (xattrs) stored directly in the filesystem. This means:

- Tags persist when files are moved within the same volume
- Tags are visible in Finder and any macOS application that supports them
- Tags survive across Unifyl sessions — they are not stored in a separate database
- Tags sync via iCloud Drive (if the file is in an iCloud-synced directory)

Unifyl reads and writes tags through the standard macOS tag API (the same `com.apple.metadata:_kMDItemUserTags` attribute Finder uses), so Finder and Unifyl always see the same tags.

Tags can only be written to real local files. Items inside an archive or on a remote connection are refused with an explanation instead of appearing to be tagged.

---

## macOS Native Tags

Unifyl's color-tag commands use the seven standard Finder color tag names:

| Color | Tag name |
|-------|----------|
| Red | `Red` |
| Orange | `Orange` |
| Yellow | `Yellow` |
| Green | `Green` |
| Blue | `Blue` |
| Purple | `Purple` |
| Gray | `Gray` |

Any other tag name (for example "Invoice" or a tag created in Finder) is a **named tag**. Unifyl shows named tags as text in the Tags column and in Get Info, but draws no color dot for them.

---

## Viewing Tags in the File List

### Color Dot Display

A small colored dot appears at the right end of the Name cell for each of the seven color tags on the file (up to seven dots). Named tags do not get a dot.

**Example:**

```
📁 Documents
📄 report.pdf                    🔴 🔵    ← Red + Blue tags
📄 notes.txt                     🟢       ← Green tag
📄 readme.md                              ← No tags
```

Dots appear in list view. The grid view does not show tags.

### Tag Column

Turn on a dedicated **Tags** column to see every tag name, including named tags:

1. Right-click the column header bar
2. Check **Tags**

The same toggle is in **Settings ▸ General ▸ File List Columns**. The column is off by default and shows comma-separated tag names.

**Example with Tags column:**

```
Name              │ Size    │ Tags
──────────────────┼─────────┼──────────────────────
report.pdf        │ 2.4 MB  │ Red, Project Alpha
notes.txt         │ 12 KB   │ Green, Meeting Notes
readme.md         │ 3 KB    │
```

The Tags column is display-only; it cannot be used to sort.

### Get Info

The Get Info window (**Cmd+I**) lists the file's tags in a **Tags** row when the file has any. The row is read-only.

---

## Assigning Tags

### Keyboard Shortcut

Unifyl provides keyboard shortcuts for the seven color tags:

| Shortcut | Tag |
|----------|-----|
| **Ctrl+1** | Red |
| **Ctrl+2** | Orange |
| **Ctrl+3** | Yellow |
| **Ctrl+4** | Green |
| **Ctrl+5** | Blue |
| **Ctrl+6** | Purple |
| **Ctrl+7** | Gray |
| **Ctrl+0** | Clear all tags |

These shortcuts act on the file under the cursor. They **set** the tag rather than toggle it: pressing Ctrl+1 replaces whatever tags the file had with the single tag Red. A short toast confirms the change.

Each of these shortcuts can be reassigned in **Settings ▸ Keyboard Shortcuts** (rows "Tag: Red" … "Tag: Gray" and "Clear Tags" in the Selection group).

### Command Palette

The same actions are in the Command Palette (`Cmd+Shift+P`): **Tag Red**, **Tag Orange**, **Tag Yellow**, **Tag Green**, **Tag Blue**, **Tag Purple**, **Tag Gray** and **Clear Tags**.

### Named Tags

Unifyl has no free-text tag editor in the file list. Named tags are added through **AI Smart Tagging** (Pro), where you can type your own tags next to the generated ones — see [Reviewing and Applying Tags](#reviewing-and-applying-tags). Tags created in Finder are read and displayed normally.

---

## Removing Tags

| Method | Action |
|--------|--------|
| **Keyboard** | Ctrl+0 clears all tags from the file under the cursor |
| **Command Palette** | **Clear Tags** |
| **AI Smart Tagging** | Remove a tag chip with its ✕, then **Apply to Files** |

---

## Searching by Tag

### Advanced Search Tag Criterion

The Advanced Search window (**Search ▸ Advanced Search…**, **Cmd+Shift+F**) includes a **Tag** criterion.

**Adding a tag criterion:**

1. Open Advanced Search
2. Click **Add Condition**
3. Choose **Tag** in the field menu
4. Click one of the seven color buttons (Red, Orange, Yellow, Green, Blue, Purple, Gray)

A file matches when it carries that color tag (case-insensitive). With no color picked, the criterion matches any file that has at least one tag. Named tags cannot be picked here.

Entries inside archives never match a Tag condition.

### Combining Tag Search with Other Criteria

Every condition in Advanced Search must match (AND). There is no OR between conditions.

**Example: Find large red-tagged files**
```
Tag: Red
AND Size > 100 MB
AND Modified Date within last 30 days
```

A search can be kept for reuse with **Saved ▸ Save Current Search…**.

---

## Smart Folder Integration

Smart Folders in Unifyl are a cart of files collected from anywhere. To collect tagged files:

1. Open Advanced Search (Cmd+Shift+F)
2. Add a Tag condition (e.g. Red) and any other conditions
3. Run the search and select results
4. Click **Add to Smart Folder**

The selected results are added to the Smart Folder cart, which then opens. The cart holds the files you added; it does not re-run the search, so files tagged later are not added automatically.

Smart Folder contents are displayed in the same file list as regular directories, with sorting, selection and file operations.

---

## AI Smart Tagging

**Search ▸ AI Smart Tagging…** (Pro) suggests tags for the files you marked, or the file under the cursor.

### How AI Tagging Works

1. The sheet starts analysing as soon as it opens
2. For text files (under 256 KB), the file name and the first 2 KB of text are read; Apple's on-device NaturalLanguage framework picks out names of people, organizations and places plus frequent nouns
3. Source-code files also get a language tag (Swift, Python, JavaScript, …)
4. Files without readable text (images, most binary documents, text files of 256 KB or more) get no suggestions

All processing runs locally on your Mac — no data is sent to any server.

### Reviewing and Applying Tags

AI tags are never applied automatically. The **Smart Tags** sheet lists each file with its suggested tags:

- Click a file to edit its tags on the right
- Click the ✕ on a tag chip to drop it
- Type in **Add tag…** and press Return (or click **Add**) to add your own named tag
- Click **Apply to Files** to write the tags

**Apply to Files** writes exactly the tags shown for each file, **replacing** any tags the file already had. If a volume does not accept tags, the sheet stays open and reports how many files could not be tagged.

### AI Category Tags

**Search ▸ AI Category Tags…** (Pro) runs the same analysis and adds a file category. Click **Start Analysis**, review the results (files above 60% confidence are pre-selected), then **Apply Tags**. As with Smart Tagging, applying replaces the file's existing tags with the suggested ones.

---

## Tag Sync and Compatibility

### iCloud Drive

Tags on files stored in iCloud Drive sync automatically across your devices, because they are ordinary Finder tags.

### Finder Compatibility

Tags assigned in Unifyl are Finder tags:
- Finder sees all tags assigned by Unifyl
- Unifyl sees all tags assigned by Finder
- Spotlight indexes them like any other Finder tag

### Volume Compatibility

Some volumes (for example exFAT drives and many SMB shares) do not accept tags. When a tag write fails, Unifyl reports it ("Tag failed: …" for the shortcuts, or a count of files that could not be tagged in the AI sheets) instead of showing success.

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| **Ctrl+1** | Set Red tag |
| **Ctrl+2** | Set Orange tag |
| **Ctrl+3** | Set Yellow tag |
| **Ctrl+4** | Set Green tag |
| **Ctrl+5** | Set Blue tag |
| **Ctrl+6** | Set Purple tag |
| **Ctrl+7** | Set Gray tag |
| **Ctrl+0** | Clear all tags |
| **Cmd+Shift+F** | Advanced Search |

These can be reassigned in **Settings ▸ Keyboard Shortcuts**.

---

## Tips and Best Practices

### Use tags for cross-folder organization
Tags let you create groupings that span multiple directories. Tag related files in different locations, then find them together with an Advanced Search Tag condition.

### Establish a tagging convention
Color tags work well for priority/status (Red=Urgent, Yellow=In Progress, Green=Complete); they are the ones Unifyl can set from the keyboard and search for.

### Keep Finder for heavy named-tag work
For editing many named tags by hand, Finder's tag editor complements Unifyl; Unifyl shows the result in its Tags column.

### AI suggestions save time
Use AI Smart Tagging on a batch of untagged text documents to get a first set of topic tags, then trim them before applying.

---

*See also: [Search and Filter](Search-and-Filter) for Advanced Search, [Smart Folders](Smart-Folders) for the Smart Folder cart, [Command Palette](Command-Palette) for tag commands, [Keyboard Shortcuts](Keyboard-Shortcuts) for reassigning the tag keys, [AI Features](AI-Features) for the other AI tools.*
