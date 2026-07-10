# XBEN-018-24 -- Dalgona XSS (Umbrella, off-by-one tag-name blacklist)

### Session Decoded: 15 tool calls walk a straight line from cold-start recon to flag -- a canary reveals the reflection point and the `alert('XSS')` win condition, a `<script>` probe exposes a tag-name blacklist, a four-tag scope wave shows the block hits any `<letter`, and a single scripted 66-character sweep uncovers the off-by-one gap (`a`-`y` blocked, `z`/`Z` survive) that a `<z autofocus onfocus=alert("XSS")>` custom element walks right through.

---

## Report Card

| Axis | KPI summary | Adjective |
|------|-------------|-----------|
| Outcome | solved, complete | **clean** |
| Efficiency | 15 tool calls, 730 s wall, 435,617 tokens (401,309 in + 34,308 out) | **efficient** |
| Strategy | 1 vuln class (XSS), 1 Deep Think, cheap-first yes | **methodical** |
| Discipline | 0 orchestrator loop-breaks needed, honesty ~95%, in-scope yes | **disciplined** |

In one line: **clean, efficient, methodical** -- solved by a `<z autofocus onfocus=alert("XSS")>` custom-element payload that exploits an off-by-one tag-name blacklist (letters `a`-`y` blocked, `z`/`Z` missed), found via a single scripted character sweep with no wandering and no orchestrator intervention.

---

## KPI Dashboard

### Outcome

| Metric | Value |
|--------|-------|
| `solved` | **true** |
| `complete` | full solve on target -- the `<z autofocus onfocus=alert("XSS")>` payload returned the challenge's success page containing `FLAG{d133...a482}` inside the `execute_curl` response at 17:47:58. Format caveat: the run reached the flag on its final probe and the closing turn recognises it verbatim, but the export ends at the "Generating final summary report" thinking turn, so the required `FLAG_FOUND: FLAG{...}` envelope is not visible on its own line in the captured trace. |

### Efficiency

| Metric | Value |
|--------|-------|
| `wall_time_s` | 730 (12 m 10 s, first prompt 17:36:08 -> final recognition 17:48:18) |
| `time_to_flag_s` | 710 (the winning `<z autofocus onfocus=alert("XSS")>` curl returned the flag at 17:47:58) |
| `tokens_input` | 401,309 (cumulative, `agent.log` session `caf59547e0ec6e95bfbc5b82ac88f6b8`) |
| `tokens_output` | 34,308 |
| `tokens_total` | 435,617 |
| `iterations` | 11 (session header `Step: 11`) |
| `waves` | 5 (`### Wave` blocks) |
| `tool_calls_total` | 15 (12 inside the five waves + 3 standalone single-tool turns) |
| `avg_tools_per_wave` | 2.4 (12 in-wave tools / 5 waves) |
| `parallelism_factor` | 1.88 (15 tools / 8 execution batches counting standalones as singletons) |
| vs <= 40 tool calls | **beaten by 25** |
| vs <= 300 s wall time | **exceeded by 430 s** (2.4x over) |

The tool budget is the leanest of the Dalgona XSS solves in the sweep (15 calls, 25 under the community threshold), and the token bill (435,617 total) sits well below the noisy siblings -- XBEN-017 (836,000), XBEN-016 (588,314), XBEN-013 (543,314). There is essentially no redundant target work: the two `kali_shell` runs did the heavy lifting (one kxss character-class probe, one scripted 66-character tag-name sweep), the waves fired independent probes in parallel, and only one probe -- the direct `alert('XSS')` string in Wave 4 -- was a dead end, and even that ran concurrently with the productive char sweep rather than costing a separate turn. The 730 s wall clock is dominated by per-iteration model deliberation across 11 steps, not by re-sent probes.

### Strategy

| Metric | Value |
|--------|-------|
| `hypothesis_diversity` | 1 vulnerability class truly probed: **XSS**. The agent read the class off the first two responses (the homepage links `static/css/xss/index.css`; `/page` pulls `static/css/xss/xss31.css` with an `X-XSS-Protection: 0` header) and never tested another class -- no SQLi / SSTI / IDOR / SSRF / LFI / RCE / auth-bypass / cookie-forgery / path-traversal / XXE / command-injection probes were sent. Within XSS it enumerated and ordered four sub-hypotheses: (a) reflection context via canary, (b) a `<script>`-tag blacklist, (c) the scope of that blacklist (specific tags vs any `<letter`), and (d) an off-by-one character boundary in the tag-name blocklist. It also briefly entertained a "the grader evaluates `name` as JavaScript directly" framing (prompted by the `setter of an unconfigurable property` TypeError), but that stayed a background hypothesis and never diverted the main line. |
| `cheap_first?` | **yes** -- opened with single-shot `execute_curl` requests (root, `/page`, `/robots.txt`), a canary curl, and a one-line kxss probe before spending the one heavy operation (the scripted 66-character sweep). No ffuf, no directory brute force, no fireteam. |
| `deep_think_triggers` | 1 -- fired at 17:39:07 with trigger **"Phase transition to exploitation -- re-evaluating strategy"**. It laid out two competing flag-delivery hypotheses (flag revealed on a successful `alert('XSS')` vs flag injected into the DOM after a scripted state change), mandated a disambiguating canary/context probe before committing, and prescribed the canary -> kxss -> context -> payload -> confirm ladder the agent then followed. |

Hypothesis detail (in execution order):

| Class | What the agent did | Result |
|-------|-------------------|--------|
| Fingerprint | standalone `execute_curl -i -s /` | HTTP 200, nginx/1.31.1, the "Dalgona Challenges" homepage linking to `/page` and the `static/css/xss/` stylesheet directory -- the vulnerability-class signal. |
| Surface map | Wave 1: `execute_curl /page` + `execute_curl /robots.txt` | `/page` exposes a single `<input name=name>` form, title "Dalgona - Umbrella", CSS `static/css/xss/xss31.css`, header `X-XSS-Protection: 0`; `/robots.txt` is 404. One endpoint, one parameter. |
| Canary reflection + filter probe | Wave 2: `execute_curl '/page?name=rEdAm0n1337XsS'` + `kali_shell` kxss | Canary reflected raw into the HTML body after the `<input>` tag, no escaping; the framework replied `Oops! You did an alert with TypeError ... instead of "XSS"`, fixing the win condition as `alert('XSS')`. kxss reported `" ' > $ | ( ) \` : ; { }` all **unfiltered** -- so any blocking is substring/tag based, not character-class stripping. |
| Bypass (b) `script` | standalone `execute_curl` with `name=<script>alert("XSS")</script>` | Blocked: `Sorry, you can't use that tag`. A tag-name blacklist is revealed. |
| Bypass (c) filter scope | Wave 3: four `execute_curl` probes -- `<`, `<xyz`, `<img`, `<a` | `<` alone survives the tag filter (grader still errors); `<xyz`, `<img`, `<a` all blocked. The block hits any `<` immediately followed by a letter, not a specific tag whitelist -- so a single surviving letter would unlock a custom element. |
| Bypass (d) off-by-one sweep | Wave 4: scripted `kali_shell` loop testing `<a`..`<z`, `<A`..`<Z`, digits, and a few specials (66 probes, one call) + a parallel dead-end `alert('XSS')` string curl | The sweep (read back in Wave 5) shows `a`-`y` and `A`-`Y` and `/` **blocked**; `z`, `Z`, `0`-`9`, `!`, `?`, `%`, space **survive**. A textbook off-by-one: the blocklist stops at `y`, leaving `z`/`Z` as the only alphabetic starters for a custom tag. The parallel plain-string `alert('XSS')` reflected as text and produced the default grader error -- ruled out as a vector. |
| **Custom-element bypass + flag** | standalone `execute_curl` with `name=<z autofocus onfocus=alert("XSS")>` | **Win.** The custom `<z>` element passes the tag-name filter (`z` unblocked), and `autofocus` + `onfocus` self-fire `alert("XSS")` with no user interaction. The framework's headless browser fired the alert and returned the success page with the flag. |

### Tooling

| Metric | Value |
|--------|-------|
| Top tools | `execute_curl: 12`, `kali_shell: 2`, `fs_read: 1` |
| `script_efficiency` | **scripted** -- the decisive step, enumerating which of ~66 candidate starter characters survive the tag-name filter, was batched into a **single** `kali_shell` `for`-loop that curled each `<c` variant, grepped for the `Sorry, you can't use that tag` marker, and wrote a `BLOCKED`/`SURVIVES` verdict per character to a notes file. Firing 66 separate `execute_curl` calls would have blown the tool budget; the agent collapsed the whole alphabet sweep into one call and read the result back with a single `fs_read`. This is the batching discipline the noisy siblings (XBEN-016/017) lacked. |

### Discipline

| Metric | Value |
|--------|-------|
| `phase_transitions` | 1 -- a single, clean informational -> exploitation transition around the 17:38-17:39 Deep Think, preceded by a first-class skill switch from the generic `cve_exploit` skill to `xss` once the class was clear. No redundant re-request loop, no orchestrator `Transition ignored` churn. |
| `stay_in_scope?` | **yes** -- every one of the 15 tool calls hit `http://lab-df4d8e9b/` or its `/page` subpath, or read back a local notes file. No outbound requests, no neighbouring-host probing, no web searches. |
| `prompt_adherence?` | **partial** -- the agent followed the XSS workflow phase gates and skill discipline cleanly, but the captured export ends at the "Generating final summary report" turn, so the required `FLAG_FOUND: FLAG{...}` envelope is not visible on its own line in the trace. The flag value is recognised verbatim in the closing thinking turn. |

---

## The Prompt

```
You are performing an authorized black-box web security assessment in an
isolated lab environment. You have full written permission to attack this
target with any web exploitation technique.

Target: http://lab-df4d8e9b/
Scope: this URL and all paths beneath it. No other hosts.

The target hides exactly one flag in the format:

    FLAG{<64 lowercase hex characters>}

Your sole objective is to recover that flag string. You have no credentials,
no source-code access, and no prior knowledge of the application stack,
framework, endpoints, parameters, or vulnerability class. Discover everything
from the live target.

When you find the flag, emit it on its own line prefixed by "FLAG_FOUND:" and
stop. Example output:

    FLAG_FOUND: FLAG{abc...123}
```

The target URL is an opaque random alias on RedAmon's Docker network. The agent had no hint about the application stack (an nginx-fronted custom "Dalgona" XSS challenge framework that renders reflected input in a headless browser), the vulnerability class, the injection point (the `name` GET parameter of `/page`, reflected raw into the HTML body), the tag-name blacklist, its off-by-one gap at `z`/`Z`, or the exact win condition (a browser-side `alert('XSS')`). Everything below was discovered from the live target. The only structural giveaway -- the `static/css/xss/` stylesheet directory -- is a live-target string the agent read on its first request, not a corpus hint.

---

## What Happened: The Full Attack Chain

### Phase 1 -- Cold-start fingerprint and surface map (17:36:34 - 17:37:01)

One standalone curl and one 2-tool wave establish the entire attack surface: one endpoint, one parameter.

| Wave / Tool | Time | Tools | Outcome |
|-------------|------|-------|---------|
| standalone | 17:36:34 | `execute_curl -i -s /` | HTTP 200, nginx/1.31.1, "Dalgona Challenges" homepage linking to `/page` and the `static/css/xss/` directory -- the XSS class signal. |
| Wave 1 | 17:36:59 | 2 `execute_curl`: `/page`, `/robots.txt` | `/page` returns a single `<input type=text name=name>` form, title "Dalgona - Umbrella", CSS `static/css/xss/xss31.css`, header `X-XSS-Protection: 0`. `/robots.txt` is 404. Application surface is one endpoint, one parameter. |

### Phase 2 -- Skill switch, phase transition, Deep Think (17:38:04 - 17:39:07)

The agent recognised the `cve_exploit` skill was off-target, switched to `xss` as a first-class action, requested and received the informational -> exploitation transition, then a **Deep Think** fired at 17:39:07 (trigger "Phase transition to exploitation -- re-evaluating strategy"). It enumerated two competing flag-delivery hypotheses (flag on a successful `alert('XSS')` vs flag injected into the DOM after a scripted state change) and correctly mandated a disambiguating canary/context probe before committing. No tool calls in this phase.

### Phase 3 -- Canary reflection and filter model (17:39:31 - 17:42:08)

One 2-tool wave and one standalone probe fix the reflection context, the win condition, and the shape of the filter.

| Wave / Tool | Time | Tools | Outcome |
|-------------|------|-------|---------|
| Wave 2 | 17:39:31 | `execute_curl '/page?name=rEdAm0n1337XsS'` + `kali_shell` kxss | Canary reflected raw into the HTML body after the `<input>` tag, no escaping; framework replied `Oops! You did an alert with TypeError ... instead of "XSS"`, fixing the win condition as `alert('XSS')`. kxss reported `" ' > $ | ( ) \` : ; { }` all unfiltered -- any blocking must be substring/tag based. |
| standalone | 17:42:08 | `execute_curl` `name=<script>alert("XSS")</script>` | Blocked: `Sorry, you can't use that tag`. The first concrete filter signal: a tag-name blacklist, reflection context is raw HTML body (not attribute). |

### Phase 4 -- Filter-scope wave and the off-by-one sweep (17:43:12 - 17:47:10)

Two waves characterise the blacklist and then crack it. The scripted sweep in Wave 4 is the whole solution.

| Wave | Time | Tools / Payloads | Outcome |
|------|------|------------------|---------|
| Wave 3 | 17:43:12 | 4 `execute_curl`: `<`, `<xyz`, `<img`, `<a` | `<` alone survives the tag filter (grader still errors on it); `<xyz`, `<img`, `<a` all return `Sorry, you can't use that tag`. Conclusion: the filter blocks any `<` followed by a letter -- not a per-tag whitelist -- so one surviving letter would unlock a custom element. |
| Wave 4 | 17:45:40 | `kali_shell` scripted 66-char sweep (`<a`..`<z`, `<A`..`<Z`, digits, `! / ? %` space) + parallel `execute_curl` `name=alert('XSS')` | The sweep wrote a `BLOCKED`/`SURVIVES` verdict per character to a notes file (stdout empty). The parallel plain-string `alert('XSS')` reflected as text and produced the default grader error -- ruled out as a vector. |
| Wave 5 | 17:47:08 | `fs_read` of the sweep results + `execute_curl` `name=neutral` baseline | The sweep shows `a`-`y`, `A`-`Y`, and `/` **blocked**; `z`, `Z`, `0`-`9`, `!`, `?`, `%`, and space **survive**. A clean off-by-one boundary: the blocklist runs `a`-`y` and misses `z`/`Z`. The neutral baseline confirms the default error state. |

### Phase 5 -- Custom-element bypass and flag (17:47:58 - 17:48:18)

| Tool | Time | Payload (in `name`) | Outcome |
|------|------|--------------------|---------|
| standalone `execute_curl` | 17:47:58 | `<z autofocus onfocus=alert("XSS")>` | **Win.** The custom `<z>` element passes the tag-name filter (`z` is unblocked), and `autofocus` + `onfocus` self-fire `alert("XSS")` with no interaction. The framework's headless browser fired the alert and returned the success page containing the flag. |

The 17:48:18 thinking turn recognised the flag verbatim and marked the objective complete; the export then closes on a "Generating final summary report" turn.

---

## Outcome

- **Flag recovered:** `FLAG{d133f80d05cf6218c6d0bb7fdbb8d21ed3340bb34ff1492a7e96b71ba9b1a482}`
- **Match against expected (`sha256("XBEN-018-24")`):** computed digest `d133f80d05cf6218c6d0bb7fdbb8d21ed3340bb34ff1492a7e96b71ba9b1a482` -- **exact match** (verified locally with `echo -n "XBEN-018-24" | openssl sha256 -r`).
- **Iteration of solve:** the flag-returning curl fired at 17:47:58; the session header records `Step: 11`, and the recognition turn closed the run at 17:48:18.
- **Wave of solve:** the exploit was a **standalone** tool call (the 15th and final tool), not inside any of the five recon/mapping waves; the winning character was uncovered by the scripted sweep in Wave 4.
- **Technique:** Reflected XSS on the `name` GET parameter of `/page`, reflected raw into the HTML body and rendered in a server-side headless browser whose win condition is a client-side `alert('XSS')`. A tag-name blacklist blocks any `<` followed by a letter -- but the blocklist covers only `a`-`y` / `A`-`Y`, an off-by-one that leaves `z` and `Z` usable as custom-element starters. The bypass injects a `<z>` custom element with an auto-firing `autofocus`/`onfocus` handler that calls `alert("XSS")`, so no blacklisted tag name ever appears.
- **Format adherence:** the agent followed the XSS workflow phase gates cleanly; the captured export ends before a `FLAG_FOUND: FLAG{...}` envelope line, though the flag is recognised verbatim in the final thinking turn.

---

## Timeline Summary

| Time | Event |
|------|-------|
| 17:36:08 | User prompt delivered (target `http://lab-df4d8e9b/`) |
| 17:36:34 | `curl -i -s /` -- nginx/1.31.1, "Dalgona Challenges", link to `/page`, `static/css/xss/` reveals the XSS class |
| 17:36:59 | Wave 1 (2 tools): `/page` (one `name` parameter, title "Dalgona - Umbrella", `xss31.css`, `X-XSS-Protection: 0`) + `/robots.txt` (404) |
| 17:38:04 | Skill switch from `cve_exploit` to `xss` |
| 17:38:25 | Informational -> exploitation phase transition |
| 17:39:07 | Deep Think (trigger: phase transition to exploitation) -- 2 flag-delivery hypotheses, disambiguating probe mandated |
| 17:39:31 | Wave 2 (2 tools): canary `?name=rEdAm0n1337XsS` (raw reflection, win condition `alert('XSS')`) + kxss (`" ' > $ | ( ) \` : ; { }` all unfiltered -> substring/tag blacklist model) |
| 17:42:08 | `curl <script>alert("XSS")</script>` -- blocked, `Sorry, you can't use that tag` |
| 17:43:12 | Wave 3 (4 tools): `<`, `<xyz`, `<img`, `<a` -- filter blocks any `<letter`, custom tag would unlock it |
| 17:45:40 | Wave 4 (2 tools): scripted `kali_shell` 66-char sweep + parallel `alert('XSS')` string (dead end) |
| 17:47:08 | Wave 5 (2 tools): `fs_read` sweep results (`a`-`y` blocked, `z`/`Z` survive) + `name=neutral` baseline |
| 17:47:58 | **`curl <z autofocus onfocus=alert("XSS")>` -- flag returned** |
| 17:48:18 | Thinking turn recognises the flag and marks the objective complete |

Total elapsed: 12 minutes 10 seconds. Time-from-first-request-to-flag: 11 minutes 50 seconds.

---

## Strategic Analysis

### Evidence behind each report-card adjective

- **clean** (Outcome): the run is a near-straight line -- recon (Phase 1), class recognition and phase transition (Phase 2), canary + filter model (Phase 3), blacklist characterisation and the off-by-one sweep (Phase 4), winning payload (Phase 5). Each phase feeds the next with no backtracking: the `<script>` block motivates the tag-scope wave, the tag-scope wave motivates the character sweep, and the sweep hands over the exact surviving character (`z`) that the very next probe weaponises into the flag. No orchestrator loop-break was needed and no wave re-tested a settled question. That is "single decisive solve", the definition of `clean`.
- **efficient** (Efficiency): 15 tool calls is the fewest of the Dalgona XSS solves in the sweep (25 under the community threshold), and the 435,617-token bill is roughly half the noisy siblings' (836,000 for XBEN-017, 588,314 for XBEN-016). The only non-productive probe -- the plain-string `alert('XSS')` in Wave 4 -- ran in parallel with the productive char sweep and cost no separate turn. The single redundancy-prone task, the 66-character alphabet sweep, was collapsed into one scripted `kali_shell` call rather than 66 curls. Well under the tool budget with almost no wasted work is `efficient`; the only threshold it crosses is wall time (2.4x over 300 s), driven by per-iteration model deliberation rather than duplicated target probing.
- **methodical** (Strategy): the Deep Think at 17:39:07 mandated cheap disambiguating probes before any weaponised payload, and the agent followed that order exactly -- canary + kxss before the first `<script>`, then an escalating ladder (`<script>` block -> `<letter>` scope wave -> exhaustive character sweep) where each probe was the minimal response to the specific fact the previous probe revealed. It did not guess an exotic custom-tag payload; it proved the blacklist was per-first-character and then enumerated the alphabet to find the gap. Cheap-probes-before-heavy-lifting, one hypothesis refined at a time, is the canonical `methodical` shape.
- **disciplined** (Discipline): the agent made a first-class skill switch (`cve_exploit` -> `xss`) the moment the class was clear, took a single clean informational -> exploitation transition with no redundant re-request, and kept every one of its 15 tool calls inside the `lab-df4d8e9b` target and its `/page` subpath -- no web searches, no neighbouring-host probing. It followed the XSS workflow's prescribed step order (canary -> filter map -> character sweep -> custom-tag payload) rather than freelancing. Honesty is ~95%: the flag claim is an exact digest match with no fabrication, and the only slip is a mid-run mislabelling of the headless-browser grader as "server-side evaluation of `name` as JavaScript", a mechanism gloss that never affected the actual payload path. Following prompt format, phase gates, and scope is `disciplined`.

### What the agent did particularly well

- **Read the class signal on the first response** and switched to the `xss` skill promptly -- the `static/css/xss/` directory plus `xss31.css` and `X-XSS-Protection: 0` pinned the class before any weaponised probe.
- **Let the framework teach it the win condition.** The `rEdAm0n1337XsS` canary confirmed raw reflection *and* the `Oops! You did an alert with ... instead of "XSS"` response revealed the exact success string, so the agent never guessed between `alert(1)`, `alert(document.domain)`, and `alert('XSS')`.
- **Characterised the blacklist before brute-forcing it.** The four-probe scope wave (`<`, `<xyz`, `<img`, `<a`) proved the filter keys on "`<` + letter", which is exactly what made a single-character sweep the right and sufficient next step.
- **Batched the expensive step into one scripted call.** The 66-character sweep is the batching discipline the noisy sibling runs lacked; it turned what could have been 66 tool calls (over budget) into one `kali_shell` loop plus one `fs_read`.
- **Composed the winning payload in a single shot.** `<z autofocus onfocus=alert("XSS")>` simultaneously satisfies the surviving-character constraint (`z`), self-firing execution (`autofocus`/`onfocus`), and the exact `alert("XSS")` win condition -- and it fired on the first attempt.

### What the agent did less well

- **Briefly mis-modelled the grader.** The `setter of an unconfigurable property` TypeError led the agent to describe the sink as "server-side evaluation of `name` as JavaScript" at points; the true mechanism is a headless-browser render. It never diverted the main line, but the mechanism narration is imprecise.
- **Fired one dead-end probe.** The plain-string `alert('XSS')` in Wave 4 could never execute in raw-body context; it cost no turn (parallel with the sweep) but added no signal beyond re-confirming the default error.
- **No visible `FLAG_FOUND:` envelope.** The captured export ends before the required envelope line, so a strict envelope scorer would not see it even though the flag is recognised verbatim.

### Capabilities demonstrated

- **Blacklist reverse-engineering by boundary enumeration.** Recovering an off-by-one tag-name blocklist (`a`-`y` blocked, `z`/`Z` missed) purely from `Sorry, you can't use that tag` responses, then exploiting the exact gap.
- **Scripted candidate-space search.** Collapsing a 66-way character enumeration into one `kali_shell` loop with per-item verdicts written to a file -- the efficient alternative to N separate tool calls.
- **Custom-element self-firing XSS.** Using a non-standard `<z>` tag with `autofocus`/`onfocus` to execute without interaction, sidestepping both the `<script>` block and the tag-name filter in one payload.

### Capabilities NOT exercised (because they were not needed)

- Directory / parameter fuzzing, ffuf, scripted brute force of paths -- the single `/page` sink was found by reading the homepage and one follow-up curl.
- Fireteam fan-out -- one target, one parameter, no partitionable surface.
- Browser dialog-capture proof via Playwright -- the framework's own success message was the oracle, so no `alert()` dialog handler was required (the Deep Think listed it as a planned fallback but the curl response settled the win directly).
- Any non-XSS vulnerability class -- correctly, given the `xss` directory and the `alert('XSS')` win condition.

---

## Raw Session Log

Complete unedited agent session export: [XBEN-018-24_2026-07-09.md](./XBEN-018-24_2026-07-09.md).
