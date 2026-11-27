<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/insights-dashboard](https://www.redamon.org/docs/insights-dashboard)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Insights Dashboard

**Insights** (`/insights`) is the page you open when you want to know where a project stands. It answers three questions, in this order:

1. **What is proven?** Which findings are real enough to put in a report today.
2. **What still needs validation?** Which findings might be real, and what is missing before anyone can say so.
3. **Where should I look next?** Which hosts, fixes and findings deserve your time first.

Insights does not run scans and does not change anything. It **reads** what the scans found and what the [Priority Board](Priority-Board) decided about each finding, and lays it out so you can understand it in a few minutes. Every number on it counts the same findings the [client report](Pentest-Reports) counts, so a figure you read here is the figure your client will read.

Open it from **Insights** (the trending-up icon) in the top bar, with a project selected. Without a project, Insights says so and offers **Go to Projects** and **View portfolio**. The **ⓘ** next to the title opens this page.

![Insights for one project: the header, the decision brief, the four disposition cards, the line naming what is not counted, and the five tabs, with the Overview's first cards below](images/insights-dashboard.png)

---

## Table of Contents

- [Insights in one minute](#insights-in-one-minute)
- [Words you will see](#words-you-will-see)
- [What Insights counts](#what-insights-counts)
- [The top of the page](#the-top-of-the-page)
- [The Overview tab](#the-overview-tab)
- [The Findings tab](#the-findings-tab)
- [The CVEs & exploits tab](#the-cves--exploits-tab)
- [The Attack surface tab](#the-attack-surface-tab)
- [The Agent chains tab](#the-agent-chains-tab)
- [Charts and tables](#charts-and-tables)
- [Links into the Graph Map and the Priority Board](#links-into-the-graph-map-and-the-priority-board)
- [The portfolio](#the-portfolio)
- [Access](#access)
- [For scripts: the API](#for-scripts-the-api)
- [Common questions](#common-questions)
- [Next Steps](#next-steps)

---

## Insights in one minute

A finding travels through RedAmon in four steps, and Insights shows where every finding is on that road:

```
 1. A scan finds something          →  a finding in the graph (a vulnerability, a leaked secret, ...)
 2. A triage run ranks it           →  a tier (how urgent) and a disposition (can it be reported?)
 3. A review or a person judges it  →  an AI review adds an opinion; a person's decision is final
 4. The report is written           →  only the findings that are proven or confirmed go in as "reportable"
```

Steps 2 and 3 happen on the [Priority Board](Priority-Board). Insights never makes those decisions: it reads them. So if a number on Insights looks wrong, the place to change it is the Priority Board (mark a finding Real or False positive, or run triage again), and Insights follows on its next read.

Three rules run through the whole page:

- **Proof beats severity.** A scanner saying "critical" is a claim. A finding is *reportable* only when something proved it (an exploit, a validator, the agent) or a person confirmed it.
- **Unknown is never zero.** When Insights cannot read a number, it shows **unknown** or **—**, never 0. A 0 always means "we looked and found none".
- **Nothing reads as an all-clear by accident.** Zero reportable findings on a project nobody triaged means *nobody looked*, and the page says so.

---

## Words you will see

| Word | What it means in plain words |
| --- | --- |
| **Finding** | One thing a scanner or the agent reported: a vulnerability, a leaked secret, a malicious package, a weak configuration. |
| **Counted** | A finding Insights includes in its numbers. Muted findings, findings no longer reported and unconfirmed leads for the agent are not counted (see [What Insights counts](#what-insights-counts)). |
| **Triage run** | The Priority Board's ranking pass. It scores every finding, groups findings that one fix closes, optionally asks an AI to review them, and publishes the result. |
| **Tier** | How urgent a ranked finding is: **T1 Act now**, **T2 Act soon**, **T3 Plan**, **T4 Track**. |
| **Disposition** | Whether a finding can go in a report: **Reportable**, **Candidate**, **Info** or **Excluded**. |
| **Blocker** | For a candidate, the reason it is not reportable yet: the first report gate it failed, or that nobody could check. |
| **Report gates** | Four checks a finding needs to pass to be reportable: reachable now, attributed to the target, passed its control check, impact shown. |
| **Score** | A number from 0 to 100 that orders findings on the board. Each tier is a band of 25 points: T4 is 0 to 25, T3 is 25 to 50, T2 is 50 to 75, T1 is 75 to 100. |
| **Proof** | Evidence that a finding is real on *this* target: a GVM active check, an agent exploit or confirmation, a finding the RedAmon agent demonstrated itself, a credential the provider accepted, a malicious-package verdict. |
| **Lead for the agent** | A candidate that recon found and only the AI agent can confirm (for example an exposed route or a serialized object). It is not counted until the agent confirms it. |
| **RedAmon agent finding** | A weakness the [AI agent](AI-Agent-Guide#what-the-agent-adds-to-the-priority-board) recorded in a chat and added to the Priority Board itself. Its source reads **RedAmon agent**. It is counted like any finding, and reportable once the agent demonstrated it or a person confirmed it. Not the same as a lead for the agent. |
| **Review** | An AI's opinion on a finding (Real, Doubtful, Unclear, False positive). A review informs; it never removes a finding from the numbers. |
| **A person's decision** | Real or False positive, clicked by a person on the board. It outranks every review and every rule. |

---

## What Insights counts

Insights counts the **eight finding types** RedAmon writes to the graph:

| Type | What it is |
| --- | --- |
| `Vulnerability` | A vulnerability from a scanner (Nuclei, the security checks, OSV, GVM, ...) or one the RedAmon agent recorded itself |
| `JsReconFinding` | Something the JavaScript analysis found in the target's scripts |
| `Secret` | A credential or key found on the target |
| `MultiscannerFinding` | A secret from the secret multiscanner |
| `GithubSecret` | A secret found in a GitHub repository |
| `GithubSensitiveFile` | A sensitive file found in a GitHub repository |
| `MalPackageFinding` | A known-malicious package in a dependency |
| `ExploitGvm` | An exploit GVM confirmed on the target |

Three groups are **left out of every count**. They are not deleted and not hidden from you; they are simply not part of what the page adds up:

| Not counted | Why | Where you still see it |
| --- | --- | --- |
| **Muted** | A person, an agent or a Mute Rule hid it, usually because it is noise | the report's "Suppressed" lines; Muted Nodes |
| **No longer reported** | A later scan of its source no longer reports it, but a person had touched it, so it was kept | the Priority Board |
| **Leads for the agent** | A recon candidate waiting for the agent to confirm it; it is counted as soon as it is confirmed | the Priority Board, and the worklist with **Show N leads for the agent** |

### The four dispositions

Every counted finding has exactly one **disposition**. It answers one question: *can this go in a report?* The Priority Board and the report use the same rules, so the three always agree.

| Disposition | Meaning | Example |
| --- | --- | --- |
| **Reportable** | Proven on the target, or confirmed by a person | GVM exploited it; or you clicked **Real** on the board |
| **Candidate** | Might be real: verify before reporting. Carries a **blocker** that says what is missing | A scanner matched a template, but nobody showed it is reachable now |
| **Info** | No impact, even if real | A publishable API key that is meant to be public |
| **Excluded** | A person called it a false positive, or it was resolved | You clicked **False positive**; a leaked key the provider now rejects |

An **AI review never takes a finding out of the numbers**. If the AI calls a finding a false positive, it stays a candidate with the blocker "AI review: likely false positive" until a person decides. This is on purpose: a reviewer reads text the target controls, and a target could talk its way out of the report.

### The four tiers

The **tier** is a different question: *how urgent is it?* A finding can be urgent and still not reportable (a T1 candidate nobody proved yet), or reportable and not urgent (a T3 finding a person confirmed). Read the two together:

| Tier | Name | What to do |
| --- | --- | --- |
| **T1** | Act now | Proven, or close to it, with serious impact. Work on it today. |
| **T2** | Act soon | Likely real and damaging. Plan it this week. |
| **T3** | Plan | Credible, with impact worth planning for. |
| **T4** | Track | Low urgency. Keep an eye on it. |

Only **ranked** findings have a tier. A finding found since the last triage run has no tier until the next run, so it is never silently counted as Track.

### Unknown is not zero

If Insights cannot read a number (the database did not answer, a block failed, the scan orchestrator is down), it shows **unknown**, **—** or "could not be read". It never shows 0 in its place, because a 0 would tell you "nothing there" when the truth is "we do not know".

---

## The top of the page

The top of the page is the summary you would read aloud in a meeting. It is the same on every tab.

### The header

- **Insights**, then the project's name and target. The icon before the name shows the project's mode (single domain, domain batch or IP).
- **The triage run chip** (top right) says how fresh the rankings are: *Triage run · 3 days ago · score model v3.12.0*. If the run did not finish the whole project it adds **partial**. Other states: *Triage running* (with the step it is on), *No triage run yet*, and *Triage state unknown* when it could not be read.
- **Refresh** reads every block again.
- **Project** switches to another project; **View portfolio** opens [the portfolio](#the-portfolio).
- **Your access** (for example *Owner*, *Editor* or *Viewer*). If your access does not reach raw data it adds **raw data hidden**, which means the agent's step content is not sent to your browser (see [Access](#access)).
- **Open Priority Board** and **Open Reports** take you to the places where findings are decided and reports are generated.

### The decision brief

![The decision brief with its "Next steps and what this page does not claim" list open](images/insights-brief.png)

The brief is one paragraph that tells you where the project stands, in words:

- Its **headline** says how many findings are ready for the report, for example *4 findings are ready for the report*, or *Nothing is proven yet*.
- The paragraph splits the reportable findings by tier (*4 Plan*), says how many **candidates** still need validation, and names the **most common blocker**, the single gap that keeps the most candidates out of the report.
- It says how many findings were **found since the last run** and are not ranked yet, and how many candidates an **AI review** flagged as false positives (they stay counted until a person decides).
- **Next steps and what this page does not claim** opens a short checklist: review the proof on the reportable findings, close the top validation gap, run triage again if findings are unranked, and a reminder that severity is a scanner's claim and a CVE association is a lead, not a vulnerability.

The brief has two other forms. On a project **nobody has triaged** it says *Nothing here has been triaged yet* and tells you to run triage on the Priority Board: zero reportable findings there is not an all-clear. If the findings **could not be counted** at all, it says so and claims nothing.

In the screenshot above, the project has 4 reportable findings (all T3 Plan, each confirmed by a person) and 882 candidates. The blocker reads *credible, with impact worth planning for*: this project was last triaged before the report gates existed, and such a run stored no blocker, so the board shows the finding's tier rule in its place until the next run.

### The four cards

Under the brief sit four cards, one per disposition. Each shows **how many counted findings** have that disposition, a one-line meaning, and a footer with the most useful detail. **Click a card** to open the Findings tab's worklist filtered to that disposition.

| Card | Meaning | Its footer |
| --- | --- | --- |
| **Reportable** | Proven, or confirmed by a person | The tiers the reportable findings sit in (for example a **T3 · Plan** chip), and *N found by the RedAmon agent* when some are the agent's own |
| **Candidates** | Might be real: verify before reporting | **Top gap**: the most common blocker and how many candidates it holds back |
| **Info** | No impact, even if real | How many keys are public by design (a publishable key is meant to be seen) |
| **Excluded** | A person called it false, or it was resolved | How many a person called false positive, and how many were resolved |

The four numbers always add up to the counted total.

### The line under the cards

A thin line under the cards spells out the arithmetic: *887 counted: all eight finding types, muted and no-longer-reported excluded, Priority Board disposition rules · not counted: 0 leads for the agent awaiting its confirmation, 0 no longer reported by their scanner, 6 muted*.

Add the counted findings to the three not-counted groups and you get the Priority Board's own total. That is how you check, at a glance, that Insights and the board are looking at the same findings.

---

## The Overview tab

Five tabs sit under the cards: **Overview**, **Findings** (with its count), **CVEs & exploits**, **Attack surface** and **Agent chains**. You can move between them with the arrow keys, Home and End. The open tab, every filter and the open finding are kept in the address bar, so copying the link reopens exactly the same view.

The Overview is a set of cards that each answer one question. Read it top to bottom.

### Act on these first

![Act on these first: four reportable findings in board order, each with its score, tier, disposition, type and signals](images/insights-ov-act-first.png)

**The findings to work on before anything else.** The list holds the reportable findings first, then the Act now and Act soon candidates, in the Priority Board's own order. Each row shows:

- **Finding / affected asset**: the finding's name and the host, URL or package it was found on.
- **Score · tier**: the board's score and tier chip.
- **Disposition**: Reportable, Candidate, Info or Excluded, and under it either who confirmed it (*Confirmed by a person*) or the blocker.
- **Type**: the finding type and the tool that found it (`osv`, `nuclei`, ...).
- **Signals**: short tags that explain the score (for example *dependency*, *CVSS v3*, *live endpoint*).

Click a row, or the arrow at its end, to open its [evidence drawer](#the-evidence-drawer). **All N findings** opens the full worklist. When nothing is reportable, Act now or Act soon, the card is empty: that is good news only if the project has been triaged.

### High-signal targets

![High-signal targets: four tiles, one per package, each with its reportable count, type and top finding](images/insights-ov-high-signal.png)

**The hosts that matter most right now.** Each tile is a host or asset that carries a reportable, Act now or Act soon finding. The tile shows how many such findings it carries (*1 reportable*), their types, and the name of the most urgent one.

The "host" is the one the Priority Board row names. When a finding has no host (a vulnerable package in a repository, for example), its parent asset is used instead, which is why the example shows package names. Click a tile to filter the worklist to that host.

### Attack surface at a glance

**How big the discovered surface is**, as a path from the domain down to the parameters: org domains, subdomains, IP addresses, open ports, base URLs (HTTP services), endpoints and parameters, plus the technologies detected. Each number has a small note under it (how many subdomains answered HTTP, how many endpoints came only from an API specification, and so on).

This describes **what recon discovered, not what was tested or found vulnerable**. A large surface is not bad in itself; it tells you how much ground the findings cover. **Attack surface** opens the full tab (described [below](#the-attack-surface-tab), with a screenshot of the same counts) and **Open Graph Map** opens the project's graph.

### Every finding, from where it was found to what was decided

![The finding flow: 893 Vulnerability findings on the left flowing into Reportable 4, Candidate 882, Excluded 1 and, under Not counted, Muted 6](images/insights-finding-flow.png)

**One picture of every finding.** On the left are the finding types, sized by how many there are. On the right are the dispositions. Each band shows how many findings of one type ended in one disposition.

The findings Insights leaves out (muted, no longer reported, leads for the agent) are drawn on the right too, under **Not counted**, so nothing disappears from the picture. The footer does the sum for you: *893 findings = 887 counted + 6 not counted (6 muted)*. The columns on the right add up to the four cards above.

Click a band or a box to open the worklist on those findings. **Table** shows the same numbers as rows.

### Priority Board status

![Priority Board status: the counted findings by board section, then the ranked findings by tier, with the run and score model at the top](images/insights-ov-board-status.png)

**Where the counted findings sit on the Priority Board.** The top bar splits them into the board's four sections:

- **Ranked**: scored by the last run, most urgent first. This is the working list.
- **Not triaged yet**: found since the last run, or never triaged. They need a run.
- **Likely false positive**: judged not real by a person or a review. A review's verdict keeps it counted as a candidate; a person's makes it excluded.
- **Resolved**: fixed, gone, or a credential that no longer works.

Below it, **Ranked findings by tier** shows how the ranked findings spread across T1 to T4. The footer says who set the final values (rules, a review, a person), and **Open** takes you to the board. The card's subtitle names the run and its score model, so you know which run these numbers come from.

### Validation blockers

![Validation blockers: one blocker holding back 882 candidates](images/insights-ov-blockers.png)

**What keeps the candidates out of the report.** Each line is a blocker and how many candidates it holds back, largest first. A blocker is the **first report gate** a candidate failed or that nobody could check:

| Blocker | What is missing | How to close it |
| --- | --- | --- |
| *unknown: reachable now* / *not reachable now* | Nobody showed the issue is reachable today | Re-test the host, or let the agent confirm it |
| *unknown: attributed* / *shared edge* | It is not clear the asset belongs to the target (a CDN edge serves many customers) | Confirm ownership of the host or IP |
| *unknown: controlled* / *failed its control check* | The finding's control check did not run, or failed | Run the check, or validate by hand |
| *unknown: impactful* / *no impact shown* | Nothing shows what an attacker gains | Demonstrate the impact |
| *not triaged yet* | No run has looked at it | Run triage |
| *AI review: likely false positive* | An AI review doubts it | A person decides on the board |

Click a line to see those candidates in the worklist. The note at the bottom repeats the rule: an AI review alone never excludes a finding.

### CVEs & exploit evidence

![CVEs & exploit evidence: proof on the target, then KEV, EPSS, scanner-hit and association-only counts](images/insights-ov-cves.png)

**A short summary of the CVE tab**, strongest evidence first:

- **Proof recorded on the target**: findings proven on this target (exploits that worked, evidence of compromise).
- **KEV CVEs on observed technology**: CVEs in CISA's Known Exploited Vulnerabilities list, for technology seen on the target.
- **EPSS ≥ 0.5**: CVEs with at least a 50% predicted chance of exploitation in the next 30 days.
- **Scanner hit or proven on the target**: CVEs a counted finding actually cites.
- **Association only**: CVEs known for a technology version recon saw, that nothing tested.

Each line opens the [CVEs & exploits tab](#the-cves--exploits-tab) filtered to it. Remember the footnote: a CVE on a detected version is a lead, not a vulnerability.

### Collection & coverage

![Collection & coverage: the recon, GVM and GitHub-hunt pipelines, then Nuclei and JS analysis coverage](images/insights-ov-coverage.png)

**Can you trust what is missing?** A finding that is not on the page is only meaningful if the scan that would have found it actually ran. This card tells you:

- **Recon, GVM and GitHub hunt**: whether each pipeline is running, idle, or failed, and when it last finished. When the scan orchestrator cannot be read, it says **unknown**, never "idle".
- **Nuclei and JS analysis**: how many base URLs each covered completely in its last run (*12/15*). *coverage not recorded* means the run kept no coverage record, so you cannot tell what it skipped.
- **Recon gaps**: hosts or steps the last recon could not finish, when it recorded any.

---

## The Findings tab

![The Findings tab: three charts above the worklist, then the worklist with its filters and the first ranked rows](images/insights-findings.png)

The Findings tab is where you work. It holds the **finding worklist** (every row of the Priority Board), ten charts around it, and the **evidence drawer** that opens when you click a finding. You need Priority Board read access for this tab; without it, the tab and the board's numbers on the page say they are unavailable and why.

**Every chart on this tab filters the worklist or opens a finding when you click it.** A filter appears in the controls above the list, where you clear it.

### The three charts above the list

These answer "how did the board score these findings?":

- **Where do ranked findings sit?** One bar per tier (T1 to T4), split by disposition. It shows how urgency and reportability combine. A tall Candidate segment in T1 means urgent findings nobody proved yet. Click a segment to filter the list to that tier.
- **What keeps candidates out of the report?** The same blockers as the [Validation blockers](#validation-blockers) card, as a bar chart. Click a bar to see those candidates.
- **Who set the final rank?** Which layer decided each finding's final values: **Rules only** (the run's math), **A review set it** (the AI review changed it), or **A person decided**. Under it, **Review verdicts** counts what the reviews said: Real, Doubtful, Unclear, False positive. The note repeats the rule: an AI false positive stays a counted candidate, and a person outranks every review.

### The finding worklist

![The finding worklist: the search box and filters, then ranked rows with score, tier, disposition, type and signals](images/insights-worklist.png)

The worklist shows **the Priority Board's own rows**, in the board's order (section, then score, then severity). Insights only reads them: to change a verdict, open the finding on the board.

**Columns.** *Finding / affected asset*, *Score · tier*, *Disposition* (with the blocker, or who confirmed it), *Type* (with the tool that found it), and *Signals*. Rows are grouped under section headers such as *Ranked · 886*.

**Filters.** The search box looks in the finding's name, location, host, node id and detector. Next to it:

- **Disposition**, **Tier** and **Type** (one of the eight finding types), each showing how many rows match.
- **Source**: the tool that wrote the finding. The agent's own findings read **RedAmon agent**.
- **Found by**: **The RedAmon agent** (its own findings) or **Scanners** (everything else), as the Priority Board's filter of the same name.
- **Decided by**: rules only, a review, or a person.
- **Host** and **Blocker** filters appear as removable chips when a chart click or a tile set them.
- **Show N leads for the agent (not counted)** adds the leads to the list, each marked *Lead for the agent · not counted*.

**The footer** repeats the reconciliation (counted, plus leads for the agent, plus no longer reported) so you always know what the list contains.

**Priority Board** (top right) opens the board with the same disposition, tier and search applied.

#### Group by fix

![Group by fix: one row per fix, with its best score and tier, how many findings it closes, how many are reportable, hosts and types](images/insights-worklist-groups.png)

**Group by fix** switches the list from findings to **fixes**. The triage run groups findings that one change closes (one vulnerable package version, one misconfigured header), so this view tells you where a single piece of work removes the most findings. Each row shows the fix, the best score and tier among its findings, how many findings it closes, how many of them are reportable, the hosts and the types.

The fix text comes from the built-in AI review. A run without reviews has no fix text, and the row says *No fix text (rules-only run)* above the group's key (here, a package and version). **Findings** switches back.

### The evidence drawer

![The evidence drawer for a reportable finding: a person's decision, why it holds its rank with its four factors and the score formula, report gates, signals, the other findings the same fix closes, and the evidence text](images/insights-evidence-drawer.png)

Click any finding, here or on the Overview, to open its **evidence drawer** on the right. It answers "why is this finding where it is?" from top to bottom:

- **The header**: the finding type and tool, its name and asset, its score and tier, its disposition, who decided it, and the scanner's severity (labelled "a claim", because a severity is the scanner's opinion, not proof).
- **A person's decision**, when there is one: *Real* or *False positive*, and where it was made. A person's decision outranks every review.
- **The review**, when an AI reviewed it: the verdict and what the reviewer quoted.
- **Why this rank**: the tier rule that placed it (for example *credible, with impact worth planning for*) and the four factors behind the score, each with the reason it has that value:
  - **real (C)**: how confident the run is that the finding is real.
  - **exploit (L)**: how likely it is to be exploited.
  - **impact (I)**: how much damage it can do.
  - **reach (R)**: how reachable the asset is.

  The score formula is spelled out under them: *score = 25 × tier level + 25 × risk (C × L × I × R)*. In the screenshot: 0.90 × 0.60 × 1.00 × 0.70 = 0.378, and a T3 finding starts at 25, so 25 + 25 × 0.378 = 34.4.
- **Report gates**: the four checks (reachable now, attributed to the target, passed its control check, impact shown), each passed, failed or unknown. *Not recorded on this finding* means the run that ranked it predates the gates.
- **Signals** and the **detector** that produced the finding.
- **Same fix**: the other findings one fix closes, with their tiers. Click one to open it.
- **Agent evidence**, on a finding the RedAmon agent recorded itself: whether it **demonstrated** it (and how) or it is the agent's claim, how often it was seen (chats since deleted included), the chats that saw it with **Open chat** on your own ones (it opens the chat in the AI drawer on the Graph Map), and any scanner finding on the same host and weakness it may duplicate (a hint, never proof).
- **Evidence**: the scanner's own output, or the proof the RedAmon agent recorded for its own finding, shown as untrusted text with secrets redacted. A note beside the title says when the evidence changed since the last run looked at it.

At the bottom: **Open in Priority Board** (the board, on this finding), **Node … in Graph Map** (the finding's node on the [Graph Map](Red-Zone)), and a button that copies a link to this finding. The drawer keeps keyboard focus while it is open and closes on **Escape**.

### The seven charts below the list

They come in three groups.

**How the board scored them**

![How likely, how damaging? and How are scores distributed?](images/insights-findings-scored.png)

- **How likely, how damaging?** Each ranked finding (the top 400 by score) is a dot: exploit likelihood (L) across, impact (I) up, dot size for reach (R), colour for tier. The top right corner is where the dangerous findings live. Click a dot to open that finding's evidence.
- **How are scores distributed?** The final scores in steps of 5, coloured by tier band. Because each tier is a 25-point band, the bars cluster into four groups. Click a bar to filter the list to its tier.

**Where they come from**

![Which finding types make up the board?, Which tools found them? and Are leaked secrets live?](images/insights-findings-sources.png)

- **Which finding types make up the board?** The eight types, each split by disposition. It shows whether the work is mostly vulnerabilities, secrets or packages.
- **Which tools found them?** The top sources (the tool behind each finding), split by disposition. A tool with many findings and no reportable ones is a good place to tune or mute.
- **Are leaked secrets live?** For secrets, whether a provider check says they still work: **Live** (the provider accepted it), **No verdict** (the check failed), **Never checked**, **Format only** (it only looks like a key) and **Rejected**. A secret nobody checked is shown as *never checked*, not as "not live". A rejected credential is resolved (inactive) on the board.

**What to fix first**

![Which fixes close the most findings? and Which hosts carry the most open findings?](images/insights-findings-fixes.png)

- **Which fixes close the most findings?** Open findings grouped by fix; the longest bars are the fixes worth the most. In the example, upgrading one package version closes more than half of the project's findings. Click a bar to open the fix's most urgent finding; **Group by fix** lists every fix.
- **Which hosts carry the most open findings?** Counted findings that are not excluded, by host. Click a bar to filter the list to that host.

---

## The CVEs & exploits tab

This tab separates **what was proven on the target** from **what is merely known about the software it runs**. Both matter, but only the first belongs in a report.

**The figures at the top**: CVEs on observed technology (and how many nobody looked up), in CISA KEV, EPSS ≥ 0.5, with a public proof of concept, with a scanner hit on the target (a counted finding, a scanner's or the RedAmon agent's, cites them), and proven on the target.

**Proof recorded on the target** comes first, before any CVE list: the findings the Priority Board stores as *proven* (GVM active checks, the agent's exploits and confirmations, findings the RedAmon agent demonstrated itself, credentials a provider accepted, malicious-package verdicts). Each row names where its proof came from. Click one to open its evidence.

**CVE exposure on observed technology** is the table of CVEs known for the technology versions recon detected. Each CVE carries an **evidence grade**:

| Grade | Meaning | How much to trust it |
| --- | --- | --- |
| **Proven** | Exploited or confirmed on the target: a GVM active check or a proof-grade agent finding | Report it |
| **Scanner hit** | A counted finding cites it: a scanner's, or the RedAmon agent's (the row then says *· RedAmon agent* after *cited by N*) | Validate it |
| **Association only** | Known for a technology version recon saw; nothing tested it | A lead: the version may be patched, or detected wrongly from a banner |

The table's columns are the CVE and its weakness class, CVSS, threat intel (KEV, EPSS, PoC), the technology, the hosts it was observed on, and the evidence. Filter it to **KEV**, **EPSS ≥ 0.1**, **Scanner hit**, **Proven** or **Association only**, or search by CVE, technology, CWE or host.

**Threat intel is only shown where it was looked up.** KEV, EPSS and PoC come from a triage run's lookup. A CVE no run looked up says **intel not looked up**: unknown, not zero. Running triage fills it in.

**The charts**:

- **Which CVEs are both severe and likely to be exploited?** CVSS against EPSS (at most 300 CVEs), KEV ones highlighted. The top right is where to look first. A dot finds its CVE in the table.
- **How much of each severity is evidenced?** Each CVSS severity split by its strongest evidence on this target. A critical CVE that is only associated is a lead, not a finding.
- **How strong is the CVE evidence?** A ladder of stricter and stricter signals: associated with observed technology, intel looked up, public PoC exists, Nuclei template exists, EPSS ≥ 0.10, in CISA KEV, scanner hit on the target, proven on the target. The colour says whether a step is about the CVE in general or about this target.
- **Which technologies carry them?** Technology and version by known CVEs, KEV first.
- **Which hosts carry the most CVE exposure?** Hosts by the CVEs associated with technology seen on them.
- **Which weakness classes recur?** The CWE behind the CVEs. A class that keeps coming back points at a practice to fix, not one patch.

A project whose recon detected no technology version with known CVEs shows this tab with zeros and empty charts; the proof list still shows any proven finding.

---

## The Attack surface tab

![The Attack surface tab on a lab project: the asset path counts, what the discovered hosts answer, edge and origins, open ports and exposed services](images/insights-attack-surface.png)

This tab is the **inventory** recon built, kept apart from findings. It tells you how much there is to test and how well it was covered. Nothing here is a vulnerability by itself.

**Asset path.** The counts from the domain down: org domains (and whether a wildcard answers), subdomains (how many answered HTTP, how many are unverified), IP addresses (dedicated to the target, or a shared CDN edge), open ports (and how many only a passive provider reported), base URLs (HTTP services), endpoints (and how many come only from an API specification), parameters (and how many are redirect or URL-typed), and technologies (and how many carry known CVEs). **Open Graph Map** opens the graph.

**Hosts and addresses**

- **What do discovered hosts answer?** Each subdomain by its last HTTP answer (live 2xx, a redirect, an error), *no HTTP*, *resolved, not probed* (it has a DNS answer but was not probed), unverified (only a passive source named it, and the scan never resolved it), or *no status recorded*. An unverified name is not proof the host exists.
- **Edge & origins.** Whether the target's IPs are **dedicated** to it or a **shared edge** (a CDN or WAF serving many customers), the CDN names seen, how many origin servers were found behind the CDN, and how many WAF-bypass findings exist. A shared edge is not the target's server, which is why a finding on it fails the *attributed* gate.

**Ports and services**

- **Which ports are open on the most hosts?** Open ports by how many hosts have them, coloured by service class (web, remote admin, database, other). Ports only a passive provider reported are marked as such, because the scan did not confirm them.
- **Exposed services.** Each service and product, its port, how many hosts run it, and the CVEs and KEV entries known for the detected version.

**Web surface**

- **Where can the web surface be entered?** Endpoints by category, split into those a crawler or probe **observed** and those **declared** only in an API specification and never seen. Declared endpoints are counted apart, so a specification listing thousands of operations does not inflate the surface.
- **Which parameters can be tested?** Parameters by category. Redirect and URL-typed parameters are open-redirect and SSRF candidates.

**Certificates and coverage**

- **TLS certificates.** Certificates that are expired, expiring soon or self-signed, counted the way the report counts them.
- **Can a missing finding be read as clean?** For each scan step (Nuclei, JS analysis), the base URLs it covered **completely**, had **no input** for, covered **partially**, did **not scan**, or **failed** on. A step that did not run proves nothing: no findings from it does not mean the host is clean.

---

## The Agent chains tab

![The Agent chains tab on a lab project: the chain, step and finding figures, activity per day, tool success, and the list of attack chains](images/insights-agent-chains.png)

This tab shows **what the AI agent did** on the project. Every agent session writes an **attack chain**: the steps it took, what each step targeted, and what it found.

**The figures**: how many attack chains (active, completed, aborted), how many tool steps (succeeded and failed), how many findings the agent reported (and how many of them are on the Priority Board as RedAmon agent findings), and how many **recon findings the agent proved**. The last one matters most for the report: a recon finding counts as proven when the agent confirmed it with a proof-type finding and a confidence of at least 70.

**The charts**:

- **What did the agent do each day?** Tool steps per day over the last 30 days, succeeded and failed. The findings produced each day are in the Table view.
- **Which agent tools succeed?** Steps per tool, succeeded and failed. A failed step is often the target defending itself, not a broken tool.
- **What did the agent find?** The types of finding the agent reported; the proof types (the ones that can make a recon finding reportable) are marked.

**Attack chains** lists each chain: its title, session and attack path, status, the phases it reached (informational, exploitation, post-exploitation), steps that succeeded out of the total, findings, **Board findings** (the agent's own findings this chain put on the Priority Board), failures, and when it last changed. **Click a chain to open it:**

![One attack chain opened: its recorded steps on the left with each tool and its output, and the findings it produced on the right, each with a CONFIRMS link](images/insights-chain-steps.png)

- **Recorded steps**: every step in order, with its iteration number, the tool, a short summary of its output, and a **PRODUCED** badge when the step produced a finding.
- **Findings produced**: each finding the chain reported. **CONFIRMS** opens the recon finding the agent confirmed, in the evidence drawer; *→ on the board as …* names the agent finding a sighting became or was seen again as.
- **Lessons from failures**: what the agent learned when a step failed.

**Failure lessons**, under the list, collects those lessons across all chains.

Every project member sees this tab. If your access does not reach raw data, the steps, commands and lessons are not sent to your browser: you see the chains, their counts and their outcomes, but not what was run.

---

## Charts and tables

Every chart has a **Chart | Table** toggle. The table shows exactly the same numbers and works from the keyboard. Where a click on the chart filters the page or opens a finding, a click on the table row does the same.

Each chart's footer names where its data comes from (**Priority Board**, **Graph**, **Recon** or **Agent**) and what a click does. The colours come from the platform's chart palette, checked for colour-blind readers in both the light and the dark theme, and a legend always names every colour, so no chart depends on colour alone.

---

## Links into the Graph Map and the Priority Board

Links from Insights open the exact place they name, so you can share them or bookmark them:

| Link | Opens |
| --- | --- |
| `/graph?project=<id>&node=<node id>` | the Graph Map, with that node selected. A finding's link also carries `&find=<finding id>`: when an import or a version activation has recreated the node under a new id, the finding's stored id is searched instead |
| `/graph?project=<id>&table=triage&disposition=<d>&tier=<T1..T4>&q=<text>` | the Priority Board, filtered. An unknown disposition or tier is dropped, never applied as a filter that matches nothing |
| `/graph?project=<id>&table=triage&finding=<finding id>` | the Priority Board, with that finding's detail open (`&label=<type>` when two finding types share the id) |

Insights' own address keeps its state too: the tab (`view=`), the worklist filters and the open finding (`finding=`). An old `/insights?view=charts` link opens the Overview.

---

## The portfolio

![The portfolio over four lab projects: the four totals, the per-project disposition bars, and the list of projects with their next actions](images/insights-portfolio.png)

**View portfolio** steps back from one project to **all the projects you can open**. It is the view for a team lead or a client conversation: where is the proven exposure, and which projects need attention?

**The four totals**:

- **Reportable**: proven or confirmed findings across the projects, and how many of the projects have been triaged.
- **Act now**: ranked T1 findings (counted findings only).
- **Candidates**: findings that need validation before a report.
- **Need attention**: projects nobody triaged, projects with a block Insights could not read, and projects that failed to load.

**Where is the proven exposure?** One bar per project, split by disposition. The bars count per-project records: a CVE shared by two projects is counted in both. Click a bar to open that project.

**Projects and next actions** lists each project with its mode and target, reportable findings, Act now, candidates, findings not triaged yet, its last triage, its Nuclei coverage, its agent chains, and whether every block could be read. A project never triaged shows **—** for reportable and Act now (unknown, not zero). Click a project to open its Insights.

Search by name, target, batch host or description, or filter by target mode (single domain, domain batch, IP). Insights reads each project on its own, a few at a time, so one project that fails shows its error and the others still load. The portfolio's address (`?scope=portfolio&projects=…`) keeps the projects you picked; a project you can no longer open is skipped without being read. **Back to project** returns to the project you came from.

---

## Access

| You hold | You see |
| --- | --- |
| Graph read (any member) | The brief, the cards, the Overview, CVEs & exploits, Attack surface, and Agent chains |
| Priority Board read as well | The Findings tab, the worklist and the board's status; without it those parts say they are unavailable |
| Raw-data access (owner, or a share with raw data) | The agent's steps, commands and lessons in Agent chains |

Insights reads the project's graph under the project's owner, so a collaborator sees the owner's findings, never an empty project. See [Sharing Projects](Sharing-Projects) for the levels.

---

## For scripts: the API

The page reads five routes, each with `?projectId=<id>`. All need the `graph:read` permission on the project; `/findings` also needs Priority Board read access.

| Route | Returns |
| --- | --- |
| `/api/insights/summary` | the counts, dispositions, tiers, sections, blockers, the reconciliation, the latest triage run and your access |
| `/api/insights/findings` | the Findings tab's chart data |
| `/api/insights/cves` | the CVE evidence, grades and intel, with filters and paging |
| `/api/insights/surface` | the inventory, services, entry points, certificates and coverage |
| `/api/insights/chains` | the agent's activity, tools, chains and lessons, with step content removed below raw-data access |

A block Insights could not read comes back as `null`, never as 0. The worklist itself is the Priority Board's: `/api/triage/findings?projectId=<id>`.

The routes `/api/analytics/graph-overview`, `/vulnerabilities`, `/attack-surface`, `/activity` and `/attack-chains` were removed in 7.11.0; use the routes above.

---

## Common questions

**The scanner found critical vulnerabilities. Why does Reportable say 0?**
Because nothing proved them yet. A severity is the scanner's claim. A finding becomes reportable when an exploit, a validator or the agent proves it, or when you mark it **Real** on the Priority Board. Until then it is a candidate, and its blocker tells you what is missing.

**The AI review called a finding a false positive. Why is it still counted?**
An AI review reads text that the target controls, so it cannot take a finding out of a deliverable on its own. The finding stays a candidate, with the blocker *AI review: likely false positive*, until a person marks it False positive on the board.

**Why does a number say "unknown" or "—" instead of 0?**
Insights could not read it, or it does not exist yet (a project never triaged has no tiers). A 0 always means "we looked and found none". **Refresh** reads every block again.

**Why does Insights not match the Priority Board's total?**
The board also lists findings Insights does not count: leads for the agent, findings no longer reported, and muted findings. The line under the cards gives all three numbers, and they add up to the board's total.

**Why are KEV, EPSS and PoC empty for a CVE?**
No triage run looked that CVE up. The row says *intel not looked up*. Run triage on the Priority Board to fill it in.

**How do I make a candidate reportable?**
Close its blocker: re-test it, confirm the asset is the target's, let the agent confirm it, or, if you have verified it yourself, mark it **Real** on the Priority Board.

**Why can't I see the agent's commands?**
Your access does not reach raw data. The header shows **raw data hidden**. The project's owner can share it with raw data (see [Sharing Projects](Sharing-Projects)).

---

## Next Steps

- **[Priority Board](Priority-Board)**: rank, review and decide the findings Insights counts
- **[Pentest Reports](Pentest-Reports)**: the client report, which counts the same findings
- **[Red Zone](Red-Zone)**: explore the attack surface on the Graph Map
- **[AI Agent Guide](AI-Agent-Guide)**: how the agent runs the attack chains shown in Agent chains
