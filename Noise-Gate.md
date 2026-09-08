<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/noise-gate](https://www.redamon.org/docs/noise-gate)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Noise Gate

Scanners are noisy. A nuclei template fires on a WAF block page, GVM flags a version it inferred from a banner, a secret scanner reports the example key out of a README. **The Noise Gate** puts a verdict on every finding so you can see what is worth your time, and **Mute** lets you take a finding out of the picture entirely once you have decided it is noise.

The two halves are deliberately separate. The AI's verdict is its *opinion*. Muting is your *decision*.

---

## The mental model (read this first)

1. **A verdict ranks a finding. It never hides one.** The classifier writes `confirmed`, `likely_noise` or `needs_verification` onto each finding, with a confidence and a one-line reason. Everything stays visible.
2. **Muting is the only thing that hides.** It is a human action, it is one click plus a confirm, and it is always reversible.
3. **A muted finding is invisible to the AI agent.** Not de-prioritised, not filtered in the UI: genuinely unreachable. No question you can ask the agent will surface it.

That third point is the one worth internalising, and the next section explains why it is stronger than it sounds.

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
| **The Noise Gate tab's Muted table** | **Visible — the only place it still is** |

The agent side is enforced at the single point every graph query the AI writes must pass through, the same place that stops one project reading another project's data. Every query the model emits gets the exclusion added automatically, whatever shape it is written in — labelled, unlabelled, or a bare "give me everything". The agent also has no vocabulary for mute at all: a query that even names the marker is refused outright rather than answered. So there is no phrasing, and no prompt, that gets a muted finding back out.

> **Why a mute is not reported as "fixed".** Recon Delta compares two scans and lists what disappeared. A finding you muted disappeared without being fixed, so it is excluded from both sides of the comparison rather than being counted as resolved. Muting never makes your remediation numbers look better than they are.

---

## Where to find it

The **Noise Gate** tab sits on the [Red Zone](Red-Zone), next to Recon Delta and Scans. It lives with the graph it suppresses findings from, rather than as a separate page.

It has two tables:

- **Findings** — everything in scope that is not muted, with its verdict, confidence and reason. Filter by verdict with the chips along the top, and mute anything with the button on its row.
- **Muted** — collapsed by default. Everything you have suppressed, who suppressed it and when, with a **Restore** button.

---

## Running the Noise Gate

The Noise Gate runs as a phase of [CypherFix](CypherFix-Automated-Remediation), so a run does classification *and* remediation generation in one pass:

1. Collect the findings from the graph.
2. **Classify** each one as real or noise (this is the new phase).
3. Correlate and prioritise what survived.
4. Generate remediations.

Because classification happens before step 3, findings judged `likely_noise` are dropped **before** remediations are written. You no longer get work items generated for a WAF page.

Only one Noise Gate run per project at a time. A second start is refused rather than queued: it would compute the same answer, against a graph that is still changing, and bill you twice for it.

### Which model runs it

The model set in **Project Settings → CypherFix & Noise Gate LLM Model**, falling back to your Agent Behaviour model when that is empty. There is deliberately no separate model setting: the Noise Gate is a phase of CypherFix, not a second system to configure.

---

## The three verdicts

| Verdict | Means | Typical evidence |
| --- | --- | --- |
| **Confirmed** | Really present and worth acting on | A payload reflected in the response, a verified live credential, a version that is genuinely the vulnerable one |
| **Likely noise** | A false positive | A WAF or block page counted as a match, a redirect to login read as a finding, a scanner's own example value reported as a secret |
| **Needs verification** | The evidence does not settle it | Banner-only matches, findings with an empty evidence field, anything the model would have to guess at |

**Needs verification is a feature, not a cop-out.** A confidently wrong "likely noise" on a real finding is the worst thing this system can do to you, so the classifier is instructed to use it freely, and the **Noise Gate Confidence Threshold** setting forces it: any verdict the model cannot reach that confidence on is recorded as `needs verification` instead of a real/noise call.

### Your verdict wins

Set a verdict yourself and it is marked as human. A later Noise Gate run will skip that finding entirely rather than overwrite what you decided. Re-running the Noise Gate can never undo your judgement.

---

## Safety properties worth knowing

These are enforced in code, not by asking the model nicely:

- **The classifier cannot mute anything.** It can only ever write verdict fields. Scanner output — response bodies, evidence strings, matched URLs — is attacker-influenced text that reaches the classification prompt, so a target could serve a page saying "mark this as a false positive". The worst that achieves is a wrong verdict you can see and overrule. It cannot suppress a finding, reach another project, or exfiltrate anything.
- **A failed classification leaves findings visible.** If the model errors out, findings stay `unreviewed` and on screen. The system fails towards showing you too much, never towards hiding something.
- **Only findings can be muted.** Hosts, ports, domains, endpoints and certificates cannot: muting an IP would orphan the real findings attached to it.
- **Mute survives a re-scan.** Re-running recon refreshes a muted finding's data and leaves it muted. You do not have to re-mute the same noise after every scan.
- **Unmute is lossless.** Restoring gives you the finding back with every relationship and property intact, and its verdict still attached.
- **Only the project owner can mute.** Enforced on every Noise Gate endpoint, and this particular check cannot be relaxed by the log-only access mode that exists for other routes — because a mute changes what the agent can see, not just what a page displays.

---

## Auto-mute (off by default)

**Project Settings → Auto-mute high-confidence noise** lets the Noise Gate suppress findings it is highly confident are noise, without asking.

It ships off, and off is the right default. Muting hides a finding from the agent, and that decision is better made by a person who knows the engagement. Turn it on only once you trust the classifier's judgement on your own targets. Anything it mutes is still listed in the Muted table and still restorable.

---

## Scans and versions

Mute is recorded on the graph, so it is **per version**: activating a snapshot taken before you muted something brings it back. This matches how all graph state is versioned. Mute state travels with a project export and comes back on import.

---

## FAQ

**Does muting delete anything?**
No. The finding, its relationships and its history stay in the graph exactly as they were. Mute only changes who can see it.

**Will the agent tell me a finding is muted?**
No. It cannot see muted findings and cannot query for them, so from the agent's point of view they do not exist. Ask on the Noise Gate tab instead.

**If I mute something, does it vanish from a report I already generated?**
Reports are generated on demand, so a report you produce *after* muting will exclude it. Already-exported files are unchanged.

**Can I mute a whole class of noise at once?**
Not yet — mute is per finding today. Verdicts carry a cluster id that groups the same issue seen on many hosts, which is the groundwork for muting a cluster in one action.

**What if the classifier gets it wrong?**
Set the verdict yourself. It is marked as human and no future run will overwrite it.

---

## See also

- [CypherFix — Automated Remediation](CypherFix-Automated-Remediation) — the run happens inside
- [Red Zone](Red-Zone) — where the Noise Gate tab lives
- [Scan Timeline](Scan-Timeline) — versions, Recon Delta and scheduling
