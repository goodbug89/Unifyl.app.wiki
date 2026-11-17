# Auto-pilot

> 🇰🇷 [한국어로 보기 (Read in Korean)](Auto-Pilot-ko)

Auto-pilot watches your Downloads folder — and any other folder you add — and proposes where each new file belongs. **Nothing moves until you approve it**, and every move is one **⌘Z** away. It is a Pro feature, new in 2.0, and off until you switch it on.

---

## Table of Contents

- [How it works](#how-it-works)
- [Turning it on](#turning-it-on)
- [The Auto-pilot Inbox](#the-auto-pilot-inbox)
- [What it proposes, and what it never touches](#what-it-proposes-and-what-it-never-touches)
- [How it learns](#how-it-learns)
- [Privacy](#privacy)
- [Troubleshooting](#troubleshooting)

---

## How it works

1. **A file arrives** in a watched folder. Files that were already there when you switched Auto-pilot on are left alone (you can ask for them — see *Propose existing files* below).
2. **It waits for the file to finish.** A file has to stop growing for 3 seconds. Browser downloads in progress (`.crdownload`, `.download`, `.part`, `.partial`) are ignored, and an empty placeholder — Firefox creates the final name empty while it writes — waits until it holds data.
3. **It works out what the file is and where it fits.** The same on-device classifier and folder profiles that power [AI Folder Suggestions](AI-Features) compare the file with the folders you already keep things in. Names the English word model cannot read — Korean, Japanese, Chinese, `IMG_4021.HEIC` — are matched on the names themselves: a file goes where the folder's name, or several of the files already in it, look like it. Sharing an extension is not a match by itself.
4. **It proposes a folder, or stays quiet.** Below 55% confidence there is no proposal. The confidence shown is capped at 95%, and drops when the runner-up folder is close behind.
5. **You approve** in the Auto-pilot Inbox. The file moves off the main thread; a name that is already taken lands as "name 2". The landing is recorded, so **⌘Z** puts it back exactly.

## Turning it on

**Settings ▸ General ▸ Auto-pilot ▸ Tidy watched folders automatically.**

- Switching it on is where Pro is checked; a free install shows the upgrade sheet there, not on the first proposal. Approving checks the licence again at that moment.
- **Watched folders** starts with ~/Downloads. **Add Folder…** adds the Desktop, a messenger's receive folder, a scanner drop — every watched folder feeds the same inbox. A watched folder is never a destination.
- In the Mac App Store edition, folders you add keep their access across relaunches.

## The Auto-pilot Inbox

**Tools ▸ Auto-pilot Inbox…**, the command palette, or the proposal count in the toolbar.

Each row reads *file → folder*, how well it matches, and why ("6 related file(s) in this folder").

| Action | Mouse | Keyboard |
|---|---|---|
| Approve one | **Approve** | **↩** on the highlighted row (one press, one file — holding it does not repeat) |
| Dismiss one | **Dismiss** | **⌫** on the highlighted row |
| Approve or dismiss everything | **Approve All** / **Dismiss All** | — |
| Close | **Close** | **Esc** |
| Undo a move, or a whole Approve All | — | **⌘Z** |

- **Propose existing files** asks Auto-pilot about the files that were already in the folder before you switched it on.
- The line at the bottom reports what happened: "Moved *invoice.pdf* to *Clients* — ⌘Z undoes it", or why a move failed. A move that fails stays in the inbox with the reason, so you can fix the cause and approve it again. **Approve All** reports how many moved.
- With VoiceOver, each row is read as one sentence — file, folder, match and reason — and its Approve and Dismiss buttons name the file.

## What it proposes, and what it never touches

**Destinations** are Documents, the Desktop and your bookmarked folders, and the folders inside them. A top-level folder with no subfolders is a destination itself; a subfolder wins whenever it is close behind.

**Never touched:**

- **~/Pictures, ~/Movies and ~/Music** are never read and never proposed — reading them is what triggers macOS's Photos permission prompt.
- **Messenger and browser receive folders** — KakaoTalk, WeChat, LINE, Daou, Whale, Telegram, Slack — are never proposed as destinations.
- **Watched folders** are never destinations.

**No single folder takes over a batch.** One pass sends at most eight files to the same folder, counting proposals already waiting, so **Approve All** cannot pour a whole download session into the one folder that happens to hold the most documents. The files that did not fit are proposed once the inbox has room.

## How it learns

- **Approving** a file-and-folder pairing makes it more likely next time.
- **Dismissing the same kind of proposal twice** silences it — Auto-pilot stops asking. A dismissal counts in every watched folder.
- **A file you put back with ⌘Z** is not proposed again.
- Rule memory and waiting proposals survive a relaunch. A damaged store is set aside, not silently dropped.
- Changing a setting restarts Auto-pilot without losing a file that was still downloading; it is proposed once it settles.

## Privacy

Everything runs on your Mac with the same local models as the rest of Unifyl's [AI features](AI-Features). No file, name or embedding leaves the machine.

## Troubleshooting

**Nothing shows up.** Check that Auto-pilot is on (the inbox says so when it is off, with an **Open Settings** button). Only files that arrive after switching it on are watched — use **Propose existing files** for the rest. A file that matches no folder with at least 55% confidence gets no proposal.

**A watched folder cannot be read.** The inbox reports it instead of treating the folder as empty, so its files are not all proposed again when it comes back.

**It keeps proposing the wrong folder.** Dismiss that proposal twice and that kind of file stops going there.

---

See also: [AI Features](AI-Features) · [Pro and Licensing](Pro-and-Licensing) · [Settings](Settings)
