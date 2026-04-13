# Developer Tools

Unifyl includes a comprehensive suite of developer-oriented tools that transform it from a file manager into a powerful development workstation. These tools are accessible from the **Developer** menu and can be opened as independent floating windows.

---

## Table of Contents

1. [Inline Terminal](#inline-terminal)
   - [Variable Insertion](#variable-insertion)
   - [Terminal Settings](#terminal-settings)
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

### Variable Insertion

The `TerminalVariableExpander` replaces special `$` tokens in your command input before execution. All path values are automatically shell-escaped using single quotes with proper escaping of embedded quotes.

| Variable | Meaning | Example Value |
|----------|---------|---------------|
| `$F` | Full path of the current (cursor) file | `'/Users/me/Documents/report.pdf'` |
| `$D` | Current directory path | `'/Users/me/Documents'` |
| `$S` | Space-separated list of all selected file paths | `'/Users/me/a.txt' '/Users/me/b.txt'` |
| `$f` | Filename only (with extension) | `'report.pdf'` |
| `$n` | Filename without extension | `'report'` |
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

The expander uses a single-pass replacement algorithm to prevent double-expansion:

1. All replacement tokens are checked from longest to shortest at each character position
2. When a `$` token matches, it is replaced with the expanded value
3. The scan continues after the replacement, not re-scanning expanded content
4. If `$F` is used but no file is selected, it expands to an empty string

### Terminal Settings

Terminal appearance and behavior can be configured in **Settings > Terminal**:

- Font family and size
- Color scheme
- Shell selection (zsh, bash, fish, etc.)
- Working directory behavior (follow active panel or fixed)

---

## Log Viewer

The Log Viewer provides real-time file tailing (similar to `tail -f`) with color-coded log levels, keyword filtering, and text highlighting. It opens as an independent floating panel.

### Opening a Log

1. **Right-click a log file** (.log, .txt, or any text file) > "Open in Log Viewer"
2. **Menu**: Developer > Log Viewer, then select a file
3. **Tools menu**: Tools > Log Viewer

The viewer opens in a window with a minimum size of 700x400 pixels.

### Color-Coded Log Levels

The Log Viewer automatically detects log levels based on keyword matching (case-insensitive) and colors each line accordingly:

| Level | Keywords Matched | Text Color |
|-------|-----------------|------------|
| Error | `ERROR`, `FATAL`, `FAIL` | Red |
| Warning | `WARN` | Orange |
| Info | `INFO` | Blue |
| Normal | (everything else) | Default label color |

Each line also displays a line number in a monospaced font on the left side (40pt wide column, right-aligned, in tertiary color).

### Keyword Filtering and Highlighting

The toolbar contains a filter text field that provides real-time filtering:

- **Filter**: Type any text to show only lines containing that text (case-insensitive)
- **Highlight**: Matching text within each line receives a yellow background highlight (30% opacity)
- **Count**: The status bar shows both total line count and matching line count when a filter is active

Example: Typing "timeout" in the filter field will show only lines containing "timeout" and highlight each occurrence in yellow.

### Pause, Resume, and Auto-Scroll

| Control | Behavior |
|---------|----------|
| **Pause/Resume** button | Toggles between pausing and resuming the tail. When paused, new data from the file is not appended to the display. A bold orange "PAUSED" indicator appears in the status bar. |
| **Auto-scroll** checkbox | When enabled, the view automatically scrolls to the bottom when new lines arrive. Disable this to hold your current scroll position. |
| **Clear** button | Removes all lines from the display (does not modify the file). |

### How Tailing Works

1. The file is opened with `FileHandle(forReadingFrom:)`
2. All existing content is read and parsed into lines
3. A `DispatchSource.makeFileSystemObjectSource` monitors the file descriptor for `.write` and `.extend` events
4. When new data arrives, it is read from the last known offset and appended to the line buffer
5. The line buffer is capped at 50,000 lines; older lines are removed when this limit is exceeded
6. When the view disappears, the file handle and dispatch source are cleaned up

---

## Process File Map

The Process File Map shows which processes have open file handles, and which files are being used by which processes. It uses `lsof` to gather this information.

### Opening

- **Menu**: Developer > Process File Map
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

- The current directory path at the top
- A list of files in that directory that have open handles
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

- **Menu**: Developer > Port / Socket Viewer
- Opens as an independent floating panel (minimum 850x500 pixels)

### Port Table

The main area displays a sortable table with the following columns:

| Column | Content |
|--------|---------|
| **Port** | Port number in monospaced semibold font |
| **Protocol** | TCP or UDP badge (TCP in blue, UDP in orange background) |
| **PID** | Process ID in monospaced caption font |
| **Process** | Process name |
| **State** | Status with a green dot indicator (e.g., "LISTEN") |
| **Address** | Binding address in monospaced font (e.g., `*`, `127.0.0.1`, `::1`) |

The toolbar includes:
- A search field that filters by port number, process name, or PID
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
Kill process "<name>" (PID <pid>)?
This will terminate the process listening on port <port>. This action cannot be undone.
```

You must confirm with "Kill Process" or cancel. The kill is performed using `kill -9 <pid>`. After a successful kill, the port list refreshes automatically.

### Data Source

The Port Viewer runs:

```
lsof -iTCP -sTCP:LISTEN -n -P -Fn -Fp -Fc
```

Results are deduplicated by port+PID combination and sorted by port number in ascending order.

---

## SSH Tunnel Manager

The SSH Tunnel Manager lets you create, save, and manage SSH port forwarding tunnels directly from Unifyl.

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

Profiles are persisted to UserDefaults under the key `unifyl.sshTunnelProfiles`.

### Starting and Stopping Tunnels

- Click the **Start** button next to a profile to establish the tunnel
- The tunnel runs as a child `Process` instance executing the `ssh` command with the `-L` flag
- Status messages are displayed per-tunnel
- Click **Stop** to terminate the SSH process
- All tunnels are automatically stopped when the SSH Tunnel Manager window closes

### Creating and Editing Profiles

- Click the **+** button to create a new profile
- A sheet appears with fields for all profile parameters
- You can edit existing profiles by selecting them and clicking Edit
- Delete profiles with the Delete button

---

## Docker Container Explorer

The Docker Container Explorer lets you browse and edit files inside running Docker containers, using `docker` CLI commands behind the scenes.

### Container List

The explorer first lists all Docker containers (running and stopped) by executing:

```
docker ps -a --format "{{.ID}}|{{.Names}}|{{.Image}}|{{.Status}}|{{.Ports}}|{{.CreatedAt}}|{{.State}}"
```

Each container entry shows:
- Container name
- Image name
- Status (running, exited, etc.)
- Port mappings
- Creation time

### File Browser

When you select a running container, Unifyl uses `docker exec` to list files inside the container:

```
docker exec <container_id> ls -la <path>
```

Each file entry displays:
- Permissions
- Owner and group
- Size
- Date
- Name
- Directory indicator

You can navigate into directories, and files can be copied to/from the container using `docker cp`.

---

## File Monitor

The File Monitor watches a directory for file system changes in real time using macOS `FSEvents`.

### Event Types

| Event Type | Color | Icon | Description |
|------------|-------|------|-------------|
| Created | Green | `plus.circle.fill` | A new file or directory was created |
| Modified | Yellow | `pencil.circle.fill` | An existing file was modified |
| Deleted | Red | `minus.circle.fill` | A file or directory was deleted |
| Renamed | Blue | `arrow.triangle.swap` | A file or directory was renamed |

### Filtering Events

- Toggle checkboxes for each event type to show/hide specific categories
- Events are displayed in a scrollable list with timestamps
- The monitored path is shown in the toolbar
- Start/stop monitoring with a single button click

### How It Works

The `FileMonitorViewModel` uses `FSEventStreamRef` to monitor the specified directory. It maintains a snapshot of known files to detect creates, deletes, and renames by comparing the current state with the previous snapshot.

---

## Feature Tier

| Tool | Tier |
|------|------|
| Inline Terminal | Free |
| Log Viewer | Pro |
| Process File Map | Pro |
| Port / Socket Viewer | Pro |
| SSH Tunnel Manager | Pro |
| Docker Container Explorer | Pro |
| File Monitor | Pro |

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
