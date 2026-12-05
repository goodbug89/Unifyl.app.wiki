# Changelog

All notable changes to Unifyl are documented in this file.

For the full engineering-detail changelog (commit-level), see [CHANGELOG.md](https://github.com/goodbug89/Unifyl.app/blob/main/CHANGELOG.md) in the public repository. This wiki page summarises user-visible changes per release.

---

## v2.0.7 — 2026-12-06

Direct download today; the Mac App Store build follows once review finishes.

- **A file you overwrite goes to the Trash, and ⌘Z brings it back.** F5, F6, ⌘D, drag and drop, paste, downloads and Folder Sync replaced files for good or left the old version in the Trash after undo. Now the new copy is written in full first, the old one goes to the Trash, and ⌘Z puts it back. On a disk without a Trash, replacing a folder is refused instead.
- **A copy that fails or is cancelled leaves no cut-off file** under the real name, and no hidden temporary copy.
- **Cancel in the "already exists" dialog** stops the whole copy or move; Escape means Cancel. Paste, drag and drop, downloads, uploads and drops into archives and server folders now ask too.
- **Only files matching** in the F5/F6 sheet: type `*.jpg;*.png` (exclusions after `|`) and only those are copied or moved, inside selected folders too, keeping their structure. **Add to Queue** runs the operation in the background.
- **View ▸ Show Only Marked (⌃⌥M)** narrows the list to the marked files.
- **Copying unmarks what was copied**, as in Total Commander; skipped and failed files stay marked. **The cursor stays on its file** after a delete or move.
- **Size, Date Modified and Kind** read at a glance: 1 GB+ in orange, "Today 9:41", a colour dot per file type. Settings ▸ General ▸ "Richer size, date and kind columns".
- **Archives.** A folder holding one file came out of an archive as a file (since April). Names with `[`, `*` or `?` were read as patterns and deleted other entries. Moving or renaming a folder in a ZIP left the old one behind. Deleting thousands of entries at once quit the app. A failed TAR rewrite could lose the whole archive. Renaming onto an existing entry replaced it. Extract Here ▸ Replace trashed whole folders. All fixed; moving out of an archive and copying into one can be undone.
- **Copying a folder lost a subfolder next to a symbolic link** (an app bundle kept 92 of 213 files). Copies now keep permissions, tags and dates, and TAR stores relative paths instead of your account name.
- Also: verify-after-move runs; a speed-limited copy no longer quits when the disk goes away; Shift+F8 inside an archive no longer deletes a real file beside it; marked names are readable on the cursor row in Nord, Solarized and Gruvbox; the seven tag commands in the palette are translated.

## v2.0.6 — 2026-11-28

Direct download today; the Mac App Store build follows once review finishes.

- **HTML and SVG previews no longer run the file's scripts or load anything from the internet**, so a file someone sent you can't report that you opened it. The preview can't navigate away either.
- **The terminal's `$F`, `$S` and other variables are safe inside quotes** (Direct download). Typed inside quotes, as in `open "$F"`, a file named `x$(command).txt` used to run the command. A file name is no longer part of the command text at all: the values are set as shell variables at the start of the command, and `$F` refers to one. See [Developer Tools](Developer-Tools#variable-insertion).
- **Big files on external and network drives.** Compare Directories, Folder Sync's checksum mode, Reclaim Space, the diff heatmap, File Split/Merge, the binary diff, File X-Ray and the preview's file-type check read whole files where a stream or a few bytes would do; on a USB or network volume, comparing two 3 GB files took 6.4 GB of memory. They now read in pieces (9 MB for the same pair). Merging split parts onto a full disk no longer quits the app.
- **The preview's Hex view follows the cursor.** It kept showing the first file's bytes under the next file's name. A Pro user with unsaved byte edits is asked before the cursor moves on.
- **"1 lines added", "1 items", "1 files".** Counts use the singular where the language has one, in all 15 languages, including Russian's and Arabic's several forms, and follow the language Unifyl is shown in rather than the Mac's region.
- **Tools ▸ Automation has its six built-in automations** (Direct download). They never appeared before, and three of them would have failed on their first run. Convert Images to WebP is now Convert Images to HEIC, because macOS can't write WebP.
- **Moving a file off a read-only disk** is refused up front with the disk's name, and a failed move no longer leaves a copy behind.
- **Select by Pattern:** `*.*` now means every file, including `Makefile` and `README`, and `*.` means files without an extension, as in Total Commander.
- **Settings ▸ General ▸ Show path bar** and the Tips window's **Don't show tips at launch** now work.
- Also: Amazon S3 requests are signed for the right query string; FTP names with double spaces open; Find Duplicates no longer offers two unreadable files as duplicates; text encoding conversion accepts UTF-16; "1024.0 KB" reads "1.0 MB"; an SMB name containing ";" is refused instead of running as extra commands (Direct download); a 100,000-item folder lists in 1.9 s instead of 2.3 s.

## v2.0.5 — 2026-11-23

A stability update for macOS 14 and 15; Direct download and Mac App Store.

- **The last places where Unifyl could quit on macOS 14 and 15.** 2.0.4 removed the runtime check behind the browsing crash from the app itself; the same check was still in the file list and the other built-in libraries — clicks, typing, drags, drawing, Quick Look and the context menu. Each could close the app the same way. A release build now carries none, and the release scripts refuse one that does. Checked on macOS 15.7.7: every menu item and palette command, run one after another.
- **Icons that were blank on macOS 14** show again: Git History in the command palette, the EXIF Editor's empty state, and AI Folder Suggestions' "No Recommendations".

## v2.0.4 — 2026-11-22

Direct download today; the Mac App Store build follows once review finishes.

- **Unifyl no longer quits on macOS 14 and 15 while you browse.** A few seconds after you began moving between folders the app could close ("quit unexpectedly"). macOS 14 and 15 sometimes draw part of a window off the main thread, and a runtime check in the path bar mistook that for a bug. Reported by a user on an M4 MacBook Air with macOS 15.7.7 — thank you.
- **Document Versions.** When a document exists in several versions on your Mac, the newest gets a green tick in the file list; on an older one the status bar says where the newer one is and when it was saved. **Search ▸ Show Document Versions** lists every version Unifyl has seen, newest first, with how many lines each one added and removed. **Compare with Older Version** puts two side by side; **Keep Newest…** moves the older ones to the Trash, and one ⌘Z brings them all back. Versions are told by what the documents say — Hancom `.hwp`/`.hwpx`, Word, Excel, PowerPoint, PDF and text — so `report_final.hwp` and `report_261105.hwp` are found to be one document, and the date saved inside the file decides which is newest. Free for everyone; nothing leaves your Mac. Not read: online-only cloud files, the text of `.xls` and `.ppt`.
- **The preview's Hex tab** shows its offset column and fits a narrow panel. Viewing bytes is free; editing them is part of Pro, as in Tools ▸ Hex Editor.
- **Compare (text)** fills its window instead of drawing a narrow block in the middle.

## v2.0.3 — 2026-11-20

Direct download today; the Mac App Store build follows once review finishes.

- **Hancom documents preview as documents.** The viewer (F3) and the preview pane draw `.hwp` and `.hwpx` the way they were written: pages on paper-sized sheets, tables with borders, shading and merged cells, pictures, text boxes, fonts, colours, numbering and footnotes. The older binary `.hwp` showed only an icon before. No Hancom Office is needed and nothing is converted or written to disk. Not drawn: headers and footers, lines and freehand shapes, WMF/EMF pictures and OLE objects (a frame holds their place), multi-column layout.
- **Unifyl opens at once while a cloud provider is busy.** Launch restored every remembered folder permission before showing a window; with a provider re-syncing and a hundred such folders inside it, no window appeared for minutes.
- **Hex Editor, EXIF Editor, Git History and Find Duplicate Files open again.** Choosing any of the four quit Unifyl before its window appeared.
- **A short folder no longer hides its first rows under the column header** on macOS 26.
- **Themes.** macOS (Automatic) follows the Mac again after a dark theme; Thumbnail and Brief view follow the theme; the panes return to equal width after Panels Above Each Other.
- **Errors and status messages are in your language.** About 200 strings were English in all fifteen languages — "Copy failed", every archive error, the progress heading, Undo's confirmations. And a failure is no longer shown in green: seven tools chose the colour by looking for the English word "Error".
- **Sizes agree between tools.** Get Info shows a folder's size and its size on disk; both duplicate tools count what deleting frees.
- **Reclaim Space no longer lists apps you use every day as unused.** It read the date on the app's folder, which launching does not change.
- **Media Info reads pictures**; Reveal in Opposite Panel puts the cursor on the file; Folder History lists each folder once; palette commands with nothing to act on say why; `/` no longer lists a second "Macintosh HD".
- **Layout.** Regex Rename's presets, Go to Folder, AI Folder Suggestions, Find Large Files, Manage Automations, Manage Plugins, the path bar, the status bar, the Folder Heatmap legend and the EXIF Editor no longer cut or float their contents.

## v2.0.2 — 2026-11-17

Direct download today; the Mac App Store build follows once review finishes.

- **SFTP downloads and uploads work.** Every transfer failed with "No such file or directory" — only browsing worked. The remote path was sent to `scp` in shell quotes, and the `scp` in current macOS takes the quotes as part of the name. Names with spaces, quotes, `*`, `?` and `[` now transfer as themselves.
- **A remote panel's path bar stays on the server.** Clicking a parent folder, or typing a path, on an SFTP or cloud panel opened that path on the Mac and dropped the connection.
- **Forget Host Key works in the Mac App Store edition**, so a server whose key has changed can be reached again.
- **S3.** A space pasted after the region no longer crashes the app; deleting or copying a folder finishes and acts on that folder only.
- **Tool windows follow the theme.** With a dark theme on a light system, Settings, Multi-Rename, the Theme Editor, alerts and menus were drawn light.
- **Auto-pilot** proposes files that arrived while Unifyl was closed, counts Dismiss All as one "no" per kind of file, and has **Ask About Every Kind Again** in Settings ▸ General ▸ Auto-pilot. It stops watching when Pro is no longer active and never proposes a package (an app, an `.rtfd`) as a destination.
- **Three commands are named for what they do.** AI Auto-Classify is **AI Category Tags**, AI Organize is **AI Folder Suggestions**, and Enhanced Duplicate Scan is **Find Similar Files**.
- **Previews.** The video preview stops when you move to another file; thumbnail view holds far less memory; the preview pane's folder size no longer walks into Photos, Music or another app's data.
- **About a hundred labels that were English in every language are translated** — the Multi-Rename rule editor, the Theme Editor's colour names, Media Info, table column titles, the delete confirmations for a server and for online-only cloud files.
- **Smaller fixes.** The path bar's sibling-folder menus load in the background; Settings ▸ General lists your shortcuts as they are bound; Advanced Search's last button is Show in Panel; the line under a short file list no longer says that nothing matches the other pane.

## v2.0.1 — 2026-11-12

- **Memory no longer grows the longer Unifyl stays open.** Each file list stayed in memory after the panel was rebuilt, with every row it had shown, so a session left open for days could reach gigabytes (one two-week session reached 19 GB; 2.0.0 sat at 619 MB after two days). Replaced lists are now freed.

## v2.0.0 — 2026-10-31

Live on both channels — direct download and the Mac App Store.

- **[Auto-pilot](Auto-Pilot) (Pro).** Unifyl watches Downloads — and any folder you add — and proposes a folder for each new file once it has finished downloading, using the same on-device classifier as AI Organize. Proposals wait in **Tools ▸ Auto-pilot Inbox…** (and as a count in the toolbar); nothing moves until you approve, every move is one ⌘Z away, and a name that is taken lands as "name 2". Dismiss a kind of proposal twice and it stops asking; a file you put back with ⌘Z is not proposed again. ~/Pictures, ~/Movies and ~/Music are never read, messenger receive folders are never destinations, and one pass sends at most eight files to the same folder. ↩ approves and ⌫ dismisses the highlighted row; VoiceOver reads each row as one sentence.
- **A quieter, editorial look.** The folder you are in is the path bar's title and never clips; the full path follows in small monospace. Size and date sit in monospace and step back behind the name; the size gauge takes the theme's accent; the toolbar keeps to navigation and the function-key bar is one line of "F5 Copy" pairs. Checked for contrast on every built-in theme.
- **Drag out of an archive.** Rows inside a ZIP, 7z, tar or RAR drag to Finder, the Desktop or the other panel and are extracted where they land.
- **S3 service presets** — NAVER Cloud, KakaoCloud, Cloudflare R2, Wasabi, DigitalOcean Spaces — fill in the region and endpoint.
- **AI reads names and text in any language.** Auto-pilot matches Korean, Japanese and Chinese file names and camera names like `IMG_4021`, which it could not read before. AI search indexes the words of Korean, Japanese and Chinese documents (re-index to pick this up for files indexed earlier), and several search words no longer have to sit side by side. Find Duplicates no longer lists unrelated non-English notes, or large text files with similar names, as duplicates.
- **SFTP in the Mac App Store edition.** Password login works, an SSH key chosen with Browse keeps working after a relaunch, and the edition no longer offers SMB, which its sandbox cannot run. See [Cloud and Remote](Cloud-and-Remote).
- **A server whose SFTP key changed can be reached again:** the panel says what happened, and a saved connection's menu has **Forget Host Key**.
- **One ⌘Z undoes a whole Approve All** in Auto-pilot.
- **The command palette** opens **Unifyl Help** and lists your most-visited folders as you type.
- **The Help manual is rewritten for 2.0 in all 15 languages**, with a shortcut list generated from the app itself. Every language now names each feature one way.
- **The direct download checks for updates once a day again.** Automatic checks had been off since 1.0.3, so installs only found an update through Unifyl ▸ Check for Updates…. An older install needs that one manual check to reach 2.0.
- **Backblaze B2 connects** — the sheet now asks for its bucket and region (it used to dial a region B2 does not have); GCS asks for its bucket; both take access keys. S3 drops an "AWS Profile" option that was never read, and WebDAV starts on port 443 with TLS on.
- **Fixed:** a new install's App Language setting showed an empty menu; the Kind column, the Connect to Server sheet and Statistics' day count were English in every language; overwriting during archive extraction now goes to the Trash; crafted binaries no longer crash File X-Ray and a malformed SFTP line no longer crashes the app; opening the disk root no longer hangs on a stalled automount; an S3/Azure object without a date no longer looks modified "now"; Traditional Chinese no longer shows ~220 Simplified entries; VoiceOver says which pane and tab are active; a second ⌘F clears the filter again; recording ⇧⌘Z or a screenshot chord warns that macOS owns it; the archive-delete confirmation no longer claims Undo cannot bring entries back.

## v1.8.0 — 2026-09-07

Live on both channels — direct download and the Mac App Store.

- **44 Total Commander habits, each verified against what a TC veteran would notice.** Directory hotlist (⌃D) with add/remove at the bottom; folder history (⌥↓) as a pickable list; linked browsing (⌥⌘L) that steps both panels together; Copy As… / Move As… (⌃F5 / ⌃F6); keyboard context menu (⇧F10); Open With submenu; Finder comments column and Edit Comment… (⌃Z); Change Attributes… (⌥⌘A) with dates and the Locked/Hidden flags; Save/Load Selection to File; Select Same Name; Sort by Extension; Reopen Closed Tab (⇧⌘T); Copy/Save Listing; a TC-style status bar; Volumes for Left/Right Panel (⌥F1/⌥F2); Open Cursor Folder in Opposite Panel (⌃⌥→); Deselect All (⌃⌘A); Brief view (⌃⌥B); Reverse Sort Order; Move to archive; Compare Directories by content; Marked-items-only and search-inside-archives on Advanced Search; Calculate Occupied Space (⌃L); Restore Selection (⌃⌥/); ⌥↩ Get Info; Panels Above Each Other; Refresh Both Panels; ⌃⇞/⌃⇟; pinned tabs that open folders in a new tab; Mirror Selection to Opposite Panel.
- **The overwrite dialog grew up.** Both files side by side with sizes and dates, the newer one marked; *Overwrite if Newer*, *Compare…*, a rename field you can type into, and a default policy in Settings ▸ General ▸ Confirmations that answers every conflict without a prompt.
- **The function-key bar shows its second layer** — hold ⇧, ⌥ or ⌃ and the buttons relabel to what that chord does.
- **Fixed:** entering a folder right after Unifyl came forward could show the wrong listing (a pinned tab's new tab opened empty). Directory loads now queue behind the activation reload.
- All new commands are in the command palette and remappable in Settings ▸ Keyboard Shortcuts; 93 new strings in all 15 languages.

## v1.7.3 — 2026-08-31

Live on both channels — a security release.

- **An app-wide key handler had been writing every character you typed into the system log, password fields included**, where it persists to disk. Fixed; `sudo log erase --all` clears what earlier builds wrote.
- **119 log sites** stopped recording your paths, file names and search queries with redaction off.
- **FTPS no longer falls back to plaintext behind a lock icon**; **WebDAV** has an explicit *Use TLS* setting instead of guessing from the port; the connection test no longer passes your password on the command line.
- Plugin signature checks now descend into nested code; the companion server honours *Allow local network only* and limits pairing attempts.
- **Fixed:** undo of a Multi-Rename across several folders, ⌘Z reaching past a failed undo, cleanup tools that left no undo entry, Directory Diff replacing newer files (they go to the Trash first), Duplicate Finder trusting a stale scan, archive operations acting on the wrong panel after Tab, opening your home folder asking for iCloud Drive, and light themes whose filenames sat near 1.3:1 contrast.

## v1.7.2 — 2026-08-23

Live on both channels — direct download and the Mac App Store.

- **Opening your home folder no longer asks for your Photos library.** The background size walk reached `~/Library/Photos`, a plain directory macOS guards behind the Photos service — not a bundle and not under `~/Pictures`, so no rule could see it. Skipped now.
- **Holding an arrow key is smooth.** Every key press had been re-decorating the entire menu bar (AppKit asks each menu to update while searching for a key equivalent). A menu now decorates only itself.
- **Columns resize like a spreadsheet's** — any divider, with a resize cursor, per panel (**Settings ▸ General ▸ Link column widths across panels**), kept across relaunches; right-click a header to show, hide or reset.
- **Finder's "Open With", a folder dropped on the Dock icon and `open -a Unifyl <folder>`** all open the folder.
- **Every language is complete again** — 620 strings that lived in no catalogue are translated in all 15 languages; every locale holds 2,072 keys.
- Command palette readable on every dark theme, arrow keys step in display order; Edit menu names and PRO badges correct.

## v1.7.1 — 2026-08-19

- Two security fixes: a filename could run a shell command through the terminal's `$e` variable; the plugin loader accepted self-signed and ad-hoc-signed bundles.
- Return no longer confirms permanent delete or PDF overwrite. Folder Sync sends overwritten files to the Trash. Ten operations now reach Undo. Thumbnail Grid behaves like the list.
- Pro is **$24.99** one-time.

## v1.7.0 — 2026-08-09

- The empty space below a short list is explained; Undo History rewinds; every animation honours Reduce Motion.

## v1.6.7 — 2026-08-09

- Undo after copy/move acts only on what actually landed; 13 languages caught up on 128 strings.

## v1.6.6 — 2026-08-03

Released to the direct download and the Mac App Store on the same day — the first time both channels have carried the same version and build.

### Fixed
- **Settings ▸ Keyboard Shortcuts now works.** All 133 commands can be given a key, and the key you assign is the key that fires. Until this release nothing you changed there had any effect: menu items declared their shortcut twice and the hardcoded one won, and the function-key handler never consulted your settings at all. A key the app cannot bind is now refused with a reason instead of being saved and silently ignored, as are a bare letter or digit (those jump to a file by name) and a chord the file panel already answers to itself.
- **Dragging between panels copies by default; hold `Cmd` or `Shift` to move.** Dropping into an open archive now lands inside it, dropping onto a remote connection uploads, dropping onto a Smart Folder is refused with an explanation, Verify After Copy runs, and a drag can be undone with `Cmd+Z`. Dragging a file to the Trash works.
- **Items inside an archive or on a remote connection now say what they cannot do.** Copy reported success and put an unusable reference on the clipboard; tagging announced a tag it never wrote; Create Symlink did nothing; the preview pane went blank with a file plainly under the cursor; Get Info sat on "Calculating…"; and double-clicking with "Open with default app" handed the file to macOS, which answered with a dialog about a URL type no application can open.
- **The right-click "Get Info" ran Reveal in Finder.** Both menus now offer both items, and each does what it says.
- **F5 / F6 to a remote panel** were refused whenever exactly one file was selected, and only checked the remote destination when the confirmation sheet was shown — so `Cmd+D`, the command palette and the skip-confirmation path wrote the files to a local folder instead of uploading them.
- **The App Store build no longer offers the terminal** through the command palette, the backtick key or the Function Key Bar. That edition cannot run a shell.

---

## v1.6.5 — 2026-08-02

### Fixed
- **Editing a file inside an archive lost the edit if you quit before switching back to Unifyl.** The write-back only ran when Unifyl regained focus, so saving in your editor and then quitting Unifyl from the Dock — or logging out, or restarting — discarded the edit, and the staged copy holding it was deleted on the way out. Edits are now written back before the app quits and picked up on the next launch after a force-quit or crash.

---

## v1.6.4 — 2026-08-01

The data-loss release. If you use Unifyl to move work around, this is the one that matters.

### Fixed
- **Folder sync deleted the files it promised to copy** — a sync planned as "copy to the right" removed them from the left instead. Cross-volume syncs copied nothing at all.
- **Copying a file onto itself deleted it.** Copying a folder into its own subfolder filled the disk instead of refusing.
- **Deleting a file inside an archive could remove a different file of the same name sitting beside the archive,** bypassing the Trash.
- **Archives listed every file as 0 B** and mangled Korean, Japanese and Chinese filenames.
- **Multi-Rename could rename the folder you were standing in,** and crashed on a large numbering value. Korean, Japanese and Chinese names were rejected at about a third of the length macOS allows.
- **The hex editor discarded everything past 10 MB when saving a large file.**
- **Encoding conversion had no Korean encoding in its fallback chain,** so Korean files were decoded as Latin text.
- **Duplicate detection counted hardlinks and copy-on-write clones** as space that deleting would not actually free.
- **Content search quietly matched nothing** for patterns like `report*.txt`, and behaved differently on the two editions.
- **Checksum verification failed for every file listed in binary mode.**
- **Three-way merge reported conflicts that were not there.**

---

## v1.6.3 — 2026-07-22

### Added
- **Tips.** A card-per-feature tour of everything Unifyl can do: one tip on every launch (rotating through the whole catalog), Previous/Next to browse all of them, and a "Don't show tips at launch" checkbox for opting out. Help ▸ Tips… and the command palette reopen it any time. Cards are generated from the localized feature catalog, so all 15 languages come along; a curated set carries handwritten usage hints with real shortcuts; Pro features wear a PRO badge with an unlock button on the free tier; and the Mac App Store build automatically skips cards for features that edition doesn't include.

---

## v1.6.2 — 2026-07-20

Mac App Store hardening plus a batch of visibility and cloud-safety fixes.

### Added
- **File ▸ New Window (⌘N).** Closing the main window previously left no menu item to reopen it. The File menu's standard New Window now recreates it, with the conventional macOS shortcut.
- **Unifyl ▸ Unifyl Pro…** A direct menu path to the upgrade sheet (one-time Pro purchase + Restore Purchases), instead of only reaching it through the upgrade banner or a Pro-gated feature.
- **Grant Access… actually grants access (Mac App Store build).** The permission-denied banner's button now opens a folder picker pre-pointed at the blocked folder and persists the grant as a security-scoped bookmark for future launches — previously it opened System Settings, which cannot pierce the app sandbox. If the bookmark can't be persisted, the banner says so instead of silently forgetting the grant.
- **A well-timed ask for a rating (Mac App Store build).** After your second 1 GiB+ transfer lands cleanly, Unifyl may show the standard macOS rating prompt — once per version at most, and only right after something went well.

### Changed
- **The paywall stops promising what Pro doesn't deliver.** The upgrade sheet advertised "60+ professional tools" (the audited count is 50+) and a "Team Management · SSO · Audit Log" row for a feature set behind an off-by-default pilot flag no buyer can reach. The count is corrected everywhere and the team row is replaced with shipped Pro value (Multi-Rename · Saved Searches · Verify-After-Copy). The Pro-unlock subheading is now actually localized, too — its lookup key never existed in the string tables, so every locale silently fell back to English.
- **The Mac App Store paywall no longer advertises features absent from that build.** Docker, the Git panel and other sandbox-dropped items were purged from the upgrade sheet's Pro list.
- **Descriptive consent prompts (Mac App Store build).** The Downloads/Documents/Desktop sandbox dialogs now explain what Unifyl does with each folder instead of showing a generic one-liner.

### Fixed
- **Marked files are visible again on dark themes.** Marked filenames were painted with the theme's `selection` token — a row-highlight *band* colour that is deliberately dark and near-surface — so on Unifyl Dark Pro a marked file's text sat at roughly 1.6:1 contrast and was effectively invisible. Marks now use a dedicated mark-text colour derived from each palette's bright red, following Total Commander's red-marking convention.
- **⌘A marks files in red like every other marking path,** instead of blue-washing the whole list. Select All from the keyboard (and select-by-pattern, Invert Selection — anything that sets marks from outside the table) mirrored the marked set into the table's native row selection, which looked nothing like the same marks made with Insert or right-click. The native blue selection is reserved for the cursor row again.
- **The right-click menu and ⌘⌫ act on the marked files again.** With the marking fix above, the context-menu actions and the table-level delete handlers still read the native selection — so with five files marked they silently operated on the cursor row alone. They now use the marked set with the cursor row as fallback, matching every other operation path.
- **The cursor row no longer drowns its own filename.** The keyboard-focus row painted the theme's cursor colour as a solid band while cell text kept its file-type colour. The band is now a 30% tint and the solid 3-px left-edge stripe continues to mark the cursor position.
- **Free tier no longer gets Pro remote protocols, clouds, or archive editing.** WebDAV/SMB, S3/B2/GCS/Azure/Google Drive/Dropbox/OneDrive, and editing archives in place had no tier gate at any entry point. They now show the upgrade prompt on Free; FTP/FTPS/SFTP, archive browsing and extraction, and creating new ZIPs stay free.
- **Restore Purchases now tells you what happened.** Restored, "no purchase on this Apple Account", and "App Store sync failed" all looked like a dead button. Each outcome now has its own message, with a spinner while it runs; an Ask to Buy purchase gets an "awaiting approval" notice, and a failed product load surfaces the real StoreKit reason.
- **Deleting a folder of online-only cloud files no longer downloads everything first — and Cancel actually cancels.** A folder of OneDrive/iCloud online-only files usually stats as materialized, so it slipped into the Trash path, where the file provider hydrates every child before the folder can leave the sync root. Delete now scans for dataless descendants and routes such folders to the cloud-delete confirmation, and every blocking call is awaited abandonably.
- **3-way merge no longer silently drops a side it couldn't read.** A file that isn't UTF-8 (CP949, Shift-JIS) was treated as empty, so the merge looked clean while one side's entire content vanished. It now aborts with a message naming the unreadable file.
- **No more surprise "enter your login keychain password" dialogs.** Saved connection passwords, licenses and trial state moved to the data-protection keychain, which is gated by app identity rather than per-item ACLs. Existing entries migrate automatically and losslessly on first read.
- **Assorted main-thread stalls removed** — AI duplicate scan, AI Keep-Best, macro replay, cloud-only tooltips, the copy-progress size probe on slow network volumes, and stale AI search results overwriting newer ones.

---

## v1.6.1 — 2026-07-10

The release that closed the long-running "drag stops working until you restart" bug.

### Fixed
- **The chronic drag-breakage root cause: an exception inside AppKit's drag-completion procedure.** `UnifylTableView.draggingEnded(_:)` called `super.draggingEnded(sender)` — but `draggingEnded:` is an *optional* `NSDraggingDestination` method that NSTableView and NSView do not implement, so the super call raised an unrecognized-selector exception inside AppKit's drag-completion proc on every single drag. The aborted completion meant the session was never closed out and stayed stranded in AppKit's registry; once enough state accumulated, every new drag was refused and left-drags degraded to band selection until relaunch. `super` is now called only when an ancestor actually implements the selector.
- **Drags no longer come loose mid-motion after the display-wake fix.** The earlier recovery for post-display-sleep drag corruption recreated both panels' file tables on every display-parameter notification — but macOS also posts that for Night Shift, HDR headroom changes and Dock geometry churn. If one landed mid-drag, the drag's source view was torn out of the hierarchy and the drag died silently. Recreation is now gated on a material display-layout change and deferred while any drag is in flight.
- **Deleting an online-only cloud file no longer just fails.** Moving a OneDrive/iCloud online-only file to the Trash failed with a cryptic "the volume doesn't contain the item" — the local Trash cannot accept a file with no local data. Unifyl now detects these and, after one confirmation, deletes them from the cloud instead (recoverable from your provider's own trash).
- **One-click Restart (⌥⌘R) to recover drag after the display sleeps.** macOS can corrupt this process's drag promotion at the window-server level after a display sleep or monitor change, and no in-app rebuild fully escapes it once it sets in. **Restart Unifyl…** (Unifyl menu, ⌥⌘R, or the command palette) saves your workspace and relaunches; tabs and panels come right back.

---

## v1.6.0 — 2026-06-13

Value pass, information density, and a small fun layer.

### Added
- **Compact list density (View ▸ Compact List Density).** Total Commander-style tight rows: row height drops from 28 to 19 px at the default font size, icons shrink to 16 px, and the macOS edge inset goes away — roughly 50% more files per screen. On by default; the View menu toggles back to the airy Comfortable layout.
- **Statistics (Tools ▸ Statistics…).** Unifyl counts what you do with it — bytes copied and moved, files renamed and deleted, archives handled, searches run — bucketed by month, entirely on-device, with a reset button and an off switch in Settings ▸ General. The numbers never leave your Mac.
- **Verify file integrity after copy and move (Pro).** A new Settings ▸ Confirmations toggle: after each copy — and after the copy half of a cross-volume move, *before* the original is deleted — both sides are re-read and their SHA-256 checksums compared, streaming in 1 MB chunks off the main thread. Mismatches are reported per file and never modify the original. Closes the classic "did 40 GB really arrive intact on the NAS?" question.
- **Saved Searches.** Find Files criteria — the full condition list, scope folder, and subfolder toggle — can be saved as named templates and re-applied from a "Saved" menu next to Add Condition. Applying a template fills the form without auto-running, so it can be tweaked first.
- **Undo History timeline (Edit ▸ Undo History…).** Every undoable file operation of the session, newest first — operation type, file count, destination, relative timestamp — each row expandable to the exact files, with a plain-language note of what undoing it would do. The top entry carries a "Next Undo" badge, so ⌘⌥Z stops being a leap of faith.
- **Folder Sync shows its execution plan.** After Compare, every row gets a plan column — "→" / "←" (will copy) or "–" (will skip) — with a tooltip explaining exactly why, and the status line summarizes the totals. The executor routes through the same planner the preview uses, so what you see is what Execute does.
- **Automation run history.** Every automation run is recorded (start time, duration, trigger, success or failure with the error, and a tail of the script output) in a 200-entry persistent log. An automation whose last run failed shows an error badge in the list — a silently failing scheduled job is no longer invisible.
- **Folder Heatmap: file-type breakdown.** The heatmap aggregates the scanned tree by category into a proportional stacked bar with a legend — "this folder is 50 GB of video" at a glance.
- **Multi-Rename shows exactly what happened.** After applying, the sheet switches to a result phase: "Renamed N file(s)" with a per-file old → new list audited against what actually landed on disk, and failures broken out with the reason.
- **Smart Tagging learns your folder's own taxonomy.** Suggestions now include tags already applied to sibling files in the same folder, weighted by how widely each is used there. Every chip explains where it came from on hover.
- **AI indexing and AI Rename report their failures.** Files that fail to write to the semantic index are counted instead of hidden behind an unqualified "Done", a vector index that fell back to temporary storage now warns you, and AI Rename rows that produced nothing say why — with a "Retry Failed" button for just those files.
- **Transient network errors auto-retry.** Remote transfers retry (1 s, then 3 s) on timeouts, dropped connections and resets. Permanent errors — auth, missing file, disk full — still fail immediately.
- **A little celebration for big transfers.** When a 1 GiB+ copy or move lands with zero failures, the progress card's checkmark does one happy bounce. Respects Reduce Motion, never appears on errors, and Settings ▸ General ▸ "Playful touches" turns it off.
- **A hidden something.** Type a certain word into the command palette. Norton Commander fans will know which one.

### Changed
- **Default panel font size is now 11 pt (was 13).** With the new compact density this matches Total Commander's information density out of the box. Anyone who ever adjusted the size keeps their setting.
- **Folders always sort by name, pinned above files.** Sorting by Size, Date or Kind reorders only the files; folders keep their alphabetical order at the top, as in Total Commander. Only the Name column's direction applies to folders. Trade-off: ranking computed folder sizes via the Size column no longer reorders folders.
- **Design-token sweep across 24 views.** Status colours that had drifted to raw literals now use the semantic palette, so every "done", "failed" and "in progress" reads the same hue app-wide; all rounded corners are continuous squircles on the shared radius scale; ad-hoc animation timings collapsed onto the standard motion presets.

### Fixed
- **F2 rename no longer freezes the app on Return.** Committing an inline rename handed keyboard focus back to the table while the field editor was still resigning, re-entering AppKit's end-editing machinery in infinite recursion. Focus is now restored after editing has fully ended. The hazardous call shipped as far back as 1.2.0.
- **List row height no longer depends on whether you ever touched the font size.** The table started at a hardcoded 28 px but recomputed as fontSize + 10 after any ⌘+/⌘− press, so two users at the same font size saw different densities. One formula now drives both.
- **Batch delete no longer abandons the rest of the batch on one failure.** Each item is attempted independently and a partial result is reported explicitly.
- **Folder Sync uploads to remotes are now atomic.** Uploads went straight to the final filename, so a dropped connection left a truncated file where the real one should be — and the next Compare could read it as identical by date. Uploads now land on a hidden temp name and are renamed into place.
- **Undo of a rename no longer claims success when nothing was undone**, and copy/paste failures now say how far they got.
- **Cloud folders no longer masquerade as empty on a bad listing** — an unparseable `rclone lsjson` result surfaces a listing error instead of an empty folder.
- **Stale error banners cleared on retry** across Git History, Media Info, File Diff and the video preview.

---

## v1.5.0 — 2026-06-09

A Total Commander parity sweep, plus the first root-cause fix in the drag saga.

### Added
- **Thumbnail grid keyboard parity.** The grid (⌃G) previously only moved with arrow keys; it now matches the list view's core navigation — type-ahead (case- and diacritic-insensitive, Hangul partial-jamo aware), Return to open, Backspace for the parent folder.
- **Left-drag marquee selection in the list view.** Press and drag from the empty area below the file list to sweep a selection rectangle over rows, Finder-style, with Shift/Cmd to add to existing marks.
- **Compare Directories (Mark Newer).** Marks, in each panel, the files unique to that side or newer than the same-named file opposite — the files you'd copy outward. Name matching is case-insensitive with a 2-second mtime tolerance. (Pro.)
- **Select / Unselect by pattern (Total Commander Num+ / Num−).** Mark or unmark every item matching a TC-style mask. Multiple masks separated by `;`, `,` or space are OR'd (`*.txt;*.doc`); a `|` splits include from exclude (`*.* | *.bak;*.tmp`). Closes a long-standing group-selection gap.
- **Numpad gray keys.** Keypad `+` opens Select by Pattern, keypad `−` Unselect by Pattern, keypad `*` inverts the selection — matched by keypad key code, so the top-row `+ − *` still flow into type-ahead.
- **Select Same Extension (TC Alt+Num+).** One keystroke to add every file sharing the cursor item's extension to the selection.
- **Test Archive Integrity.** Verifies one or more selected archives without extracting — per-entry CRC for ZIP/7z/RAR, a full-stream walk for the tar family, stream tests for gzip and zstd, a listing probe for ALZ. Reports the first corrupt archive with the tool's diagnostics.
- **"Open in New Tab" and "Open in Other Panel" on folders.** Right-clicking a directory (or `..`, which resolves to the real parent) now offers both.
- **Drag a tab to reorder it.** Tabs can be dragged onto each other to change their order; the active tab stays selected as it moves.
- **Content search and Find Files accept multiple masks.** `*.h;*.cpp` in the content-search Pattern field, and `pdf;doc;txt` in the advanced-search Extension criterion.

### Fixed
- **Drag-and-drop no longer stops working after a long session.** The recurring symptom was a `reloadData()` corrupting the table's drag machinery in the brief window after the drag ended but before NSTableView finishes unwinding its own session state. Earlier fixes guarded the live drag window, but that flag clears synchronously at the end, leaving the unwind tail unguarded — a background refresh landing there fired a reload mid-unwind, and over a long session the coincidence eventually corrupted the table for good. The deferral now extends one runloop turn past the end of the drag, in both the list view and the thumbnail grid.
- **Type-ahead search now shows what you've typed.** A small capsule appears at the bottom-left of the list while you type and fades out when the buffer resets.
- **SFTP: filenames with multiple consecutive spaces are no longer mangled.** The listing parser split the whole line on spaces and rejoined with single spaces, so `my  file.txt` became an un-openable `my file.txt`. It now splits only the eight leading metadata columns.
- **SMB: directory entries no longer vanish under a non-English locale.** smbclient now runs with `LC_ALL=C`; a `ko_KR` or `ja_JP` client locale previously made every entry fail the listing parser's English date regex and disappear.
- **FTP: you can finally enter remote subdirectories.** Listings used NLST, which returns bare filenames with no type information, so every subfolder showed up as a file you couldn't open. Listings now use a full LIST, falling back to NLST only for unrecognized formats.
- **Quick Terminal (backtick) now expands `$F` / `$D` / `$S` / `$f` / `$e` / `$n`,** matching the Integrated Terminal.
- **Folder Sync no longer treats local and remote hidden files asymmetrically,** and no longer counts skipped entries as synced.

### Changed
- **Cleaner chrome and a useful toolbar center.** The toolbar keeps the Unifyl brand lockup and turns the once-inert current-folder label into an action hub — Reveal in Finder, Copy Path, Open in Terminal Here, Add to Favorites, Recent Folders. The font-size stepper, theme picker and palette button collapse into a single trailing **⋯** menu. The bottom upgrade nudge loses its orange gradient pill for a quiet accent text link, and can now be dismissed.

---

## v1.4.0 — 2026-05-29

**Unifyl is now free to download.**

> **Pre-1.4.0 Pro users — your Pro stays Pro.** A LemonSqueezy license bought before 1.4.0 restores from Keychain on first launch of the new build exactly as before: no action required, no re-activation. The freemium switch only changes what new users see.

### Added
- **Freemium business model.** Anyone can install Unifyl — from the Direct download or the Mac App Store — and use the full free tier: dual/triple/free-split panes, command palette, F1–F8 function bar, FTP/SFTP, ZIP reading, basic search, bookmarks, inline terminal, file history, checksums and permissions, git status badges, plus every CJK power-user feature already shipped, all 15 UI locales including RTL Arabic, and all 12 built-in themes. The 50+ Pro features stay behind a single one-time purchase.
- **Mac App Store distribution — Pro via In-App Purchase.** The sandboxed build gains a StoreKit 2 path to Pro: a non-consumable in-app purchase at the same $39.99, with Family Sharing and a Restore Purchases button for "I bought it on a different Mac". The upgrade sheet shows Apple's localized price on that build; Direct builds still use LemonSqueezy, unchanged.
- **Either purchase path unlocks the same Pro.** Whichever of the two resolves to Pro wins, so a LemonSqueezy license and an App Store purchase are interchangeable from the app's point of view.

---

## v1.3.2 — 2026-05-27

Mostly internal: the Mac App Store build's remaining subprocess dependencies were replaced with pure-Swift equivalents, so features that had been stubbed out in that edition now work. Two user-visible changes:

### Changed
- **The F1–F8 function key bar is visible by default again.** 1.0.8's design overhaul had defaulted the Total Commander-style hint bar to off; feedback after 1.3.1 was that TC migrators expect it at first launch. Anyone who explicitly turned it off keeps that preference — only new installs and users who accepted the old default see the change. View ▸ Show Function Key Bar still toggles it.
- **The Mac App Store build asks for a folder on first launch.** A sandboxed app cannot read any folder until you grant access, so that edition now opens a folder picker once on first launch and remembers the choice.

### Added — Mac App Store parity
- Creating ZIP, TAR and TAR.GZ archives, searching file contents, 3-way merge, xlsx preview, and File X-Ray's ZIP / Mach-O / disk-image analysis all work in the App Store edition now, via in-process implementations rather than command-line tools. Git integration and ffmpeg-based media conversion remain unavailable there — both need binaries the sandbox forbids. Use the direct download if you need them.

---

## v1.3.1 — 2026-05-26

CJK power-user focus + Mac App Store infrastructure. F4–F7 of the CJK wedge shipped together with the parallel sandbox-ready Xcode target.

### Added — CJK wedge (cont. from 1.3.0)
- **F4 Messenger / cloud folder auto-bookmarks.** `AutoBookmarkScanner` detects 12 known attachment paths — KakaoTalk, LINE, WeChat, Telegram, Discord, Slack, iCloud Drive, Google Drive, Dropbox, OneDrive, Box, pCloud — and surfaces them as sidebar bookmarks when present on disk. Removes the "where did my KakaoTalk download go?" hunt.
- **F5 Full-width ↔ half-width search folding.** Typing `Unifyl` matches `Ｕｎｉｆｙｌ` (and vice versa). Implemented via CFStringTransform with an opt-out toggle in Settings → General → Search. Pure-ASCII queries pay zero cost (early-exit).
- **F6 Encoding conversion action.** Right-click a CP949 / EUC-KR / Shift-JIS / GBK / Big5 text file → "Convert to UTF-8". Detection sweeps the file header (chardet-style); Replace-Original writes a `.unifyl-bak.<unixtime>.<ext>` sidecar BEFORE rewriting so power-cut interruptions leave recoverable bytes on disk. The whole batch is one `FileOperationHistory.encodingConvert` op — Cmd-Z restores every converted file at once.
- **F7-lite Korean government form heuristic detection.** `KoreanGovFormDetector` recognises 31 high-density Korean form signature phrases (주민등록번호, 사업자등록번호, 신청인, 별지 제 X 호 서식, etc.); threshold of 3 distinct hits keeps single-mention false positives out. 256 KB scan window caps latency at ~100 ms on 1 MB documents. HWPX preview shows a tinted pill badge for matched documents with the matched phrases on hover. Foundation work for the full F7 fingerprint database (3 of 50 seed entries committed; corpus capture user-driven).

### Added — Mac App Store readiness
- **Parallel `UnifylMASLite` Xcode target.** Same source tree as Direct, different settings: `com.unifyl.app.maslite` bundle ID (vs `com.unifyl.app`), `Info.MASLite.plist` (no Sparkle keys, no custom URL scheme), `Unifyl.MASLite.entitlements` with `app-sandbox=true`, no Sparkle SPM dependency, no 7zz / unalz `Resources/bin/` postBuildScript. Both targets `xcodebuild` BUILD SUCCEEDED. The two `.app` bundles can be installed side-by-side on one Mac.
- **9 / 9 `[drop]` Process() sites wrapped with `#if MAS_LITE`.** ScriptRunner, InlineTerminal, CommandLineBar, SSHTunnel, DockerExplorer, PortViewer, ProcessFileMap, NewConnectionSheet ssh-keygen, MediaConverter ffmpeg, AudioConverter afconvert, PDFConvertSheet osascript, AboutView git fallback. Each MAS_LITE branch returns or throws a localized "feature unavailable" message via a typed `LocalizedError` enum.
- **First true `[lib]` migration.** `PDFConvertSheet.convertDocToPDF` no longer spawns `/usr/bin/textutil` — reads `Data(contentsOf:)` off-main, constructs `NSAttributedString(data:options:documentAttributes:)` on the main actor (TextKit Cocoa importers sniff the document type from the data prefix — the same path textutil(1) wraps internally), renders to PDF via a new `renderAttributedToPDF` helper shared with the existing text-to-PDF path.

### Changed
- **Hangul → Hanja search expansion: 15.6× faster** (563 ms → 36 ms on 10K items). Switched single-character Hanja candidates from substring scan to `Set<Character>` membership over haystack chars. Multi-character candidates (Romaji segments, fullwidth-folded forms) still use the substring path. Korean type-ahead is now instant on listings up to 50K items.
- **15-locale stub messages** for all new MAS-Lite "feature unavailable in the Mac App Store variant — use the direct download from unifyl.app …" surfaces. `make audit` parity at 0 drift across en / ko / ja / zh-Hans / zh-Hant / de / fr / es / pt-BR / it / ru / tr / ar / th / vi.

### Fixed
- **AzureBlobFileSystem paging loop force-unwrap** rewritten as a safer `marker.map { !$0.isEmpty } ?? false` so a future contributor doesn't trip over the unwrap.
- **CustomTheme.exportTheme write failures** now surface to the UI instead of being silently swallowed by `try?`.
- **EncodingConvertSheet main-actor blocking** during multi-file batches: detect + convert now hop to `Task.detached`; `Detection` and `ConversionResult` marked `Sendable` for the boundary crossing.

---

## v1.3.0 — 2026-05-17

CJK power-user wedge — F1, F2, F3 — plus the global outer shell (15-language landing pages, 14 translated READMEs, all 15 locales for `InfoPlist.strings`, RTL Arabic support, 5-language marketing copy files, 4 business planning docs).

### Added — CJK wedge
- **F1 ALZ archive support.** `.alz` (Korean legacy format from ESTsoft's ALZip) now extracts via a bundled `unalz` binary (kippler/unalz, BSD-licensed, universal arm64 + x86_64, codesigned). Read-only — listing, extract-all, selective-extract. EGG (also ESTsoft) deferred to a 1.3.x patch — no maintained open-source extractor exists.
- **F2 HWPX inline preview.** Hancom Office's XML format (`.hwpx`) previews inline in the file panel via a pure-Swift section-XML text extractor. 6 parser tests cover empty / multi-paragraph / XML entities / multi-run paragraphs / real HWPX fixture.
- **F3 Multilingual filename search.** Type `wen` → matches `文書 / 文件 / 文字` (Pinyin → Hanzi via CC-CEDICT-derived map); type `tokyo` → matches `東京` (Romaji → Kana → Kanji); type `한글` → matches `韓國語` (Hangul → Hanja via Unihan map). Bundled JSON resource data; per-transform tests. Opt-out toggle in Settings → General; telemetry counts expansion-driven hits for future tuning.

### Added — Global outer shell
- **Landing page in 15 languages.** `docs/landing/` is now built per-locale from `keys.{locale}.json` + a shared template via `scripts/build_landing_i18n.py`. Each variant ships with the correct `lang`/`dir` attribute, hreflang map (15 + x-default), OG locale tag, and an in-nav language switcher. Arabic gets `dir="rtl"`. Hosting layout: `/` is English (canonical), `/ja/`, `/de/`, `/zh-Hans/`, etc.
- **Translated READMEs** for the top 5 locales: `README.ja.md`, `README.zh-Hans.md`, `README.de.md`, `README.es.md`, `README.fr.md`. Language-switcher banner on the canonical English README.
- **InfoPlist.strings × 15.** `Unifyl/Resources/{locale}.lproj/InfoPlist.strings` localizes `NSHumanReadableCopyright` in all 15 locales.
- **Marketing copy files for 5 languages.** `docs/marketing/i18n/copy.{ja,zh-Hans,de,es,fr}.md` ship reusable per-locale tagline / long description / category tags / pricing phrasing / CTA variants.

### Fixed
- **RTL (Arabic) navigation directionality.** 7 SF Symbols that used literal-direction variants now use auto-mirroring directional variants. Toolbar back/forward, breadcrumb separators in PathBarView and ArchivePathBarView, rename-flow indicators in MultiRenameView / RegexRenameView / LargeFileFinderView. Bidirectional icons (`arrow.left.arrow.right`) left as-is.

---

## v1.2.3 — 2026-05-13

Polish pass on top of 1.2.2, accumulated across multiple audit-driven sessions.

### Added
- **Universal undo for encoding conversion.** Predecessor work for F6 — the Replace-Original write path records a `FileOperationHistory.encodingConvert` op with `.unifyl-bak.<unixtime>` sidecars so Cmd-Z restores the original bytes for the whole batch.
- **10K-item search performance benchmark suite.** New `PerformanceTests` suite in UnifylCore exercises ASCII substring, CJK substring, multilingual expansion, fullwidth fold, regex, and glob paths against a 10K-item synthetic listing. Budget assertions catch regressions before release.

### Changed
- **2 NSAlert sites in sheet-hosted views switched to `beginSheetModal(for:)`** instead of `runModal()`. NLCommandPreviewSheet and AIEngineViewModel.applyKeepBest — same family as the PDF Tool sheet-modal fix earlier in 1.2.x.
- **15 persistence sites route corrupt blobs through `PersistenceBackup`** instead of `try?`-wiping user data. SSHTunnels, ScheduledTasks, OAuth tokens (Keychain), IncrementalBackup profiles, FileColorSettings, IconThemeManager × 3, SSOAuthManager × 2 (Keychain), KeychainService.debugLoadAll, SecurityBookmarkManager, RecentPathsStore, Companion SessionManager, CompanionServerConfig.
- **AIEngine no longer crashes when every vector-index disk path fails.** Falls back to SQLite `:memory:` so AI search keeps working for the session.

### Fixed
- **`Select PDF…`** (and every other Browse-for-file button inside a sheet) now actually opens the panel. 9 sites across 7 views (PDF Tool, Folder Report export, SSH Tunnel key chooser, Large-File Finder scan root, Scheduled Task pickers, Audio Converter output folder, Audio Metadata album-art) plus 14 more found in an audit follow-up.
- **All 7 hardcoded English alert + confirmation-dialog titles** now ship native translations in all 15 locales.
- **Companion error messages** now ship native translations in all 15 locales instead of always rendering in Korean.

---

## v1.2.2 — 2026-05-11

Multi-axis polish pass on top of 1.2.1, accumulated across multiple audit-driven sessions.

### Added
- **193 previously-hardcoded UI strings localized into all 14 non-English locales** (ja, ko, zh-Hans, zh-Hant, de, fr, es, pt-BR, it, ru, tr, ar, th, vi). Roughly half of the app's `Text(...)` literals — mostly inside viewer / tool sheets (Checksum, AI Auto-Classify, AI Search, App Uninstaller, Audio Converter, SSH Tunnel, Git History, File X-Ray, PDF Convert, Theme presets, etc.) — had no entries in `Localizable.strings`, so non-English locale users saw English fallback text in those surfaces despite the rest of the app being native. Each locale now ships +193 entries (343 → 536 keys).
- **Onboarding slide 4 ("Pick a folder to begin") now localized in all 15 languages.** The slide was added in 1.2.0 but its 5 `NSLocalizedString` keys were never added to `Localizable.strings`, so 14 non-English locale users saw the English `value:` fallback for the post-onboarding "now what?" guidance.
- **`.stringsdict` plural rules for 5 hardcoded English `(s)` patterns.** AppViewModel (clipboard sources missing), AIRenameView ×2 (rename suggest / will-rename count), EnterpriseTeamView (member count), DuplicateFinderView (will-go-to-Trash count) used to render "5 파일s" / "5 ファイルs" in non-English locales because the code embedded `count == 1 ? "" : "s"`. macOS plural infrastructure (CLDR rules per locale) now picks the right form.
- **`Error.humaneMessage` extension** maps low-level Foundation / POSIX / NSURLError codes to localized user-facing strings. Falls through to `errorDescription` for `LocalizedError` types and to `localizedDescription` as last resort.
- **Viewer NSPanel windows now persist size + position across launches.** The Hex / Log / Git / EXIF / Compare / Dir Compare / Media / Docker / Git History / Process Map / Port Viewer / Theme Editor / 3-Way Merge / File Preview viewer windows used to open at the same default-centered + offset rect every time. They now derive a per-viewer autosave key from the title prefix (e.g. "Hex: foo.bin" → key "Hex"), so AppKit persists the frame and restores it on the next open.

### Changed
- **All ~112 user-facing error banners now route through `error.humaneMessage`** instead of `error.localizedDescription`. AppViewModel (26 sites), FileOperationManager (10), AIEngineViewModel (7), PanelViewModel (5), ConnectionViewModel (1), TeamSettingsView (4), TeamOnboardingSheet (2), AuditLogView (2), plus 55 sites across 43 view-layer files. Result: localized messages for `EACCES` / `ENOSPC` / `ENOENT` / `EBUSY` / etc. instead of raw English `localizedDescription` from the system.
- **93 semantic color literals migrated to DesignTokens.** `.foregroundStyle(.green / .red / .orange)` for success / error / warning intent now route through `DesignTokens.Colors.success / .error / .warning` so the status palette can be re-tuned in one place. Visual values unchanged (`#34D399` / `#F87171` / `#F59E0B`).

### Fixed
- **18 Xcode build warnings cleared.** PortViewerView's `errData` was a captured `var Data()` mutated from `Pipe.readabilityHandler` callbacks while the outer `Task.detached` owned the closure scope — Swift 6 strict concurrency flagged it as a real data race; wrapped in a lock-protected `ErrDataBox`. UnifylTests' `override func setUp() / tearDown()` were declared without `async throws` in `@MainActor` classes, breaking MainActor isolation; converted to async-throws variants. Cloud HTTP calls (Dropbox/Google/OneDrive — `post`/`patch`/`delete` × 8) had unused results that look like silent fails — made the discard explicit with `_ = try await ...`. Plus 1 var→let cleanup and 3 unused-let → `_` cleanups in tests.
- **Hidden-file toggle (⌘⇧.) now persists across launches.** `AppViewModel.showHiddenFiles` was a plain `var` initialised to `false`, so every relaunch reset it. Added a `didSet` observer mirroring the existing `splitRatio` / `bookmarks` persistence pattern (`@AppStorage` doesn't compose with `@Observable`'s init-accessor synthesis).
- **OAuth callback URL scheme now declared in `Info.plist`.** `OAuth2Configuration` ships `redirectURI = "com.unifyl.basic://oauth2/callback"` for Native Google Drive / Dropbox / OneDrive providers, but `CFBundleURLTypes` was missing — macOS had nowhere to route the callback, so the auth flow would hang forever. (Native OAuth providers are still gated behind `unifyl.enableOAuthPilot` while their client IDs remain placeholders.)
- **Smart quote / dash / period / text-replacement substitutions disabled app-wide.** macOS NSTextField default was ON, silently mangling file names typed into inline rename, ⇧⌘G Go to Folder, and the inline command bar. Per-app default, doesn't touch system-wide settings.
- **CustomTheme load + import use PersistenceBackup on schema drift.** `try?` was returning nil when the on-disk theme JSON failed to decode (typical after an upgrade adds a new color token), and the next `save()` overwrote the disk file with `[]`. Now stashes the corrupt file via `PersistenceBackup.stashCorruptFile`.
- **`applicationWillTerminate` flushes UserDefaults before quit.** Quick ⌘Q after a bookmark add could lose the entry on systems that hadn't auto-synced defaults yet.
- **URLSession `timeoutInterval`.** TeamSyncClient gets 15s (matches LemonSqueezyClient); IconThemeManager per-asset SVG fetch caps at 30s and the manifest JSON download at 60s.
- **A11y polish on tab bar + status bar.** TabBar's `xmark` close button gained `.accessibilityLabel("Close Tab")` (was announcing as generic "button"); the `pin.fill` and `cloud.fill` chips on the tab title and PanelStatusBar's optional toast icon gained `.accessibilityHidden(true)` because they're decorative.

---

## v1.2.1 — 2026-05-10

Patch release closing two more "shipped UI, missing gate or stale copy" gaps caught during a deep audit five days after 1.2.0 build 19.

### Fixed
- **`Ctrl+M` (Total Commander Multi-Rename alias) now goes through the Pro feature gate.** The keyboard shortcut opened the Multi-Rename sheet directly without the `isUnlocked(.multiRename)` check the menu and Command Palette already had — Free users could trigger a Pro feature for free via the alias. Now request-upgrade-sheet on Free, open-the-sheet on Pro.
- **Help / User Manual FAQ no longer cites the dropped 4-tier pricing model.** A leftover sentence from the v1.0-era pricing — "Requires the AI tier ($59.99) or higher." — sat in every shipped manual's FAQ even after the 1.2.0 build-17 sweep cleaned the Edition Comparison table. All 15 localized manuals now read "Included with Pro." in the user's language. Mirrors the rest of the now-2-tier pricing copy elsewhere in the app.

---

## v1.2.0 — 2026-05-01

Polish + UX clarity sweep across 19 surface areas (41 fixes / 25 additions / 7 changes), plus full UI translations for 13 additional languages.

> **Same-day respin builds (2026-05-05).** ShortVersionString remained `1.2.0` while CFBundleVersion bumped through 16 → 17 → 18 → 19 to fix shipped UI that had silent backends:
> - **build 16** — In-app Help / User Manual updated end-to-end for v1.2.0 (was v1.0 era), now shipped in **all 15 languages** (was English + Korean only). Fixes a Help locale bug where the WKWebView always rendered Korean regardless of system language (un-localized base `manual.html` masked lproj resolution).
> - **build 17** — Drops a v1.0-era 4-tier (FREE/PRO/AI/TEAM) Edition Comparison table from every shipped manual; current model is just Free + Pro, with all AI tools included in Pro.
> - **build 18** — Hides Tools ▸ Team Management… (menu + Command Palette) behind a `unifyl.enableTeamPilot` opt-in default. The team UI shipped publicly but the `TeamSyncClient` backend doesn't, so Send Invite silently no-op'd.
> - **build 19** — Hides the three "Native OAuth" connection types (Google Drive / Dropbox / OneDrive Native) from the New Connection picker — their `OAuth2Configuration` ships placeholder client IDs (`YOUR_GOOGLE_CLIENT_ID` etc.) so Authorize always failed PKCE handshake. The rclone-based variants stay visible. Settings ▸ Companion now shows an "iOS Companion app pending App Store" notice above the server toggle so users don't read "Enable Companion Server" + "0 paired devices" as a broken feature.
>
> Sparkle picks up each build-number bump.

### Added
- **Tab middle-click closes** (browser convention). Pinned tabs ignore middle-click so saved locations can't be lost.
- **Cloud chip on remote tabs.** Tabs sitting on a remote VFS (SFTP / S3 / WebDAV / OAuth cloud) show a small cyan `cloud.fill` icon so users see at a glance which tabs are local vs over the network.
- **Connections sidebar open/closed state persists** across launches.
- **Status bar shows "Space preview" hint** when the cursor is on a file — boosts Quick Look discoverability.
- **One rotating "Did you know?" tip per launch** in the status bar (pool of 12 tips). Opt-out via `defaults write … unifyl.showLaunchTips -bool false`.
- **Cursor item info in Finder style** in the status bar — "filename · 1.5 MB · Apr 15, 2026 14:30" when nothing is marked.
- **Recent Folders dropdown in the toolbar** (clock-arrow icon, same store as Go ▸ Recent Folders).
- **Filter field placeholder + tooltip teach the syntax** — "Filter — try *.png or /regex/".
- **Permission-denied panel banner offers a one-click "Open Settings"** jump straight to System Settings ▸ Privacy & Security ▸ Files and Folders.
- **Status-bar Free space refreshes every 10 s** instead of only on first appear.
- **Clipboard ⌘C / ⌘X / ⌘V show confirmation toasts** so the action is visible.
- **Onboarding slide 4 — "Pick a folder to begin"** with three concrete entry actions (drag from Finder / ⌘⇧G / ⌘K).
- **Help button in the toolbar** (`?` icon, ⌘?).
- **Empty-folder state suggests next actions** instead of just stating the obvious.
- **Folder Bookmarks can be reordered** by drag or right-click context menu.
- **Go ▸ Connect to Server… (⌘K)** — standard ForkLift / Cyberduck / Finder convention.
- **Sort By submenu now has keyboard shortcuts** (⌃⌥N / ⌃⌥S / ⌃⌥D / ⌃⌥K for Name / Size / Date / Kind).
- **Newly bound shortcuts**: File Permissions ⌥⌘I, File History ⌥⌘J, Theme Editor ⌥⇧⌘T, Download from Remote ⇧⌘↓, Upload to Remote ⇧⌘↑.
- **F-key labels in menus**: "Compress… (⌥F5)", "Extract to Folder… (⌥F9)", "Duplicate in Same Folder (⇧F5)", "New Text File + Edit (⇧F4)" — bindings always worked, the labels now make them discoverable.
- **Full UI translations for 13 additional languages** — Japanese, Simplified Chinese, Traditional Chinese, German, French, Spanish, Brazilian Portuguese, Italian, Russian, Turkish, Arabic, Thai, Vietnamese — each expanded from a 57-key starter to the full 343-key surface English and Korean already shipped. Pro upgrade sheet, Settings panes, Audit Log, Team Management, AI tools, onboarding, error messages, and About view all native per locale.

### Changed
- **Destructive confirmations now follow a "name what + offer the safer alternative" pattern.** Permanent delete (⇧F8), Port Viewer Force Quit, and Duplicate Finder bulk delete each name the target and recommend the safer route ("Use F8 instead to move to Trash safely").
- **Pro upgrade sheet explains what the locked feature does, not just its name.** 30+ Pro features got a `shortDescription`. Headline names the trigger; body answers "what does this thing do?".
- **Trial-active chip on the upgrade sheet** — orange hourglass capsule reads "Free trial active · N days remaining".
- **Toolbar Back / Forward / Up disable when there's nowhere to go**, with a tooltip explaining why.
- **Toast / status messages name the file and the action result** — "Cleared all tags from 'file.txt'" instead of "Tags removed: file.txt".
- **Move-to-Trash confirmation reads as a question, not an interrogation** — "Move 'filename' to the Trash? You can restore it from the Trash if you change your mind."
- **Settings ▸ Timing labels rewritten in plain language** — "Spring-loaded folder delay" → "Folder hover-to-open delay".

### Fixed
- **Folder move appearing "to do nothing" after a stuck drag flag.** Added a 10-second watchdog so the panel always recovers if AppKit's `endedAt` callback is missed.
- **File drag in CloudStorage / iCloud / OneDrive folders no longer "snaps back" mid-drag.** Cloud-status monitor short-circuits when status hasn't actually changed.
- **`FileTableView` defers `updateItems` while a drag session is active** — background updates from the file watcher / folder-size calc / git status no longer abort the drag.
- **Bookmark row reorder works on the row content, not just the separator** — replaced `List` + `.onMove` with `ScrollView` + per-row `.draggable`.
- **Status bar item count now matches the size total** — both numbers come from a single cached pass that excludes the synthetic `..` row.
- **Delete now refreshes the inactive panel too** — when both panels point at the same directory, both reload.
- **⌘F now toggles the toolbar filter** — pressing it again clears and returns focus.
- **New Folder (⌘N) and New Text File (⇧F4) are now undoable via ⌘Z.**
- **Pasting from the clipboard skips deleted sources cleanly** instead of bailing on the first miss; surfaces a humane message naming the missing files.
- **Corrupt `unifyl_file_history` JSON no longer silently wipes the user's full Recent-Files list** — routes through `PersistenceBackup.stashCorruptUserDefaultsBlob` recovery.
- **Theme preset switch invalidates the file-table row cache** so colours don't lag.
- **FTP transfers no longer hang forever when the server stalls mid-stream** — added `--max-time 300`.
- **Anonymous FTP via saved connections now actually connects** — `--anonymous-ftp` was an rclone flag pasted into curl; replaced with `-u anonymous:anonymous@unifyl.local`.
- **Failed copy no longer leaves a half-written destination file on disk.**
- **`cd ~/Documents` (and any tilde-prefixed path) now works in the inline command bar.**
- **Go to Folder (⇧⌘G) accepts paths copied from Terminal or Finder** — strips `file://` prefix, unescapes `\ `.
- **Status-bar total size no longer recomputes O(N) on every render** — cached and refreshed only on `items.count` change.
- **Filter that hides every item now shows "No Matches" with a Clear Filter button** instead of "Empty Folder".
- **Cancelling a running file operation from the queue bar actually stops it.**
- **Connections sidebar rows are click-anywhere and keyboard-activatable** with proper VoiceOver labels.
- **Toolbar buttons have proper VoiceOver labels** — Back / Forward / Up / Bookmarks / Connections / Hidden Files / font-size were icon-only with `.help(...)` tooltips that VoiceOver doesn't read.
- **Korean translations added for Git Panel / AI Classify / Checksum / About surfaces** — buttons that were appearing in English under Korean system locale.
- **AI Classify empty state no longer renders broken plurals in non-English locales** — separate templates for `Analyse 1 file …` vs `Analyse %d files …`.
- **Settings ▸ Keyboard Shortcuts ▸ Reset All / Reset Category now confirm** before destroying customisations.
- **Cancel button on the file-operation progress dialog reflects the press immediately** — title flips to "Cancelling…" and the button disables.
- **Overall progress bar can no longer jump backward between files** — clamped monotonic.
- **Loading spinner no longer flashes on fast directory loads** — debounced 250 ms.
- **Spring-loaded folder no longer auto-opens the wrong folder** when the listing mutates mid-drag.
- **`UnifylFileError` and `VectorIndexError` conform to `LocalizedError`** — no more "error 4" raw enum dumps.
- **Right-click on a file moves the cursor to the clicked row** (TC parity).
- **Selection survives switching to another window and back** — remap by URL across the listing swap.
- **Stale error banner clears on each directory reload** — no more sticky red banner across navigation.
- **Inline rename commit returns keyboard focus to the file table.**
- **⌃⇥ tab cycling lands keyboard focus back on the file table** even if a filter field had it.
- **Closing a tab clamps `cursorIndex` to the surviving tab's item count** — no more silent arrow-key no-ops.

---

## v1.1.0 — 2026-04-30

Quality + standards-compliance release. Big focus on legacy-format
compatibility, Total Commander parity, and silent failures that had
been swept under the rug.

### Added
- **Legacy CJK ZIP filename auto-decoding.** Chinese (CP936/GBK), Japanese (CP932/Shift-JIS) and Korean (CP949/EUC-KR) ZIPs created on legacy Windows now decode correctly. Previously Chinese ZIPs (e.g. `新建文件夹.zip`) garbled into Korean jumble (`劤쉔匡숭셸`) because the decoder always tried EUC-KR first; the new decoder trusts UTF-8 when bytes parse cleanly and otherwise scores GBK / EUC-KR / Shift-JIS candidates by Hangul / Kana / Hanja distribution.
- **HWP / HWPX → PDF with Hancom-app fallback.** When LibreOffice's HWP filter rejects a file (embedded objects, password sections, newer-than-5.0 features), the alert now offers a one-click "Open in Hancom" button when Hancom Office, Hancom Viewer, Hancom Office Hangul, 한컴오피스 or Polaris Office is installed.
- **Main window remembers its size and position across launches.** AppKit's frame-autosave (key: `NSWindow Frame UnifylMainWindow`) wired in via a one-shot NSViewRepresentable bridge.
- **Overwrite confirmation when extracting archives or copying out of them.** Same Skip / Rename / Overwrite dialog used by normal copies, with "Apply to all remaining conflicts" defaulting on.
- **Archive entry timestamps preserved on extract.** ZIP DOS times + 7z `Modified =` fields decoded in local timezone and restored via `setAttributes`. Fixes the "extracted file is 9 hours off" symptom on KST machines.
- **`make build-fast`** parallel SwiftPM build (8.0s → 0.5s no-op rebuild) and **`make doctor`** environment pre-flight check.

### Changed
- **F2 = Inline Rename** (Total Commander standard). Refresh moved to `⌘R`. Shift+Arrow now extends the text selection inside the rename field; ⌘A selects all; Esc cancels.
- **F3 = Viewer Window** that survives app switching (Preview-app style). Quick Look stays on `Space`.
- **F7 New Folder positions the cursor on the new folder** so Enter / F2 / ⌘↓ act on it without an extra search step.
- **Function-key bar height bumped** 18 → 26pt; font 11 → 12pt for legibility on Retina.
- **EXIF Editor uses cursor fallback** — point at an image without multi-selecting and the editor opens with that file (was opening at "0 image(s)").
- **Sheet padding tokenised** — design-system Spacing scale across all modals.
- **Design tokens grow** semantic colors (success / warning / error / info), shadow scale (card / popover / modal), text 4-tier (added `textTertiary`), `bgSelectedActive` for the focused panel's selection, and a `focusRing` token.

### Fixed
- **Drag initiation regression** that an earlier audit's `@MainActor` annotation on `UnifylTableView` had silently introduced — reverted with a sentinel comment so it doesn't get re-introduced.
- **Sparkle update auto-detection** when migrating from very old builds (1.0.7).
- **Saved remote connections + recorded macros** survive schema changes (`PersistenceBackup` helper preserves the corrupt blob to a timestamped sidecar before the next save can clobber it).
- **Multi-file remote download / upload** accumulates per-file failures into a "3 of 10 failed:" summary instead of last-error overwrites.
- **`LocalFileSystem` errors** no longer all collapse to "directory not found"; permission denied / I/O errors / network unreachable each get distinct typed errors.
- **`GitStatusProvider` cache eviction** — was append-only behind a 5s TTL; now caps at 256 entries with TTL-based pruning.
- **Cloud-status `lstat` skipped** outside iCloud-rooted paths (huge listing-time win on 100K-file local directories).
- **Folder-size flush** O(N×M) → O(batch_size) via URL→index snapshot.

---

## v1.0.7 — 2026-04-19

Major archive rework + Total Commander-style selection modifiers + AI onboarding + HWPX fallback, and 8 bug-hunt fixes that landed the same day.

### Added
- **Right-drag selection (Total Commander style)**: hold right mouse button and drag to mark files. The cursor tracks the pointer so you can see where the drag will land, and **sequential drags accumulate onto the existing marks** instead of replacing — start on an unmarked file to add a range, or on a marked file to subtract one.
- **Shift / Cmd / Ctrl + click** in the file list: Shift-click range-marks from the current cursor to the clicked row (Finder-style); Cmd-click or Ctrl-click toggles the clicked row's mark without disturbing existing marks. Both ⌘ and ⌃ are accepted so macOS-Finder users and Total Commander veterans get the same result.
- **Bundled 7zz binary** (~5.6 MB universal Mach-O, LGPL-2.1) in the app package. Password-protected archives, WinZip AES, LZMA, and PKZIP 5.1+ archives now open without requiring `brew install p7zip`.
- **Password-protected archive extraction**: new `Password-Protected Archive` prompt (SecureField, autofocus, Return-to-extract) used both when extracting a whole archive and when copying selected entries out via F5 / F6. Wrong password shows "Incorrect password" and re-opens the prompt.
- **Wrapper-folder unwrap**: zips that package a file inside a same-named folder (`X.hwp/X.hwp` — common for HWP, Numbers, Keynote, Pages, Sparkle xcframework wrappers) now extract as a single file at the destination. macOS bookkeeping siblings (`__MACOSX`, `.DS_Store`, `._*` AppleDouble) are discarded silently; real user-created siblings prevent the unwrap.
- **Drop external files onto an archive row** to add them into the archive at its root. ZIP / 7z / TAR families are valid drop targets; the row highlights during the drag.
- **Hancom / Polaris Office passthrough for HWPX → PDF**: when LibreOffice's HWP filter fails on an HWPX file (the 2010+ XML format LibreOffice doesn't natively support), Unifyl shows an **Open in `<installed-app>`** button. Detected apps: Hancom Office (any year), Hancom Viewer, Hangul.app, the Korean-named bundles, and Polaris Office v9+. When none are installed, the button opens hancom.com's download page.
- **Recent Folders** menu under `Go` — frecency-ranked list (visit count × 7-day half-life decay) of the last 40 directories the user navigated to. Top 12 live entries display with a `Clear Recent Folders` button; paths that no longer exist are filtered out.
- **AI Semantic Search onboarding**: first-time users who invoke AI search while the index is empty see a focused pitch card (local / concept-based / fast / controllable) with `Index Home Folder`, `Choose Folder…`, and `Skip for now` buttons. Dismissal remembered in UserDefaults.
- **Live keyboard-shortcut sync** — remapping any of the 120+ shortcuts in Settings updates the macOS menu-bar indicator immediately. No quit-and-relaunch required.
- **Theme Editor as an independent window** (via `ViewerWindowManager`, movable/resizable/multi-instance) with a new **Apply as Active Theme** button and **Live Apply** toggle for real-time preview.
- **Cursor color theme token** — distinct from selection color. Single-row focus is drawn with a 3-px left-edge stripe in the theme's cursor color, matching the Theme Editor's preview.

### Changed
- **Inside-archive F5 / F6 routing**: pressing F5 / F6 on files browsed inside an archive now routes through `copyFromArchive` / `moveFromArchive` (extract via 7zz into a scratch dir, relocate to destination). Previously the operation fell through to the regular file-copy path which handed synthetic archive URLs to FileManager — at best a no-op.
- **Destination path resolution for single-item archive extraction**: `FileOperationConfirmView` passes `destinationPath/<filename>` in the single-item rename form, which archive extraction used to treat as a parent directory and then append `<filename>` again — producing the `destination/X.hwp/X.hwp` wrapper folder users kept reporting.
- **ZIP extraction prefers bundled 7zz over `ditto`**: `ditto -xk` wraps certain zips (especially CJK-named single-file archives) with an extra directory layer that doesn't match the zip's central directory. 7z reads the CD the same way Unifyl does, so the extracted tree matches the archive listing.
- **Move-from-archive removal enumerates the full entry list**: `zip -d` doesn't support glob patterns (POSIX Info-Zip matches entry names literally), so the previous `dir/*` hack silently left directory children inside the archive after a move. Now collects every entry path with the removed directory's prefix for literal removal.
- **Archive extraction progress toast**: long extractions post `📂 Extracting …` / `📂 Moving …` / `📦 Adding …` to the notification bar while running and clear on completion so the UI never looks frozen.

### Fixed
- **Theme Editor "Apply" silently did nothing** when the custom theme's id wasn't one of the 13 built-in presets. `ThemeManager.currentTheme` now falls back to the custom-theme store when the selected id isn't a preset, and a revision counter bumps on every activation so `NSViewRepresentable` wrappers refresh correctly.
- **Theme Editor crash** when opened as the independent window — `ViewerWindowManager`'s fresh `NSHostingView` does not inherit the main window's SwiftUI environment, so `ThemeEditorView`'s `@Environment(ThemeManager.self)` tripped a fatal "No Observable object" error on first render.
- **Pre-1.0.6 `.ultratheme` files** now decode cleanly via a backward-compatible parser (legacy `textHex` / `selectionHighlightHex` mapped to new field names; missing surface/altRow/cursor/textSecondary synthesised from accent/background).
- **`unwrapWrapperFolder` no longer destroys real user siblings** — previously the multi-child path would find a matching file, moveItem it aside, removeItem the whole wrapper dir (quietly losing every other file), then moveItem the match back. Now only promotes when the only real children (after ignoring `__MACOSX` / `.DS_Store` / `._*`) are either a single same-named file or a single child of any name.
- **`collapseSingleSameNamedChild` depth guard** — a malicious archive with `X/X/X/X/…` nested same-named dirs no longer loops forever; bounded to 64 layers.
- **`ArchivePasswordSheet` dismiss race** — stopped calling `@Environment(\.dismiss)` alongside `ui.isArchivePasswordOpen = false`; the binding alone drives dismissal. The double-flip was collapsing the retry-on-wrong-password re-open.
- **`preflightExtractionSafety` dead code removed** — used to log "blocked archive" without throwing, leaving the attack archive still to extract. The real guard (`preflightOrThrow`) was already called from every extract path.

### Testing
- Added 8-test `ArchiveEngineTests` suite covering format detection, password probing, plain/encrypted/Korean-filename extraction round-trips. All pass.

---

## v1.0.5 — 2026-04-18

### Fixed
- **Live LemonSqueezy checkout**: builds up through 1.0.4 shipped with LemonSqueezy Test-store credentials, so the checkout page showed "Test mode is currently enabled" and real cards could not complete a purchase. 1.0.5 is wired to the Live store — purchases now process normally. Users who attempted to buy on 1.0.4 saw no charge on their card.

### Changed
- **Tab bar / path bar chrome unified** — both rows now share a single background and 28 px height, removing the visible seam between them.
- **Theme tokens applied to chrome** — panel background, folder tree, active-panel edge indicator, toolbar status badge, command-line output, and onboarding CTA now follow the selected theme instead of raw AppKit semantic colors. Non-"System Default" presets now visibly tint every piece of chrome.

### Added
- **`EmptyStateView` component** — reusable empty-state presentation (icon + title + optional message + optional CTA) used by empty folders, Smart Folder, advanced search with no matches, and Git panel states (not a repo, working tree clean, no diff selected).

---

## v1.0.4 — 2026-04-18

Large consolidation release: four full scan passes across the codebase landed dozens of silent-failure fixes, data-integrity guards, and accessibility improvements, plus a native PRO badge system on menu items and real theme-system expansion.

### Added
- **Full theme system** — every visible surface (backgrounds, alternating rows, borders, text hierarchy) now follows the selected theme. 12 built-in presets across light/dark (Classic Navy, Midnight, Nord, Solarized Dark/Light, Dracula, One Dark, Gruvbox, Rosé Pine, GitHub Light, High Contrast, Unifyl Dark Pro) + full Theme Editor with Import / Export of `.ultratheme` files.
- **PRO badges on menu items** — menu items tied to Pro features now show a small native `NSMenuItemBadge` on Free tier (auto-hidden on Pro).
- **File size gauges for files** — file list rows now show a background gauge proportional to file size (separate scale from folder size gauges).

### Fixed (respin builds 5 → 6 → 7 → 8)
- **Respin 6 — "Check for Updates…" stuck disabled**: the menu item's `.disabled` modifier was wired through a KVO-mirrored view model that sometimes latched at `false`, permanently greying out the button. Button is now always clickable; Sparkle's internal session guard prevents double-check.
- **Respin 7 — crash navigating to the top-level folder**: `GitStatusProvider.runGitCommand` passed the panel's `currentPath` directly into `Process.currentDirectoryURL`, which raises `NSInvalidArgumentException` if the URL isn't a file URL or if the path contains unresolved `..` segments. Guards added for both conditions.
- **Respin 8 — `file:///..` crash from `goUp` at root**: build 7's guards still let Foundation reject `Process.currentDirectoryURL` because `deletingLastPathComponent()` on `/` returns `/..`. `GitStatusProvider` now normalises via `.standardizedFileURL` before assignment; `PanelViewModel.goUp` bails when already at `/`.

### Fixed
- **Mirror Active Panel / Back / Forward / Cmd+R in Smart Folder & archives**: all used to do nothing silently because `PanelViewModel.navigate` bails inside special modes. Each now exits the mode first, then navigates.
- **F3 (Preview) / F4 (Edit) fallback**: now use cursor item when nothing marked (project-wide `selectedOrCursorItems` rule).
- **AI Smart Tag / Classification apply** — tag-assignment failures (sandbox / permission / disk errors) were silently swallowed by `try?`; now logged and surfaced via `aiError`.
- **Archive tar removal** — partial-failure silent rollback replaced with accumulated-failure throw.
- **VectorIndex schema migration** — silent `try?` on `ALTER TABLE` replaced with `Logger.fault`-level error.
- **LLM model update check / Automation manager load / Script library install** — every `try?` replaced with a logged specific error.
- **Per-sheet state leakage** — Multi-Rename, Regex Rename, AI Rename, Advanced Search all reset on `.onAppear` to prevent ghost state.
- **Duplicate Detector hardlink guard** — hardlinks to same inode no longer grouped as "duplicates" (was destroying the underlying file on bulk-delete).
- **AudioPlayer timer leak** — `Timer.scheduledTimer` replaced with `DispatchSourceTimer` that `nonisolated deinit` can cancel.
- **Circular symlink traversal** — file enumeration now tracks `(st_dev, st_ino)` to detect cycles.
- **Zip-slip / decompression bomb pre-checks** — archives inspected before `ditto`/`tar`/`7z` runs; `>50×` and `>2 GiB` claims rejected with actionable error.
- **AppleScript injection via malicious filename** — PDF convert sheet's AppleScript interpolation now escapes `\`, `"`, `\n`, `\r`.
- **Regex ReDoS in Advanced Search** — `NSRegularExpression` (bounded backtracking) + 4 KB filename cap.
- **OneDrive `idCache` staleness** — mutating operations invalidate cache entries for affected URL and descendants.
- **Case-insensitive rename** (`Photo.jpg` → `photo.jpg`) — `(st_dev, st_ino)` self-collision check allows the 2-step staging path.
- **Undo move / copy with rename-on-conflict** — history records carry actual per-source destinations so renamed-suffix files are correctly reversed.
- **Workspace JSON schema evolution** — every field is now optional with defaults + explicit `schemaVersion`. A new required field no longer wipes the user's tab layout on upgrade.
- **KeyBindingManager orphan customizations** — renamed commands now preserve the binding in `orphanedCustomizations` instead of silently dropping it.
- **PanelViewModel tab-close race** — async load now captures tab UUID instead of index, re-resolves after every await, and bails cleanly if the tab was closed.

### Security
- **Markdown preview XSS** — `WKWebView.loadHTMLString` now sanitises `javascript:` / `vbscript:` / `data:text/html` schemes, inline `on*=` handlers, and `<script>` blocks. Content-Security-Policy header applied. `baseURL = nil` prevents relative-path escapes.
- **License trial clock-rollback** — wall-clock ratchet persists the highest observed time to Keychain; clock-rollback attempts are capped.

### i18n
- **CJK dictionary-order sort** — Korean/Japanese/Chinese names now sort as users expect (via `localizedStandardCompare`) instead of by Unicode codepoint.
- **Turkish / Greek case folding** — filter searches use `localizedCaseInsensitiveContains` instead of `.lowercased().contains()`.
- **File-copy speed readout locale** — German/French users now see "1,5 GB/s" correctly.
- **CommandPalette NFC / NFD match** — queries typed composed match titles stored decomposed.

### UX
- **Inline Terminal PATH** — now uses zsh login shell (`-l`), so Homebrew / nvm / pyenv / rbenv paths from `~/.zprofile` are visible.
- **Password-protected PDF preview** — actionable placeholder with "Open in Preview" button instead of a blank pane.
- **Text preview size cap** — 5 MB cap with "Open in TextEdit" fallback prevents UI freeze on multi-GB log files.
- **Text preview encoding detection** — BOM sniffing for UTF-16/UTF-32, Windows-1252 fallback for Windows-generated text.
- Accessibility: SSH tunnel / Docker status icons now include SF Symbol overlay for color-blind users; hex editor / HTML preview / archive extract dialog all have proper VoiceOver labels.

---

## v1.0.3 — 2026-04-17

Large-scale quality release. Focus areas: data integrity, Swift 6 concurrency safety, Korean/CJK filename correctness, Total Commander keyboard compatibility, and discoverable UI.

### Added
- **Total Commander key compatibility**: F2 = Rename, Shift+F5 = Duplicate in same folder, Alt+F5 = Pack, Shift+F9 = Pack (alt), Alt+F9 = Unpack, Shift+F4 = New text file + edit, Ctrl+U = Swap panels, Opt+← / Opt+→ = Copy path to opposite panel (remapped from Ctrl+← / Ctrl+→ because of the macOS Mission Control reservation), Alt+Shift+Enter = Compute folder sizes, Ctrl+\ = Volume root, Ctrl+B = Branch view, Ctrl+M = Multi-rename alias, Insert = Toggle select + advance cursor.
- **Volume / drive picker** in the toolbar — click the external drive icon to switch the active panel between any mounted volume.
- **Bottom terminal toggle button** in the function-key bar so users discover Cmd+Opt+T.
- **Toolbar status center** — product name + version + Free/Pro capsule + active-panel selection/free-space summary.
- **HWP / HWPX → PDF** conversion via LibreOffice's HWP import filter.
- **Terminal pin / follow mode** (respin) — every session defaults to 🔒 pinned; click the lock to switch to ⇆ follow mode where the cwd tracks the active panel.

### Changed
- **Pro price**: $49.99 → **$39.99**.
- Incremental backup: failed files tracked individually with reason + "Retry Failed" button.
- Sparkle auto-update failures now show an actionable "enable App Management" dialog with a one-click Settings link.
- First launch one-time prompt guides users to enable App Management for auto-updates.

### Fixed (critical)
- **Checksum verification**: typing `"error"` into the verify field falsely matched files where the checksum computation errored. Error states now isolated from hash strings.
- **Mass-delete risk**: `DirectorySyncEngine` / `DiffEngine` swallowed `contentsOfDirectory` errors via `try? … ?? []`, making a permission-denied folder look empty and generating a mass-delete plan under one-way sync. Both engines now throw.
- **Silent move failures**: AI Organization "Apply recommendation" used `try? fm.moveItem`, so failed moves vanished while UI claimed success. Failures are now surfaced per-recommendation with a Retry button.
- **Duplicate false positives**: Vision FeaturePrint failure was being treated as `distance = 0`, flagging unrelated images as identical.
- **FSEvents use-after-free**: `PluginFSEventsWatcher` context pointer lifetime fixed (passRetained + explicit release on stop).
- **NSFileCoordinator race**: concurrent `.cancel()` from three tasks serialized through a lock-held `CoordinatorBox`.
- **Enterprise audit log compliance**: `AuditLogger` silently swallowed persistence failures (SOX/GDPR incident). Now emits `Logger.fault`.

### Fixed (CJK / i18n)
- **Korean filename corruption on cloud**: APFS stores CJK filenames in NFD, but S3, Dropbox, OneDrive, WebDAV, SMB, SFTP, FTP, and Google Drive all store NFC. Added `String.asRemoteFilename` normalization to every remote adapter — Korean/Japanese/Chinese filenames round-trip correctly.
- **Legacy CJK text preview**: Text viewer and AI content extractor only tried UTF-8 and isoLatin1, turning EUC-KR / CP949 / Shift-JIS / GB18030 / Big5 files into mojibake. Added statistical encoding detection with CJK fallback chain.

### Fixed (respin build 4)
- **Auto-update configuration lost** in the earlier 1.0.3 build: `project.yml` contained a duplicate orphaned `info:` block that clobbered Sparkle settings during `xcodegen generate`, shipping without `SUFeedURL` / `SUPublicEDKey`. Users on the earlier 1.0.3 must reinstall from the replaced DMG to regain auto-update capability.

### Developer
- DEBUG builds bypass the login keychain and use `~/Library/Application Support/<bundle-id>/debug-keychain.json` instead — eliminates the "wants to access key 'Unifyl'" prompt on every rebuild.

---

## v1.0.2 — 2026-04-16

Sparkle re-signing infrastructure fix. Sparkle nested binaries (Autoupdate, Installer.xpc, Downloader.xpc) now re-signed with `--preserve-metadata=entitlements,flags` to preserve the `com.apple.application-identifier` entitlement — without it, auto-update failed at the "launch installer" step with a generic error.

---

## v1.0.1 — 2026-04-15

Bug-fix release following v1.0.0 launch.

### Security
- Feature gates added to all 47+ Command Palette Pro commands
- Feature gates added to 9 right-click context menu Pro actions
- Feature gates added to Ctrl+S, Ctrl+H, Ctrl+P keyboard shortcuts
- Developer menu Git Panel, Git History, Log Viewer properly gated
- Trial timestamp moved from UserDefaults to Keychain (tamper-resistant)
- Trial expired ratchet prevents clock manipulation bypass

### Stability
- AdvancedSearch: file enumeration moved to `Task.detached` (no UI freeze)
- FolderHeatmap: file limit applied during enumeration (memory fix)
- SmartFolder: async file attribute loading
- ThumbnailGrid: LRU cache + async image loading
- FileMonitor: weak wrapper prevents use-after-free crash
- LogViewer: cancel DispatchSource before closing FileHandle
- IncrementalBackup: atomic file replacement
- DockerExplorer: 1-second debounce on edit sync

### UX
- Delete confirmation dialogs for Advanced Search and Connections
- File operation error handling (copy/move/delete report failures)
- Paste and batch rename register undo history
- Cursor position preserved per tab
- Smart Folder X button properly exits mode
- Ctrl+S adds file to cart + opens Smart Folder panel
- Menu items disabled when no files selected
- About view links point to correct URLs
- Writing Tools and AutoFill removed from Edit menu
- System window tabs disabled

### Landing Page
- Cloud provider claims updated (removed unimplemented OAuth providers)
- Shortcut count corrected (110+)

---

## v1.0.0 — 2026-04-13 — Initial Release

First public release. Covers the core feature set (see other wiki pages for each area):

- Dual-pane file management (single/dual/triple/free-split layouts, tabs, workspaces)
- AI-powered semantic search, auto-classification, smart tagging, AI rename
- Archive virtual folders (ZIP, 7-Zip, TAR, GZ, BZ2, XZ, RAR, ZSTD)
- File comparison (text diff, binary HEX, image overlay, directory recursive)
- 3-Way merge (diff3-based conflict resolution)
- Directory sync (bidirectional/one-way, local↔remote)
- Multi-rename with regex / numbering / EXIF / AI
- Command palette (Cmd+Shift+P) with natural-language commands
- Inline terminal with variable insertion
- Plugin system (6 types: Viewer, Packer, Content, FileSystem, Action, AI)
- 110+ keyboard shortcuts, customizable via Settings
- Remote connections: FTP/SFTP/FTPS, WebDAV, SMB, AFP, NFS
- Cloud: Google Drive, Dropbox, OneDrive, iCloud, Amazon S3, Backblaze B2, GCS, Azure Blob
- Developer tools: Git integration, Docker container file editing, SSH tunnel manager
- Sparkle auto-update, 12 built-in themes
