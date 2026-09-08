<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/priority-board](https://www.redamon.org/docs/priority-board)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Priority Board

![Priority Board](images/priority-board.png)

A finished scan hands you hundreds of findings and no order to work them in. A malicious dependency sits in the same flat list as a missing DMARC record. **The Priority Board** ranks every finding by how exploitable and how exposed it is, worst first, so the few things that actually matter float to the top. **Mute** then lets you take a finding out of the picture entirely once you have decided it is not worth looking at.

The two halves are deliberately separate. The ranking is computed *for* you. Muting is a decision *by* you.

The ranking is done in code, not by an AI guessing. A large language model is used only at the end, and only to explain and group the findings that already rose to the top. Run it with no model configured and you still get a correct, complete ranking.

---

## The mental model (read this first)

1. **A rank orders a finding. It never hides one.** Every finding gets a priority score, a set of signal chips that show *why* it landed where it did, and (for the top ones) a one-line "why it matters". Everything stays visible.
2. **Muting is the only thing that hides.** It is a human action, one click plus a confirm, and always reversible.
3. **A muted finding is invisible to the AI agent.** Not de-prioritised, not filtered in the UI: genuinely unreachable. No question you can ask the agent will surface it.

That third point is the one worth internalising, and the ["What muted actually means"](#what-muted-actually-means) section explains why it is stronger than it sounds.

---

## How the ranking works

The score is a sum of weighted **signals** read straight from the graph. The presence of a signal raises a finding's priority; a few signals lower it. This is deterministic: the same graph always produces the same order, and every point is traceable to a signal you can see on the row.

### Signals that raise priority

| Signal | Weight | What it means |
| --- | ---: | --- |
| `chain_exploit_success` | 1200 | The agent opened a session or got code execution on this |
| `confirmed_exploit` | 1000 | A GVM exploit module actually ran a payload (QoD 100) |
| `chain_access_gained` | 900 | The agent gained access or escalated privilege here |
| `cisa_kev` | 800 | On the CISA Known-Exploited-Vulnerabilities list, or a known public exploit exists |
| `chain_credential` | 700 | The agent recovered a credential from this |
| `malicious_package` | 600 | An OSV-confirmed malicious dependency |
| `secret_exposed` | 500 | A leaked secret or sensitive file |
| `host_compromised` | 300 | The agent popped the *host* this sits on (adjacency, not proof of this finding) |
| `chain_reachability` | 200 | Internet-facing or origin-exposed asset |
| `suspicious_package` | 150 | A GuardDog heuristic lead, not yet confirmed |
| `dast_confirmed` | 150 | A live nuclei/DAST match with a real captured response |
| `injectable_param` | 100 | A fuzzed, injectable parameter |
| `cert_expired` | 80 | An expired certificate |
| `cert_weak` | 40 | A weak certificate |
| `gvm_qod` | 30 | GVM Quality-of-Detection of 70 or higher |

On top of the signals, the finding's own **severity** adds a floor (critical 50, high 40, medium 20, low 10) and its **CVSS** score contributes up to 100 more. So a finding with no special signals still sorts sensibly by severity, and the signals lift the ones with real evidence above it.

### Signals that lower priority

The graph sometimes shows a finding is *less* urgent than its raw scanner severity claims:

| Signal | Weight | What it means |
| --- | ---: | --- |
| `gvm_remediated` | −1000 | A GVM re-scan confirmed it is already patched |
| `chain_exploit_failed` | −600 | The agent attacked it and failed |
| `secret_unvalidated` | −300 | The credential was checked and is dead |
| `cdn_fronted_only` | −100 | Behind a CDN with no origin found, so less directly reachable |

A demotion never deletes or mutes a finding. `chain_exploit_failed`, in particular, means "the agent tried and did not get in" — which might mean the vuln is not exploitable, or might mean the agent's approach was wrong. So it drops down the list but stays fully visible and actionable.

### Tiers and the "proven" mark

The raw score is banded into a colour tier, used only for the filter chips: **Critical** (≥ 1000), **High** (≥ 500), **Medium** (≥ 150), **Low** (≥ 40), else **Info**. Most header-hygiene facts land in Low/Info, which is exactly where they belong.

A finding is marked **proven** when a real exploitation signal fired — a successful attack chain, a confirmed exploit module, or a validated live secret. This flag comes from the graph, never from the AI. It is the honest "we know this one is real" mark.

### Where the exploitation proof comes from

The scorer reads the agent's own results back out of the graph: the exploit modules GVM executed (`ExploitGvm`, QoD 100), the attack-chain outcomes the agent recorded (`ChainFinding` with `exploit_success`, `access_gained`, `credential_found`, `privilege_escalation`), the failures it recorded (`ChainFailure` with `exploit_failed`), the CISA-KEV flag and known-exploit intelligence, and the live DAST evidence (a nuclei match with a captured response). Exploitation is matched to a network vulnerability by shared CVE and by direct host, not by a fragile multi-hop traversal, so a chain success on one host does not wrongly credit every finding on it.

---

## What "muted" actually means

When you mute a finding, RedAmon adds a marker to that node in the graph. From that moment:

| Where | What you see |
| --- | --- |
| The graph view | Gone |
| The AI agent | Gone, and it cannot be asked about |
| RedZone panels | Gone |
| Insights & analytics | Gone, including the node counts |
| Reports | Gone |
| Recon Delta | Not reported as "resolved" (see below) |
| **The Priority Board's Muted table** | **Visible — the only place it still is** |

The agent side is enforced at the single point every graph query the AI writes must pass through, the same place that stops one project reading another project's data. Every query the model emits gets the exclusion added automatically, whatever shape it is written in — labelled, unlabelled, or a bare "give me everything". The agent also has no vocabulary for mute at all: a query that even names the marker is refused outright rather than answered. So there is no phrasing, and no prompt, that gets a muted finding back out.

> **Why a mute is not reported as "fixed".** Recon Delta compares two scans and lists what disappeared. A finding you muted disappeared without being fixed, so it is excluded from both sides of the comparison rather than being counted as resolved. Muting never makes your remediation numbers look better than they are.

---

## Where to find it

The **Priority Board** tab sits on the [Red Zone](Red-Zone), next to Recon Delta and Scans. It lives with the graph it ranks and suppresses findings from, rather than as a separate page.

It has two tables:

- **Findings** — everything in scope that is not muted, ranked worst-first, with its rank number, signal chips, severity, location and the "why it matters" line. Filter by priority tier with the chips along the top, and mute anything with the button on its row.
- **Muted** — collapsed by default. Everything you have suppressed, who suppressed it and when, with a **Restore** button.

Reading a row: the **#** is its rank in the current list, the **Signals** chips are the exact reasons it scored where it did (`cisa kev`, `dast confirmed`, `injectable param`, `chain exploit failed`, …), and **Why** is the AI's one-line explanation when the finding is near the top.

---

## Running the Priority Board

It runs as a phase of [CypherFix](CypherFix-Automated-Remediation), so one run ranks the findings *and* generates remediations for the top of the list:

1. **Collect** the findings from the graph — all eight finding types (network and DAST vulnerabilities, secrets, JS-recon, multiscanner, supply-chain packages, GitHub secrets and sensitive files).
2. **Score and rank** every finding in code, and write the priority score and its signals back to the graph. No AI is involved in this step.
3. **Cluster and explain** — one or two AI calls group cross-tool duplicates and write the one-line "why it matters" for the top findings.
4. **Generate remediations** for the highest-ranked work.

Because the ranking is deterministic, a run with no LLM key configured still completes steps 1, 2 and 4 correctly; only the plain-English "why" in step 3 falls back to the raw signal list.

The run is a **background** job: it outlives the tab that started it. Leave the page mid-run and it keeps going; come back and it re-attaches and shows you where it got to. Only pressing **Stop** cancels it. Only one run per project at a time — a second start attaches to the run already going rather than launching a duplicate.

### Which model runs it

The model set in **Project Settings → CypherFix & Priority Board LLM Model**, falling back to your Agent Behaviour model when that is empty. There is deliberately no separate model setting: the Priority Board is a phase of CypherFix, not a second system to configure. The **Priority Board: findings sent to the LLM** setting caps how many of the top findings get an AI-written explanation (the ranking always covers everything regardless).

### Your override wins

Set a verdict on a finding yourself and it is marked as human. A later run recomputes every score deterministically but will not overwrite a finding you have decided on. Re-running can never undo your judgement, and the main human action — mute — always survives a re-run.

---

## Safety properties worth knowing

These are enforced in code, not by asking the model nicely:

- **The ranking cannot mute anything.** Scoring only ever writes priority fields. Scanner output — response bodies, evidence strings, matched URLs — is attacker-influenced text, but it feeds a deterministic scorer, not a decision to hide. Even the AI explanation step can only write a sentence; it cannot suppress a finding, reach another project, or exfiltrate anything.
- **A failed run leaves findings visible.** If the AI step errors out, the deterministic ranking still stands and everything stays on screen. The system fails towards showing you too much, never towards hiding something.
- **Only findings can be muted.** Hosts, ports, domains, endpoints and certificates cannot: muting an IP would orphan the real findings attached to it.
- **Mute survives a re-scan.** Re-running recon refreshes a muted finding's data and leaves it muted. You do not have to re-mute the same noise after every scan.
- **Unmute is lossless.** Restoring gives you the finding back with every relationship and property intact.
- **Only the project owner can mute.** Enforced on every Priority Board endpoint, and this particular check cannot be relaxed by the log-only access mode that exists for other routes — because a mute changes what the agent can see, not just what a page displays.

---

## Scans and versions

Mute is recorded on the graph, so it is **per version**: activating a snapshot taken before you muted something brings it back. This matches how all graph state is versioned. Mute state travels with a project export and comes back on import.

---

## FAQ

**Does muting delete anything?**
No. The finding, its relationships and its history stay in the graph exactly as they were. Mute only changes who can see it.

**Will the agent tell me a finding is muted?**
No. It cannot see muted findings and cannot query for them, so from the agent's point of view they do not exist. Look on the Priority Board tab instead.

**Why is a header-hygiene finding at the very bottom?**
Because it scored low: it has no exploitation signal, and its severity floor is all it gets. That is correct — it is a real fact, just not where your time should go first.

**If I mute something, does it vanish from a report I already generated?**
Reports are generated on demand, so a report you produce *after* muting will exclude it. Already-exported files are unchanged.

**Can I mute a whole class of noise at once?**
Not yet — mute is per finding today. Findings carry a cluster id that groups the same issue seen on many hosts, which is the groundwork for muting a cluster in one action.

**Do I need an AI key to use it?**
No. The ranking is computed in code. A key only adds the plain-English "why it matters" lines and the cross-tool grouping.

---

## See also

- [CypherFix — Automated Remediation](CypherFix-Automated-Remediation) — the run happens inside
- [Red Zone](Red-Zone) — where the Priority Board tab lives
- [Scan Timeline](Scan-Timeline) — versions, Recon Delta and scheduling
