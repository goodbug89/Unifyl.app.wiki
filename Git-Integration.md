# Git Integration

Unifyl provides a comprehensive built-in Git integration that brings essential version control operations directly into your file manager workflow. No need to switch to a separate Git client or terminal -- stage, commit, push, pull, and browse history without ever leaving Unifyl.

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
| **Path Bar Git Branch** | Shows the current branch name in the path bar for any directory inside a Git repository | Always visible (Free tier) |
| **Git Panel** | Full staging, committing, push/pull interface with inline diff | Developer > Git Panel (Pro tier) |
| **Git History** | Per-file commit log with diff viewer and version restore | Right-click > Git History (Pro tier) |

The underlying `GitStatusProvider` actor caches results for 5 seconds to keep the file list responsive, even in large repositories. All Git commands are executed via `/usr/bin/git` in a detached task to avoid blocking the main thread.

---

## Git Status in the Path Bar

When you navigate into a directory that is part of a Git repository, Unifyl automatically detects this and displays the current branch name in the path bar. This feature is available in the Free tier.

### How It Works

1. The `GitStatusProvider` actor runs `git rev-parse --git-dir` to determine if the current directory is inside a Git working tree.
2. If it is, `git branch --show-current` retrieves the active branch name.
3. The branch name appears as a capsule badge next to the directory path in the path bar.
4. Results are cached for 5 seconds to avoid excessive process spawning.

### Branch Display Format

- **Normal branch**: Displays the branch name (e.g., `main`, `feature/login`)
- **Detached HEAD**: Displays the abbreviated commit hash
- **Non-Git directory**: No branch badge is shown

### File Status Indicators

In the file list, each file that has a Git status receives a colored indicator:

| Status | Badge | Color | Meaning |
|--------|-------|-------|---------|
| Modified | `M` | Orange | File has been changed since the last commit |
| Added | `A` | Green | New file staged for commit |
| Deleted | `D` | Red | File has been deleted |
| Renamed | `R` | Default | File has been renamed |
| Untracked | `?` | Gray (secondary) | File is not tracked by Git |
| Conflict | `!` | Purple | File has merge conflicts |

---

## Git Panel

The Git Panel is a full-featured staging and commit interface, comparable to the Git views found in VS Code or Tower. It opens as an independent NSPanel window (via ViewerWindowManager), meaning you can reposition it, resize it, and keep it open alongside your file manager panels.

### Opening the Git Panel

There are several ways to open the Git Panel:

1. **Menu**: Developer > Git Panel
2. **Command Palette**: `Cmd+Shift+P`, then type "Git Panel"
3. **Keyboard shortcut**: Configurable via Settings > Key Bindings

The panel opens for the currently active panel's directory. If that directory is inside a Git repository, the panel loads immediately. If not, you will see a prompt to initialize a new repository.

### Branch Display

At the top of the Git Panel toolbar, the current branch name is displayed in a monospaced font inside a capsule-shaped badge:

```
[arrow.triangle.branch icon]  Git Panel    main
```

The branch name updates automatically when you refresh the panel or after performing Git operations that may change the branch.

### Changed Files List

The left side of the Git Panel shows all changed files detected by `git status --porcelain`. Each file entry displays:

- **Status badge**: A single character (`M`, `A`, `D`, `R`, `?`, `!`) in a monospaced bold font, color-coded by status type
- **Filename**: The last path component of the file
- **Relative path**: Shown in a smaller font below the filename
- **Stage/Unstage button**: A mini bordered button that toggles the file's staging state

The file count is shown in a capsule badge in the section header. When there are no changes, the panel displays a green checkmark with the message "Working tree clean."

### Inline Diff Viewer

The right side of the Git Panel shows a syntax-colored diff for the currently selected file. The diff uses standard `git diff` output with the following color coding:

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

After each staging operation, the file list and diff view refresh automatically.

### Committing Changes

The commit bar at the bottom of the Git Panel contains:

1. **Stage All button**: Stages all changed files at once
2. **Commit message field**: A text field with placeholder "Commit message..."
3. **Commit button**: A prominent bordered button that creates the commit

To commit:

1. Stage the files you want to include
2. Type your commit message in the text field
3. Press the **Commit** button or use `Cmd+Return`
4. On success, the message field clears and a green "Committed successfully" status message appears for 3 seconds
5. On failure, a red error message appears

The Commit button is disabled when:
- The commit message is empty (whitespace-only counts as empty)
- A Git operation is currently in progress

### Pull and Push

The toolbar includes Pull and Push buttons:

- **Pull** (`arrow.down.circle` icon): Runs `git pull` and refreshes the file list on success
- **Push** (`arrow.up.circle` icon): Runs `git push` to the default remote

Both operations:
- Show a loading state while in progress
- Display a green success or red error message for 3 seconds
- Are disabled while another operation is running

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

1. **Right-click a file** in the file list and select "Git History"
2. **Menu**: Developer > Git History (operates on the selected file)
3. Available for any file that is tracked in a Git repository

The history view opens as an independent NSPanel window (minimum 800x500 pixels).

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
3. Unifyl retrieves the file content at that commit using `git show <hash>:<relative-path>`
4. The content is written atomically to the current file location
5. The button is disabled while the restore operation is in progress

**Important**: This overwrites the current file on disk. The change will appear as a modification in Git, so you can always undo it by reverting the working tree change.

---

## Git Status Overlays in File List

Beyond the Git Panel, Unifyl shows Git status information directly in the main file list:

1. **Status badges**: Each file with a Git status shows a colored badge (M, A, D, etc.) in the file list
2. **Path bar branch**: The current Git branch is always visible in the path bar
3. **Automatic refresh**: Status overlays update when you navigate, create, or modify files (cached for 5 seconds)

The `GitStatusProvider` actor provides this data efficiently:
- Uses `git status --porcelain` for file statuses
- Uses `git branch --show-current` for the branch name
- Caches results per directory with a 5-second TTL
- Supports cache invalidation when file operations occur

---

## Feature Tier

| Feature | Tier |
|---------|------|
| Git status badges in file list | Free |
| Branch name in path bar | Free |
| Git Panel (stage, commit, push, pull) | Pro |
| Git History (commit log, diff, restore) | Pro |

---

## Keyboard Shortcuts

| Action | Default Shortcut |
|--------|-----------------|
| Open Git Panel | Configurable via Settings |
| Commit (in Git Panel) | `Cmd+Return` |
| Close Git Panel | `Esc` |
| Close Git History | `Esc` |
| Refresh | Click refresh button |

---

## Screenshots

### Git Panel

![Git Panel](images/git-panel.png)

The Git Panel showing the branch selector, changed files list with status badges, inline diff viewer with color-coded additions and deletions, and the commit bar at the bottom.

### Git History

![Git History](images/git-history.png)

The Git History window displaying the commit list for a selected file on the left, with the full diff view for the selected commit on the right. The "Restore this version" button is visible in the top-right corner.

---

## Troubleshooting

### "Not a Git Repository" appears for a directory that should be a Git repo

- Ensure the directory is inside a Git working tree (not just adjacent to one)
- Check that `/usr/bin/git` is available on your system (Xcode Command Line Tools must be installed)
- If the `.git` directory is in a parent folder, navigate to a subdirectory within the working tree

### Git Panel shows no changes but terminal shows modifications

- Click the **Refresh** button to clear the cache
- The GitStatusProvider caches results for 5 seconds; wait and try again
- Ensure the panel is pointing to the correct directory

### Push fails with "Authentication required"

- Unifyl runs `git push` using the system Git configuration
- Ensure your SSH keys or HTTPS credentials are configured in the system keychain or SSH agent
- The `GIT_TERMINAL_PROMPT` environment variable is set to `0` to prevent interactive prompts that would hang the process

### Diff shows nothing for a staged file

- Staged files use `git diff --cached`. If the file was staged and then modified again, the diff shows only the staged changes
- Unstage the file to see the working tree diff, or check both views

### "Restore this version" does not work

- The file's relative path must be correctly resolved by `git ls-files --full-name`
- Binary files may not restore correctly if their content is not valid UTF-8 (the restore uses `String.write`)
- Check write permissions on the target file
