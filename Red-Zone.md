# Red Zone

The **Red Zone** (`/graph`) is the primary interface of RedAmon. This is where you visualize your attack surface, launch scans, interact with the AI agent, and explore findings. This page gives you a complete tour of every element on screen.

---

## Accessing the Red Zone

1. Select a project from the **Project Selector** dropdown in the top navigation bar (or navigate from the Projects page)
2. Click **"Red Zone"** in the top navigation bar (the crosshair icon)
3. You'll land on the Graph page with your selected project loaded

<!-- Screenshot: 05-graph-page-overview.png — Full Graph page showing the toolbar at the top, the graph canvas in the center, and the bottom bar with node type legend -->
![Graph Page Overview](images/05-graph-page-overview.png)

---

## Page Layout

The Graph page is organized into several sections:

| Area | Location | Purpose |
|------|----------|---------|
| **Global Header** | Top | Navigation, project selector, theme toggle |
| **Graph Toolbar** | Below header | Scan controls, view toggles, agent status |
| **View Tabs** | Below toolbar | Switch between Graph Map, Data Table, Reverse Shell, RedAmon Terminal, and RoE |
| **Main Canvas** | Center | 2D/3D graph visualization or data table |
| **Bottom Bar** | Bottom | Node type legend with filtering |
| **Node Drawer** | Left side (on click) | Detailed properties of selected node |
| **Logs Drawer** | Right side (during scans) | Real-time scan logs |
| **AI Agent Drawer** | Right side (on toggle) | AI chat interface |

---

## Global Header

The top navigation bar is present on every page.

<!-- Screenshot: 18-project-selector.png — The project selector dropdown in the header showing a list of available projects -->
![Project Selector](images/18-project-selector.png)

| Element | Description |
|---------|-------------|
| **RedAmon Logo** | Click to go home |
| **Projects** (folder icon) | Navigate to the Projects management page |
| **Red Zone** (crosshair icon) | Navigate to the Red Zone (current page) |
| **Project Selector** | Dropdown to switch between projects. Shows project name and target domain. Selection persists across sessions |
| **Theme Toggle** | Switch between light and dark mode |
| **User Avatar** | Shows the current user |

---

## Graph Toolbar

The toolbar is organized into **two rows** with action groups.

<!-- Screenshot: 09-toolbar-recon.png — Close-up of the Graph toolbar showing both rows: visualization controls on top, action groups below -->
![Graph Toolbar](images/09-toolbar-recon.png)
![Graph Toolbar](images/09b-toolbar-recon.png)

### Row 1 — Visualization Controls & Emergency Pause

| Control | Description |
|---------|-------------|
| **2D / 3D Toggle** | Switch between 2D force-directed and 3D WebGL graph rendering |
| **Labels Toggle** | Show/hide node name labels on the graph |
| **Target Info** | Displays the current project's target domain and subdomain configuration |
| **Stealth Indicator** | Shows if stealth mode is active (passive-only scanning) |
| **PAUSE ALL** | Emergency button (red/yellow) — instantly freezes **all** running pipelines (Recon, GVM, GitHub Hunt, TruffleHog) and stops all AI agent conversations. Disabled when nothing is running. Shows "PAUSING..." with a spinner while the operation is in progress |

> **When to use PAUSE ALL:** If you notice the recon, GVM scanner, or AI agent are targeting something unintended, click this button immediately. It freezes containers via Docker cgroups (no data loss) and cancels all running agent tasks. You can resume individual pipelines afterwards using their respective Resume buttons.

### Row 2 — Action Groups

The second row contains four color-coded action groups:

#### Recon Actions (Green)

| Button | Description |
|--------|-------------|
| **Start Recon** | Launches the 6-phase reconnaissance pipeline. Shows a confirmation modal first. Spinner appears while running |
| **Pause** (pause icon) | Freezes the recon container. Only visible while running |
| **Stop** (square icon) | Stops and removes the recon container permanently. Only visible while running or paused |
| **Resume** | Resumes a paused recon from where it left off |
| **Logs** (terminal icon) | Opens the logs drawer to show real-time recon output. Only visible during an active scan |
| **Download** (download icon) | Download the recon results as JSON. Only available after recon completes |

#### GVM Vulnerability Scan (Yellow, Shield icon)

| Button | Description |
|--------|-------------|
| **GVM Scan** | Launches a GVM/OpenVAS network vulnerability scan. Disabled in stealth mode |
| **Pause** / **Stop** / **Resume** | Same lifecycle controls as Recon (see above) |
| **Logs** (terminal icon) | Opens the GVM logs drawer |
| **Download** (download icon) | Download GVM results as JSON |

#### Other Scans (Blue, GitHub icon)

| Button | Description |
|--------|-------------|
| **Other Scans** | Opens a modal containing both **GitHub Secret Hunt** and **TruffleHog Secret Scanner**. Each scanner has independent Start, Pause, Stop, Resume, Logs, and Download controls within the modal |

The **Other Scans** modal provides two secret scanning modules:

| Scanner | Description |
|---------|-------------|
| **GitHub Secret Hunt** | Regex-based secret scanning with 40+ patterns and Shannon entropy analysis. See [GitHub Secret Hunting](GitHub-Secret-Hunting) |
| **TruffleHog Secret Scanner** | 700+ secret detectors with optional verification against live APIs. See [TruffleHog Secret Scanning](TruffleHog-Secret-Scanning) |

Both scanners share the GitHub Access Token configured in Global Settings and can run independently with their own lifecycle controls (Start, Pause, Stop, Resume, Logs, Download).

#### Agent Status (Right side)

| Element | Description |
|---------|-------------|
| **Conversation Badge** | Shows the number of active AI agent conversations |
| **Phase Badge** | Current agent phase (Informational / Exploitation / Post-Exploitation) with phase-specific color |
| **Step Counter** | Current iteration number of the agent |
| **AI Agent Button** | Toggle the AI Agent drawer open/closed |

---

## View Tabs

Just below the toolbar, five tabs let you switch views:

| Tab | Icon | Description |
|-----|------|-------------|
| **Graph Map** | Waypoints | The interactive graph visualization (default) |
| **Data Table** | Table | A searchable, sortable table of all nodes |
| **Reverse Shell** | Terminal | Manage agent-opened sessions — meterpreter, netcat, reverse/bind shells, listeners (formerly "Remote Shells") |
| **RedAmon Terminal** | SquareTerminal | Direct interactive PTY shell access to the Kali sandbox container via xterm.js |
| **RoE** | Shield | Rules of Engagement configuration and status |

When in **Data Table** mode, additional controls appear:
- **Search input** — filter rows by any text
- **Row count** — shows filtered vs. total rows
- **Export to XLSX** — download the entire table as an Excel file

---

## RedAmon Terminal

The **RedAmon Terminal** tab provides full interactive shell access to the **kali-sandbox** Docker container directly from the browser. It uses [xterm.js](https://xtermjs.org/) with a WebSocket-based PTY connection, giving you a real Kali Linux terminal with all pre-installed pentesting tools.

### Architecture

```
Browser (xterm.js) → WebSocket → Agent proxy (/ws/kali-terminal) → kali-sandbox terminal server (port 8016) → PTY /bin/bash
```

### Features

| Feature | Description |
|---------|-------------|
| **Full PTY** | Interactive bash shell with command history, tab completion, arrow keys, Ctrl+C, etc. |
| **Dark theme** | Ayu-inspired color scheme with custom prompt (`redamon@kali`) |
| **Connection status** | Real-time indicator: Connected (green), Connecting (yellow pulse), Disconnected (grey), Error (red) |
| **Auto-reconnect** | Exponential backoff (2s, 4s, 8s, 16s, 32s) up to 5 attempts on disconnect |
| **Fullscreen** | Toggle fullscreen mode for immersive terminal use |
| **Reconnect** | Manual reconnect button (disabled during connection attempts) |
| **Keepalive** | Browser-side ping every 30 seconds to prevent idle disconnects |
| **Resize sync** | Terminal dimensions automatically sync with window size via ResizeObserver |

### Use Cases

- **Manual tool execution** — run Metasploit, Nmap, Hydra, sqlmap, or any Kali tool directly
- **Debugging** — inspect the sandbox environment, check processes, review logs
- **Scripting** — write and execute custom scripts inside the container
- **Supplementing the agent** — perform manual steps the AI agent cannot or should not automate

> **Note:** This tab provides direct sandbox access. For managing **remote sessions opened by the AI agent** (meterpreter, reverse shells, etc.), use the **Reverse Shell** tab instead.

---

## Graph Canvas

The graph canvas is the main visualization area where your attack surface is displayed as an interactive node-link diagram.

### 2D Mode

<!-- Screenshot: 06-graph-2d.png — 2D graph view showing interconnected nodes (Domain, Subdomain, IP, Port, etc.) with labels and color coding -->
![2D Graph View](images/06-graph-2d.png)

- **Pan**: Click and drag the background
- **Zoom**: Mouse scroll wheel
- **Select node**: Click on any node to open the Node Drawer
- Nodes are **color-coded** by type (see Bottom Bar)
- Nodes are positioned by a force-directed layout algorithm

### 3D Mode

<!-- Screenshot: 07-graph-3d.png — 3D WebGL graph view with rotatable perspective showing nodes floating in 3D space -->
![3D Graph View](images/07-graph-3d.png)

- **Rotate**: Click and drag
- **Pan**: Right-click and drag
- **Zoom**: Mouse scroll wheel
- **Select node**: Click on any node
- Provides a more immersive view for large graphs

### Auto-Refresh

During active reconnaissance, the graph **auto-refreshes every 5 seconds** to show new nodes as they're discovered. The refresh stops when the scan completes.

---

## Data Table

<!-- Screenshot: 08-data-table.png — Data table view showing rows of nodes with columns for type, name, and properties, plus the search bar and export button -->
![Data Table](images/08-data-table.png)

The data table provides a flat, searchable view of all nodes in the graph:

- **Columns**: Node type, name, and key properties
- **Row expansion**: Click a row to see all properties in detail
- **Global search**: Filter across all columns
- **Sorting**: Click column headers to sort
- **Excel export**: Download the entire dataset as `.xlsx`

---

## Bottom Bar (Node Legend & Filter)

The bottom bar displays a **scrollable row of color-coded chips**, one for each node type present in the graph.

| Feature | Description |
|---------|-------------|
| **Color chips** | Each node type has a distinct color matching the graph |
| **Count badges** | Shows how many nodes of each type exist |
| **Click to filter** | Click a chip to show/hide that node type on the graph |
| **All / None** | Quick actions to show all or hide all node types |

This is especially useful for large graphs where you want to focus on specific node types (e.g., only Vulnerabilities and CVEs).

---

## Node Drawer

When you click on a node in the graph (or a row in the data table), the **Node Drawer** slides in from the left.

<!-- Screenshot: 17-node-drawer.png — The Node Drawer showing a selected node with its type badge, name, ID, and all properties listed -->
![Node Drawer](images/17-node-drawer.png)

| Element | Description |
|---------|-------------|
| **Type badge** | Color-coded label showing the node type (e.g., "Subdomain", "Vulnerability") |
| **Node ID** | The internal identifier |
| **Node name** | The display name (e.g., domain name, IP address, CVE ID) |
| **Properties** | All properties of the node, formatted and labeled |
| **Delete button** | Only shown for Exploit nodes — allows removing a specific exploit record |

> Internal fields like `project_id` and `user_id` are hidden automatically.

---

## Logs Drawer

During any active scan (Recon, GVM, GitHub Hunt, or TruffleHog), a **Logs Drawer** slides in from the right showing real-time output.

<!-- Screenshot: 11-recon-logs.png — The Logs Drawer open during a reconnaissance scan, showing the current phase, progress indicator, and streaming log messages -->
![Recon Logs](images/11-recon-logs.png)

| Element | Description |
|---------|-------------|
| **Phase indicator** | Shows the current scanning phase (e.g., "Phase 2: Port Scanning") |
| **Phase number** | Progress through the pipeline |
| **Log messages** | Real-time streaming of scan output |
| **Clear button** | Clear the current log display |

Each scan type (Recon, GVM, GitHub Hunt, TruffleHog) has its own independent logs drawer, toggled by the respective "Logs" button in the toolbar or modal.

---

## AI Agent Drawer

The AI Agent drawer is the most feature-rich panel. It provides a full chat interface for interacting with the autonomous AI agent. See the dedicated **[AI Agent Guide](AI-Agent-Guide)** for a complete walkthrough.

---

## Next Steps

Now that you're familiar with the Red Zone, learn how to:

- **[Run your first reconnaissance](Running-Reconnaissance)** to populate the graph
- **[Use the AI Agent](AI-Agent-Guide)** to analyze findings and perform automated pentesting
