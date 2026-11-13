<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/sharing-projects](https://www.redamon.org/docs/sharing-projects)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Sharing Projects

A project has one owner. With sharing on, the owner can let colleagues open it **read-only**: they see the owner's graph, findings and reports exactly as the owner does, and they change nothing. The owner chooses who, whether they also get the raw data and files, and until when, and can take the access back at any moment. Administrators who hold oversight can also read any project, and every such read is shown to the owner.

This page covers read sharing. Read & Write sharing (changing settings, running scans, using the agent on someone else's project) is a separate switch; until it is on, those choices are shown in the share window but cannot be picked.

---

## Turning sharing on

Sharing needs two things, and with either one off every project is private exactly as before:

1. **The switch.** In `.env` set `RBAC_IDENTITY_ENABLED=true`, `RBAC_PERMISSIONS_ENABLED=true` and `RBAC_SHARING_ENABLED=true` (sharing needs the other two; see [User Management](User-Management#permissions-rbac_permissions_enabled)), then run `./redamon.sh up`. After turning the permissions switch on or off, also run `docker compose restart agent`.
2. **Root's sharing policy.** In the **Admin console**, **Instance**, **Sharing policy**, Root ticks **Sharing is on** and confirms with Root's password. Only a [confirmed Root](User-Management#root) can change the policy. The other settings there:

| Setting | What it does |
|---|---|
| **Sharing is on** | Off (the default): no project can be shared, and existing shares give no access until it is on again |
| **Highest level a share may have** | Read, or Read & Write once write sharing exists |
| **Members may grant Exploitation & shells** | A write extra; off by default |
| **Administrators see every share** | On (the default): an administrator with oversight can list a project's shares and sees the share rows in its activity |
| **Default share expiry (days)** | Empty: a share has no end unless the owner sets one. A number from 1 to 3650: a share made without an end date ends after that many days |

Turning sharing off again (the switch or the policy) makes every project private at once. The shares are kept and count again when sharing is back on.

---

## Access levels

| Choice in the share window | Gives |
|---|---|
| **Viewer** | Read |
| **Analyst** | Read + Raw data & files |
| **Custom** | Read, with or without Raw data & files |
| Editor, Operator, Red-teamer, Co-owner | Read & Write presets: listed, but disabled ("Coming when write sharing is on") |

**Read** opens the project and its results. **Raw data & files** adds what can hold credentials or a target's private data: captured traffic, the agent's workspace files, the raw scan outputs and the content of the agent's attack-chain steps. Give it as you would hand over the files.

### What a collaborator sees

| Area | Read | Read + Raw data & files |
|---|---|---|
| Graph, Insights dashboards, Red Zone | Yes, the owner's graph, node for node | Yes |
| Attack chains | Their structure and findings; each step's thought, reasoning, command line, output and error are hidden, as are a failure's lesson, a decision's reason, a chain's final outcome and an exploit finding's commands and cracked password | Everything |
| Saved graph views | The owner's views, listed; a view whose query names a step's content is refused, and a view that returns a table rather than nodes answers no rows | Run in full |
| Recon status and logs, scan timeline and versions | Yes | Yes |
| Scan result downloads (recon JSON, GVM, GitHub hunt, JS recon, supply chain, TruffleHog) and the AI attack-surface transcript | No | Yes |
| Reports | Listed and opened; a report that holds the Fireteam's step content opens only with raw data | Yes |
| Priority Board, findings, evidence, muted findings, mute rules, remediations | Yes | Yes |
| Rules of Engagement | A summary: the document's name, type, size and date, the engagement dates and the limits RedAmon enforces. Never the contacts, the text or the document itself | Same |
| Authentication profile | Its type, header names, scope hosts and status, never a value | Same |
| Scan schedules | The list, with who created each one and who started each run | Same |
| Captured traffic (TrafficMind), workspace files | No | Yes, the owner's |
| Project settings | Every setting, read-only, except the owner's secrets (below) | Same |

A collaborator never gets, at any level:

- **The owner's secrets in the project settings**: the CypherFix GitHub token, the GraphQL authentication value, the ownership token, the phishing SMTP settings, the OpenAPI sources, the Rules of Engagement contacts, document and parsed text, and every tool's custom request headers.
- **The agent's conversations** on the project: they stay their author's.
- **The Kali terminal**, the agent chat, the Cypher assistant (it spends the owner's model key), a project export, or any change.

**Found secrets are part of what recon found.** Every level, Viewer included, shows the graph as the owner sees it, so the secrets recon found (the Red Zone **Secrets** screen, the full links that carried a token) and the reports are readable. The share window says so on every level.

**The Kali sandbox is shared.** Every project on the server runs its agent commands and terminal in one Kali container. A read share runs nothing there; the share window shows this notice beside **Use AI agent** and **Exploitation & shells**, the write extras that would.

---

## Sharing a project

1. On the **Projects** page, press **Share** on your project's card, or **Share** beside the settings icon in the header while the project is open.
2. Type the person's **exact email**. There is no list of accounts to pick from.
3. Pick **Viewer**, **Analyst** or **Custom**; optionally an end date (**Ends on**: the share ends at the end of that day) and a note (at most 500 characters).
4. Press share. The window shows the person the server found, with their name, email and account type, so you can check it is the right one.

The server refuses an email with no account (*"No account has this email."*), an account that is disabled or has not finished its invitation, yourself, the owner, and someone who already has a share (change theirs instead). Each lookup is recorded without the email; a person may look up 20 emails a minute.

You need the `project:share` permission (every member holds it unless an administrator took it away). Sharing is refused while an administrator acts as you.

---

## Changing, revoking and leaving

The share window lists **People with access**: each person's level, Raw data & files, end date (an expired share says so and gives no access), who granted it, and the note.

- **Change** edits the level, Raw data & files, the end date or the note.
- **Revoke** (after a confirmation) ends the access at the person's next click. A page they have open notices within 30 seconds, sends them to the Projects page and says *"Access ended"*.
- **Leave**: a collaborator gives up a share from the project's card or the header. The owner sees it in the activity.

## Shared with me

The **Projects** page gets a **Shared with me** section once something is shared with you: each card says who shared it (*Shared by* name and email) and your level (*Read* or *Read + Raw data*), with a filter **All / My projects / Shared with me**. A shared card has **Leave** and never **Delete**.

## Working in a shared project

Everything you cannot do is greyed out with the reason as its tooltip, *"Read access, shared by Anna (anna@example.com)"*: the scan starts, pauses and stops, the Priority Board's verdicts, mutes and triage run, report generation and deletion, the workspace uploads and deletions, traffic deletion, the scan versions and schedules, and the scan queue's actions. The project settings open read-only with a notice, and the RedAmon Terminal tab is hidden. **Save as Preset** stays: it copies the settings into your own presets.

The page checks your access every 30 seconds while the project is open: when it ends you are taken to the Projects page, and when it narrows (raw data taken away) the controls follow.

## Expiry

A share with an end date stops working at that moment: every request checks it. Every 5 minutes the recon orchestrator also removes the expired shares (`RBAC_SWEEP_INTERVAL` in `.env`, in seconds), records each one as *A share expired* and closes the person's open connections to that project.

---

## The project activity

Under sharing, the project's settings page has an **Activity** link (`/projects/<id>/activity`) for the owner and for administrators with oversight. It lists who did what on the project, newest first, 50 at a time: sharing changes, oversight reads and break-glass, actions an administrator took while acting as someone, settings, scans, findings, agent work and MCP clients. Each line names the person with their email and account type, the person a share was given to, and when an administrator acted as someone, both of them. A filter picks one group. It never shows the details of a change, a lookup's email or an account id. Collaborators have no Activity link.

---

## Oversight and break-glass

**Oversight.** With sharing on, an administrator holding `projects:oversee` (*Full admin*, which every administrator without a profile is, and *Security auditor*) can read any project at **Read**, without raw data and files and without anyone's agent conversations. On the Projects page, **All projects (oversight)** lists every project with its owner. The first read of a project by an administrator each day (UTC) is recorded as *Read the project by oversight* and shows in the owner's activity. Oversight never applies while the administrator acts as someone, and never reaches an MCP token.

**Break-glass.** For an emergency, the confirmed Root can open a project with Raw data & files too: on the project's card in **All projects (oversight)**, give a reason, a duration (at most 240 minutes) and Root's password. The owner is told at their next sign-in, the activity shows *Opened break-glass access* (and *Closed break-glass access* when Root closes it early), and the access ends by itself when the time runs out.

**In the admin console.** With the [admin console](Admin-Console#projects-and-shares) on, **Admin → Projects** lists every project with its owner and live share count, with **Open read-only** (oversight, as above), and **Admin → Shares** lists every share on the instance with its level, raw data and expiry, while **Administrators see every share** is on. There the confirmed Root can also revoke any share (Root's password; the person's open connections to the project close, and the revoke is recorded as forced, also in the owner's activity) and delete a project.

## Acting as a collaborator

An administrator acting as someone reaches the projects shared with that person read-only, never more, whatever the administrator's own access. The first time each day (UTC) the administrator opens such a project, the owner's activity shows *Opened the project*, naming the administrator and the person they act as.

## MCP tokens

An [MCP Server](MCP-Server#minting-a-token) token reaches the projects shared with you only when you tick **Include projects shared with me** (asks your password), optionally limited to the shared projects you pick. On a shared project only the read tools answer; raw Cypher and saved views need a share with Raw data & files, and natural-language questions are refused.

---

## What is recorded

Every share, change, revoke, leave and expiry, each email lookup (without the email), each day's oversight read, break-glass opened and closed, and a change of the sharing policy (its setting names) go to the audit log: `project.share.grant`, `.update`, `.revoke`, `.leave`, `.expired`, `.lookup`, `project.oversee`, `project.breakglass`, `project.breakglass.end`, `instance.settings_changed`. A share's note is never recorded.

## Next steps

- [User Management](User-Management): roles, Root, permissions and acting as a user.
- [MCP Server](MCP-Server): tokens for your own agents.
