# App Uninstaller

Unifyl's App Uninstaller is an application removal tool that goes beyond simply dragging an app to the Trash. It looks for the app's support files in the standard `~/Library` locations -- Application Support, Caches, Preferences, Containers, Group Containers and Saved Application State -- and moves them to the Trash together with the app.

---

## Table of Contents

1. [Overview](#overview)
2. [Opening the App Uninstaller](#opening-the-app-uninstaller)
3. [App Scanning](#app-scanning)
   - [Scan Sources](#scan-sources)
   - [Scan Performance](#scan-performance)
4. [App List](#app-list)
   - [Sorting](#sorting)
   - [Searching](#searching)
   - [App Icons](#app-icons)
5. [App Detail View](#app-detail-view)
   - [App Header](#app-header)
   - [Support File Detection](#support-file-detection)
   - [Action Buttons](#action-buttons)
6. [Support File Locations](#support-file-locations)
7. [Complete Uninstall Process](#complete-uninstall-process)
   - [Confirmation Dialog](#confirmation-dialog)
   - [What Gets Removed](#what-gets-removed)
   - [Safety Measures](#safety-measures)
8. [Reveal in Finder](#reveal-in-finder)
9. [Feature Tier](#feature-tier)
10. [Screenshots](#screenshots)
11. [Troubleshooting](#troubleshooting)

---

## Overview

When you install a macOS application, it typically creates files in several locations beyond the `/Applications` directory:

- Application Support directories for databases and configuration
- Caches for temporary data
- Preferences (plist files) for settings
- Container directories for sandboxed apps
- Group Containers for shared app group data
- Saved application state

Simply dragging an app to the Trash leaves these files behind, wasting disk space. Unifyl's App Uninstaller finds the ones stored under the app's bundle identifier in these locations and removes them with the app. It does not look for login items, launch agents, or files stored elsewhere.

---

## Opening the App Uninstaller

1. **Menu**: Tools > Disk & System > App Uninstaller…
2. **Command Palette**: `Shift+Cmd+P`, type "App Uninstaller"

The App Uninstaller opens as a sheet over the main window (minimum 780x500 pixels); `Esc` or the close button dismisses it. It immediately begins scanning for installed applications.

---

## App Scanning

### Scan Sources

The `AppScanner` searches for applications in the following locations:

| Location | Description |
|----------|-------------|
| `/Applications` | System-wide applications |
| `~/Applications` | User-installed applications |

Only `.app` bundles directly inside these folders are listed; apps in subfolders (such as `/Applications/Utilities`) are not.

For each `.app` bundle found, the scanner:

1. Reads the `Info.plist` to extract the bundle identifier, version, and display name
2. Searches for associated support files using the bundle identifier as a key
3. Calculates the total disk footprint (app bundle + all support files) from the space actually allocated on disk, so sparse files such as VM images are not overstated

### Scan Performance

- Scanning runs on a detached task at `.userInitiated` priority
- A progress indicator and "Scanning…" text appear in the toolbar during the scan
- App icons are loaded on the main thread after scanning completes (using `NSWorkspace.shared.icon(forFile:)`)
- The app count is displayed in the toolbar (e.g., "142 apps")

You can rescan at any time by clicking the **Rescan** button.

---

## App List

The left sidebar (280pt wide) displays all discovered applications in a scrollable list.

### Sorting

Applications are sorted by **total disk footprint in descending order** -- the apps consuming the most space appear at the top. This makes it easy to identify the biggest space hogs.

### Searching

The toolbar includes a search field ("Search apps…") that filters the app list by name. The filter is case-insensitive and matches anywhere in the app name.

### App Icons

Each app row displays:

- The application icon (loaded from NSWorkspace)
- The application name
- The total footprint size

When no apps are found (e.g., fresh scan with no results), an empty state with "No Apps Found" is shown.

---

## App Detail View

Selecting an app in the list reveals its detail pane on the right side.

### App Header

The header section contains:

| Element | Description |
|---------|-------------|
| **App icon** | 64x64 pixel application icon |
| **App name** | In title2 semibold font |
| **Version** | "Version X.Y.Z" (if available from Info.plist) |
| **Bundle ID** | The CFBundleIdentifier (selectable text, in caption font) |
| **Install location** | Parent directory path of the .app bundle |
| **Total footprint** | Sum of app bundle + all support files, in title3 medium font |

The header is displayed in a rounded rectangle card with a system control background color.

### Support File Detection

Below the header, the "Files & Directories" section lists every file and directory associated with the application:

1. **App bundle** (shown first): The `.app` directory itself, with a blue app icon
2. **Support files**: All detected support directories, with a gray folder icon

Each entry shows:
- An icon (blue app.fill for the main bundle, gray folder for support files)
- The full file path in monospaced caption font (single line, truncated, selectable)
- A **Reveal in Finder** button (arrow.up.forward.square icon) that opens Finder with the file selected

### Action Buttons

At the bottom of the detail pane:

| Button | Action |
|--------|--------|
| **Launch** | Opens the application using `NSWorkspace.shared.open()` |
| **Uninstall** | Initiates the complete uninstall process (red destructive button) |

---

## Support File Locations

The App Uninstaller searches for support files in these standard macOS locations, using the app's bundle identifier as the lookup key:

| Location | Path Pattern | Content Type |
|----------|-------------|--------------|
| **Application Support** | `~/Library/Application Support/<BundleID>/` | Databases, configuration, plugins |
| **Caches** | `~/Library/Caches/<BundleID>/` | Temporary cached data |
| **Preferences** | `~/Library/Preferences/<BundleID>*` (every file whose name starts with the bundle ID) | User preferences and settings |
| **Containers** | `~/Library/Containers/<BundleID>/` | Sandboxed app data (entire container) |
| **Group Containers** | `~/Library/Group Containers/*<prefix>*/` | Shared data between related apps |
| **Saved Application State** | `~/Library/Saved Application State/<BundleID>.savedState/` | Window positions, last state |

The scanner matches by bundle identifier only. For Group Containers it matches on the first two parts of the bundle ID (for `com.example.editor`, any group container whose name contains `com.example`), so the list can include containers shared with other apps from the same developer. Review the list before uninstalling.

---

## Complete Uninstall Process

### Confirmation Dialog

When you click the **Uninstall** button, a confirmation dialog appears:

```
Uninstall "<App Name>"?
The app and its support files will be moved to the Trash.
[Cancel]  [Move to Trash]
```

This is a standard macOS confirmation dialog with the "Move to Trash" button styled as a destructive action.

### What Gets Removed

Upon confirmation, Unifyl processes each file and directory in order:

1. The main `.app` bundle
2. All detected support files and directories

Each item is moved to the Trash using `FileManager.trashItem(at:resultingItemURL:)`. This means:

- **Files are recoverable** from the Trash until you empty it
- The operation respects macOS file permissions
- System Integrity Protection (SIP) prevents removal of system apps

### Safety Measures

- **Trash, not delete**: All files are moved to the Trash, not permanently deleted
- **Sequential processing**: Each file is processed one at a time; if one removal fails, the rest are still attempted
- **Error reporting**: If any file cannot be removed (e.g., permission denied), an error alert says how many items were moved to the Trash and how many could not be removed, with the first failure's file name and error
- **App list update**: After a fully successful uninstall, the app is removed from the list; if anything was left behind, it stays listed
- **No system apps**: The scanner only looks in `/Applications` and `~/Applications`, not system directories

---

## Reveal in Finder

Each support file entry has a small reveal button (arrow icon) that calls:

```swift
NSWorkspace.shared.activateFileViewerSelecting([url])
```

This opens a Finder window with the specific file or directory selected, allowing you to inspect it before deciding whether to uninstall.

---

## Feature Tier

The App Uninstaller is a **Pro** feature. On the Free tier, choosing it shows the upgrade prompt.

---

## Screenshots

### App Uninstaller

![App Uninstaller](images/app-uninstaller.png)

The App Uninstaller showing the app list on the left sorted by total footprint (largest first), with the selected app's detail view on the right. The detail view displays the app icon, name, version, bundle ID, total footprint size, and a list of all associated files and directories. The "Uninstall" button (red, destructive) and "Launch" button are visible at the bottom. Each support file has a "Reveal in Finder" button.

---

## Troubleshooting

### Some apps are not showing in the list

- The scanner only checks the top level of `/Applications` and `~/Applications`; apps in subfolders such as `/Applications/Utilities` are not listed
- Apps installed via Homebrew in non-standard locations may not appear
- Currently running apps will still appear in the list and can be uninstalled, but you should quit them first

### Uninstall fails with "Permission denied"

- Some files may be owned by root or protected by SIP
- Apps installed by macOS itself (Safari, Mail, etc.) cannot be removed
- Try quitting the app before uninstalling
- Unifyl does not ask for an administrator password; if an app needs one to be removed, remove it in Finder

### Total footprint seems too small

- The scanner may not find all support files if the app stores data under a name other than its bundle identifier
- Some apps create files in locations not covered by the scanner (e.g., `~/Library/Logs`, `~/Library/HTTPStorages`, launch agents, or custom directories in `~/Documents`)
- App extensions (.appex) inside the bundle are included in the bundle size but counted as part of the main app

### App reappears after uninstall

- If the app was installed via the Mac App Store, macOS may re-download it during software updates
- Check for login items or launch agents that might trigger reinstallation
- Verify that the Trash was not restored

### I accidentally uninstalled an app

- Check the Trash -- all files are moved there, not permanently deleted (the uninstall is not recorded in Unifyl's Undo History)
- Drag the `.app` bundle back to `/Applications`
- Support files can also be restored from the Trash to their original locations
- Note: some apps may need to be re-configured after restoring support files
