<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/priority-board](https://www.redamon.org/docs/priority-board)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Priority Board

![Priority Board](images/priority-board.png)

A finished scan hands you hundreds of findings and no order to work them in. A malicious dependency sits in the same flat list as a missing DMARC record. **The Priority Board** scores every finding out of 100 (how likely it is to be real, how likely it is to be exploited, how bad that would be, and how reachable it is) and puts it in one of four tiers: **Act now**, **Act soon**, **Plan**, **Track**. **Mute** then lets you take a finding out of the picture entirely once you have decided it is not worth looking at.

The two halves are deliberately separate. The ranking is computed *for* you. Muting is a decision *by* you.

The ranking is done in code, not by an AI guessing. A model is used at one step,
and only to check the findings that already rose to the top against their own
evidence. Set the review budget to 0 and run it with no model at all, and you
still get a correct, complete ranking.

---

## Table of Contents

- [The mental model (read this first)](#the-mental-model-read-this-first)
- [What a triage run actually does](#what-a-triage-run-actually-does)
- [How the ranking works](#how-the-ranking-works)
  - [The four tiers](#the-four-tiers)
  - [State comes before score](#state-comes-before-score)
  - [The four sections](#the-four-sections)
  - [Where the proof comes from](#where-the-proof-comes-from)
  - [Three layers, one result](#three-layers-one-result)
  - [What the client report and Insights count](#what-the-client-report-and-insights-count)
  - [Disposition: can it go in a report?](#disposition-can-it-go-in-a-report)
    - [Tier and disposition answer different questions](#tier-and-disposition-answer-different-questions)
    - [The order the rules are checked in](#the-order-the-rules-are-checked-in)
    - [The four gates](#the-four-gates)
    - [What moves a finding from one disposition to another](#what-moves-a-finding-from-one-disposition-to-another)
    - [Where each disposition sits on the board](#where-each-disposition-sits-on-the-board)
    - [What each disposition means in the client report](#what-each-disposition-means-in-the-client-report)
    - [One finding, from scan to report](#one-finding-from-scan-to-report)
  - [The board learns from your Real and False positive clicks](#the-board-learns-from-your-real-and-false-positive-clicks)
- [Findings the RedAmon agent found](#findings-the-redamon-agent-found)
  - [How they rank](#how-they-rank)
  - [Disagreeing with one](#disagreeing-with-one)
  - [Deleting the chat that found them](#deleting-the-chat-that-found-them)
- [What the AI actually does](#what-the-ai-actually-does)
- [What "muted" actually means](#what-muted-actually-means)
- [Where to find it](#where-to-find-it)
- [Reading the board](#reading-the-board)
  - [The four sections, always in this order](#the-four-sections-always-in-this-order)
  - [Every column](#every-column)
  - [The Score column, in detail](#the-score-column-in-detail)
  - [Before and after a run: three things the Score cell can say](#before-and-after-a-run-three-things-the-score-cell-can-say)
    - [Before the first run there is no score](#before-the-first-run-there-is-no-score)
    - [What "math only" actually means](#what-math-only-actually-means)
    - [The rules score and the final score](#the-rules-score-and-the-final-score)
  - [The Decided by column, in detail](#the-decided-by-column-in-detail)
  - [The Signals column, in detail](#the-signals-column-in-detail)
  - [The row actions](#the-row-actions)
  - [The detail panel](#the-detail-panel)
  - [Filters](#filters)
  - [Mute outside the board](#mute-outside-the-board)
  - [Where muted findings went](#where-muted-findings-went)
- [Running the Priority Board](#running-the-priority-board)
  - [Which model runs it](#which-model-runs-it)
  - [Your override wins](#your-override-wins)
- [Triage from an external agent (MCP)](#triage-from-an-external-agent-mcp)
- [Safety properties worth knowing](#safety-properties-worth-knowing)
- [Scans and versions](#scans-and-versions)
  - [A version is a photograph, so it keeps whatever was true when it was taken](#a-version-is-a-photograph-so-it-keeps-whatever-was-true-when-it-was-taken)
  - [Switching versions is safe in both directions](#switching-versions-is-safe-in-both-directions)
  - [The fix list does not switch with it](#the-fix-list-does-not-switch-with-it)
- [FAQ](#faq)
- [See also](#see-also)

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

4. **Nobody writes a score.** A finding's score has three stored layers: the
   rules, a review (the built-in AI's, or an external agent's), and your own
   decision. RedAmon computes the final score from them; the higher layer wins.

The third point is the one worth internalising, and the
["What muted actually means"](#what-muted-actually-means) section explains why it
is stronger than it sounds.

---

## What a triage run actually does

One run, in this order. Everything up to the publish happens **in memory**; the
publish is the only step that writes findings. (Scoring does refresh the shared
CVE intelligence cache, which is not project data. The refresh runs in the Kali sandbox
of the person who started the run; an account that cannot have one, such as one holding
only the triage permission, gets no refresh, and the CVEs the cache does not hold yet rank
on their class priors.)

| Step | What happens | AI? |
| --- | --- | --- |
| **1. Score** | Every open finding is read out of the graph with the project's facts (which hosts are live, which ports an active scan found, which packages are actually served, what the agent proved) and scored 0-100. This is the **rules** layer. | No |
| **2. Read what is already decided** | The reviews and your decisions already on each finding. A review whose evidence has not changed is kept, not paid for again. | No |
| **3. Group** | Findings that share one fix become one group: the same CVE on three hosts, or every advisory on one package. A leaked secret is grouped by its value, so the same key found in three places is one rotation and two different keys on one site are two. | No |
| **4. Review** | Findings with **no still-valid review** whose evidence can be judged are sent to the model in batches, with the request, the response, the file path and the validation result. It corrects the **factors**; it never produces a score. | Yes |
| **5. Combine** | Rules, review and your decision become the final score. The groups are then scored again from the result, so a false positive found in this run no longer lifts its group. | No |
| **6. Fix items** | One remediation per group, in the board's order, written into [CypherFix](CypherFix-Automated-Remediation). | Partly |
| **7. Publish** | The result is written in batches. Your decisions and any review an agent wrote while the run worked are read again at this moment, so they win. | No |

Because nothing about a finding is written before step 7, a run you **Stop** or
one that is refused leaves the previous ranking exactly as it was. Once the run
is publishing, Stop is refused: the publish takes moments, and stopping halfway
would leave the board half new and the fix list old.

A real run on a 536-finding project, for scale: scored in about a second, 97
groups, 150 findings reviewed in 13 model calls, the whole thing in **9
minutes**, producing 88 fix items. The next run over the same evidence reviews
only what changed.

**What the AI is not allowed to do:** it never sets a score, never mutes
anything, never overrules your decision, never replaces a still-valid review an
external agent wrote, and never talks down a finding something proved. It has no
tools bound at all, so an instruction hidden in scanner output has nothing to
reach for.

---

## How the ranking works

For every open finding, RedAmon estimates four things, each between 0 and 1:

| Factor | The question it answers | Where it comes from |
| --- | --- | --- |
| **Real** | How likely is this finding to be true? | How it was detected: an exploit that ran, a matcher that captured proof, a version guess from a banner |
| **Exploit** | If it is real, how likely is it to be exploited? | The strongest signal available: CISA KEV, EPSS, a public proof of concept, a usable credential, the CVSS exploitability metrics |
| **Impact** | How bad would that be? | The CVSS impact metrics, else the severity, else what kind of thing it is |
| **Reach** | How does an attacker get to it? | A live endpoint, an open port an active scan found, a package actually served, a login wall, a local-only vector |

Reach reads a finding's own port when it names one. A Shodan CVE on port 22 is
judged by what is known about port 22, not by port 443 being open on the same
IP: found open by an active scan is 1.0, seen only by a passive provider is 0.7,
and a passive CVE whose port no scan found open is 0.7 at most, never the 0.8
the board gives when it knows nothing. A port the port scan found counts as
actively found even when a passive provider reported it first.

Reach is capped at **0.5**, below the 0.7 the **Act now** (KEV) and **Act soon**
rules need, when [IP Attribution](Running-Reconnaissance#ip-attribution-after-group-4)
says the address may not be the target's own:

- the finding sits on an IP tagged **shared edge** (a CDN edge serving many
  companies), or on a URL addressed to that IP. A site served through the CDN
  under its own name is not capped: it is still the target's application;
- a passive CVE (Shodan, Netlas, CriminalIP...) sits on an IP that no current
  DNS name of the target points at: the IP may have left the target. Never for
  an IP-mode target, which you listed by address.

The same 0.5 cap holds a passive CVE whose IP is no longer in the graph. A full
scan rebuilds the IP nodes from its own targets, and a passive CVE on an IP it
no longer covers is kept until a scan asks about that IP again, so nothing in
the current graph says whether it is reachable. Its Reach evidence says the IP
is no longer among this run's targets.

An IP scanned before IP Attribution existed has no tag and keeps the reach it
had. Its "gone host" check also ignores a link Shodan's reverse DNS created: a
PTR record does not say the name points at that IP today.

Those four are **multiplied**, not added:

```
risk  = real x exploit x impact x reach
score = 25 x tier + 25 x risk          ->  0 to 100
```

Multiplying is the whole point. Risk is likelihood times impact, so something
harmless can never outrank something devastating just by being easy, and a
finding nobody can reach cannot outrank one sitting on the open internet.

A few rule rows worth knowing:

- **urlscan history** (`urlscan_leak`): a public record of what someone opened,
  never confirmed live. Its Real is 0.4, each type has its own class (a leaked
  reset link or an open console seen on urlscan ranks above a folder listing),
  and a "false positive" teaches only its own type and kind: one on a folder
  listing says nothing about leaked reset links.
- **Page Content checks** (live titles, Server headers and certificates): an
  open console or an installer anyone can finish is classed like an exposed
  debug console, a debug page or a listing like a debug error page, a
  deleted-service page like a takeover (not exploitable when the provider now
  only leaves the name dangling), a defaced page as someone else's write. The
  title-based ones are 0.75 Real: a title is strong evidence, not proof.
- **Origin Discovery**: an origin that served the site's own build file byte for
  byte is 0.9 Real, above a page-only match.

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
| Fixed | The scanner confirmed it is patched; or a completed scan of its source no longer reports it, and the finding was kept because a person decided it (**Real** or **False positive**), an attack-chain outcome of the agent confirms it, the agent compromised its host, or someone muted it (a [Mute Rule](Mute-Rules)'s mute does not count). Any other finding a scan stops reporting is deleted, not marked fixed |
| Gone | The host has no live endpoint, no open port, and nothing in DNS still points at it. A host the last scan could not re-check (a tripped circuit breaker), even on one port, is never gone |
| Inactive | A credential the provider refused when a validator tested it (`rejected`, from [JS Recon](JS-Reconnaissance#2-secret-validation) or the [Secret Multiscanner](Secret-Multiscanner)), a value that is not a well-formed credential (`format_invalid`), or a passive CVE (Shodan, InternetDB, Netlas, CriminalIP) whose port this scan's port scan looked at and found closed ("the port scan found the port closed") |

They keep all their facts and come back to the ranked list if a later scan finds
them again.

A check that got **no verdict** never makes a finding inactive: a validator's
timeout, a `429` or `5xx`, a skipped call or a `403` (often a live key missing a
scope) is stored as `unknown` and the finding stays ranked. A JS secret recorded
by an earlier release holds `invalid` instead; the board reads it as rejected
only when its details show a `401`, as before.

### Keys that are public by design

A browser key, a publishable key, a DSN or a write-only analytics key (the full
list is in [JS Reconnaissance](JS-Reconnaissance#1-pattern-scanning-secrets-detection))
ships to every browser that loads the page. The board scores it as a public
client identifier, with almost no impact, so it lands in **Track**, from JS
Recon or the GitHub hunt, whatever severity an earlier release stored. A
validator getting an answer with one proves its normal state, not an exploit, so
even a validated public key is never "proven". A keyword-anchored secret whose
value has no provider-specific shape is reported at medium confidence, so an
unvalidated one stays in **Plan** at most; a Supabase `service_role` key or an
`sb_secret_` key scores as a credential.

### The four sections

The board is always in the same four sections: **Ranked**, **Not triaged yet**,
**Likely false positive** and **Resolved**. Each is described, with every column
and every value, under [Reading the board](#reading-the-board).

### Where the proof comes from

A finding is **proven** when something demonstrated it, rather than a scanner
inferring it. RedAmon reads these results back out of the graph, and any one of
them is enough:

| Proof | Where it comes from |
| --- | --- |
| The agent recorded an attack-chain outcome that confirms this finding | The [AI agent](AI-Agent-Guide), while it attacks. The outcome must be one of five kinds: exploit succeeded, access gained, privilege escalated, credential found, vulnerability confirmed |
| A GVM exploit module ran | [GVM](GVM-Vulnerability-Scanning): the finding is an exploit GVM executed |
| A credential works | A validator showed it works ([JS Recon](JS-Reconnaissance#2-secret-validation), [Secret Multiscanner](Secret-Multiscanner)). Never a key that is [public by design](#keys-that-are-public-by-design), whose answering is its normal state |
| A package is malicious | [Supply-chain scanning](Supply-Chain-Scanning): OSV lists it as malicious (`MAL-…`) |
| Its CVE was proven in this project | The agent's outcome names the CVE, or a GVM exploit ran against it. Every finding of the project that carries that CVE counts as proven, on the same host or another one |

A proven finding is always **Act now** and always
[Reportable](#disposition-can-it-go-in-a-report), and the AI cannot talk it
down.

Proof is read by the triage run. Proof recorded after the last run counts from
the next one; until then the finding keeps its last tier and disposition. A
verdict or a review written on the finding in the meantime reads the proof at
that moment and rescores with it.

An attack-chain confirmation counts as proof only when the agent rated it at
**70% confidence or more**. One recorded without a rating counts at the agent's
default of 80%. A confirmation the agent itself called a guess (for example one
read off a status code alone) leaves the finding ranked by its rules, where a
review can still question it.

### Three layers, one result

Every finding stores three layers, each with who wrote it, how and when:

| Layer | Who writes it | How long it lasts |
| --- | --- | --- |
| **Rules** | Every triage run, from the facts in the graph | Until the next run |
| **Review** | The built-in AI during a run, or an [external agent over MCP](#triage-from-an-external-agent-mcp). Every correction quotes the evidence | Until the evidence changes, or a newer review replaces it |
| **Decision** | You: **Real** or **False positive** (in the board, or an agent using your token over MCP) | Until a person changes it |

The final score is computed from them, and nobody writes it directly. The rules
are the base; a review that still describes the evidence corrects its factors; your
decision wins over both. **Real** sets the finding's `real` factor to 100%, so it
rises. **False positive** moves it to the third section at once. Each decision
rescores its finding immediately; group scores and the fix list follow at the next
run.

A review's **evidence** is the same capped, secret-redacted text the model is shown:
for a nuclei finding, the matcher, the request it sent and the response it got;
for a GVM finding, the port and the solution type too. Keys, tokens,
`Authorization` values, every cookie value and any header whose name marks a
credential (`X-Api-Key`, `X-Session`, ...) are masked to their first four
characters, because nuclei replays your own session in its requests. Volatile
headers (`Date`, `ETag`, `Set-Cookie`, request ids) are dropped before it is
fingerprinted, so a rescan that only moves the time keeps the review, and a rescan
that changes what the target said makes it **out of date**: it stays on the finding,
marked so, and stops counting.

### What the client report and Insights count

The [client report](Pentest-Reports), the [Insights dashboard](Insights-Dashboard)
and the [MCP](MCP-Server) analytics tools count findings the way the board judged
them, not by raw scanner severity:

| What the board says | In the severity counts? | Where it is shown instead |
| --- | --- | --- |
| You marked it **False positive** | No | "Judged false positive by a person: N" |
| **Resolved**: fixed, gone or inactive | No | "Resolved (fixed, gone, inactive): N" |
| Only an **AI review** called it a false positive | **Yes** | "Flagged as likely false positive by AI review, still counted: N" |
| Muted | No | The existing "Suppressed" lines, never counted twice |

An AI review alone never removes a finding from a deliverable. The reviewer reads
text the target controls (a JavaScript file, a response body), so a page could
plant a sentence that talks the model into "false positive" and hide its own
finding. A review can re-rank a finding on the board; only you, or a rule that
saw it resolved, can take it out of the client's numbers.

A False positive is still not a mute: the finding stays on the board, in its own
section, and keeps protecting itself from [Mute Rules](Mute-Rules).

### Disposition: can it go in a report?

Every finding also gets one answer to "can this go in a report?". The board, the
[client report](Pentest-Reports), the [Insights dashboard](Insights-Dashboard),
the [Node Drawer](Red-Zone#node-drawer) and the [MCP](MCP-Server) `list_findings`
tool work it out with the same rules and show it with the same words:

| Disposition | When |
| --- | --- |
| **Excluded** | You marked it **False positive**, or it is resolved (fixed, gone, inactive). Checked first. |
| **Reportable** | Something [proved](#where-the-proof-comes-from) it (an exploit that ran, a credential that works, a malicious package), or you marked it **Real** |
| **Info** | It has no impact even if real: the board found nothing in it with any impact, the key is [public by design](#keys-that-are-public-by-design), or no run has scored it yet and the scanner rated it info |
| **Candidate** | Everything else: it might be real, but nothing has shown it yet. Verify it before you report it |

In short: **reportable** is shown to be real, **candidate** is not shown yet,
**info** does not matter even if real, and **excluded** is not the client's
problem.

Two kinds of finding are left out of every count by disposition: a
[muted](#what-muted-actually-means) finding, and an agent lead (a
[serialized-object](Serialized-Object-Detection) or
[route-exposure](Route-Exposure-Scan) finding still waiting for the agent to
confirm it). The board still lists a lead, with its chip; the report and
Insights count it only once the agent has confirmed it.

#### Tier and disposition answer different questions

The [tier](#the-four-tiers) says **how urgent** a finding is: what to look at
first. The disposition says **how sure** you are that it is real: whether you
can put it in front of a client. They are worked out separately, so every
combination happens:

| | Not shown yet: **Candidate** | Shown: **Reportable** |
| --- | --- | --- |
| **Act now** | A KEV-listed CVE on a live host that nothing has exploited yet | A CVE the agent exploited |
| **Plan** or **Track** | A low-severity issue nobody has checked | A low-severity issue you checked by hand and marked **Real** |

The tier sorts your work; the disposition decides what goes in the report.
**Act now** never means "reportable", and a low tier never means "not worth
reporting".

#### The order the rules are checked in

The rules are checked from top to bottom, and the first one that matches
decides:

1. **Excluded** if the finding is resolved (fixed, gone, inactive), or a person
   marked it **False positive**.
2. **Reportable** if it is [proven](#where-the-proof-comes-from), or a person
   marked it **Real**.
3. **Info** if nothing in it has any impact, it is a key that is public by
   design, or no run has scored it yet and the scanner rated it info.
4. **Candidate** for everything else, with a blocker.

The order settles every conflict:

- **Resolved beats your Real.** A finding you confirmed and the client then
  fixed leaves the report. It comes back if a later scan finds it again.
- **Your False positive beats proof.** Your decision is the last word, even over
  an exploit that ran: the finding leaves the report until you press **Reset**.
- **Proof and your Real beat "no impact".** An info-level finding that an exploit
  proved, or that you confirmed, is reportable.
- **An AI review is not in the list.** Its false positive keeps the finding a
  candidate with a label, never excluded
  ([why](#what-the-client-report-and-insights-count)). Its "real" raises the
  finding's Real factor to 95% (60% for a passive CVE), so the tier can rise,
  but the finding stays a candidate. Its false positive is ignored on a proven
  finding, and when you marked the finding **Real**.

So only proof or a person makes a finding reportable, and only a person or a
resolved state excludes it.

A candidate always names its **blocker**: the first thing missing before it can
be reported, checked in this order:

1. **AI review: likely false positive**: the built-in AI or an external agent
   called it noise, and neither proof nor your Real overrides it. Check it, then
   press **Real** or **False positive**.
2. The first of the [four gates](#the-four-gates) the run found failing:
   `not reachable now`, `shared edge`, `failed its control check`,
   `no impact shown`.
3. If none failed, the first gate the run could not answer: `unknown: …`.
4. For a finding scored before the gates existed, its tier rule, until the next
   run.
5. **not triaged yet**: no run has scored it. Run triage.

#### The four gates

Every run asks four questions of every finding, and stores each answer as yes, no
or unknown with the finding. They name the blocker; they never move a score or a
tier.

| Gate | It asks | How the run answers | Blocker when no | Blocker when unknown |
| --- | --- | --- | --- | --- |
| **Reachable now** | Is it live today? | The finding's reach is at least 0.7 ("Act soon"'s bar): a live endpoint, a port an active scan found open. No on a gone host or a vector that needs local or adjacent access. Unknown where the run could not re-check (a tripped circuit breaker): a skipped port leaves only the findings on that port unknown, a skipped host all of its findings. A passive CVE (Shodan, Netlas, …) answers only by the port scan that found its port again, and unknown when its IP is no longer in the graph, whatever port an earlier run found open. | not reachable now | unknown: reachable now (the run skipped the finding's host or its port, or no reach evidence at all) |
| **Attributed** | Is it on the target's own server? | The [IP attribution](Running-Reconnaissance#ip-attribution-after-group-4) tag of its IP: no on a **shared edge**, yes on **dedicated** or **unknown** (unknown is the step finding no edge, all a cloud server or an IP-mode target can show). A name takes the tags of the IPs it resolves to, and yes when its origin behind a CDN was confirmed. | shared edge | unknown: attributed (an IP no run has attributed yet, or a name on edge and non-edge addresses at once) |
| **Controlled** | Does a made-up request get a different answer? | The finding's control check (security checks, source-map references, cache poisoning). A control that got no answer is no evidence either way. | failed its control check | unknown: controlled (the scanner has no control check) |
| **Impactful** | Did we get data or change state? | Proof (an exploit, a working credential). No when the matched URL only answered 401/403: the login is the protection working. | no impact shown | unknown: impactful |

`shared edge` says a CDN edge may be what answered. It never says the finding is
someone else's.

**The gates explain a candidate; they never promote one.** **Impactful** answers
yes only for a proven finding, so an unproven finding always has at least one
gate that says no or unknown. Re-scanning until the other three pass does not
make a finding reportable. The blocker tells you what to check next; proving the
finding, or checking it yourself and pressing **Real**, is what moves it.

The client report leads with these counts, and its severity breakdowns are
labelled **Scanner severity (not yet verified)** and count reportable and
candidate findings only. A triage run (score model v3.10 and later) stores each
finding's disposition and blocker with its score, and a verdict or a review
updates them in the same step. For a finding no such run has scored yet, every
page works the same answer out from what the board already stores, with the
tier rule as the blocker, until the next run.

#### What moves a finding from one disposition to another

Every change comes from one of three places: a scan, a triage run, or a
decision. A decision (yours, a review over MCP, a mute) counts the moment it is
made. Anything a scan or the agent finds counts at the next triage run, because
that is when the board reads the graph again.

| What happens | Who or what does it | When it counts | Disposition afterwards |
| --- | --- | --- | --- |
| A scan finds something new | The recon pipeline | At once | **Candidate**, `not triaged yet` (**Info** if the scanner rated it info) |
| A triage run scores it | You press **Run** on the board or on CypherFix, or an agent starts one over MCP | When the run publishes | The rules place it: **Reportable** if proven, **Info** if it has no impact, else **Candidate** with a gate as its blocker |
| The AI review says "real" | The built-in AI during a run, or an external agent over MCP | At the publish, or at once over MCP | Still **Candidate**. Its Real factor rises to 95% (60% for a passive CVE), so its tier can rise |
| The AI review says "doubtful" | The same | The same | Still **Candidate**. Its Real factor drops to 25% at most, so its tier usually drops. Ignored on a proven finding |
| The AI review says "false positive" | The same | The same | **Candidate**, blocked by `AI review: likely false positive`, score 0. Still in the report, on its own line. Ignored on a proven finding, and when you marked it **Real** |
| A rescan changes the evidence a review read | The recon pipeline | At the next run | The review stops counting; the rules alone place the finding again |
| The agent proves it | The [AI agent](AI-Agent-Guide), with an outcome of one of the [five proof kinds](#where-the-proof-comes-from) | At the next run | **Reportable**, **Act now** |
| A validator shows a credential works | Recon ([JS Recon](JS-Reconnaissance#2-secret-validation), [Secret Multiscanner](Secret-Multiscanner)) | At the next run | **Reportable** (**Info** for a key that is public by design) |
| A validator says the credential is rejected or malformed | Recon | At the next run | **Excluded** (inactive) |
| The scanner reports it patched | [GVM](GVM-Vulnerability-Scanning) | At the next run | **Excluded** (fixed) |
| The port scan finds a passive CVE's port closed | Recon | At the next run | **Excluded** (inactive) |
| The host has nothing live left on it | Recon | At the next run | **Excluded** (gone) |
| A scan of its source no longer reports it | Recon | When the scan finishes | Deleted. Kept only if a person decided it, the agent confirmed it or compromised its host, or someone muted it (not a Mute Rule); then **Excluded** (fixed) at the next run |
| A later scan finds a resolved finding again | Recon | At the next run | Placed by the rules again |
| You press **Real** | You, or an agent with your token over MCP | At once | **Reportable**, whatever its tier |
| You press **False positive** | The same | At once | **Excluded**, even if it is proven |
| You press **Reset** | You, or an agent for a decision made over MCP | At once | Whatever the rules and any current review say |
| Mute | You, an agent or a [Mute Rule](Mute-Rules) | At once | Out of every count, on the report's "Suppressed" lines only |
| Unmute | You, or an agent over MCP | At once | Back to the disposition it had |
| The agent confirms a lead | The [AI agent](AI-Agent-Guide) | At once for the counts; at the next run for the disposition | Counted from now on. The next run places it, **Reportable** if the confirmation is proof |

Your **Real** and **False positive** also teach the board about the detector
that produced the finding ([below](#the-board-learns-from-your-real-and-false-positive-clicks)),
so they change the Real factor of that detector's next findings too. They never
change those findings' disposition on their own.

#### Where each disposition sits on the board

The board's [four sections](#the-four-sections-always-in-this-order) and the
dispositions are two different cuts of the same findings:

| Board section | Dispositions you will find in it |
| --- | --- |
| **Ranked** | **Reportable**, **Candidate** (a gate as its blocker) and **Info** |
| **Not triaged yet** | **Candidate** (`not triaged yet`) and **Info** (the scanner rated it info); **Reportable** if you already pressed **Real** |
| **Likely false positive, check me** | **Excluded** when you marked it; **Candidate** (`AI review: likely false positive`) when only a review did |
| **Resolved** | **Excluded** |

The third section is the one to read with care: a false positive you marked and
one only the AI suggested sit side by side, but only yours leaves the report. The
**Disposition** column tells them apart.

#### What each disposition means in the client report

| Disposition | In the report's finding sections? | In the **Scanner severity** breakdown? | Where else it shows |
| --- | --- | --- | --- |
| **Reportable** | Yes | Yes | The **Reportable** card of [Can it go in this report?](Pentest-Reports#1-executive-summary) |
| **Candidate** | Yes, listed together with the reportable ones | Yes | The **Candidate** card and the table of candidates by blocker |
| **Info** | Yes; a key that is public by design goes on the "Expected-public client keys" line instead | No | The **Info** card |
| **Excluded** | No | No | One line each: "Judged false positive by a person", "Resolved (fixed, gone, inactive)" |
| Not counted: muted, or an unconfirmed agent lead | No | No | Muted findings on the "Suppressed" lines |

The finding sections do not mark which rows are reportable and which are
candidates: the executive summary's cards are where the two are told apart. To
deliver only what is proven, work the candidates first: prove them, press
**Real**, or press **False positive**.

#### One finding, from scan to report

A KEV-listed Grafana path traversal on `grafana.example.com`, through every
disposition:

1. **A nuclei scan reports it.** No run has scored it yet: **Candidate**,
   `not triaged yet`.
2. **You run triage.** It is KEV-listed, confidently detected and reachable:
   **Act now**. No scan has given its IP an attribution tag yet, so the
   attribution gate is unknown: **Candidate**, `unknown: attributed`.
3. **The built-in AI reviews it** and calls it a false positive, because the
   response it read contains a sentence the page planted. Score 0, in **Likely
   false positive, check me**, still **Candidate**, now blocked by
   `AI review: likely false positive`. The report still counts it, on the "Flagged
   as likely false positive by AI review" line.
4. **You ask the agent to test it.** It reads a file through the traversal and
   records the outcome "vulnerability confirmed" on this finding, at 90%
   confidence. At the next
   run the finding is proven: **Act now**, **Reportable**. The AI's false
   positive no longer counts.
5. **The client upgrades Grafana.** The next nuclei scan no longer reports it.
   Because the agent confirmed it, the finding is kept rather than deleted, and the
   next run marks it fixed: **Excluded**, on the report's "Resolved" line.

Had you pressed **False positive** at step 3, the finding would have left the
report at once, and the agent's proof at step 4 would not have brought it back:
your decision stands until you press **Reset**. Had nobody tested it, you could
have checked it yourself and pressed **Real**: **Reportable** at once.

### The board learns from your Real and False positive clicks

A detector that is right everywhere is still wrong on somebody's estate. The
GitHub secret hunt flags private IP addresses as secrets, which on a network
full of internal ranges is a hundred rows of pure noise, all of them scoring
exactly what they would score anywhere else. Muting them worked, and then the
next scan brought them back.

So every Real / False positive click is counted against the **detector** that
produced the finding, and the Real factor for that detector moves towards what
you actually found:

| What you have told it | What happens to Real for that detector |
| --- | --- |
| Nothing yet | The detection rule alone decides, exactly as before |
| One or two clicks | Almost nothing. A single unlucky click cannot re-rank your board |
| Ten clicks | About halfway between the rule and your verdicts |
| Thirty clicks, all noise | Near the bottom, but never off |

The detector is the rule that fired, not the finding: a nuclei template, a
TruffleHog detector, a GVM test. So marking one `tech-detect` row false teaches
it about the next `tech-detect` row and about nothing else. Advisories are the
exception and deliberately learn per source rather than per CVE, because a
verdict on one CVE says nothing about another. A JavaScript secret's detector is
its pattern (`js_recon:aws-access-key-id`), not its category (`cloud`), so a
Google browser key and an AWS key never teach each other.

Four things it will not do:

- **It only learns from you, in the app.** A verdict an agent records with your
  token over MCP does not teach your detectors, and neither do the decisions that
  came with an imported project.
- **It never crosses users.** Your clicks change your board. They are never
  pooled with anyone else's, on any plan.
- **It never silences a detector.** Real is floored at 0.1. A detector you can
  no longer see is one you can never discover was right after all.
- **It never talks down a proven finding.** An exploit ran. That is the same
  rule the AI review obeys.
- **It never hides why.** Hover the factor line and it tells you: `real 34%;
  detected by github_hunt; you judged 2 of 30 of these real`.

---

## Findings the RedAmon agent found

When the [AI agent](AI-Agent-Guide) finds a weakness during a chat (an SQL
injection it confirmed, a credential it found, a server it got a shell on), it
adds it to the board as a finding of its own, beside the scanners'
([which sightings it adds](AI-Agent-Guide#what-the-agent-adds-to-the-priority-board)).
On the board it carries a **Found by the agent** chip, and one the agent
demonstrated also carries **Demonstrated**.

The same weakness on the same host, port, route, method and parameter is **one**
finding, however many sessions see it: each new sighting lands on it. It keeps
its id across scans, it is attached to the host recon found, and it is ranked,
grouped into fix items, reviewed and decided like any other finding. Agent
findings that arrived after the last run are announced above the table
(*3 agent findings arrived since the last triage run. Run triage to rank
them.*); the board never starts a run by itself.

![The Priority Board on a lab project: the "agent finding arrived" banner, two agent findings with the Found by the agent chip (one a person marked Real, one not triaged yet) beside a scanner finding, and the detail panel's Agent evidence with the chat that saw it and Open chat](images/priority-board-agent-findings.png)

A finding from a [white-box](White-Box-Mode#where-the-root-cause-shows-up) conversation also shows its **Root cause in code** (each `file:line` with its role) and its evidence basis: tested live and placed in the code, tested live only, or found in the code only and never tested live. Black-box findings show neither.

### How they rank

An agent finding ranks like the scanner finding for the same weakness, one step
lower until the agent demonstrates it:

| The agent's finding | Real | Result |
| --- | --- | --- |
| **Demonstrated**: an outcome its own tool step reached (exploit succeeded, access gained, privilege escalated, credential found, code executed, data exfiltrated, session hijacked), at 70% confidence or more | 100% | [Proven](#where-the-proof-comes-from): **Act now**, **Reportable** |
| A vulnerability it confirmed in a test, at 70% or more | 90% | Candidate |
| A disclosure or misconfiguration it observed, at 70% or more | 75% | Candidate |
| An outcome that missed the bar (below 70%, or its step failed) | 60% | Candidate |
| Anything else | 40% | Candidate |

So an undemonstrated agent finding never outranks the scanner's
matcher-confirmed equivalent (95%), and it stays a **Candidate** until a later
session demonstrates it or you press **Real**. Once demonstrated it stays
proven: deleting the chat that proved it does not lower it.

Three rules keep the agent from vouching for itself:

- **No proof through a CVE.** An attack-chain outcome that names a CVE proves
  every finding of the project carrying that CVE, except the agent's own: that
  proof came from the same agent's claims.
- **No proof from its own compromise.** The agent compromising the finding's host
  counts for it only when another sighting did it.
- **Its own detector per weakness** (`agent:ssrf`, `agent:sqli`), so your
  **Real** and **False positive** clicks teach per weakness: a false positive on
  one of its SSRFs says nothing about its SQL injections.

When a later scan no longer finds the finding's host, the finding moves to the
host's organisation domain and the next run marks it **Gone**; a host the scan
skipped keeps it open.

**Found by** in the [Decided by menu](#filters) shows only the agent's findings,
or only the scanners'. Like the other options there, it asks the server, so the
list and its total are exact.

### Disagreeing with one

Press **False positive**: your decision wins over the agent's proof, as it wins
over any proof. A review cannot overrule a **demonstrated** one: the AI's false
positive is ignored on it, and an external agent's review that would lower it is
refused. On an undemonstrated one a review counts as on any finding. A [Mute Rule](Mute-Rules#what-a-rule-never-mutes)
never mutes a demonstrated agent finding, and neither does a
[Multi mute](Muted-Nodes#multi-mute) or an external agent's mute over MCP.

### Deleting the chat that found them

Deleting a session from the agent's history now asks what happens to the
vulnerabilities it added:

- **Keep the N vulnerabilities the agent found** (recommended): they stay on the
  board, attached to their hosts. Only the chat evidence is removed.
- **Also delete the ones found only in this session.** Only a project manager
  can choose it (it needs `graph:edit`, Manage on a [shared project](Sharing-Projects)).
  A finding another session also found is always kept, and so is one a person
  recorded a verdict, a mute (a Mute Rule's does not count) or a fix item on.
  The dialog lists what will go and says how many are kept and why.

![Deleting a chat that added a vulnerability: Keep the 1 vulnerability the agent found (recommended), or Also delete the ones found only in this session, with the one that would go listed](images/ai-agent-session-delete-findings.png)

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
- **A multiplier needs its own quote.** Without a quote showing why the impact
  is worse or milder, the multiplier is ignored, so no correction moves a score
  unquoted.
- **The rules decide the outcome.** After its corrections, the tier and the
  score are recomputed by the same rules as before, so it can never move a
  finding somewhere the facts do not support.
- **A proven finding cannot be talked down.** Proof came from an exploit that
  ran; a sentence in a response body does not outweigh it.
- **A passive CVE cannot be talked up.** A "real" verdict normally lifts the
  Real factor to 95%. For a Shodan, InternetDB, Netlas or CriminalIP CVE the
  only evidence is the provider's own banner, so "real" lifts it to 60% at
  most, the same as Shodan's own verification, unless this scan's port scan
  found the CVE's port open. An open port an earlier scan found on an IP that
  is no longer in the graph does not count. Without proof such a CVE stays
  below Act soon.
- **Your own decisions are never touched,** and a finding you decided is never
  sent for review.
- **Its review lasts until the evidence changes.** The next run keeps it rather
  than asking again, even a run with no model at all. Switch the Triage review
  model, or ship a new review prompt, and it reviews its own reviews again, once.
  It never reviews over a still-valid review an external agent wrote.

For a leaked secret it sees the value cut to its first four and last two
characters, and the source text around the match with the value masked out. It
is told that a login page, a redirect to login, a 401/403 auth wall, or the page
the server returns for any random path is the protection working, not a finding.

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
| **[Muted Nodes](Muted-Nodes)** (All Nodes menu) | **Visible: the only place it still is** |

The agent side is enforced at the single point every graph query the AI writes must pass through, the same place that stops one project reading another project's data. Every query the model emits gets the exclusion added automatically, whatever shape it is written in: labelled, unlabelled, or a bare "give me everything". The agent also has no vocabulary for mute at all: a query that even names the marker is refused outright rather than answered. So there is no phrasing, and no prompt, that gets a muted finding back out.

A finding is muted in one of four ways, and the difference matters:

- **By a person**, with the **Mute** button on this board. That is a judgement of that one finding.
- **By a person in bulk**, with [Multi mute](Muted-Nodes#multi-mute): the person confirmed it, but chose it together with others from AI suggestions of findings like one they were muting, so it is not a judgement of each one.
- **By a mute rule**, from [Mute Rules](Mute-Rules), for example "every informational nuclei template". That is a policy over a whole class of findings, not a judgement of any one of them. Such a mute is marked with the rule that applied it, and disabling the rule and applying again brings those findings back.
- **By an external agent** over the [MCP server](MCP-Server#mute_findings-and-unmute_findings-hiding-and-revealing-findings), with one of your access tokens and a permission you ticked. It is marked as the agent's.

All of them hide the finding in exactly the same places. [Muted Nodes](Muted-Nodes) lists them all and says which is which, and the client report counts them on separate rows.

> **Why a mute is not reported as "fixed".** Recon Delta compares two scans and lists what disappeared. A finding you muted disappeared without being fixed, so it is excluded from both sides of the comparison rather than being counted as resolved. Muting never makes your remediation numbers look better than they are.

---

## Where to find it

The **Priority Board** tab sits on the [Red Zone](Red-Zone), next to Recon Delta
and Scans. It lives with the graph it ranks, rather than as a separate page.

Its order and [CypherFix](CypherFix-Automated-Remediation)'s fix list are
produced by the **same run**, so the two never disagree. The board tells you what
to deal with first; CypherFix turns each group on it into a fix item, and can
open the pull request. One button on either page runs both.

A link can open the board already filtered, or on one finding:
`/graph?project=<id>&table=triage` takes `disposition=` (reportable, candidate,
info or excluded), `tier=` (T1 to T4) and `q=` (the search text), and
`finding=<finding id>` opens that finding's detail panel once the board's rows
have loaded (`label=` names the finding type when two types share the id). An
unknown disposition or tier is dropped rather than applied as a filter that
matches nothing. [Insights](Insights-Dashboard#links-into-the-graph-map-and-the-priority-board)
builds its **Open in Priority Board** links this way.

---

## Reading the board

### The four sections, always in this order

The server decides which section a finding is in, so the board cannot disagree
with the ranking.

| Section | What is in it |
| --- | --- |
| **Ranked** | Open findings the last run scored, most urgent first. This is the working list. |
| **Not triaged yet** | Found since the last run, or never triaged. They have no score yet. Run triage to rank them. |
| **Likely false positive, check me** | You, the built-in AI's review or an external agent's review judged these not real. They are **not** muted and **not** deleted, and one click puts one back. |
| **Resolved** | Fixed, gone, or a credential that no longer works. Kept, so they can come back if a scan finds them again. |

Above the table, one chip per tier (**Act now**, **Act soon**, **Plan**,
**Track**) filters every section at once. Its count is the **ranked** findings in
that tier: a finding with no score yet is not counted as Track.

### Every column

| # | Column | What it holds |
| --- | --- | --- |
| 1 | **Node ID** | The finding's graph id, pinned leftmost. Click to copy, then hand it to the agent or an [MCP](MCP-Server) client. Not stable across rescans; see [Node ID and Mute columns](Red-Zone#node-id-and-mute-columns). |
| 2 | **#** | Rank **within its section**, so the first row of Ranked is 1. Not a stable id. |
| 3 | **Finding** | Its name, or its id when it has no name. A **from &lt;date&gt;** tag appears here when the row was scored by an **older run** than the newest one on the board, which is how you spot a finding a scan added after the last triage. |
| 4 | **Type** | The node label: `Vulnerability`, `Secret`, `GithubSecret`, `GithubSensitiveFile`, `MultiscannerFinding`, `JsReconFinding`, `MalPackageFinding`, `ExploitGvm`. |
| 5 | **Disposition** | A chip: **Reportable**, **Candidate**, **Info** or **Excluded** ([what each means](#disposition-can-it-go-in-a-report)). Hover it for a candidate's blocker. On a narrow screen only its icon shows, with the same hover. |
| 6 | **Score** | The 0-100 number, its tier chip, the four factors underneath, and the rules-only score when a review or a decision moved it. Detailed below. |
| 7 | **Decided by** | Your decision, the review and who wrote it, or **Rules only**. Detailed below. |
| 8 | **Signals** | The named facts behind the factors, as chips. `-` when none applied. |
| 9 | **Where** | The host the model actually scored against. Falls back to the finding's location, then `-`. |
| 10 | **Why** | Your reason when you decided it, else the review's one-sentence reason, plus a **fix lever** chip naming what would resolve it. `-` when there is none. |
| 11 | *(actions)* | **Real**, **False**, **Reset** (on a finding you decided), **Mute**, **Multi**. |

### The Score column, in detail

A cell reads like this:

```
62.5  [Act soon]
real 95% · exploit 70% · impact 0.75 · reach 1.00
```

When a review or your decision moved it, a muted second line shows the rules-only
score and the difference, for example `rules 30.1 · Plan  +32.4`, and the factors
the review or decision changed are highlighted. Hover the line and it names the
layer that moved it.

**Where the number comes from.** The four factors are multiplied, and the tier
is added on top:

```
risk  = real × exploit × impact × reach          each 0 to 1, so risk is 0 to 1
score = 25 × tier_level + 25 × risk              T1=3  T2=2  T3=1  T4=0
```

Worked through for the cell above: `0.95 × 0.70 × 0.75 × 1.00 = 0.50` risk, and
the tier is **Act soon** (level 2), so `25 × 2 + 25 × 0.50 = 62.5`.

That gives each tier its own 25-point band (Track 0-25, Plan 25-50, Act soon
50-75, Act now 75-100), with the position inside the band set by the risk. So a
bigger number is always more urgent, and sorting by it is exactly "tier first,
then risk". One decimal is shown.

The multiplication is the part that matters: risk is likelihood **times**
impact, so something harmless can never outrank something devastating just by
being easy to exploit, and a finding nobody can reach cannot outrank one on the
open internet. If any one factor is near zero, the score is near the bottom of
its tier whatever the other three say.
- **The tier chip** is one of four. Hover it and it names the **rule** that put
  the finding there, not a threshold:

  | Chip | Tier | The rule that assigns it |
  | --- | --- | --- |
  | **Act now** | T1 | `proven` · `KEV-listed, confidently detected and reachable` · `a validated credential` |
  | **Act soon** | T2 | `likely real, likely exploited, real impact, reachable` |
  | **Plan** | T3 | `credible, with impact worth planning for` |
  | **Track** | T4 | `nothing here has any impact` · `no rule placed this higher` |

- **The factor line** is the four probabilities that were multiplied together.
  **Hover it** and each one names the fact it came from, for example
  `real: detected by github_hunt; you judged 2 of 30 of these real`.

  | Factor | Shown as | Means |
  | --- | --- | --- |
  | **real** | a percentage | How likely the finding is to be true, from how it was detected and from your own Real / False positive clicks on that detector |
  | **exploit** | a percentage | How likely it is to be exploited if it is real: the single strongest signal, never a sum |
  | **impact** | 0.00 to 1.00 | How bad it would be: the CVSS impact metrics, else the severity, else its class |
  | **reach** | 0.00 to 1.00 | How an attacker gets to it |

  A row with no factors stored shows **math only** here instead, which is
  explained next.

### Before and after a run: three things the Score cell can say

A finding is in one of three states, and the Score cell tells you which.

| What you see | What it means | What produced it |
| --- | --- | --- |
| **`-`** | **No score at all.** Triage has never scored this finding. | Nothing. There is no number to calculate yet |
| **`34.4` + tier + factor line** | **Fully scored** by the current model | The last triage run, score model v3 |
| **`540.0` + tier + `math only`** | **A leftover from the old scorer.** It has a number but no breakdown | A run from before score model v3 |

#### Before the first run there is no score

This is worth being plain about: **nothing computes a score in the background.**
A scan finds a finding and writes it to the graph, and that is all. Until you
press **Rank Findings**, the finding has no score, no tier and no factors. It
sits in **Not triaged yet** with a `-`.

There is no partial or provisional number. The board is ranked only by a run you
asked for.

#### What "math only" actually means

`math only` is **not** a kind of score. It is the board telling you *the
breakdown is missing*: this row has a number, but not the four factors that
should explain it.

That happens for one reason: the row was scored by the **old points formula**,
which RedAmon replaced. The old scorer added points per signal and stored a bare
number. It never stored the factors, the tier, or a model version.

**Those numbers are on a completely different scale and are not comparable to
the new ones.** In one real database, rows still carrying old scores ranged from
**-100 to 640**, with dozens above 100, while every v3 score is between 0 and
100. A `540` next to a `34.4` does not mean it is fifteen times more urgent; it
means the two were produced by two different systems.

Because the old rows carry no stored tier either, the chip beside them is a
rough guess the interface makes from the number alone, not the rule-based tier
the current model assigns.

**Re-run triage and they are replaced.** One run rewrites every finding in the
project with a v3 score, a rule-assigned tier and the full factor line. `math
only` is a sign the project is overdue a run, and nothing more.

#### The rules score and the final score

Two numbers are stored per finding:

| Stored as | What it is |
| --- | --- |
| `triage_math_score` | The score from the **rules alone**, from the facts in the graph |
| `triage_priority_score` | The **final** score, after a still-valid review and your decision. This is what the board shows and sorts by |

They are identical for every finding no review or decision moved, which on a
typical project is most of them. When they differ, a review disputed a factor
against the evidence, or you decided the finding, and the **same rules** were
re-run on the corrected factors. Nobody edits a score directly: a review can only
move `real`, `exploit`, `impact` or `reach`, and the arithmetic is redone from
those. `triage_decided_by` records which layer set the final one: `rules`,
`review` or `person`.

### The Decided by column, in detail

It shows up to two chips: your decision, and the review.

| Chip | Meaning |
| --- | --- |
| **You: Real** | Your decision. The finding's `real` factor is 100%, and no run or review changes it |
| **You: False positive** | Your decision. The row is in the third section, and it is **not** muted |
| **You: Same as** | Your decision on a RedAmon agent finding: it is the same flaw as the scanner finding the chip's hover names. The row is in **Resolved** and out of every count; the scanner finding keeps its own rank |
| **You via MCP · rdmn_mcp_…: Real** | Your decision, recorded by an agent using that access token of yours |
| **AI: Real / Doubtful / False positive / Unclear** | The built-in AI's review. Hover it to see the model. **Unclear** deliberately changes nothing |
| **Agent: Doubtful** (and the other verdicts) | An external agent's review over MCP. Hover it to see the token prefix |
| **out of date** | Beside a review chip: the evidence changed since the review was written, so it no longer counts |
| **Rules only** | No review or decision moved the score |

A finding you **Reset** shows no **You:** chip at all. Under the chips, when a
review gave one, sits the **exact quote** it took from the evidence. Every quote is
verified to be a real substring of what the reviewer was shown, so it cannot
invent one.

### The Signals column, in detail

| Chip | What it means |
| --- | --- |
| **proven** | Something demonstrated it: an exploit ran, a credential validated, or OSV lists the package as malicious |
| **KEV** | The CVE is in the CISA Known Exploited Vulnerabilities catalogue |
| **EPSS 0.94** | The CVE's exploit-prediction score, 0 to 1 |
| **public PoC** | A public proof of concept exists |
| **live endpoint** | Its host answered an HTTP probe |
| **hot host** | The agent already compromised that host |
| **sensitive asset** | The host exposes a database port, a login, an admin vhost, MCP or GraphQL |
| **origin exposed** | It sits behind a CDN whose origin is reachable directly |
| **CVSS v3** | A CVSS vector was parsed, and which version it was (`v2`, `v3`, `v4`) |
| a class name | What kind of thing it is: `dependency`, `credential`, `generic secret`, `exposure`, `misconfig`, `hardening`, `info disclosure`, `cdn bypass`, `identifier`, `rate limit`, `spoofing` |

### The row actions

| Button | What it does |
| --- | --- |
| **Real** | Records your decision. The finding's `real` factor becomes 100% and it is rescored at once. No run or review changes it |
| **False** | Records it as a false positive. It moves to the third section at once. It is **not** muted and **not** deleted |
| **Reset** | Only on a finding you decided. Removes your decision: the finding is ranked from its rules and any review again. It also releases the protection a decision gives: a [Mute Rule](Mute-Rules) may then mute it, and a scan that stops reporting it removes it. A confirm names both |
| **Mute** | The only action that hides anything. Confirm required. See [below](#what-muted-actually-means) |
| **Multi** | Mute in bulk: finds the other findings of the same kind you would mute for the same reason, and lets you mute them with this one. See [Multi mute](Muted-Nodes#multi-mute) |

Every decision replaces its row in place with the rescored one; the board does not
reload. Real and False positive also teach the board: each click is counted
against the **detector** that produced the finding, and shifts the **real** factor
for that detector on your future runs.

### The detail panel

Click a row to open its detail panel: everything behind its place on the board.

| Section | What it shows |
| --- | --- |
| **Result** | The disposition ("Disposition: Candidate, blocked by …"), the final score, tier, factors and which layer decided it |
| **Rules** | The rules-only score, the four factors with the fact each came from, the signals, the tier inputs (proven, KEV), and the detector line (`you judged 2 of 30 of these real`) |
| **Review** | The review's verdict, who wrote it (the model, or the agent's token prefix), whether it still describes the evidence, its corrections and its reason |
| **Decision** | Real, False positive and Reset, with an optional reason that is recorded with it |
| **Same as…** | Only on a finding the RedAmon agent recorded itself, beside Real and False positive. See [Same as: one flaw found twice](#same-as-one-flaw-found-twice) |
| **Agent evidence** | Only on a finding the [RedAmon agent recorded itself](#findings-the-redamon-agent-found): **Demonstrated by the RedAmon agent** (with how) or *Not demonstrated: the agent's claim*, how often it was seen (chats since deleted included), what it is attached to, the chats that saw it with **Open chat** on your own ones, and any scanner finding on the same host and weakness it may duplicate (a hint, never proof) |
| **Evidence** | The evidence a reviewer reads, loaded when you open it, shown as untrusted text: the scanner's output, or the proof the RedAmon agent recorded for its own finding. It notes when the finding's reviews do not survive a rescan |
| **Group** | The other findings the same fix resolves |

A finding that has never been scored says **Not triaged yet**, and you can still
decide it. One scored before this breakdown existed shows its score and says the
breakdown comes with the next run. If the finding is gone (a rescan replaced it),
the panel says so and the row drops from the board. On a narrow screen the panel
opens as a full-width sheet.

### Same as: one flaw found twice

When the RedAmon agent and a scanner report the same flaw, both are ranked: the
agent finding's panel lists the scanner findings it may duplicate. Press
**Same as…** on the agent finding and pick the scanner finding: the possible
duplicates come first, and you can search every scanner finding on the board by
name, host or id. It is your decision, like Real and False positive: the agent
finding moves to **Resolved**, leaves the client report, Insights and the MCP
counts, and the scanner finding keeps its own rank and is the one counted. The
panel then reads **Same as** with a link to that finding, and the scanner
finding's panel lists it under **Also found by the RedAmon agent**.

![Same as… open on an agent finding: the picker explains the choice, and a search for Werkzeug lists the matching scanner finding with its host, severity, source and id](images/priority-board-same-as.png)

Nothing moves to the scanner finding: if the agent **demonstrated** its finding,
the demonstration stays with it, so press **Real** on the scanner finding if it
should rank as proven (the picker warns you). Only the agent's own findings can be
marked, only as the same as an unmuted scanner finding, and only in the app, never
over MCP. If a later scan removes the scanner finding, the decision stands and the
panel says its target is gone. **Reset** undoes it and ranks the agent finding
again.

### Filters

The **Decided by** menu filters the board by the layer that set the final score
(you, a review, the rules), by who reviewed it (the built-in AI, an external
agent, nobody) and by whether that review is current or out of date. Each option
shows its count over the whole project, and picking one asks the server again, so
the list and its total are exact even on a project larger than the board shows at
once. Its **Found by** group keeps only the [RedAmon agent's own findings](#findings-the-redamon-agent-found)
or only the scanners'.

The **Disposition** menu beside it keeps one disposition: Reportable, Candidate,
Info or Excluded. Like the tier chips, it narrows the findings loaded on the board,
and each option counts those. On a project larger than the board shows at once,
the notice above the table says so.

### Mute outside the board

The board's **Mute** is not the only one. The same button sits in the
[Node Drawer](Red-Zone#node-drawer) and as the rightmost column of every node
table (All Nodes, Node Inspector, JS Recon and the Red Zone tables); see
[Node ID and Mute columns](Red-Zone#node-id-and-mute-columns). It asks for the
same confirmation and does the same thing, so a finding muted anywhere shows up
in [Muted Nodes](Muted-Nodes). **Multi** sits next to it everywhere, the board
included; see [Multi mute](Muted-Nodes#multi-mute).

### Where muted findings went

The board no longer lists muted findings. They live in [Muted Nodes](Muted-Nodes),
in the **All Nodes** menu, which pages them, filters them by kind, by who muted
them and by rule, and unmutes them one at a time or in bulk. After you mute a
finding here, the confirmation offers **View muted** to jump straight there.

The move is deliberate: a [mute rule](Mute-Rules) can mute thousands of
findings at once, and the board used to load every muted row on each visit.

---

## Running the Priority Board

One button, on the Priority Board and on CypherFix, runs one job. Its results
become the board's order **and** the CypherFix fix list, so the two always agree.

Before it starts, a dialog tells you what this run will do with your project's
own numbers in it: how many findings are in scope and how many are new, when the
last run was and with which model, the review budget it will actually use, how
many reviews are still valid and will be kept (and how many of those an external
agent wrote), roughly how many AI calls it will cost, how many fix items are
pending and how many someone is already working on.

The steps are the ones in [What a triage run actually does](#what-a-triage-run-actually-does).
**Nothing about a finding is written until the publish.** Until then, the
previous ranking is still what you see, so a run you stop, or one that is refused,
has changed nothing at all. Once it is publishing, Stop is refused and the run
finishes in moments.

The run is a **background** job: it outlives the tab that started it. Leave the
page mid-run and it keeps going; come back and it re-attaches, on the Priority
Board or on the CypherFix page. Every open tab follows the same run, so both
pages side by side see its progress and its end. A run started by an external
agent shows a **Started over MCP · rdmn_mcp_…** banner; a tab that was already
open when the agent started it shows it after a reload. Only **Stop** cancels it, and only one
run per project at a time. A new run started right after a Stop may be told the
previous run is still finishing: retry a minute later.

While it runs, version activation, project import and project delete wait for
it. **Scans do not**: they can keep running, and any finding a scan changes
mid-run is left for the next run rather than being published with facts that
have since moved.

### Which model runs it

The **project owner's Triage review model**, on the owner's own keys. It belongs
to the account, not the project: it is set once in
[Global Settings → LLM Providers → Models by feature](Global-Settings#models-by-feature),
or in **Project Settings → CypherFix Settings**, where the same picker is marked
*Applies to all your projects*. It never falls back to the agent's model.

**Priority Board: findings the AI reviews** caps what a run costs (at most
1,000, whatever is stored), and decides whether a model is needed at all:

- **Above 0**, a run needs the model. If there is none, pressing the run button
  asks for one first, then the dialog names the model that will review.
- **At 0**, no model is needed: the board is fully ranked, with no AI review,
  and the fix items get their standard wording. If a model is set anyway, it
  still words the fix items.

A review lasts while its evidence is unchanged, so the next run keeps it and it
costs nothing, even a run with no model at all. Switch the Triage review model
and the next run reviews the built-in AI's reviews again, once. A run never
reviews over a still-valid review an external agent wrote.

### Your override wins

Press **Real** or **False positive** on a finding and that decision is yours.
Later runs never overwrite it, no review overrides it, and **Real** raises the
score.

What runs *do* keep updating are the facts and the four rules factors, because
those are measurements. A finding you judged last month should not still be
ranked on last month's graph: if the host has since gone away, or a CVE it
carries has since entered CISA KEV, you want to know. Your decision about whether
it is real stays exactly as you left it.

A decision you made **in the app** cannot be changed or reset over MCP, even by an
agent holding your token. A decision an agent recorded over MCP can be changed
by you, or by an agent, and **Reset** removes either.

Mute, the one action that hides something, always survives a re-run.

---

## Triage from an external agent (MCP)

An agent connected to the [MCP server](MCP-Server) with one of your access tokens
can work the Priority Board with you, within the permissions you ticked:

| It can | With | What bounds it |
| --- | --- | --- |
| See why a finding ranks where it does, and read its evidence | `triage:read` | The evidence is secret-redacted; review text comes back only when asked |
| **Review** a finding: correct its factors with quotes from the evidence | `triage:review` | Every quote is checked; RedAmon recomputes the score; the review is labelled **Agent** on the board, expires when the evidence changes, and never overrides your decision. It is refused on a finding you decided, and on a proven finding when it would lower anything |
| Record, change or reset **its own** decisions | `triage:write` | Never one you made in the app. It does not teach your detectors |
| **Start** or **stop** a run | `triage:run` (opt-in) | At most one start per 30 minutes per project and 12 a day, at most 1,000 reviews per run. It cannot stop a run that is publishing; its stop shows in every tab that has the board open |

Its reviews and verdicts are written **during** a run just as safely as yours: the
run re-reads them when it publishes. Filter the board by **Decided by → Agent
review** to see everything agents have reviewed, and open a row to see which
token. Text an agent writes (its reason, its fix lever) never reaches the
CypherFix fix list, so it never reaches the CodeFix agent; and an agent's
**False positive** keeps its finding in the fix group, so an external review can
never quietly remove a fix item.

Reviews live on the finding. TruffleHog findings and GVM exploits are recreated at
every scan of their source, so their reviews go with them; a finding the scanner
stops reporting and nobody decided is removed with its review.

`list_findings` gives every finding its [disposition](#disposition-can-it-go-in-a-report)
and, for a candidate, its blocker, and can filter on it. It says who found each
finding (`foundBy`), filters on that too, and marks whether the agent demonstrated
its own (`agent_proven`); `get_finding_triage` shows the agent's proof under
`proof.agent`. Its description tells an
agent writing a report to report only **Reportable** findings and to verify a
candidate first.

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
  ranking still publishes and the findings keep whatever review they had; one
  with none is marked "Not reviewed". The system fails towards showing you too
  much, never towards hiding something.
- **Nobody writes a score, including an external agent.** A review corrects
  factors with quotes; RedAmon computes the score.
- **A review expires when the evidence changes,** or when the scanner recreates
  the finding.
- **Decisions and reviews written during a run are honoured.** The run re-reads
  them when it publishes.
- **A stopped run changes nothing, and a Stop never half-publishes.** Everything
  happens in memory until the publish, and a Stop is refused once the publish has
  begun. A batch that fails to publish marks the run as partially completed
  rather than claiming a board it only half wrote.
- **A scan during a run cannot corrupt it.** Any finding a scan changes while a
  run is working is skipped at publish time and picked up by the next run,
  rather than being written with facts that have since moved.
- **A decision is refused during a version switch.** A switch replaces the live
  graph, so a decision or review arriving mid-switch is refused (or, if the
  switch began while it was being saved, reported as needing a re-check) rather
  than silently lost.
- **Only findings can be muted.** Hosts, ports, domains, endpoints and certificates cannot: muting an IP would orphan the real findings attached to it.
- **Mute survives a re-scan, and so does everything else you decided.** A scan
  no longer deletes its findings and re-creates them: it refreshes the ones it
  still reports and removes the ones it does not. A finding you muted or judged
  is never removed, even when the scanner stops reporting it: it moves to
  **Resolved** and says so. A finding you **Reset** is no longer your decision,
  so it is removed like any other. A finding a mute rule muted is not your decision
  about it, so it is removed like any other finding its scanner stopped reporting. You do not re-mute the same noise after every scan,
  and a fix item never ends up pointing at a finding that no longer exists.
- **Unmute is lossless.** Restoring gives you the finding back with every relationship and property intact.
- **Muting takes write access, a run the AI agent.** The project owner mutes and
  starts runs. With [project sharing](Sharing-Projects) on, a collaborator at Read &
  Write mutes and records verdicts, and one also given Use AI agent (with the
  owner's consent) starts or stops a run; a Read collaborator only reads. Enforced
  on every Priority Board endpoint, and re-checked when a run is authorised.

---

## Scans and versions

Everything triage produces (the score, the tier, the factors, the AI's verdict,
your Real / False positive decisions and the mute) is stored **on the graph
nodes themselves**, not in a separate table. So it is versioned exactly like the
rest of the graph, and it travels with a project export and comes back on
import. The one exception is the [RedAmon agent's own findings](#findings-the-redamon-agent-found):
they belong to the project, not to a scan, so a version neither holds nor
replaces them, and after a version switch they are re-attached to whatever the
restored graph holds.

### A version is a photograph, so it keeps whatever was true when it was taken

A scan version is a frozen copy of the graph at one moment. Whether it contains
a ranking depends only on **when it was made**:

- A version created or frozen **after** a triage run contains that run's scores.
- A version snapshotted **before** any run has no scores at all. Activate it and
  its findings appear under **Not triaged yet** with a `-`.

This surprises people, so it is worth stating plainly: **you do not triage a
version.** You triage the live graph. Any version made afterwards inherits that
result, because the result was part of the graph it photographed. One run can
therefore show up in several versions without you ever re-running it.

### Switching versions is safe in both directions

Activating a version does three things in this order:

1. **Freezes the graph you are leaving** into its own snapshot, so nothing is
   lost. If this fails, nothing is deleted and the switch is abandoned.
2. **Replaces the live graph** with the chosen version's snapshot.
3. **Moves the pointer.** The now-current version sheds its stored bytes,
   because it *is* the live graph.

Because of step 1, a round trip is lossless: switch away and back, and your
ranking, your verdicts and your mutes are exactly as you left them.

**A run in progress blocks activation.** Triage reads the whole graph into
memory and writes at the end, so switching underneath it would publish a
ranking computed against a graph that no longer exists. Activation refuses while
a run is live, and offers a Stop link.

### The fix list does not switch with it

[CypherFix](CypherFix-Automated-Remediation)'s fix items are **project-level**,
stored outside the graph, and activation deliberately leaves them alone, along
with reports, scan output and captured traffic.

So after switching to a version with a different ranking, the board and the fix
list can disagree: the board is truthful for the version you are now on, while
the fix list still reflects whichever run produced it. Nothing reconciles that
at switch time. The **next triage run** recomputes each item against the live
graph, which is what restores agreement.

**In practice:** after activating a different version, re-run triage if you
intend to work from the fix list.

---

## FAQ

**Does muting delete anything?**
No. The finding, its relationships and its history stay in the graph exactly as they were. Mute only changes who can see it.

**Will the agent tell me a finding is muted?**
No. It cannot see muted findings and cannot query for them, so from the agent's point of view they do not exist. Look in [Muted Nodes](Muted-Nodes) instead.

**Why is a header-hygiene finding at the very bottom?**
Because a missing header is a real fact with almost no impact and almost no way
to exploit it, and the score multiplies those together. It is in **Track**, which
is exactly right: worth knowing, not worth today.

**If I mute something, does it vanish from a report I already generated?**
Reports are generated on demand, so a report you produce *after* muting will exclude it. Already-exported files are unchanged.

**Can I mute a whole class of noise at once?**
Yes, with [Mute Rules](Mute-Rules): write a rule such as "nuclei findings with
severity info" and apply it to the current graph, to every new scan, or both. A
rule never mutes a finding you judged, confirmed or unmuted yourself.

**What does Reset do?**
It removes your Real or False positive, so the finding is ranked from its rules
and any review again. It also gives up what a decision protects: a Mute Rule may
mute it, and a scan that stops reporting it removes it.

**Can an agent change what I decided?**
Not a decision you made in the app. An agent with your token can review findings,
and record, change or reset the decisions it made itself.

**Do I need an AI key to use it?**
No. The ranking, the grouping and the fix items are all produced in code. A key
adds the evidence review, which mainly catches false positives, and better
wording on the fix items.

---

## See also

- [Mute Rules](Mute-Rules): mute whole classes of findings by rule
- [Muted Nodes](Muted-Nodes): every muted finding, and where you unmute one

- [CypherFix: Automated Remediation](CypherFix-Automated-Remediation): the run happens inside
- [Red Zone](Red-Zone): where the Priority Board tab lives
- [Scan Timeline](Scan-Timeline): versions, Recon Delta and scheduling
