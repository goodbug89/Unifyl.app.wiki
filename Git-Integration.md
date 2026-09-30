# Git Integration

Unifyl provides a built-in Git integration that brings essential version control operations directly into your file manager workflow. No need to switch to a separate Git client or terminal -- stage, commit, push, pull, and browse history without ever leaving Unifyl.

Git integration is part of the Direct edition only. The Mac App Store edition has no Git features (no status dots, branch badge, Git Panel or Git History).

---

## Table of Contents

1. [Overview](#overview)
2. [Git Status in the Path Bar](#git-status-in-the-path-bar)
3. [Git Panel](#git-panel)
   - [Opening the Git Panel](#opening-the-git-panel)
   - [Branch Display](#branch-display)
   - [Changed Files List](#changed-files-list)
   - [Inline Diff Viewer](#inline-diff-viewer)
   - [Staging and Unstaging](#staging-and-unstaging)
   - [Committing Changes](#committing-changes)
   - [Pull and Push](#pull-and-push)
   - [Initializing a Repository](#initializing-a-repository)
4. [Git History](#git-history)
   - [Opening Git History](#opening-git-history)
   - [Commit List](#commit-list)
   - [Diff Viewer](#diff-viewer)
   - [Restoring a Previous Version](#restoring-a-previous-version)
5. [Git Status Overlays in File List](#git-status-overlays-in-file-list)
6. [Feature Tier](#feature-tier)
7. [Keyboard Shortcuts](#keyboard-shortcuts)
8. [Screenshots](#screenshots)
9. [Troubleshooting](#troubleshooting)

---

## Overview

Unifyl's Git integration consists of three interconnected components:

| Component | Purpose | Access |
|-----------|---------|--------|
| **Path Bar Git Branch** | Shows the current branch name in the path bar when the folder is a repository root | Automatic (Free tier) |
| **Git Panel** | Staging, committing, push/pull interface with inline diff | Tools > Developer > Git Panel… (Pro tier) |
| **Git History** | Per-file commit log with diff viewer and version restore | Right-click > Git History... (Pro tier) |

The underlying `GitStatusProvider` actor caches results for 5 seconds to keep the file list responsive, even in large repositories. All Git commands are executed via `/usr/bin/git` in a detached task to avoid blocking the main thread.

---

## Git Status in the Path Bar

When a local panel shows the root folder of a Git repository (the folder that contains `.git`), Unifyl displays the current branch name in the path bar. This feature is available in the Free tier.

### How It Works

1. The `GitStatusProvider` actor runs `git rev-parse --git-dir` to determine if the current directory is inside a Git working tree.
2. If it is, `git rev-parse --abbrev-ref HEAD` retrieves the active branch name.
3. If the folder contains a `.git` entry, the branch name appears as a badge (branch icon + name) in the path bar. Subfolders of a repository show status dots but no branch badge.
4. Results are cached for 5 seconds to avoid excessive process spawning.

### Branch Display Format

- **Normal branch**: Displays the branch name (e.g., `main`, `feature/login`)
- **Detached HEAD**: Displays `(detached <short hash>)`
- **Non-Git directory**: No branch badge is shown

### File Status Indicators

In the file list, each file that has a Git status receives a small colored dot on its icon:

| Status | Dot color | Meaning |
|--------|-----------|---------|
| Modified (`M`) | Yellow | File has been changed since the last commit |
| Added (`A`) | Green | New file staged for commit |
| Deleted (`D`) | Red | File has been deleted |
| Untracked (`?`) | Gray | File is not tracked by Git |
| Renamed, Copied, Unmerged (`R`, `C`, `U`) | Orange | Other states, including merge conflicts |

A folder that contains changed files gets a dot too. VoiceOver reads the status in words. You can hide the dots with **Settings > General > Show git status dots**.

---

## Git Panel

The Git Panel is a staging and commit interface. It opens as an independent NSPanel window (via ViewerWindowManager), meaning you can reposition it, resize it, and keep it open alongside your file manager panels.

### Opening the Git Panel

There are several ways to open the Git Panel:

1. **Menu**: Tools > Developer > Git Panel…
2. **Keyboard shortcut**: `Opt+Cmd+G` (rebindable in Settings > Keyboard Shortcuts)
3. **Command Palette**: `Shift+Cmd+P`, then type "Git Panel"

The panel opens for the currently active panel's directory. If that directory is inside a Git working tree (checked with `git rev-parse --is-inside-work-tree`), the panel loads immediately. If not, you will see a prompt to initialize a new repository.

### Branch Display

In the Git Panel toolbar, the current branch name (from `git branch --show-current`) is displayed in a monospaced font inside a capsule-shaped badge:

```
[arrow.triangle.branch icon]  Git Panel    main
```

The branch name updates when you click the refresh button or after performing Git operations. On a detached HEAD no branch badge is shown.

### Changed Files List

The left side of the Git Panel ("Changed Files") shows all changed files detected by `git status --porcelain -z`. Each file entry displays:

- **Status badge**: A single character (`M`, `A`, `D`, `R`, `?`, `!`) in a monospaced bold font, color-coded by status type (M orange, A green, D red, ? gray, ! purple for conflicts)
- **Filename**: The last path component of the file
- **Relative path**: Shown in a smaller font below the filename
- **Stage/Unstage button**: A mini bordered button that toggles the file's staging state

The file count is shown in a capsule badge in the section header. When there are no changes, the panel displays a green checkmark with the message "Working tree clean."

### Inline Diff Viewer

The right side of the Git Panel ("Diff Preview") shows a color-coded diff for the currently selected file. The diff uses standard `git diff` output with the following color coding:

| Line prefix | Color | Background | Meaning |
|-------------|-------|------------|---------|
| `+` (not `+++`) | Green | Green at 8% opacity | Added line |
| `-` (not `---`) | Red | Red at 8% opacity | Removed line |
| `@@` | Cyan | Transparent | Hunk header |
| Other | Default label color | Transparent | Context line |

The diff view supports:

- **Text selection**: You can select and copy diff text
- **Monospaced font**: 11pt system monospaced font for consistent alignment
- **Automatic refresh**: Selecting a different file loads its diff immediately
- **Untracked files**: For new files, the diff is generated using `git diff --no-index /dev/null <file>`
- **Staged files**: For staged files, the diff uses `git diff --cached`

### Staging and Unstaging

You can stage and unstage files in two ways:

1. **Individual file**: Click the "Stage" or "Unstage" button next to each file in the list
2. **Stage All**: Click the "Stage All" button in the commit bar at the bottom

Behind the scenes:
- **Stage**: Runs `git add -- <filepath>`
- **Unstage**: Runs `git restore --staged -- <filepath>`
- **Stage All**: Runs `git add -A`

After each staging operation, the file list refreshes automatically.

### Committing Changes

The commit bar at the bottom of the Git Panel contains:

1. **Stage All button**: Stages all changed files at once
2. **Commit message field**: A text field with placeholder "Commit message..."
3. **Commit button**: A prominent bordered button that creates the commit

To commit:

1. Stage the files you want to include
2. Type your commit message in the text field
3. Press the **Commit** button or use `Cmd+Return`
4. On success, the message field clears and "Committed successfully" appears in the toolbar for 3 seconds
5. On failure, "Commit failed:" followed by Git's error appears in the toolbar

The Commit button is disabled when:
- The commit message is empty (whitespace-only counts as empty)
- A Git operation is currently in progress

### Pull and Push

The toolbar includes Pull and Push buttons:

- **Pull** (`arrow.down.circle` icon): Runs `git pull` and refreshes the file list on success
- **Push** (`arrow.up.circle` icon): Runs `git push` to the default remote

Both operations:
- Are disabled while another operation is running
- Show a success or failure message ("Pushed successfully", "Push failed: …", etc.) in the toolbar for 3 seconds

### Initializing a Repository

If you open the Git Panel in a directory that is not a Git repository, you see:

- A large orange warning triangle icon
- "Not a Git Repository" heading
- The directory path
- An "Initialize Repository" button

Clicking this button runs `git init` and then refreshes the panel to show the (empty) working tree.

---

## Git History

The Git History view shows the commit log for a specific file, letting you browse through all changes ever made to that file and optionally restore a previous version.

### Opening Git History

1. **Right-click a file** in the file list and select "Git History..."
2. **Menu**: Tools > Developer > Git History… (shows the history of the active panel's current folder)
3. **Command Palette**: "Git History" (also the current folder)

The history view opens as an independent NSPanel window (minimum 850x500 pixels).

### Commit List

The left side shows a scrollable list of all commits that affected the selected file, retrieved via:

```
git log --format=%H|%an|%ai|%s -- <filepath>
```

Each commit entry displays:

- **Commit message**: In medium-weight body font, limited to 2 lines
- **Short hash**: First 8 characters of the commit SHA, shown in accent color monospaced font
- **Author name**: In caption font
- **Date**: Formatted as "YYYY-MM-DD HH:mm"

The first commit is automatically selected when the history loads.

### Diff Viewer

The right side shows the diff for the selected commit. The view includes:

- **Commit hash**: Displayed as "Commit: <8-char hash>" at the top
- **Restore button**: "Restore this version" with an undo arrow icon
- **Diff content**: Full `git diff` output in monospaced font with text selection enabled

The diff is generated using:
- For normal commits: `git diff <hash>~1..<hash> -- <filepath>`
- For initial commits (where there is no parent): `git diff --root <hash> -- <filepath>`

### Restoring a Previous Version

To restore a file to a previous version:

1. Select the desired commit in the history list
2. Click the "Restore this version" button
3. Unifyl resolves the file's repository path with `git ls-files --full-name` and retrieves its content at that commit using `git show <hash>:<relative-path>`
4. The content replaces the file on disk (keeping the file's metadata)
5. The button is disabled while the restore operation is in progress

**Important**: This overwrites the current file on disk, including uncommitted work. Unifyl keeps a copy of the previous contents first, so you can take the restore back with `Cmd+Z` (Undo File Operation) or from Undo History, where it is listed as "Restored 1 file(s) to an earlier Git revision".

---

## Git Status Overlays in File List

Beyond the Git Panel, Unifyl shows Git status information directly in the main file list:

1. **Status dots**: Each file with a Git status shows a colored dot on its icon
2. **Path bar branch**: At a repository root, the current Git branch is shown in the path bar
3. **Automatic refresh**: Status is re-read each time a local folder loads (cached for 5 seconds)

The `GitStatusProvider` actor provides this data efficiently:
- Uses `git status --porcelain=v1` for file statuses
- Uses `git rev-parse --abbrev-ref HEAD` for the branch name
- Caches results per directory with a 5-second TTL
- Skips remote connections

---

## Feature Tier

| Feature | Tier |
|---------|------|
| Git status dots in file list | Free |
| Branch name in path bar | Free |
| Git Panel (stage, commit, push, pull) | Pro |
| Git History (commit log, diff, restore) | Pro |

All of the above are Direct edition only.

---

## Keyboard Shortcuts

| Action | Default Shortcut |
|--------|-----------------|
| Open Git Panel | `Opt+Cmd+G` |
| Open Git History | None by default (assignable in Settings > Keyboard Shortcuts) |
| Commit (in Git Panel) | `Cmd+Return` |
| Close Git Panel | `Esc` |
| Close Git History | `Esc` |
| Refresh (Git Panel) | Click refresh button |

---

## Screenshots

### Git Panel

![Git Panel](images/git-panel.png)

The Git Panel showing the branch badge, changed files list with status badges, inline diff viewer with color-coded additions and deletions, and the commit bar at the bottom.

### Git History

![Git History](images/git-history.png)

The Git History window displaying the commit list for a selected file on the left, with the full diff view for the selected commit on the right. The "Restore this version" button is visible in the top-right corner.

---

## Troubleshooting

### "Not a Git Repository" appears for a directory that should be a Git repo

- Ensure the directory is inside a Git working tree (not just adjacent to one)
- Check that `/usr/bin/git` is available on your system (Xcode Command Line Tools must be installed)
- You are using the Mac App Store edition, which has no Git features -- use the Direct edition

### No branch badge in the path bar

- The badge appears only at the repository root (the folder containing `.git`); navigate up to it

### File list dots don't match the terminal

- Status is cached for 5 seconds; reload the folder after a moment
- The Git Panel does not use this cache -- click its refresh button to re-run `git status`

### Push fails with "Authentication required"

- Unifyl runs `git push` using the system Git configuration and cannot answer interactive credential prompts
- Ensure your SSH keys or HTTPS credentials are available without a prompt (for example an SSH agent or the `osxkeychain` credential helper)

### Diff shows nothing for a staged file

- Staged files use `git diff --cached`. If the file was staged and then modified again, the diff shows only the staged changes
- Unstage the file to see the working tree diff

### "Restore this version" does not work

- The file's relative path must be correctly resolved by `git ls-files --full-name`
- Binary files may not restore correctly, because the content is handled as UTF-8 text
- Check write permissions on the target file
