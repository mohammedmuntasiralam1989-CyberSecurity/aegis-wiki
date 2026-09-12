<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/priority-board](https://www.redamon.org/docs/priority-board)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Priority Board

![Priority Board](images/priority-board.png)

A finished scan hands you hundreds of findings and no order to work them in. A malicious dependency sits in the same flat list as a missing DMARC record. **The Priority Board** scores every finding out of 100 (how likely it is to be real, how likely it is to be exploited, how bad that would be, and how reachable it is) and puts it in one of four tiers: **Act now**, **Act soon**, **Plan**, **Track**. **Mute** then lets you take a finding out of the picture entirely once you have decided it is not worth looking at.

The two halves are deliberately separate. The ranking is computed *for* you. Muting is a decision *by* you.

The ranking is done in code, not by an AI guessing. A model is used at one step,
and only to check the findings that already rose to the top against their own
evidence. Run it with no model configured and you still get a correct, complete
ranking.

---

## The mental model (read this first)

1. **A rank orders a finding. It never hides one.** Every finding gets a 0-100
   score, the four factors behind it, the facts each factor came from, and (for
   the ones the AI reviewed) a verdict and the exact evidence it quoted.
   Everything stays visible.
2. **Muting is the only thing that hides.** It is a human action, one click plus
   a confirm, and always reversible.
3. **A muted finding is invisible to the AI agent.** Not de-prioritised, not
   filtered in the UI: genuinely unreachable. No question you can ask the agent
   will surface it.

That third point is the one worth internalising, and the
["What muted actually means"](#what-muted-actually-means) section explains why it
is stronger than it sounds.

---

## How the ranking works

For every open finding, RedAmon estimates four things, each between 0 and 1:

| Factor | The question it answers | Where it comes from |
| --- | --- | --- |
| **Real** | How likely is this finding to be true? | How it was detected: an exploit that ran, a matcher that captured proof, a version guess from a banner |
| **Exploit** | If it is real, how likely is it to be exploited? | The strongest signal available: CISA KEV, EPSS, a public proof of concept, a usable credential, the CVSS exploitability metrics |
| **Impact** | How bad would that be? | The CVSS impact metrics, else the severity, else what kind of thing it is |
| **Reach** | How does an attacker get to it? | A live endpoint, an open port an active scan found, a package actually served, a login wall, a local-only vector |

Those four are **multiplied**, not added:

```
risk  = real x exploit x impact x reach
score = 25 x tier + 25 x risk          ->  0 to 100
```

Multiplying is the whole point. Risk is likelihood times impact, so something
harmless can never outrank something devastating just by being easy, and a
finding nobody can reach cannot outrank one sitting on the open internet.

### The four tiers

The score is not a band applied afterwards. Fixed rules put each finding in a
tier from its facts, and the tier is built INTO the score, so a bigger number
always means more urgent:

| Tier | What it means | Rule |
| --- | --- | --- |
| **Act now** | Proven, or known-exploited and reachable | Something demonstrated it; or it is in CISA KEV, confidently detected and reachable; or it is a credential that was tested and works |
| **Act soon** | Likely real, likely exploited, real impact, reachable | All four factors above their thresholds |
| **Plan** | Credible, with impact worth scheduling | Plausibly real, with some impact |
| **Track** | Everything else | Real facts, but not where your time goes |

On a row, the score reads as a sentence:
`real 95% · exploit 70% · impact 0.75 · reach 1.0`. Every one of those numbers
names the fact it came from, so you can disagree with a specific input rather
than with the conclusion.

### State comes before score

A finding that is **fixed**, **gone** or **inactive** leaves the ranking
altogether rather than being demoted to a small number that still sorts above
something real:

| State | What it means |
| --- | --- |
| Fixed | The scanner confirmed it is patched, or a completed scan no longer reports it |
| Gone | The host has no live endpoint and no open port left |
| Inactive | A credential that was tested and does not work |

They keep all their facts and come back to the ranked list if a later scan finds
them again.

### The four sections

The board is always in this order:

1. **Ranked**: open findings the last run scored, most urgent first
2. **Not triaged yet**: found since the last run, or never triaged
3. **Likely false positive, check me**: the AI or a person judged these not
   real. They are **not** muted and not deleted; one click puts one back
4. **Resolved**: fixed, gone or inactive

### Where the proof comes from

RedAmon reads its own agent's results back out of the graph: the exploit modules
GVM executed, the attack-chain outcomes the agent recorded, validated
credentials, and malicious packages OSV confirmed. A proven finding is always
Act now, and the AI cannot talk it down.

---

## What the AI actually does

It does **not** produce a score, a severity or a priority. Those come from the
rules above.

Its job is the one thing rules cannot do: read the evidence a scanner captured
(the request and the response, the file path, the validation result) and say
whether the four factors match it. A nuclei "exposed .env" whose stored response
is the site's own homepage is a false positive, and nothing about the graph's
shape reveals that. The response body does.

Everything it says is checked in code before it counts:

- **Every quote must really appear in the evidence it was sent.** A correction
  it cannot point at becomes "no change". This is the main defence against an
  invented reason.
- **Saying nothing costs nothing.** "Unclear" with no disputes changes nothing
  at all, so an unsure model is never pushed towards a guess.
- **It can only correct named things.** A verdict, an impact multiplier between
  0.5 and 1.5, and one of eight named facts it can dispute. Nothing else.
- **The rules decide the outcome.** After its corrections, the tier and the
  score are recomputed by the same rules as before, so it can never move a
  finding somewhere the facts do not support.
- **A proven finding cannot be talked down.** Proof came from an exploit that
  ran; a sentence in a response body does not outweigh it.
- **Your own verdicts are never touched.**

Findings it cannot usefully judge never reach it at all: a missing security
header is a fact, and a dependency advisory's evidence is the advisory text
rather than anything about your target. On a real project that is most of the
graph, which is where the cost would otherwise go.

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

It has the four sections above, plus a **Muted** table, collapsed by default,
listing everything you have suppressed, who suppressed it and when, with a
**Restore** button.

Reading a row:

| Column | What it is |
| --- | --- |
| **#** | Its rank within its section |
| **Score** | 0 to 100, with its tier chip, and underneath the four factors that produced it |
| **Verdict** | What the AI concluded, with the exact text it quoted, or `You: Real` / `You: False positive` when you decided |
| **Signals** | The facts behind the factors: `KEV`, `EPSS 0.94`, `live endpoint`, `hot host` |
| **Where** | The host the model resolved, which is the one it actually scored against |
| **Why** | The AI's sentence, and what would fix it |

The row actions are **Real**, **False positive** and **Mute**. The first two
record your judgement; only Mute hides anything.

---

## Running the Priority Board

One button, on the Priority Board and on CypherFix, runs one job. Its results
become the board's order **and** the CypherFix fix list, so the two always agree.

Before it starts, a dialog tells you what this run will do with your project's
own numbers in it: how many findings are in scope and how many are new, when the
last run was and with which model, roughly how many AI calls it will cost, how
many fix items are pending and how many someone is already working on.

1. **Score.** Every finding, from the facts in the graph. No AI.
2. **Group.** Findings that share a fix are grouped: one CVE on three hosts is
   one group, and every advisory on one package is one group.
3. **Review.** The AI checks the evidence behind the findings it can judge.
4. **Fix items.** One per group, in the same order as the board.
5. **Publish.** Everything at once, at the end.

**Nothing is written until the last step.** Until then, the previous ranking is
still what you see, so a run you stop, or one that is refused, has changed
nothing at all.

The run is a **background** job: it outlives the tab that started it. Leave the
page mid-run and it keeps going; come back and it re-attaches. Only **Stop**
cancels it, and only one run per project at a time.

While it runs, version activation, project import and project delete wait for
it. **Scans do not**: they can keep running, and any finding a scan changes
mid-run is left for the next run rather than being published with facts that
have since moved.

### Which model runs it

The model set in **Project Settings → CypherFix & Priority Board LLM Model**,
falling back to your Agent Behaviour model when that is empty. **Priority Board:
findings the AI reviews** caps what a run costs; set it to 0 for a fully ranked,
AI-free board. Findings whose evidence has not changed since the last review are
reused and cost nothing.

### Your override wins

Press **Real** or **False positive** on a finding and that verdict is yours.
Later runs never overwrite it, and neither can the AI.

What they *do* keep updating are the facts and the four factors, because those
are measurements. A finding you judged last month should not still be ranked on
last month's graph: if the host has since gone away, or a CVE it carries has
since entered CISA KEV, you want to know. Your decision about whether it is real
stays exactly as you left it.

Mute, the one action that hides something, always survives a re-run.

---

## Safety properties worth knowing

These are enforced in code, not by asking the model nicely:

- **A run cannot mute anything.** There is no code path from a triage run to the
  mute label, and there never must be. Scanner output (response bodies, evidence
  strings, matched URLs) is attacker-influenced text, and the worst it can
  achieve is a visible, reversible verdict on the finding whose own evidence
  carried it.
- **The AI has no tools.** The review and the fix-item calls bind none, so an
  injected instruction has nothing to reach for. It cannot query the graph,
  search the web, reach another project, or write anything but the handful of
  validated fields listed above.
- **A failed run leaves findings visible.** If the model is unreachable, the
  ranking still publishes and the findings are marked "Not reviewed". The system
  fails towards showing you too much, never towards hiding something.
- **A stopped run changes nothing.** Everything happens in memory until the last
  step, so stopping mid-run leaves the previous ranking exactly as it was.
- **A scan during a run cannot corrupt it.** Any finding a scan changes while a
  run is working is skipped at publish time and picked up by the next run,
  rather than being written with facts that have since moved.
- **Only findings can be muted.** Hosts, ports, domains, endpoints and certificates cannot: muting an IP would orphan the real findings attached to it.
- **Mute survives a re-scan, and so does everything else you decided.** A scan
  no longer deletes its findings and re-creates them: it refreshes the ones it
  still reports and removes the ones it does not. A finding you muted or judged
  is never removed, even when the scanner stops reporting it: it moves to
  **Resolved** and says so. You do not re-mute the same noise after every scan,
  and a fix item never ends up pointing at a finding that no longer exists.
- **Unmute is lossless.** Restoring gives you the finding back with every relationship and property intact.
- **Only the project owner can mute, or start a run.** Enforced on every
  Priority Board endpoint, and re-checked when a run is authorised. Neither check
  can be relaxed by the log-only access mode that exists for other routes,
  because both change what the agent can see rather than what a page displays.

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
Because a missing header is a real fact with almost no impact and almost no way
to exploit it, and the score multiplies those together. It is in **Track**, which
is exactly right: worth knowing, not worth today.

**If I mute something, does it vanish from a report I already generated?**
Reports are generated on demand, so a report you produce *after* muting will exclude it. Already-exported files are unchanged.

**Can I mute a whole class of noise at once?**
Not yet: mute is per finding today. Findings that share a fix are grouped, and
the board shows a group as one row, which is the groundwork for muting a group in
one action.

**Do I need an AI key to use it?**
No. The ranking, the grouping and the fix items are all produced in code. A key
adds the evidence review, which mainly catches false positives, and better
wording on the fix items.

---

## See also

- [CypherFix — Automated Remediation](CypherFix-Automated-Remediation) — the run happens inside
- [Red Zone](Red-Zone) — where the Priority Board tab lives
- [Scan Timeline](Scan-Timeline) — versions, Recon Delta and scheduling
