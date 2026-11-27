<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/scan-timeline](https://www.redamon.org/docs/scan-timeline)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Scan Timeline

<a href="https://www.redamon.org/how-the-recon-pipeline-works"><img height="30" src="https://img.shields.io/badge/%E2%96%B6_Interactive_Walkthrough-Inside_the_Recon_Pipeline-A01025?style=for-the-badge&labelColor=000000" alt="Interactive walkthrough: Inside the Recon Pipeline"/></a>

**Scan Timeline** gives every RedAmon project a *history* of its recon scans. Instead of each new scan silently wiping and rebuilding the graph, you can keep each full scan as an immutable **version**: a point-in-time snapshot of the entire attack-surface graph. From there you can view any past version read-only, **activate** any version to make it the live graph the agent works on, **compare** two versions field by field (**Recon Delta**), rename/pin/delete versions (**Version Manager**), and **schedule** future scans to run automatically. The **Scans** tab collects all of that scan lifecycle in one place: what will run, what is running or waiting, and what already ran.

Think of it as *git for your recon graph*: the live Neo4j graph is your working copy, past versions are commits you can diff and check out, and the **Scans** tab is your cron plus your job queue.

---

## The mental model (read this first)

Three ideas make everything else obvious:

1. **The live Neo4j graph *is* the current (active) version.** It behaves exactly as it always has: the agent, RedZone analytics, partial recon, and every live feature read and write it. The active version defaults to the newest scan.
2. **A past version is a saved snapshot.** It is the `{nodes, links}` payload of the graph at a moment in time, serialized and gzip-stored in Postgres. Past versions are **read-only**. Nothing live (the agent, partial recon, analytics) can ever touch old snapshot data, so history can never leak into a running operation.
3. **You snapshot *before* a scan overwrites the graph, and only if you ask for it.** When you start a full scan you choose whether to keep the outgoing graph as a version or discard it.

Everything you do with versions (switch, compare, rename, delete, schedule) operates on stored snapshots plus the live graph. Nothing is rewritten historically inside Neo4j, and the graph schema is untouched.

> **What activation swaps, and what it does NOT.** Activating a version swaps **only the recon graph**. Derived artifacts that live at the project level (GVM / secret-scan output, CypherFix remediations, reports, and captured [TrafficMind](TrafficMind) traffic) stay put and continue to reflect the latest scan. Only the nodes and relationships of the attack-surface graph change.

---

## Where to find it

Scan Timeline surfaces in two places on the **[Red Zone](Red-Zone)**:

- **The version switcher** in the global header, next to the target name. It reads `Scan N — <date> UTC` and opens the list of versions.
- **Two top-level tabs** next to **Graph Map**: **Recon Delta** and **Scans** (each carries a green **NEW** badge). *The Scans tab was called “Scan Scheduler” before it grew the live queue.*

<!-- Screenshot placeholder: scan-timeline-tabs.png -- The Red Zone header + tab bar showing (left to right) the version switcher "Scan 2 — 2026-07-30 20:00 UTC" dropdown, then the tabs: Graph Map, Recon Delta (NEW badge), Scans (NEW badge), Node Inspector. Also visible: the "PAUSE ALL" emergency button. -->
![Scan Timeline entry points: the version switcher and the Recon Delta / Scans tabs](images/scan-timeline-tabs.png)

---

## Creating a version

There are two ways a version comes into existence.

### 1. When you start a full scan

When you click **Start Recon** (see [Running Reconnaissance](Running-Reconnaissance)) and a graph already exists, the confirmation modal shows an **Existing Data Found** notice and asks what to do with it. This is the **scan mode**:

| Scan mode | Label in the Start Recon modal | What happens to the current graph |
|-----------|--------------------------------|-----------------------------------|
| `new` | **Create a new version (recommended)** | The current graph is **frozen** (captured, gzip-compressed, and stored as a past version), demoted to history, and the scan builds a fresh **current** version on top. Nothing is lost. The confirm button reads **Save Version & Start**. |
| `overwrite` | **Overwrite current version** | No snapshot is taken. The scan wipes and rebuilds the live graph in place. Faster and uses no storage, but the previous graph is gone (*"This cannot be undone"*). The confirm button reads **Discard & Start**. |

If the project has **no** graph yet, there is nothing to keep, so the modal skips the choice and simply starts a fresh scan.

> **A note on wording.** A [schedule](#scans) offers the same two modes but labels them **Keep as a new version** and **Overwrite (discard)** in its **Previous graph** dropdown. Same behavior, slightly different phrasing.

> **Fail-closed guarantee.** In `new` mode the freeze happens *before* the scan is allowed to start. If the snapshot capture fails for any reason, the scan does **not** run, so you can never lose the old graph to a half-finished freeze.
>
> **Empty graphs are not snapshotted.** If the current graph has 0 nodes, there is nothing worth keeping, so `new` simply reuses the current version row instead of storing an empty snapshot.

Auto-generated version labels follow the format `Scan {N} — YYYY-MM-DD HH:MM UTC` (this is the string you see in the header switcher). If you rename a version, your custom label is preserved across future scans.

### 2. "Save current graph as a version"

You can also snapshot the live graph at any time from the **Version Manager** with the **Save current graph as a version** button (see below). This freezes the graph *now* as a past version and immediately rotates to a fresh current version, without running a scan. Useful for bookmarking a graph state before you hand it to the agent or start manual testing.

You cannot save an empty graph ("The graph is empty, there is nothing to save as a version."), and you cannot save while a scan or activation is writing to the graph (to avoid capturing a half-written state).

A scan start, a save and a version activation take one lock on the project's graph, held from their check until their last write (for a start, until the orchestrator accepts the scan), so none of them can slip in between another's check and its change. A save never waits for it: while a scan start or an activation holds it, the save is refused with HTTP 409 naming the holder ("Cannot save a version while a scan is being started for this project. Try again once it finishes.").

---

## Switching between versions (read-only viewing)

Click the header switcher to open the **Scan versions** list.

Each row shows:

- The version **label**.
- An **Active** badge (with a radio icon) on the current version. Its tooltip: *"This version is the live graph the agent works on."*
- A check mark on the row you are currently viewing.
- A meta line: `v{seq} · {date} · {node count} nodes` (for example `v3 · 2026-07-30 14:22 · 1,204 nodes`). A non-current version with no stored snapshot appends `· no snapshot`.
- At the bottom: **Manage versions…**, which opens the Version Manager.

> **Selecting a version only changes what you SEE.** Clicking a past version renders that snapshot read-only in the graph map and node tables. It **never** touches the live graph and does **not** activate anything. Activation is a separate, explicit step (see below). Click the current (Active) version to return to the live view.

While you are viewing a past version, a **read-only** badge appears next to the label, and a banner explains the situation:

> **This analysis reflects the active version ({active label})**
> You are viewing {viewed label}, a saved snapshot. The graph map and node tables show that snapshot, but analytics run against the live graph. **[Activate this version]** to analyze it.

The reason for this split: RedZone analytics panels (Insights, attack-path scoring, and so on) run live Cypher queries against the active graph. They always reflect whatever version is *active*, and cannot be recomputed from a static snapshot. So to fully analyze a past version, you activate it.

---

## Version Manager

Open it from **Manage versions…** in the switcher, or the **Manage** entry point on the toolbar. The modal is titled **Scan versions**.

> Each version is a point-in-time snapshot of this project's recon graph. **View** renders a snapshot read-only; **Activate** makes it the live graph the agent, RedZone analytics and partial recon work on. Agent findings are kept across versions: a snapshot never holds them, and activating one re-attaches them to its graph.

The last sentence is about the [findings the AI agent added to the Priority Board](Priority-Board#findings-the-redamon-agent-found).

<!-- Screenshot placeholder: scan-timeline-version-manager.png -- The "Scan versions" modal: the "Save current graph as a version" button at top, then the versions table with columns #, Label, Nodes, Snapshot, State, Actions. Show the Active badge on the current row (Snapshot = "live"), a Pinned badge on another row, and the per-row action buttons View / Activate / Rename / Pin / Delete. -->
![The Version Manager modal with the versions table and per-row actions](images/scan-timeline-version-manager.png)

### Columns

| Column | Meaning |
|--------|---------|
| **#** | The version sequence, shown as `v{seq}`. |
| **Label** | The version label plus its created date. Inline-editable via **Rename**. |
| **Nodes** | Node count in that version (or `—`). |
| **Snapshot** | Stored snapshot size for past versions (`B` / `KB` / `MB`). The current version shows `live` (it is the graph itself, not a stored blob). |
| **State** | Status badges: **Active** (current), **Pinned**, **No snapshot** (a past version whose bytes cannot be restored, so it cannot be activated). If a scan is writing to the current version, a live badge shows its phase: **Starting**, **Running**, **Pausing**, **Paused**, or **Stopping**. |
| **Actions** | The per-row buttons below. |

### Per-row actions

- **Save current graph as a version** (top of the modal): freeze the live graph as a new past version right now. Success toast: *"Current graph saved as a version."*
- **View**: render that version read-only. Disabled for a past version with no snapshot.
- **Activate** (play icon): make this version the live graph. Disabled for the current version and for any version without a snapshot. See the next section.
- **Rename** (pencil icon): inline-edit the label (max 120 chars; Enter saves, Escape cancels).
- **Pin / Unpin** (pin icon): protect a version from automatic cleanup. Pinned versions are never auto-deleted by retention.
- **Delete** (trash icon): permanently remove the version and its snapshot. Disabled for the current version (it is the live graph) and for pinned versions (unpin first). Confirmation: *"Delete "{label}"? Its saved snapshot ({size}) is removed permanently and cannot be recovered."*

> **You cannot delete the active version**, and you cannot delete a pinned version until you unpin it. This makes it hard to accidentally destroy the graph you are currently working on.

### Activating a version

**Activate** swaps the live Neo4j graph for the chosen snapshot. The confirmation reads:

> This will save the current graph as a version and load "{label}" as the working graph the agent uses. Only the recon graph is swapped: GVM/secret scan output, remediations, reports and captured traffic stay project-level and still reflect the latest scan.

Under the hood, activation is safe and atomic:

1. It **freezes the outgoing current version from the live graph first** (not from old stored bytes, because partial recon may have edited the graph since). If this freeze fails, the whole activation aborts and nothing is deleted (fail-closed).
2. It clears the live recon graph (keeping agent session nodes and the [AI agent's own findings](Priority-Board#findings-the-redamon-agent-found)) and restores the target snapshot. Its timestamps come back as real dates, so the next scan prunes a restored finding it no longer reports, or marks it stale when you muted or judged it, like any other.
3. It moves the "current" pointer in a single database transaction. The newly-active version sheds its stored snapshot bytes, because from now on it renders straight from the live graph.
4. It invalidates the graph cache so every panel reflects the swap.

The agent's own findings, kept through step 2, then hang off nodes that no longer
exist, so they are re-attached to the hosts the restored version holds. If that
fails, the activation still succeeds and says so in a warning; the next recon or
triage run re-attaches them.

Guards you may encounter:

- A version **with no snapshot** cannot be activated (it predates Scan Timeline or its capture failed).
- You **cannot activate while another writer is running**: a full or partial recon, a GVM, secret, supply-chain or AI attack-surface scan, a triage run, a Mute Rules apply, or an agent session. Stop it first. An agent session counts only while the agent confirms it is running, so one left marked as running by an agent that restarted mid-run does not block you (see [Troubleshooting](Troubleshooting#an-agent-session-is-running-but-none-is)).
- You **cannot activate while a scan is being started or the graph is being saved as a version**: the activation is refused with HTTP 409 naming the holder, and it never waits. The other way round, while a save or an activation holds the project's graph lock, every scan start whose run writes the graph (full or partial recon, GVM, GitHub hunt, TruffleHog, supply chain, AI attack surface; by button, schedule, queue or MCP) is refused as busy with HTTP 409, and the job queue retries it later. Two starts on one project wait for each other instead.

---

## Recon Delta (comparing two versions)

The **Recon Delta** tab diffs any two comparable versions and tells you exactly what changed on your attack surface between them: new ports, new CVEs, resolved vulnerabilities, certificate rotations, technology upgrades, and more.

Pick the two versions with the **From** and **To** dropdowns (an arrow sits between them). Only versions that are current or have a stored snapshot are comparable. If a project has fewer than two comparable versions, you will see: *"Recon Delta needs at least two versions to compare."* Run another scan with **Create a new version** selected, or save the current graph as a version first.

> **Across the registrable-domain upgrade.** A version scanned before the graph
> moved to one Domain per registrable domain names its Domain nodes after the old
> scan roots, so comparing it with a newer version shows those Domains as
> removed and the registrable domains as added, once. The hosts under them are
> compared as usual.

The findings the AI agent added to the Priority Board are in no version, so a comparison never shows them as new or resolved. The [Priority Board](Priority-Board#findings-the-redamon-agent-found)'s **Found by** filter lists them.

Once loaded, a **totals bar** summarizes the diff: `{n} added`, `{n} removed`, `{n} changed`, `{n} unchanged`, and `{fromNodes} → {toNodes} nodes`. Above the tabs, **scorecard chips** break the change down per node type (for example `Port +2 ~1`). The **JSON** button exports the whole diff as `recon-delta-{from}-to-{to}.json`.

<!-- Screenshot placeholder: scan-timeline-recon-delta-tabs.png -- The Recon Delta view. Ideally a montage (or one wide shot) showing the From/To selectors + totals bar, the tab strip (New, Removed, Changed, Relationships, Security, Graph overlay), and one representative tab body: e.g. the Changed table (Type / Asset / Field / Before / After) and, inset, the Graph overlay with the "Show unchanged" checkbox and colored nodes. -->
![The Recon Delta tabs: New, Removed, Changed, Relationships, Security, and Graph overlay](images/scan-timeline-recon-delta-tabs.png)

### The six tabs

| Tab | Shows | Columns / content |
|-----|-------|-------------------|
| **New ({n})** | Nodes that exist in **To** but not **From** (newly discovered assets). | `Type`, `Asset`, `Details`. Empty: *"Nothing added."* |
| **Removed ({n})** | Nodes that were in **From** but are gone in **To**. | `Type`, `Asset`, `Details`. Empty: *"Nothing removed."* |
| **Changed ({n})** | Nodes present in both whose properties changed, one row per changed field. | `Type`, `Asset`, `Field`, `Before` (old value, red), `After` (new value, green). Empty: *"Nothing changed."* |
| **Relationships ({n})** | Added and removed graph relationships (edges). | `Relationship`, `From`, `To`, with `+` for added and `−` for removed. Empty: *"No relationship changes."* |
| **Security ({n})** | Security-focused lenses that translate raw diffs into "what matters" (see below). | A titled list per lens; an empty lens shows `None`. |
| **Graph overlay** | Both versions merged and drawn on the graph canvas, colored by change state. | Interactive graph (see below). |

**Node ID.** The **New**, **Removed** and **Changed** tabs also start with a **Node ID** column (click to copy), so you can hand an asset straight to the agent. Only the **live graph** can name an id: a stored version keeps no internal ids, and its nodes may have been deleted or recreated since. So the column is filled only when one side of the comparison is **Current (live graph)** and the asset exists there; otherwise it shows `-`. See [Node ID and Mute columns](Red-Zone#node-id-and-mute-columns).

### The Security lenses

The **Security** tab is the fastest way to read a delta from an attacker's or defender's point of view. Each lens is a named list of the affected assets:

| Lens | Tone | Meaning |
|------|------|---------|
| **Newly exposed ports** | Bad | Ports that opened between the two versions. |
| **New vulnerabilities** | Bad | Vulnerability findings that appeared. |
| **New CVEs** | Bad | CVE identifiers newly associated with your assets. |
| **Resolved vulnerabilities** | Good | Findings that are no longer present (likely remediated). |
| **Closed ports** | Good | Ports that were open in **From** and are closed in **To**. |
| **New parameters / inputs** | Neutral | Newly discovered request parameters / input surfaces. |
| **Certificate changes** | Neutral | TLS certificate changes (rotation, issuer, expiry). |
| **Technology version changes** | Neutral | Tech stack version moves, rendered as `{asset}: {old} → {new}`. |

### The Graph overlay

The overlay draws both versions on one canvas so you can *see* the change spatially. Nodes are colored by state:

| Color | State |
|-------|-------|
| 🟢 Green | Added / new |
| 🔴 Red | Removed |
| 🟠 Amber | Changed |
| ⚪ Grey | Unchanged (stable) |

By default the overlay hides unchanged nodes so the diff stands out. Tick **Show unchanged** (on the controls bar) to bring the stable nodes back into view. Click any node to open a side drawer with its name/type, a `{type} · {state}` line, and a field-change table (`Field`, `Before`, `After`); if nothing changed at the field level it reads *"No field-level changes."*

---

## Scans

The **Scans** tab is where a project's scan lifecycle lives, in three sections, top to bottom:

| Section | Answers |
|---------|---------|
| **Scheduled scans** | What *will* run, and on what cadence. **Full recon only.** |
| **Scan queue** | What is running or waiting **right now**, across every scan type. |
| **Run history** | What already ran, and how it ended. |

<!-- Screenshot placeholder: scan-timeline-scan-schedule.png -- The Scans tab. Show the "Scheduled scans" create form (When / Previous graph / Label / Add schedule) and its table, then the "Scan queue" table (Scan, Status, Since, Reason, Actions) with a running full recon and queued partial recons, then the "Run history" table (Type, Trigger, Mode, Status, Version, Started, Duration, Nodes, Reason) with a mix of kinds. -->
![The Scans tab: scheduled scans, the live scan queue and the run history](images/scan-timeline-scan-schedule.png)

### Creating a schedule

> **Schedules run the full recon pipeline, and only that.** The other scans — [GVM](GVM-Vulnerability-Scanning), [GitHub Secret Hunt](GitHub-Secret-Hunting), [Secret Multiscanner](Secret-Multiscanner), [Supply Chain](Supply-Chain-Scanning), [AI attack surface](AI-Gauntlet) — and partial recon are started by hand from their own cards; there is no cadence for them. They still appear in **Scan queue** and **Run history** once started.

Under **Scheduled scans**, fill in the form:

- **When**: the cadence.
  - **Once**: pick a **Date/time (local)**. Fires exactly once, then disables itself.
  - **Every N minutes**: set **Minutes** (minimum 15, default 1440 = daily).
  - **Cron**: a UTC cron **Expression** (for example `0 3 * * *` for 03:00 UTC daily).
- **Previous graph**: the scan mode for each run (the same two modes as the manual Start Recon choice, worded here as): **Keep as a new version** (`new`) or **Overwrite (discard)** (`overwrite`).
- **Label**: an optional name (max 120 chars).
- Click **Add schedule**.

### The schedules table

| Column | Meaning |
|--------|---------|
| **Label** | Your schedule name. |
| **Schedule** | The cadence in words: `once at {date}`, `every {n} min`, or `cron {expr} (UTC)`. |
| **Previous graph** | `keep as version` or `overwrite`. |
| **Next run** | When it fires next. |
| **Last run** | When it last fired. |
| **State** | **Enabled** or **Disabled**. |
| **Actions** | Pause/resume (disable/enable) and **Delete**. Deleting a schedule keeps its past runs in the history. |

Pausing takes effect even while one of the schedule's runs is starting: the run does not switch it back on.

**A scheduled run waits for an agent session.** When an occurrence comes due while an [AI agent](AI-Agent-Guide) session is running on the project (or the session is marked running and the agent cannot be reached to confirm it), the scan does not start, because it would clear the graph the agent is working on. The occurrence goes into the [Scan queue](#scan-queue) instead, and runs once the session ends; the schedule still moves on to its next run, and a one-off schedule is spent. While a full recon of the project is already queued or running, a further occurrence adds no second queue entry.


A schedule you did not disable can also read **Disabled** after a [Rules of Engagement](Rules-of-Engagement#when-a-change-takes-effect) document was replaced or removed. A schedule starts with whatever settings are current, so a change that widens the engagement pauses every enabled schedule, and a narrower window or end date pauses the ones it would make fail. The review lists them before you confirm. Check the new terms, then resume the schedules.

A schedule can also read **Disabled** because an MCP agent added hosts to a batch project's host list: that pauses every enabled schedule of the project, so no unattended run reaches the new hosts before you have looked at them. Check the host list, then resume the schedules. See [MCP Server](MCP-Server#update_project_scope-changing-a-projects-target-lists).

### Scan queue

The **Scan queue** section is the live view: everything running or waiting for this project **right now**, of every scan type — full recon, partial recon, GVM, GitHub hunt, Secret Multiscanner (one entry per source), supply chain (including per-repo org batch items) and AI attack surface.

| Column | Meaning |
|--------|---------|
| **Scan** | The scan type. |
| **Status** | `running`, `starting`, `paused`, `stopping`, `queued` or `needs review`. |
| **Since** | When it started, or when it was queued if it has not started yet. |
| **Reason** | Why a queued job is waiting, verbatim from the dispatcher (for example *"Full recon is running for project X. Stop it first."*), or the tool for a run-keyed scan. |
| **Actions** | **Cancel** a queued job, or **Re-confirm** one waiting for review. A scan that is already running is stopped from its own card in the toolbar, not here. |

Below the table, a line summarises your **other** projects (`N running, M queued`) and, on a shared install, everyone else's work as an anonymised count. Other people's scans are never listed row by row.

**How a scan gets into the queue.** Starting a scan normally runs it immediately. If it *cannot* start — not enough memory, a scan already running on the project, a version activation in flight — the refusal dialog offers **Add to queue**. Queued jobs are also created by a [schedule](#creating-a-schedule) and by a [supply-chain org batch](Supply-Chain-Scanning#github-organization-mode), which queues one scan per repository. A background dispatcher then starts each job as capacity frees up, re-running every check (rules of engagement, guardrails, target validation, memory admission) at dispatch time rather than trusting the checks made when it was queued.

A queued **full recon** also waits while an agent session is running on the project, because it would wipe the graph under the agent; its **Reason** says so, and says when the agent could not be reached to confirm the session.

**When a queued start fails.** A refusal the job can wait out (not enough memory, a concurrency limit, the project busy, a version activation) puts it back in the queue for a short recheck, as often as it takes. A start that fails on a passing error the orchestrator answered (a 500 or 503, for example *"Cannot verify scan scope: the webapp is unreachable"*) is retried with a growing backoff, from one minute up to thirty, and the job is marked failed after about 7.5 hours of failed attempts. A refusal no retry can fix (outside the Rules of Engagement window, an invalid scope, a scan container that could not be created) fails the job at once. The same rules decide whether a [schedule](#creating-a-schedule)'s occurrence is queued: a passing error is, a permanent refusal is recorded as a failed run.

**needs review.** A job moves to `needs_review`, and runs only once you **Re-confirm** it (or **Cancel** it), in two cases:
- the project's scan-relevant settings changed between queueing and dispatch, so it is **not** run with stale settings: Re-confirm accepts the current settings. Re-confirming an [AI Gauntlet](AI-Gauntlet) job asks again that its targets are within the current Rules of Engagement (**Confirm the Rules of Engagement**, then **Confirm and re-queue**): the confirmation it was queued with covered the old settings;
- its start got **no answer** from the orchestrator (*"the orchestrator did not answer; check whether the scan started"*), so the scan may or may not be running and a blind retry could start it twice. Check the project first; Re-confirm only if nothing started. For a full recon the dispatcher settles this itself where it can: if the orchestrator reports a scan that started after the job was picked up, the job is marked running; if it reports nothing running, the job is retried like a passing error. A scheduled occurrence whose start got no answer is not queued at all; its run is recorded as failed with that reason.

> **After an orchestrator restart.** The queue itself is stored in the database and survives restarts. A scan that was already running when the orchestrator restarted loses its live tracking, and its history row is closed as `canceled` on the next status poll even if the container is still alive.

### Run history

The **Run history** table records every scan that touched this project, whatever its type and whether it was launched manually, by a schedule, or by the queue.

| Column | Meaning |
|--------|---------|
| **Type** | The scan type: `Full recon`, `Partial recon`, `GVM`, `GitHub hunt`, `Secret Multiscanner`, `Supply chain`, `Supply chain (repo)` or `AI attack surface`. |
| **Trigger** | `manual`, or `scheduled` for a schedule's run and for any run the [Scan queue](#scan-queue) started. |
| **Mode** | `new`, `overwrite`, or `—` (only full recon versions the graph). |
| **Status** | The outcome (see below). |
| **Version** | The version the run produced (`v{seq}`) or `—`. |
| **Started** | When the run began. |
| **Duration** | How long it ran. |
| **Nodes** | Node count produced. |
| **Reason** | Why a run was deferred or could not start (RAM headroom, an activation in progress, or a scan already running). `—` when not applicable. |

Tick the checkbox on any row to delete history records; the scans themselves and their versions are untouched, and a scan still running keeps running.

> **Scans that predate this history.** Only full recon used to be recorded. Runs of the other scan types that finished before the multi-type history shipped left no row and cannot be recovered.

**Status values:**

| Status | Meaning |
|--------|---------|
| **completed** | The scan finished successfully. |
| **running** | The scan is in progress. |
| **deferred_ram** | The scheduler postponed the run because the host did not have enough free memory. The **Reason** column explains. |
| **failed** | The run could not start or did not finish. The **Reason** column explains (for example, a scan or version activation was already in progress). |
| **queued** / **canceled** | Waiting to start / stopped before completion. A run whose scan the orchestrator no longer knows about is also closed as `canceled`. |

> **What if a schedule fires while a scan is already running?** RedAmon will not start a second concurrent scan on the same project. The scheduled run is **not** silently dropped: it is recorded in the run history as **failed** (or **deferred_ram** if the block was memory pressure) with the reason, so you always have a trace of every fire. The schedule then rolls forward to its next slot instead of hot-looping.

---

## Frequently asked

**Does activating a version delete my reports, remediations, or captured traffic?**
No. Activation swaps only the recon graph. GVM/secret-scan output, CypherFix remediations, pentest reports, and TrafficMind captures are project-level and keep reflecting the latest scan.

**Can I lose my graph by starting a new scan?**
Only if you choose the **overwrite** mode (**Overwrite current version** in the Start Recon modal, **Overwrite (discard)** in a schedule). In **new-version** mode the old graph is frozen before the new scan starts, and if the freeze fails the scan is refused.

**Why can't I activate one of my versions?**
It has no stored snapshot (it predates Scan Timeline, or its capture failed), or a scan / partial recon is currently writing to the graph. The **State** column shows **No snapshot** in the first case.

**Why does an old version look "read-only" and its analytics look wrong?**
Viewing a past version renders the snapshot, but analytics run against the *active* graph. Activate the version to analyze it fully.

**What happens to the findings the AI agent added to the Priority Board?**
They belong to the project, not to a scan. A version neither saves nor replaces
them: they stay through every scan and activation, are re-attached to whichever
hosts the live graph holds, and never show up in Recon Delta. Deleting the chat
that found them asks whether to keep them ([how](AI-Agent-Guide#deleting-conversations)).

**Do my old versions fill up disk forever?**
No. Retention can auto-clean old, unpinned versions. **Pin** any version you want to keep permanently.

---

## Related pages

- **[Red Zone](Red-Zone)**: the main interface where the version switcher and Scan Timeline tabs live.
- **[Supply-Chain Scanning](Supply-Chain-Scanning)**: the org batch that queues one scan per repository.
- **[Running Reconnaissance](Running-Reconnaissance)**: starting a full scan and choosing the "Create a new version vs Overwrite" scan mode.
- **[Attack Surface Graph](Attack-Surface-Graph)**: the Neo4j node/relationship schema that versions snapshot.
- **[Data Export & Import](Data-Export-and-Import)**: exporting a project and its graph data.
- **[Insights Dashboard](Insights-Dashboard)**: the analytics that always reflect the *active* version.
