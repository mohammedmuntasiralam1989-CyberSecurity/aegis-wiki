<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/cypherfix-automated-remediation](https://www.redamon.org/docs/cypherfix-automated-remediation)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# CypherFix — Automated Vulnerability Remediation

CypherFix is RedAmon's automated remediation pipeline. One triage run scores every vulnerability, CVE, secret and attack-chain finding in your Neo4j graph, groups the ones that share a fix, and writes one fix item per group. A second AI agent then clones your repository, implements the fix, and opens a pull request, all from within the RedAmon interface.

The same run produces the [Priority Board](Priority-Board)'s order, so the board and the fix list always agree. The scoring and the grouping are done in code and need no AI key at all.

### CypherFix and the Priority Board are two views of one run

They are not two features that happen to agree. One button, on either page, runs
one job, and each page shows a different half of its result.

| | [Priority Board](Priority-Board) | CypherFix |
| --- | --- | --- |
| Answers | *What should I deal with first?* | *What do I actually change?* |
| A row is | one finding | one **group** of findings that share a fix |
| Shows | score, tier, the four factors, the AI's verdict and quote | the fix, its diff, and the pull request |
| You act by | Real / False positive / Mute | Start CodeFix, approve a diff, dismiss |

Because a fix item is a **group**, one CypherFix row can clear many board rows at
once: one dependency upgrade closing sixty-eight advisories is normal. Each fix
item carries the group's priority score, so the fix list is in the board's order.

For what every board column and value means, see
[Reading the board](Priority-Board#reading-the-board).

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Configuring CypherFix Settings](#configuring-cypherfix-settings)
- [Step 1: Starting Vulnerability Triage](#step-1-starting-vulnerability-triage)
- [Step 2: Understanding the Triage Progress](#step-2-understanding-the-triage-progress)
- [Step 3: Browsing the Remediation Dashboard](#step-3-browsing-the-remediation-dashboard)
- [Step 4: Viewing Remediation Details](#step-4-viewing-remediation-details)
- [Step 5: Starting the CodeFix Agent](#step-5-starting-the-codefix-agent)
- [Step 6: The Activity Log](#step-6-the-activity-log)
- [Step 7: Reviewing Diff Blocks](#step-7-reviewing-diff-blocks)
- [Step 8: Pull Request Creation](#step-8-pull-request-creation)
- [Remediation Lifecycle](#remediation-lifecycle)
- [Remediation Types](#remediation-types)
- [Re-running Triage](#re-running-triage)
- [Troubleshooting](#troubleshooting)

---

## Prerequisites

Before using CypherFix you need:

- **Reconnaissance data** — run at least one reconnaissance scan so the graph contains vulnerabilities, CVEs, and other findings for the triage agent to analyze
- **A GitHub repository** with the source code of the target application (or the project you want fixes applied to)
- **A GitHub Personal Access Token** with `repo` scope — needed for cloning, pushing branches, and creating pull requests
- **An LLM provider** in Global Settings, and two models chosen for your account in **Global Settings → LLM Providers → [Models by feature](Global-Settings#models-by-feature)**: **CodeFix**, and **Triage review** if triage runs review findings. Each is asked for the first time it is needed, and neither falls back to the agent's model

---

## Configuring CypherFix Settings

Navigate to **Project Settings** and open the **CypherFix Settings** tab (Tab 12).

<!-- Screenshot: cypherfix-settings-tab.png — The CypherFix Settings tab showing GitHub token, repository, branch, prefix, approval toggle, and the account-wide Triage review and CodeFix model pickers -->
![CypherFix Settings](images/cypherfix-settings-tab.png)

### Required Settings

| Setting | Example | Description |
|---------|---------|-------------|
| **GitHub Token** | `ghp_xxxxxxxxxxxx` | Personal Access Token with `repo` scope for cloning and pushing |
| **Default Repository** | `myorg/myapp` | Target repository in `owner/repo` format |
| **Default Branch** | `main` | Base branch the agent creates fix branches from |
| **Branch Prefix** | `cypherfix/` | Prefix for auto-created fix branches (e.g., `cypherfix/fix-sqli-42`) |

### Optional Settings

| Setting | Default | Description |
|---------|---------|-------------|
| **Require Approval** | On | Pause before each code edit so you can review and accept or reject it. Recommended for production repositories |
| **Triage review model** | (not set) | The model that reviews the top findings' evidence and words the fix list. **Yours, not this project's**: the same setting as Global Settings → LLM Providers → Models by feature, used in all your projects, and saved as soon as you pick it. Needed only when **Priority Board: findings the AI reviews** is above 0 |
| **CodeFix model** | (not set) | The model the CodeFix agent runs on. Account-wide like the one above. It needs a strong model that supports tool calls, and CodeFix does not start without it |
| **Priority Board: findings the AI reviews** | 150 | How many findings a triage run reviews with the AI. 0 ranks every finding with no AI review and needs no Triage review model |

> There is no per-project CypherFix model: both models belong to your account, and triage and CodeFix run on the **project owner's** models and keys. A CypherFix model saved on a project before this change is ignored.

> **Important:** If any required setting is missing, the CodeFix button on remediation details will be disabled with an alert listing exactly which fields need to be filled in.

### Creating a GitHub Personal Access Token

1. Go to **GitHub** → **Settings** → **Developer settings** → **Personal access tokens** → **Tokens (classic)**
2. Click **Generate new token (classic)**
3. Give it a descriptive name (e.g., "RedAmon CypherFix")
4. Select the **`repo`** scope (full control of private repositories)
5. Click **Generate token** and copy the `ghp_...` value
6. Paste it into the **GitHub Token** field in CypherFix Settings

---

## Step 1: Starting Vulnerability Triage

1. Open the **Red Zone** for your project
2. Click the **CypherFix** tab in the view tabs at the top

<!-- Screenshot: cypherfix-empty-state.png - the CypherFix tab's empty state, with the Start Triage button -->
![CypherFix Empty State](images/cypherfix-empty-state.png)

3. If no fix items exist yet, you'll see the **Empty State** screen with a
   three-step visual: score every finding, group by fix, one fix item per group
4. Click **Start Triage**

A dialog appears first, with this project's own numbers in it: how many findings
are in scope and how many are new since the last run, when the last run was and
with which model, roughly how many AI calls this one will cost, and how many fix
items are pending or already being worked on. If something is blocking a run
(a version activation, or another run already going) it says so and the button
is disabled.

If the run would review findings and you have no **Triage review** model yet,
the model picker opens before the dialog. Once you pick one, the dialog names
it as the model that will review. With **Priority Board: findings the AI
reviews** at 0, no model is asked for.

> The same button, with the same dialog, is on the [Priority Board](Priority-Board).
> It is one job: whichever page you start it from, both update.

---

## Step 2: Understanding the Triage Progress

A modal overlay appears showing real-time triage progress:

<!-- Screenshot: cypherfix-triage-progress.png — The triage progress modal with progress bar, phase label, thinking section, and live findings list -->
![Triage Progress](images/cypherfix-triage-progress.png)

### Triage Phases

One run. Only the last step writes findings.

| Phase | What happens | AI? |
|---|---|---|
| **Authorizing** | Checks the project is yours, that no version activation is in progress, and that no other run is already going. Nothing is read until this passes | no |
| **Scoring** | Reads the project's facts once (which hosts are live, which ports an active scan found, which packages are actually served, what the agent proved), then one row per finding, and scores each out of 100 | no |
| **Grouping** | Findings that share a fix become one group: one CVE on three hosts, or every advisory on one package. A leaked secret groups by its value: one key found in three places is one rotation, two different keys on one site are two | no |
| **Reviewing (n/N)** | The model reads the evidence behind each finding it can judge that has no still-valid review, and corrects the four factors. Every quote it gives is checked | yes |
| **Writing fix items (n/N)** | One item per group, in the same order as the board. The fields are computed; only the wording comes from the model | yes |
| **Publishing** | The ranking is written to the graph and the fix list is upserted, both at once | no |

**Nothing is written until Publishing.** Stop a run before then and your previous
ranking and fix list are exactly as they were. Once it is publishing, Stop is
refused: stopping halfway would leave the board and the fix list disagreeing.

**Runs can also start over MCP.** An external agent holding one of your access
tokens with the opt-in `triage:run` permission can start or stop a run; the
dashboard then shows **Started over MCP · rdmn_mcp_…**. Runs an agent starts are
spaced 30 minutes apart per project, capped at 12 a day, and review at most 1,000
findings. See [Priority Board: Triage from an external agent](Priority-Board#triage-from-an-external-agent-mcp).
The CypherFix page shows a run started anywhere else as soon as you open it.

Findings the model cannot usefully judge never reach it: a missing security
header is a fact, and a dependency advisory's evidence is the advisory text
rather than anything about your target. On a real project that is most of the
graph, which is where the cost would otherwise go.

A review lasts while its evidence is unchanged, so a later run keeps it and it
costs nothing.

**Where a fix item's text comes from.** A fix item's solution and evidence come
from the built-in AI's review only. An external agent's review over MCP can move a
finding's score, but its text never reaches a fix item, and so never reaches the
CodeFix agent. And an agent's **false positive** keeps its finding in the fix
group: only your own False positive, or the built-in review's, takes a finding out
of its fix item.

**A fix item follows its findings when the grouping changes.** A run can produce a
group key no fix item carries yet: after a change to how findings are grouped
(secrets now split per key), a project import or a scan-version restore. Before
creating a new item, the run looks for an existing one that no group of this run
claims and that shares at least half of the new group's findings, and moves it to
the new group instead. The largest overlap wins; on a tie, an item somebody is
working on, then the most recently updated. Each item moves at most once per run.
A moved item keeps everything it had: a **dismissed** item stays dismissed, and an
item a CodeFix session, branch or pull request owns keeps its session, branch, PR
and wording, with only its rank and findings refreshed. So a dismissed or
in-progress fix is never split from a fresh duplicate. A run's result reports how
many items moved (`repointed`), next to how many were created, updated and deleted.

### What You See During Triage

- **Progress bar** — fills as phases complete (0-100%)
- **Phase label** — name of the current phase (e.g., "Collecting CVE Chains")
- **Thinking section** — shows the AI's reasoning in real-time (last 200 characters visible)
- **Live findings** — the last 6 findings appear with severity badges as they're generated

### Controls

| Button | Action |
|--------|--------|
| **Stop** | Aborts the triage immediately |
| **Close** | Hides the modal (triage continues running in the background) |
| **View Dashboard** | Appears when triage completes; navigates to the remediation dashboard |

---

## Step 3: Browsing the Remediation Dashboard

After triage completes, the dashboard shows all generated remediations sorted by priority:

<!-- Screenshot: cypherfix-dashboard.png — The remediation dashboard showing the header with counts, filters, and the remediations table with severity badges, titles, types, statuses, and actions -->
![Remediation Dashboard](images/cypherfix-dashboard.png)

### Dashboard Header

- **Total count** badge next to the "Remediations" title
- **Critical count** badge (red) if any critical-severity items exist
- **Refresh** button to reload data from the server
- **Re-triage** button to run a new triage analysis

### Filtering

Two dropdown filters at the top of the table:

- **Severity** — All Severities, Critical, High, Medium, Low, Info
- **Status** — All Statuses, Pending, In Progress, No Fix, Code Review, PR Created, Resolved, Dismissed

A **Clear** button appears when any filter is active.

### Remediations Table

Sorted by priority (highest first), then by severity. Each row shows:

| Column | Description |
|--------|-------------|
| **#** | Priority rank number |
| **Severity** | Color-coded badge: Critical (red), High (orange), Medium (yellow), Low (blue), Info (gray) |
| **Title** | Vulnerability title. May include "Exploit Available" or "CISA KEV" tags, and **Agent-verified** on a fix item grouped from findings the [RedAmon agent recorded itself](Priority-Board#findings-the-redamon-agent-found) (a fix shared with a scanner's CVE groups by the CVE and carries no badge) |
| **Type** | Remediation type icon: Code Fix, Dependency Upgrade, Config Change, Infrastructure or Manual Review (see [Remediation Types](#remediation-types)) |
| **Status** | Status badge with icon: Pending (clock), In Progress (play), No Fix (alert), Code Review (eye), PR Created (git), Resolved (check), Dismissed (x) |
| **CVEs** | Associated CVE identifiers |
| **Actions** | Dismiss and Delete buttons |

### Row Actions

- **Click a row** — opens the full remediation detail view
- **Dismiss** — marks the remediation as dismissed (only available for pending items)
- **Delete** — permanently removes the remediation from the database

---

## Step 4: Viewing Remediation Details

Click any row in the dashboard to see the full remediation detail:

<!-- Screenshot: cypherfix-remediation-detail.png — The remediation detail view showing severity badge, status badge, title, description, evidence section with affected assets and identifiers, solution section, and CodeFix button -->
![Remediation Detail](images/cypherfix-remediation-detail.png)

### Header

- **Badges** — severity, status, remediation type, CVSS score (if available), and **Agent-verified** when the item is grouped from findings the RedAmon agent recorded itself
- **Title** — full remediation title
- **Description** — detailed description of the vulnerability and its impact

### Evidence Section

- **Affected Assets** — collapsible list showing asset type (package, host, URL), name, and address. The heading counts every asset the fix covers; when the item stores fewer than that, it says how many it shows (*Affected Assets (40), showing 25*)
- **Identifiers** — clickable tags for CVE IDs (blue), CWE IDs (orange), and CAPEC IDs (purple)
- **Raw Evidence** — code block with terminal output, matched URLs, curl commands, or nuclei results
- **Root cause in code** — when a [white-box](White-Box-Mode#where-the-root-cause-shows-up) session placed any of the item's findings in the source: each file and line with its role. The CodeFix agent starts its work from them
- **Attack Chain Path** — if the vulnerability was confirmed through an attack chain, shows the graph path. When the RedAmon agent found any of the item's findings, it says in how many chat sessions that still exist (*Found by the RedAmon agent in 2 sessions.*), or that those sessions have since been deleted

### Solution Section

- **Suggested Solution** — markdown-rendered remediation guidance with specific, actionable steps
- **Fix Complexity** — estimated difficulty: Trivial, Low, Medium or High (an item from an older release that says critical reads High)
- **Estimated Files** — how many files the fix is expected to touch

### Review History Section

What the last CodeFix run on this item proposed, file by file, and what became of
each block: **accepted**, **rejected** or **not reviewed** (the run ended before
anyone decided, or **Require Approval** was off). Read-only. Every ending of a run
writes it, including a run that pushed nothing, so the work of an unfinished run
is never lost. A very long history keeps the accepted and the newest blocks first
and says how many it left out.

### CodeFix Section

At the bottom of the detail view, the CodeFix section shows one of these states:

| State | What You See |
|-------|--------------|
| **Ready** | "Start CodeFix Agent" button enabled, with a note about what the agent will do |
| **Missing settings** | Yellow alert listing which CypherFix settings need to be configured. Button disabled |
| **Manual only** | "This remediation type (*type*) requires manual intervention.", where *type* is the item's label from the shared vocabulary: **Manual Review** or **Infrastructure**, the two types CodeFix does not handle (**Other** for a type no release knows) |
| **Already has PR** | **View Pull Request**, a link to the pull request on GitHub, with its status |
| **In progress** | **Open the running CodeFix**: the fix keeps running after you close the tab, and this button takes you back to it ([details](#closing-the-tab-does-not-stop-the-fix)) |
| **Could not fix** | The agent's notes on why it could not fix the issue, and **Retry CodeFix Agent** |

### Navigation

- **Back to Dashboard** button (top-left) returns to the remediations list
- **Dismiss** and **Delete** buttons available in the top-right

---

## Step 5: Starting the CodeFix Agent

1. From the remediation detail view, click **"Start CodeFix Agent"**
2. You'll be taken to the **DiffViewer** — a full-screen activity log view

The first time, before anything starts, you are asked to choose your **CodeFix** model; it is saved to your account ([Models by feature](Global-Settings#models-by-feature)). CodeFix never starts without one, and never on a default. Choose a strong model that supports tool calls: the agent works entirely through the tools listed below. If the provider refuses the model, *Your model X could not be used* appears and the picker opens again.

<!-- Screenshot: cypherfix-codefix-start.png — The DiffViewer showing the header with back button, remediation title, and stats, plus the activity log starting with the cloning phase -->
![CodeFix Starting](images/cypherfix-codefix-start.png)

The CodeFix agent performs these steps automatically:

1. **Clones** your repository (the configured default repo and branch)
2. **Explores** the codebase — reads files, searches for relevant code, maps the repository structure
3. **Plans** the fix — generates a fix plan with the list of files to modify and the approach
4. **Implements** changes file by file — each edit produces a diff block for your review
5. **Verifies** the fix — runs basic checks to ensure the code compiles
6. **Commits, pushes, and opens a PR** on GitHub

### Header Controls

| Control | Description |
|---------|-------------|
| **Back** (arrow) | Returns to the remediation detail view. Does not stop the agent |
| **Stats** | Shows "X accepted, Y rejected, Z pending" for diff blocks |
| **Stop** | Halts the agent immediately. Nothing is pushed; the proposed blocks are kept in the item's [Review History](#review-history-section) |

### Closing the tab does not stop the fix

The run belongs to RedAmon, not to your browser tab:

- **Close the tab and the fix goes on.** A run that finishes opens its pull
  request with nobody connected.
- **Come back to it** with **Open the running CodeFix** on the item: the activity
  log is replayed in order, with every block in its current state and the one
  waiting for your review. Only the person who started the run can open it.
- **A change waiting for your review** is rejected (never accepted) after 5
  minutes while a tab is open. With no tab open the run pauses instead, for up to
  30 minutes; then it stops, pushes nothing, and the item goes back to Pending
  with its blocks kept.
- **One session per item.** While a fix runs, starting it again from another tab
  of yours opens the same run. Anyone else's start on that item is refused:
  *Another session is fixing this item. Nothing was changed.* The item is free
  again once that run ends, or within two minutes when the agent restarts under it.

---

## Step 6: The Activity Log

The activity log is a chronological stream of everything the CodeFix agent does — similar to watching a developer work in real-time:

<!-- Screenshot: cypherfix-activity-log.png — The activity log showing a mix of phase separators, thinking blocks, tool calls with their output, a fix plan, and diff blocks -->
![Activity Log](images/cypherfix-activity-log.png)

### Entry Types

| Icon | Type | Description |
|------|------|-------------|
| — | **Phase** | Horizontal separator showing the current phase (e.g., "Cloning Repository", "Exploring Codebase", "Implementing Fix") |
| Brain | **Thinking** | The AI's reasoning text. Collapsible — click "Show more" for long reasoning blocks |
| Wrench | **Tool Call** | A tool execution (e.g., `github_read src/auth.ts`). Shows a spinner while running, then the output when done. Click to expand/collapse |
| Clipboard | **Fix Plan** | The agent's planned approach: a description of what will change and a list of files to modify or create. Expanded by default |
| File | **Diff Block** | A proposed code change requiring your review. See [Step 7](#step-7-reviewing-diff-blocks) |
| Git merge | **PR Created** | Link to the created pull request with title and file change stats |
| Alert | **Error** | Error message if something goes wrong |
| Checkmark | **Complete** | "CodeFix completed" confirmation |

### Auto-Scroll Behavior

- The log **auto-scrolls** to the bottom as new entries appear
- If you **scroll up** to review earlier entries, auto-scroll pauses
- **Scrolling back to the bottom** resumes auto-scroll

**Long runs are shortened, never cut off.** Before a model call that would pass
80% of the model's context window, the oldest tool output is replaced by a
one-line note of what was dropped, then old reasoning. Your guidance, every edit
the agent proposed and the latest turn are never shortened. No model is asked to
summarise anything.

### CodeFix Agent Tools

The agent has 11 tools for exploring and modifying the cloned repository:

| Tool | Purpose |
|------|---------|
| `github_glob` | Find files by glob pattern (e.g., `**/*.ts`, `src/**/*.py`) |
| `github_grep` | Search file contents with regex |
| `github_read` | Read a file's full contents |
| `github_edit` | Edit a file — produces a diff block for approval |
| `github_write` | Create a new file — produces a diff block for approval |
| `github_bash` | Run build/test commands in the cloned repo (e.g., `npm install`, `go build`) — executed inside an isolated sandbox (see below) |
| `github_list_dir` | List directory contents |
| `github_symbols` | Search for code symbols (functions, classes, variables) |
| `github_find_definition` | Find where a symbol is defined |
| `github_find_references` | Find all references to a symbol across the codebase |
| `github_repo_map` | Get a high-level repository structure overview |

### Security: builds run in an isolated sandbox

Because CodeFix clones and builds **your repositories** — which can contain attacker-influenced content (a malicious `postinstall` script, a prompt-injected README) — every build/test command (`github_bash`) runs inside a **dedicated, locked-down sandbox container**, not inside RedAmon's agent:

- The sandbox is **spawned fresh for each remediation and destroyed afterwards**.
- It holds **no RedAmon secrets** and **cannot reach RedAmon's internal services** (it has internet access only, so dependency installs still work).
- It runs **non-root with all Linux capabilities dropped, a read-only filesystem, and CPU/memory limits**.
- Your **GitHub token never enters the sandbox** — cloning, committing, and pushing happen outside it.
- Commits include **only the files the agent edited and you approved** (build artifacts and any files a build slips in are excluded), and the agent will **refuse to push to your default branch / `main` / `master`**.

This requires the sandbox image to be built once: `docker compose --profile tools build codefix-sandbox`. If it is missing, `github_bash` is disabled (the agent can still read and edit files) rather than running unsandboxed.

**The agent is told exactly which toolchains it can build with.** The sandbox image records the runtimes it carries (Node, Python, git and the others it was built with), and each run reads that list once the sandbox is up: the agent's instructions name those and nothing else, so it never plans a build with a compiler the sandbox lacks. With no sandbox, its instructions say builds are unavailable.

---

## Step 7: Reviewing Diff Blocks

When the agent proposes a code change (via `github_edit` or `github_write`), a **diff block** appears inline in the activity log:

<!-- Screenshot: cypherfix-diff-block.png — A diff block showing the file header, block info bar, split diff view with red (removed) and green (added) lines, and Accept/Reject buttons -->
![Diff Block](images/cypherfix-diff-block.png)

### Diff Block Layout

1. **File header** — filename and detected programming language
2. **Block info** — block number (e.g., "Block 1 of 5"), affected line range, description of the change
3. **Split diff view** — side-by-side comparison:
   - **Left pane (OLD)** — original code with removed lines highlighted in red
   - **Right pane (NEW)** — modified code with added lines highlighted in green
   - Gray lines show unchanged context
4. **Action buttons** — Accept or Reject

### Accepting a Block

Click **Accept** (checkmark icon). The block is marked as accepted and the agent continues to the next step.

### Rejecting a Block

1. Click **Reject** (X icon)
2. An input field appears where you can type an optional rejection reason (e.g., "Use parameterized queries instead of string escaping")
3. Click **Reject** again to confirm, or **Cancel** to go back
4. The agent receives your rejection reason and adjusts its approach accordingly

> **Tip:** With **Require Approval** on (the default), the agent waits for your decision on each block before it goes on. With a tab open, a block nobody answers is **rejected** after 5 minutes, never accepted; with no tab open the run pauses for up to 30 minutes, then stops without pushing. With **Require Approval** off, each change goes into the pull request without a review, and the item's Review History shows it as *not reviewed*.

### Block Statuses

| Status | Meaning |
|--------|---------|
| **Pending** | Awaiting your decision |
| **Accepted** | You approved the change — it will be included in the commit |
| **Rejected** | You rejected the change — the agent may try an alternative approach |

---

## Step 8: Pull Request Creation

A pull request is opened only when the run **finishes**. A run that reaches its
iteration limit, keeps failing on the model, is stopped, pauses past 30 minutes
with nobody to review, or loses the item to another session pushes nothing: half
a fix must not read as a finished one. The item goes back to **Pending**, its notes
say why nothing was pushed, and every proposed block is kept in its
[Review History](#review-history-section). Start the fix again to continue.

When the run finishes, the agent:

1. **Commits** all accepted changes with a descriptive commit message
2. **Pushes** to a new branch using the configured prefix (e.g., `cypherfix/fix-sql-injection-42`)
3. **Opens a pull request** on GitHub targeting the default branch

<!-- Screenshot: cypherfix-pr-created.png — The PR Created entry in the activity log showing the PR title, files changed count, lines added/removed, and a View PR button -->
![PR Created](images/cypherfix-pr-created.png)

The PR entry in the activity log shows:

- **PR title** — descriptive title summarizing the fix
- **File stats** — number of files changed, lines added and removed
- **View PR** button — opens the pull request on GitHub in a new tab

The remediation status automatically updates to **PR Created**, and the remediation detail view will show a direct link to the PR on GitHub.

---

## Remediation Lifecycle

Each remediation follows this lifecycle:

```
pending
├── Start CodeFix → in_progress
├── Dismiss → dismissed
└── Delete → (removed)

in_progress
├── Agent succeeds → pr_created
├── Agent cannot fix it → no_fix
├── Stop agent → pending
└── Run ends unfinished (iteration limit, model failures,
    30 minutes waiting for a review, item taken over) → pending

no_fix
├── Retry CodeFix → in_progress
├── Dismiss → dismissed
└── Delete → (removed)

pr_created
├── View PR on GitHub
├── Mark as resolved → resolved
└── Delete → (removed)

code_review
├── Mark as resolved → resolved
└── Dismiss → dismissed

resolved (final state)

dismissed (final state)
```

---

## Remediation Types

Not all remediations can be handled by the CodeFix agent:

| Type | Agent Support | Description |
|------|:---:|-------------|
| **Code Fix** | Yes | Source code changes (e.g., fix SQL injection, add input validation, patch XSS) |
| **Dependency Upgrade** | Yes | Upgrade vulnerable packages in package.json, requirements.txt, go.mod, etc. |
| **Config Change** | Yes | Modify configuration files (nginx.conf, Apache configs, app settings) |
| **Infrastructure** | No | Requires infrastructure-level changes (firewall rules, network configuration, cloud settings) |
| **Manual Review** | No | A person must act: rotating a leaked credential or API key, or checking something no code change fixes |

Triage, the dashboard, the detail view and CodeFix use these five names and nothing else. A fix item written by an older release keeps working: *Dependency Update* reads as Dependency Upgrade and *Secret Rotation* as Manual Review.

For remediation types that require manual intervention, the detail view displays an informational message instead of the CodeFix button.

---

## Re-running Triage

You can re-run triage at any time to pick up new findings:

- From the **dashboard header**, the **Re-triage** button
- From the **empty state**, the **Start Triage** button
- From the **Priority Board** toolbar, the same button again

**When to re-run triage:**

- After running a new reconnaissance scan that discovered additional vulnerabilities
- After a GVM scan completes with new network-level findings
- After running attack chains that produced new exploit confirmations
- After updating the target application and wanting to verify fixes

The triage agent is smart enough to skip issues that already have existing remediations, avoiding duplicates.

A finding's review is kept while its evidence is unchanged. After you switch the Triage review model, the next run reviews the built-in AI's reviews again, once; an external agent's review is never re-reviewed by a run.

**Muted findings leave triage.** At the next run, a fix item whose findings are all muted is removed if nobody has touched it, or kept with no live findings if someone owns it. [Multi mute](Muted-Nodes#multi-mute) says how many fix items will update when you close it.

---

## Troubleshooting

### CodeFix button is disabled

**Cause:** Missing required CypherFix settings.

**Fix:** Go to Project Settings (**Ops Config** in the top bar) → CypherFix Settings tab. The alert below the button lists exactly which fields are missing (GitHub Token, Default Repository, Default Branch, or Branch Prefix).

---

### Triage finds no remediations

**Cause:** The Neo4j graph has no vulnerability data.

**Fix:** Run at least one reconnaissance scan first. The triage agent queries the graph for vulnerabilities, CVEs, secrets, and security check results. If none exist, there's nothing to triage.

---

### Agent fails with "authentication error"

**Cause:** GitHub token is expired, revoked, or lacks the required `repo` scope.

**Fix:** Generate a new Personal Access Token at GitHub → Settings → Developer Settings → Personal Access Tokens → Tokens (classic). Make sure to select the `repo` scope.

---

### Agent fails with "repository not found"

**Cause:** Incorrect repository format or insufficient permissions.

**Fix:** Check that the Default Repository setting uses the exact `owner/repo` format (e.g., `myorg/myapp`, not just `myapp`). Verify your token has access to that repository (especially for private repos).

---

### Diff blocks time out

**Cause:** With "Require Approval" on, the agent waits for your accept/reject decision on each block. With the tab open, a block you do not answer within 5 minutes is rejected (never accepted), and the agent tries another approach. With no tab open, the run pauses; after 30 minutes it stops and pushes nothing.

**Fix:** Answer each block while the tab is open, or come back within 30 minutes with **Open the running CodeFix**. If you start the fix again, the earlier proposal is in the item's Review History. Turn "Require Approval" off only for a repository where changes may go into a pull request unreviewed.

---

### Agent produces incorrect fix

**Cause:** The AI may misunderstand the codebase structure or the correct fix approach.

**Fix:** Reject the diff block and provide a descriptive reason (e.g., "Use prepared statements instead of input escaping"). The agent reads your feedback and attempts an alternative approach. You can also stop the agent and retry with more specific guidance.
