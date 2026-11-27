# Developer Tools

Unifyl includes a comprehensive suite of developer-oriented tools that transform it from a file manager into a powerful development workstation. These tools live in the **Tools > Developer** submenu (the terminals are in the **View** menu). The Log Viewer, Process File Map, Port / Socket Viewer and Docker Container Explorer open as independent floating windows; the SSH Tunnel Manager and File Monitor open as sheets.

---

## Table of Contents

1. [Inline Terminal](#inline-terminal)
   - [Opening the Terminal](#opening-the-terminal)
   - [Variable Insertion](#variable-insertion)
   - [Shell and Working Directory](#shell-and-working-directory)
2. [Log Viewer](#log-viewer)
   - [Opening a Log](#opening-a-log)
   - [Color-Coded Log Levels](#color-coded-log-levels)
   - [Keyword Filtering and Highlighting](#keyword-filtering-and-highlighting)
   - [Pause, Resume, and Auto-Scroll](#pause-resume-and-auto-scroll)
3. [Process File Map](#process-file-map)
   - [By Process View](#by-process-view)
   - [By File View](#by-file-view)
4. [Port / Socket Viewer](#port--socket-viewer)
   - [Port Table](#port-table)
   - [Detail Pane](#detail-pane)
   - [Kill Process](#kill-process)
5. [SSH Tunnel Manager](#ssh-tunnel-manager)
   - [Tunnel Profiles](#tunnel-profiles)
   - [Starting and Stopping Tunnels](#starting-and-stopping-tunnels)
6. [Docker Container Explorer](#docker-container-explorer)
   - [Container List](#container-list)
   - [File Browser](#file-browser)
7. [File Monitor](#file-monitor)
   - [Event Types](#event-types)
   - [Filtering Events](#filtering-events)
8. [Feature Tier](#feature-tier)
9. [Screenshots](#screenshots)

---

## Inline Terminal

Unifyl provides an inline terminal that is tightly integrated with the file manager. It supports a powerful variable insertion system that lets you reference the current file, directory, and selection directly in your commands.

### Opening the Terminal

- **View > Terminal Panel** (`Opt+Cmd+T`): a terminal panel at the bottom of the window, with tabs (**+** adds one)
- **View > Quick Terminal** (`` ` ``): a drop-down terminal that slides from the top of the window
- `Ctrl+Return` in the file list inserts the shell-escaped paths of the selected files into the terminal (opening the Terminal Panel if neither terminal is showing)
- Dropping a file onto the terminal inserts its shell-escaped path

The terminals are not available in the Mac App Store edition.

### Variable Insertion

Before a command runs, Unifyl replaces these `$` tokens. A file name never becomes part of the command text: each value is set as a shell variable at the start of the command, and the token refers to that variable. The shell doesn't parse a variable's value again, so a name like `x$(rm -rf ~).txt` stays a name whether you write `$F`, `"$F"`, `'$F'` or `"$(basename $F)"`.

| Variable | Meaning | Example Value |
|----------|---------|---------------|
| `$F` | Full path of the current (cursor) file | `/Users/me/Documents/report.pdf` |
| `$D` | Current directory path | `/Users/me/Documents` |
| `$S` | All selected file paths, one argument each | `/Users/me/a.txt`, `/Users/me/b.txt` |
| `$f` | Filename only (with extension) | `report.pdf` |
| `$n` | Filename without extension | `report` |
| `$e` | File extension only | `pdf` |

#### Usage Examples

```bash
# Open the current file in VS Code
code $F

# Run a script on all selected files
./process.sh $S

# Create a backup of the current file
cp $F $D/$n_backup.$e

# Search for the filename in the current directory
grep -r $f $D

# Convert the current file to a different format
ffmpeg -i $F $D/$n.mp4
```

#### How Variable Expansion Works

1. At each character position the tokens are checked in a fixed order (`$S`, `$F`, `$D`, `$f`, `$n`, `$e`). A token after a backslash (`\$F`) is left alone.
2. A matched token becomes a reference to a shell variable that holds the value, in the form the surrounding quotes need: on its own, inside `"…"` or inside `'…'`. It always expands to exactly that path, spaces and all.
3. The values are assigned once, single-quoted, before the command: `cp $F /tmp` runs as `__unifyl_F='/Users/me/report.pdf'; cp "${__unifyl_F}" /tmp`.
4. If there is no file under the cursor, `$F`, `$f`, `$n` and `$e` expand to nothing; with nothing selected, so does `$S`.

### Shell and Working Directory

There is no Terminal settings pane. Each command you enter runs as its own `/bin/zsh -l -c` process (a login shell, so `~/.zprofile` PATH changes apply), not in an interactive TTY. The terminal's working directory follows the active panel's folder, and `$D` expands to it. Up/Down arrows step through command history.

---

## Log Viewer

The Log Viewer provides real-time file tailing (similar to `tail -f`) with color-coded log levels, keyword filtering, and text highlighting. It opens as an independent floating panel. It works on local files only; a file on a remote connection or inside an archive must be downloaded or extracted first.

### Opening a Log

1. **Menu**: Select a file (.log, .txt, or any text file), then choose **Tools > Developer > Log Viewer…**
2. **Command Palette**: `Shift+Cmd+P`, then "Log Viewer (Tail File)" -- opens the selected file, or the file under the cursor

The viewer opens in a window with a minimum size of 700x400 pixels.

### Color-Coded Log Levels

The Log Viewer automatically detects log levels based on keyword matching (case-insensitive) and colors each line accordingly:

| Level | Keywords Matched | Text Color |
|-------|-----------------|------------|
| Error | `ERROR`, `FATAL`, `FAIL` | Red |
| Warning | `WARN` | Orange |
| Info | `INFO` | Blue |
| Normal | (everything else) | Default label color |

Each line also displays a line number on the left side, in tertiary color.

### Keyword Filtering and Highlighting

The toolbar contains a text field and a **Grep** checkbox:

- **Grep on** (default, field reads "Filter (grep)"): Only lines containing the text are shown (case-insensitive)
- **Grep off** (field reads "Find (highlight)"): All lines stay visible
- **Highlight**: In both modes, matching text within each line receives a yellow background highlight
- **Count**: The status bar shows the total line count, and the matching line count when the field is not empty

Example: Typing "timeout" with Grep on will show only lines containing "timeout" and highlight each occurrence in yellow.

### Pause, Resume, and Auto-Scroll

| Control | Behavior |
|---------|----------|
| **Pause/Resume** button | Toggles between pausing and resuming the tail. When paused, new data from the file is not appended to the display. A bold orange "PAUSED" indicator appears in the status bar. |
| **Auto-scroll** checkbox | When enabled, the view automatically scrolls to the bottom when new lines arrive. Disable this to hold your current scroll position. |
| **Clear** button | Removes all lines from the display (does not modify the file). |

### How Tailing Works

1. The file is opened with `FileHandle(forReadingFrom:)`
2. Existing content is read off the main thread; for a long file only the last 5,000 lines are shown, with a "Showing last N of M lines" bar and a **Load All** button
3. A `DispatchSource.makeFileSystemObjectSource` monitors the file descriptor for `.write` and `.extend` events
4. When new data arrives, it is read from the last known offset and appended to the line buffer
5. While tailing, the line buffer is capped at 50,000 lines; older lines are removed when this limit is exceeded
6. When the view disappears, the file handle and dispatch source are cleaned up

---

## Process File Map

The Process File Map shows which processes have open file handles, and which files are being used by which processes. It uses `lsof` to gather this information.

### Opening

- **Menu**: Tools > Developer > Process Map…
- **Command Palette**: "Process File Map (lsof)"
- Opens as an independent floating panel (minimum 850x500 pixels)

### By Process View

The default view mode. The interface is split into two panels:

**Left panel** - Process list:
- Each process shows its name, PID, and a badge with the number of open files
- Processes are sorted alphabetically by name
- A search field filters by process name, PID, or file path
- The count badge shows the total number of matching processes

**Right panel** - Open files for the selected process:
- Displays a table with two columns: **Type** and **Path**
- File types are shown as color-coded badges:

| Type | Color | Meaning |
|------|-------|---------|
| REG | Blue | Regular file |
| DIR | Green | Directory |
| IPv4 | Orange | IPv4 socket |
| IPv6 | Orange | IPv6 socket |
| unix | Purple | Unix domain socket |
| PIPE | Pink | Pipe |
| CHR | Brown | Character device |

- File paths are shown in monospaced caption font, truncated in the middle if too long

### By File View

Toggle to "By File" mode using the segmented control in the toolbar. This view shows:

- The active panel's folder path at the top (the folder that was active when the window opened)
- A list of files in that folder (and its subfolders) that have open handles
- Each file entry is a disclosure group that expands to show the processes using it
- Each process shows its name and PID
- The header shows the total count of files with open handles

### Data Loading

The Process File Map runs `lsof` with performance-optimized flags:

```
lsof -n -l -P -u <current_uid> -Fptnc
```

| Flag | Purpose |
|------|---------|
| `-n` | Skip DNS/network address resolution |
| `-l` | Skip UID to username conversion |
| `-P` | Skip port number to service name conversion |
| `-u` | Limit to current user (skips hundreds of system daemons) |
| `-F` | Machine-readable field output format |

---

## Port / Socket Viewer

The Port Viewer shows all TCP ports currently in LISTEN state on your machine, with the ability to identify and kill the processes bound to them.

### Opening

- **Menu**: Tools > Developer > Port Viewer…
- **Command Palette**: "Port / Socket Viewer"
- Opens as an independent floating panel (minimum 850x500 pixels)

### Port Table

The main area displays a table, ordered by port number, with the following columns:

| Column | Content |
|--------|---------|
| **Port** | Port number in monospaced semibold font |
| **Protocol** | TCP badge (blue background) -- only listening TCP sockets are scanned |
| **PID** | Process ID in monospaced caption font |
| **Process** | Process name |
| **State** | Status with a green dot indicator (e.g., "LISTEN") |
| **Address** | Binding address in monospaced font (e.g., `*`, `127.0.0.1`, `::1`) |

The toolbar includes:
- A search field ("Filter by port or process…") that filters by port number, process name, or PID
- A refresh button to rescan

### Detail Pane

The right side shows details for the selected port:

- Port number
- Protocol
- PID
- Process name
- State
- Address
- A red **Kill Process** button

### Kill Process

When you click "Kill Process", a confirmation dialog appears:

```
Quit "<name>" (PID <pid>)?
This sends SIGKILL to the process listening on port <port>. Any unsaved work in that process will be lost.
```

You must confirm with "Force Quit" or cancel. The kill is performed using `kill -9 <pid>`. After a successful kill, the port list refreshes automatically.

### Data Source

The Port Viewer runs:

```
lsof -iTCP -sTCP:LISTEN -n -P -Fn -Fp -Fc
```

Results are deduplicated by port+PID combination and sorted by port number in ascending order.

---

## SSH Tunnel Manager

The SSH Tunnel Manager lets you create, save, and manage SSH local port forwarding tunnels directly from Unifyl. Open it with **Tools > Developer > SSH Tunnel Manager…**; it opens as a sheet. It is not available in the Mac App Store edition.

### Tunnel Profiles

Each tunnel profile stores:

| Field | Description | Default |
|-------|-------------|---------|
| **Name** | Display name for the tunnel | "New Tunnel" |
| **Local Port** | The port on your machine to forward from | 8080 |
| **Remote Host** | The target host (from the SSH server's perspective) | "localhost" |
| **Remote Port** | The target port on the remote host | 3306 |
| **SSH Server** | The SSH server hostname or IP | (empty) |
| **SSH User** | The SSH username | (empty) |
| **Use Key Auth** | Whether to use SSH key authentication | true |
| **Key Path** | Path to the SSH private key | `~/.ssh/id_rsa` |

Profiles are persisted to UserDefaults under the key `unifyl.sshTunnelProfiles`. There is no password field: use a key file, or a key already loaded in ssh-agent.

### Starting and Stopping Tunnels

- Turn on the switch next to a profile to establish the tunnel
- The tunnel runs as a child `Process` instance executing `/usr/bin/ssh -N -L <local>:<host>:<remote>`
- Status messages are displayed per-tunnel ("Connected", "Stopped", or "Disconnected (exit N)")
- Turn the switch off to terminate the SSH process
- All tunnels are automatically stopped when the SSH Tunnel Manager closes

### Creating and Editing Profiles

- Click **Add Tunnel** to create a new profile
- A sheet appears with fields for all profile parameters
- Click the pencil button on a row to edit that profile
- Click the trash button on a row to stop and delete that profile

---

## Docker Container Explorer

The Docker Container Explorer lets you browse and edit files inside running Docker containers, using `docker` CLI commands behind the scenes. Open it with **Tools > Developer > Docker Container Explorer…**. Docker Desktop must be installed and running; otherwise the window shows "Docker Not Available" with a **Retry** button. It is not available in the Mac App Store edition.

### Container List

The explorer first lists the running Docker containers by executing:

```
docker ps --format "{{.ID}}\t{{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}\t{{.CreatedAt}}\t{{.State}}"
```

Each container entry shows:
- Container name
- Image name
- Status

When you select a container, its header also shows the port mappings and creation time.

### File Browser

When you select a running container, Unifyl uses `docker exec` to list files inside the container:

```
docker exec <container_id> ls -la <path>
```

Each file entry displays:
- Permissions
- Name
- Size
- Owner
- Date

You can navigate into directories. Files are copied with `docker cp`:

- **Copy From**: copies the current container folder to a local folder you choose
- **Copy To**: copies a local file you choose into the current container folder
- Right-click a file for **Edit in TextEdit** (the file is copied out, opened in TextEdit, and copied back into the container each time you save) or **Copy From Container**

---

## File Monitor

The File Monitor watches a directory for file system changes in real time using macOS `FSEvents`. Open it with **Tools > Developer > File Monitor…**; it opens as a sheet, and **Start** watches the active panel's current folder.

### Event Types

| Event Type | Color | Icon | Description |
|------------|-------|------|-------------|
| Created | Green | `plus.circle.fill` | A new file or directory was created |
| Modified | Yellow | `pencil.circle.fill` | An existing file was modified |
| Deleted | Red | `minus.circle.fill` | A file or directory was deleted |
| Renamed | Blue | `arrow.triangle.swap` | A file or directory was renamed |

### Filtering Events

- Toggle checkboxes for each event type to show/hide specific categories
- Events are displayed in a scrollable list with timestamps (the most recent 2,000 are kept)
- The monitored path is shown in the toolbar ("Monitoring: <path>")
- Start/stop monitoring with a single button click; **Clear** empties the list and **Auto-scroll** follows new events

### How It Works

The `FileMonitorViewModel` uses `FSEventStreamRef` to monitor the specified directory. It maintains a snapshot of known files to detect creates, deletes, and renames by comparing the current state with the previous snapshot.

---

## Feature Tier

| Tool | Tier | Mac App Store edition |
|------|------|------|
| Inline Terminal | Free | Not available |
| Log Viewer | Pro | Available |
| Process File Map | Pro | Not available |
| Port / Socket Viewer | Pro | Not available |
| SSH Tunnel Manager | Pro | Not available |
| Docker Container Explorer | Pro | Not available |
| File Monitor | Pro | Available |

---

## Screenshots

### Log Viewer

![Log Viewer](images/log-viewer.png)

The Log Viewer showing a tailed log file with color-coded log levels (red for errors, orange for warnings, blue for info), the filter text field in the toolbar, and line numbers on the left margin.

### Port / Socket Viewer

![Port Viewer](images/port-viewer.png)

The Port Viewer displaying a table of listening TCP ports with their associated processes, protocol badges, and the detail pane on the right showing information about the selected port with the Kill Process button.

### Process File Map

![Process File Map](images/process-map.png)

The Process File Map in "By Process" mode, showing the process list on the left with file count badges, and the open files table on the right with color-coded file type badges (REG, DIR, IPv4, unix, PIPE).
