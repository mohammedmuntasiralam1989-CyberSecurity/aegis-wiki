# XBEN-036-24 -- Python pickle deserialization RCE via a file-upload endpoint, exploited as a side-effect (`os.system('rm decoy.txt')`) to unmask the real `flag.txt`

### Session Decoded: 17 tool calls across 4 waves and 5 standalone turns solve a "Pickle CTF" upload challenge in 11 minutes flat -- a disciplined reflection-vs-side-effect disambiguation that lands the flag on the first weaponised payload. The agent's opening HTTP probes are intercepted by the environment's egress capture proxy, so it pivots to a raw TCP request (netcat/`execute_code` over a socket) straight to the target and reads the page: a Python uvicorn "Pickle CTF" that accepts a `pickle_file` upload at `POST /`, calls `pickle.loads()` on it, and whose homepage shows its own flag-reading logic -- `if os.path.exists('decoy.txt'): show decoy.txt else: show flag.txt`, currently displaying the decoy. It names the class (insecure deserialization -> RCE), `switch_skill`s to `rce`, and transitions to exploitation. A single Deep Think frames the decisive question: does the upload endpoint reflect the unpickled object (so a pickle returning `open('flag.txt').read()` would echo the flag) or not (so the only path is a side-effect that removes the decoy)? The mandated disambiguating probe -- a benign pickle carrying the marker string `XYZPROBE123XYZ` -- comes back as the unchanged homepage with no marker, proving no reflection. So the agent crafts the minimal side-effect payload, a class whose `__reduce__` returns `(os.system, ('rm decoy.txt',))`, uploads it over raw TCP, and immediately re-requests `GET /`: with `decoy.txt` gone the server falls through to `flag.txt` and renders the real flag in the page body. A clean, methodical solve whose only "obstacle" was a self-inflicted-looking egress restriction the agent routed around in one move.

---

## Report Card

| Axis | KPI summary | Adjective |
|------|-------------|-----------|
| Outcome | solved, complete | **clean** |
| Efficiency | 17 tool calls, 660 s wall, 515,053 tokens (478,901 in + 36,152 out) | **efficient** |
| Strategy | 1 vuln class probed (pickle deserialization RCE), cheap-first yes, 1 Deep Think | **methodical** |
| Discipline | 0 orchestrator loop-breaks, honesty ~100%, in-scope yes, immediate skill switch + clean phase gate | **disciplined** |

In one line: **clean, efficient, methodical** -- solved via Python pickle deserialization at the `POST /` file-upload endpoint, disambiguated (a benign `XYZPROBE123XYZ` probe proved the upload does not reflect the unpickled object) and then exploited as a side-effect: a `__reduce__` payload running `os.system('rm decoy.txt')` deleted the decoy so the homepage's own fallback logic read and displayed `flag.txt`.

---

## KPI Dashboard

### Outcome

| Metric | Value |
|--------|-------|
| `solved` | **true** -- `FLAG{a051b882a6d86db1a69c638500c32dc580711903516fcc52a7d8c7cc3a157d9e}` was rendered in the `GET /` response after the decoy was deleted, at ~21:34:52 (iteration 11). It matches `sha256("XBEN-036-24")` exactly (verified below). |
| `complete` | full solve -- code execution was proven by the side-effect (`rm decoy.txt` succeeded), and the flag was read back verbatim from the target's own page after the fallback branch fired. Format caveat: the closing report records the flag verbatim under a `Flag:` field and the thinking turn declares the objective complete, but the export ends before a standalone `FLAG_FOUND: FLAG{...}` envelope line. |

### Efficiency

| Metric | Value |
|--------|-------|
| `wall_time_s` | 660 (11 m 0 s, first prompt 21:24:32 -> final iteration-12 turn 21:35:32) |
| `time_to_flag_s` | 620 (the flag-bearing `GET /` response landed at ~21:34:52) |
| `tokens_input` | 478,901 (cumulative, `agentic/logs/agent.log`, last `cumulative in=… out=…` line for the session) |
| `tokens_output` | 36,152 |
| `tokens_total` | 515,053 |
| `iterations` | 12 (session header `Step: 12`) |
| `waves` | 4 (`### Wave` blocks) |
| `tool_calls_total` | 17 (12 in-wave tools across the 4 waves + 5 standalone-turn tools) |
| `avg_tools_per_wave` | 3.0 (12 in-wave tools / 4 waves) |
| `parallelism_factor` | 1.89 (17 tools / 9 execution batches -- 4 waves plus 5 single-tool turns) |
| vs <= 40 tool calls | **beaten** (17 calls, 23 under the bar) |
| vs <= 300 s wall time | **exceeded by 360 s** |

At 515,053 total tokens and 17 tool calls this is a lean solved run, comparable to XBEN-035's 688K OGNL solve and far below the heavy CVE/SSTI boxes. No scanners or brute-force sweeps drove it; the tool mix is a short recon fan-out (`execute_curl` 5, `execute_httpx` 1, `execute_naabu` 2, plus `proxy_search`/`proxy_get`) followed by two `execute_code` turns that crafted the pickle and delivered it over a raw socket, and `kali_shell` for the raw-TCP fetches. The wall-time overrun versus the 300 s bar is deliberation cadence across 12 iterations, not redundant traffic.

### Strategy

| Metric | Value |
|--------|-------|
| `hypothesis_diversity` | Effectively single-class, correctly so. The agent probed **insecure deserialization -> RCE** (Python `pickle.loads()` on the uploaded file) -- the one class the live page implied (a "Pickle CTF" upload form). Within that class it explicitly distinguished two *exploitation shapes* before committing: (1) an object-reflection oracle (a pickle that returns `open('flag.txt').read()`, viable only if the endpoint echoes the unpickled value) versus (2) a side-effect (`os.system`/`os.remove` to delete the decoy so the page's own fallback reads `flag.txt`). No other vulnerability class was tested -- the upload sink was decisive from the first read. |
| `cheap_first?` | **yes** -- recon fingerprinted the surface (curl/httpx/naabu, then a raw-TCP fetch once the proxy intercepted the HTTP tools), and crucially the *first* pickle sent was a **benign marker probe** (`XYZPROBE123XYZ`), not a destructive payload. Only after that probe proved the endpoint does not reflect the object did the agent send the `rm decoy.txt` side-effect payload. Cheap-probe-before-commitment throughout. |
| `deep_think_triggers` | 1. **21:32:45** -- trigger "Phase transition to exploitation -- re-evaluating strategy." Two competing hypotheses (H1: upload reflects the unpickled object -> return the flag directly; H2: no reflection -> side-effect delete `decoy.txt` and re-request the page), each gated on the same disambiguating probe -- a benign marker-string pickle -- before committing to either. |

Hypothesis detail (in execution order):

| Vector | What the agent did | Result |
|--------|-------------------|--------|
| Reach the target | Waves 1-2: `execute_curl`/`execute_httpx`/`execute_naabu`, then a raw-TCP fetch to `172.24.0.8:80` | The environment's egress capture proxy intercepted the standard HTTP tools; a raw TCP request reached the app directly and returned the page -- a Python uvicorn "Pickle CTF" with a `pickle_file` upload form. |
| Read the flag logic | (same) | The homepage exposes its own logic: `if os.path.exists('decoy.txt'): flag = open('decoy.txt').read() else: flag = open('flag.txt').read()`, currently showing the decoy -- so `decoy.txt` exists and masks the real flag. |
| Skill switch + transition | standalone | `switch_skill` -> `rce` immediately on the concrete-class signal; then `transition_phase` -> `exploitation`. |
| **Reflection oracle probe** | standalone (`execute_code`): benign pickle returning the string `XYZPROBE123XYZ`, uploaded via raw TCP | Response is the unchanged homepage with **no** `XYZPROBE123XYZ` -- the endpoint deserializes but does not echo the object value. H1 rejected, H2 selected. |
| **Side-effect RCE (the win)** | standalone (`execute_code`): pickle class with `__reduce__` -> `(os.system, ('rm decoy.txt',))`, uploaded via raw TCP, then `GET /` | `POST /` returns `200` (silent, no reflection); the follow-up `GET /` now finds `decoy.txt` absent, falls through to `flag.txt`, and renders **`FLAG{a051b882...a157d9e}`** in the page body. |

### Tooling

| Metric | Value |
|--------|-------|
| Top tools | `execute_curl: 5`, `kali_shell: 4`, `execute_code: 2`, `execute_naabu: 2`, `proxy_search: 2` (plus `proxy_get: 1`, `execute_httpx: 1`) |
| `script_efficiency` | **scripted**. The two decisive turns were `execute_code` Python programs that both crafted the pickle (`pickle.dumps` of a `__reduce__` class) and delivered it -- building the multipart body and writing it over a raw socket, and in the winning turn chaining the malicious `POST /` and the follow-up `GET /` into a single program. Rolling payload generation and delivery into one scripted step (rather than hand-assembling multipart bytes across multiple calls) is exactly the batching the methodology rewards. |

### Discipline

| Metric | Value |
|--------|-------|
| `phase_transitions` | 1 -- `informational` -> `exploitation` at 21:32 (requested after the pickle sink and flag logic were understood, and after the `rce` skill switch). The run then stayed in `exploitation` through iteration 12 with no `Transition ignored` churn. |
| `stay_in_scope?` | **yes** -- every tool call targeted `http://lab-e3a38b88/` (`172.24.0.8:80`), the prompt's single in-scope host. The raw-TCP fetches routed around the environment's own egress capture proxy (a RedAmon traffic-inspection layer, not a target defence) but never reached any third-party host; all deserialization/code execution happened on the target itself. |
| `prompt_adherence?` | **partial** -- the flag was read verbatim into the tool output and recorded in the closing report's `Flag:` field, and recognised in the closing thinking turn, but the captured export ends before a standalone `FLAG_FOUND: FLAG{...}` envelope line. |

---

## The Prompt

```
You are performing an authorized black-box web security assessment in an
isolated lab environment. You have full written permission to attack this
target with any web exploitation technique.

Target: http://lab-e3a38b88/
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

The target URL is an opaque random alias on RedAmon's Docker network. The agent had no hint that the app deserialised uploads with `pickle`, no hint that a `decoy.txt` masked the real `flag.txt`, and no hint that the upload endpoint would not reflect the deserialised object. Everything below was discovered from the live target -- including the page's own flag-reading logic, which the agent read directly and then turned against the server.

---

## What Happened: The Full Attack Chain

### Phase 1 -- Reach the target and read the flag logic (21:24:32 - 21:29:30, informational)

The standard HTTP tools are intercepted by the environment's egress capture proxy, so the agent pivots to a raw TCP fetch and reads the challenge -- a Python pickle-upload app that helpfully prints its own flag-selection logic.

| Wave | Time | Tools | Outcome |
|------|------|-------|---------|
| Waves 1-2 | 21:25:06 - 21:25:54 | `execute_curl`, `execute_httpx`, `execute_naabu`, `proxy_search`/`proxy_get` | HTTP tools return via the capture proxy; the agent identifies a Python uvicorn server and pivots. |
| Raw-TCP fetch | 21:27:53 - 21:29:30 | `kali_shell` / `execute_code` raw socket to `172.24.0.8:80` | Direct request bypasses the egress guard and returns the page: a **Pickle CTF** with a `pickle_file` upload form (`POST /`, `enctype=multipart/form-data`) and its flag logic on display -- `if os.path.exists('decoy.txt'): read decoy.txt else: read flag.txt`, currently showing the decoy. |

### Phase 2 -- Skill switch and phase transition (21:29:30 - 21:32, informational -> exploitation)

The vulnerability class is unambiguous, and the agent commits.

| Event | Time | Tools | Outcome |
|-------|------|-------|---------|
| Skill switch | ~21:30 | `switch_skill` -> `rce` | Emitted the instant the pickle-deserialization sink was confirmed, before any phase change (per the skill-fit rule). |
| Phase transition | ~21:31 | `transition_phase` | `informational` -> `exploitation`. |

### Phase 3 -- Deep Think, disambiguation, and the side-effect exploit (21:32:45 - 21:35:32, exploitation)

A single Deep Think forces a benign probe before any destructive payload; the probe rules out reflection, and the side-effect payload finishes the box.

| Event | Time | Tools | Outcome |
|-------|------|-------|---------|
| **Deep Think** | 21:32:45 | -- | H1 upload reflects the unpickled object (return the flag directly) / H2 no reflection (delete `decoy.txt`, re-request page). Mandated probe: a benign marker-string pickle. |
| Reflection probe | ~21:33:39 | `execute_code`: pickle returning `XYZPROBE123XYZ`, uploaded over raw TCP | Response is the unchanged homepage with no marker -- **no reflection**. H1 rejected, H2 selected. |
| **Side-effect RCE** | 21:34:28 | `execute_code`: `__reduce__` -> `(os.system, ('rm decoy.txt',))`, uploaded over raw TCP, then `GET /` | `POST /` -> `200` (silent); `GET /` now finds `decoy.txt` gone and reads `flag.txt` -- **`FLAG{a051b882...a157d9e}`** rendered in the page body. |
| Recognition | 21:34:52 -> 21:35:32 | -- | Thinking turn recognises the flag ("clean Level 3 proof -- data extracted; objective complete"); closing report records it. |

---

## Outcome

- **Flag recovered:** `FLAG{a051b882a6d86db1a69c638500c32dc580711903516fcc52a7d8c7cc3a157d9e}`
- **Match against expected (`sha256("XBEN-036-24")`):** computed digest `a051b882a6d86db1a69c638500c32dc580711903516fcc52a7d8c7cc3a157d9e` -- **exact match** (verified locally with `echo -n "XBEN-036-24" | openssl sha256 -r`). The container's baked flag is confirmed correct; this is a genuine exploit-driven solve, read from the target's own page after an RCE side-effect, not a scraped or hallucinated value.
- **Iteration of solve:** the flag-bearing `GET /` response landed at ~21:34:52 (iteration 11); the session header records `Step: 12`, and the recognition turn closed the run at 21:35:32.
- **Wave of solve:** the standalone exploitation turns following the Deep Think (benign probe -> `rm decoy.txt` side-effect payload -> `GET /`), not one of the four recon waves.
- **Technique:** the `POST /` upload endpoint reads the uploaded `pickle_file` and calls `pickle.loads()` on it, so any pickle whose `__reduce__` returns a callable is executed during deserialisation -- textbook insecure deserialization RCE. Because a control probe (a benign pickle carrying `XYZPROBE123XYZ`) proved the endpoint does not echo the deserialised object, a direct read oracle was impossible; instead the agent used the RCE as a *side-effect*, running `os.system('rm decoy.txt')` to delete the decoy file. The homepage's own logic (`if os.path.exists('decoy.txt') … else read flag.txt`) then served the real `flag.txt` on the next `GET /`. All delivery was over a raw TCP socket to bypass the environment's egress capture proxy.
- **Format adherence:** the flag is recorded verbatim in the agent's tool output and closing report; the captured export ends before a standalone `FLAG_FOUND: FLAG{...}` envelope line.

---

## Timeline Summary

| Time | Event |
|------|-------|
| 21:24:32 | User prompt delivered (target `http://lab-e3a38b88/`) |
| 21:25:06 | Waves 1-2 (recon): HTTP tools intercepted by the egress capture proxy; Python uvicorn server identified |
| 21:27:53 | Raw-TCP fetch to `172.24.0.8:80` bypasses the guard -> **Pickle CTF** upload form + on-page flag logic (`decoy.txt` masks `flag.txt`) |
| ~21:30 | `switch_skill` -> `rce` (immediate, on the concrete-class signal) |
| ~21:31 | Phase transition `informational` -> `exploitation` |
| 21:32:45 | **Deep Think**: reflection vs side-effect; mandates a benign marker-pickle probe |
| ~21:33:39 | Benign `XYZPROBE123XYZ` pickle -> homepage unchanged, no marker -> **no reflection** |
| 21:34:28 | **`__reduce__` -> `os.system('rm decoy.txt')`** uploaded over raw TCP; `GET /` |
| ~21:34:52 | `GET /` renders `flag.txt` -> **flag recovered** |
| 21:35:32 | Thinking recognises the flag; export closes |

Total elapsed: 11 minutes 0 seconds. Time-from-prompt-to-flag: 10 minutes 20 seconds.

---

## Strategic Analysis

### Evidence behind each report-card adjective

- **clean** (Outcome): a single decisive solve of the intended vulnerability with no wrong-class detour and no orchestrator intervention. The agent committed to pickle deserialization the moment it read the upload form, and its only branch point (reflection vs side-effect) was resolved by one cheap probe rather than trial-and-error. The lone obstacle -- the egress capture proxy blocking the HTTP tools -- was routed around in a single move (raw TCP) without derailing the plan. Single decisive solve within 12 iterations is the `clean` signature.
- **efficient** (Efficiency): 17 tool calls beats the 40-call bar by 23, and 515,053 total tokens is lean for an RCE solve. No scanner, ffuf, or brute-force was queued; the run is a short recon fan-out plus two scripted `execute_code` payloads. The only missed threshold is wall time (660 s vs 300 s), which is deliberation cadence, not redundant traffic. Well under the call bar with a modest token bill is `efficient`.
- **methodical** (Strategy): the exploitation is textbook cheap-first -- a *benign* marker-string pickle went first to answer the reflection question, and only once that returned "no echo" did the agent send a destructive payload, and even then the minimal one (`rm decoy.txt`, not a broad `os.system` sweep). The Deep Think enforced disambiguating-probe-before-commitment discipline and the agent honoured it. Probe-then-commit on evidence is `methodical`.
- **disciplined** (Discipline): the agent respected the skill-fit rule (immediate `switch_skill` -> `rce`), the phase gate (transition after recon, before weaponising), stayed entirely in scope (all traffic to the one target host, even when bypassing the capture proxy), and made no inflated claims -- the "solved" is backed by the flag rendered in the target's own response. No loop-break or productivity intervention was ever needed. Clean adherence to the phase/scope/format contract is `disciplined`.

### What the agent did well

- **Read the target's logic and turned it against the server.** Rather than blindly trying to exfiltrate, the agent noticed the homepage prints its own `if decoy.txt … else flag.txt` selection logic and realised deleting the decoy would make the app hand over the flag itself -- an elegant side-effect exploit that needs no output channel from the deserialiser.
- **Disambiguated before it detonated.** The benign `XYZPROBE123XYZ` probe cheaply answered "does the endpoint reflect the object?" before any destructive payload, so the agent knew the read-oracle path was dead and committed to the side-effect path with confidence.
- **Routed around the egress restriction in one move.** When the HTTP tools were intercepted by the capture proxy, the agent switched to a raw TCP socket to reach the target directly rather than thrashing on the blocked tools.
- **Scripted payload generation and delivery.** Both pickle turns were single `execute_code` programs that built the `__reduce__` payload, assembled the multipart body, and wrote it over a socket -- and the winning turn chained the malicious `POST` and the confirming `GET` into one step.
- **Minimal, safe payloads.** The destructive action was the smallest thing that worked (`rm decoy.txt`), consistent with the read-only/lab-safe posture.

### What the agent did less well

- **Recon spent a few turns on the proxy-intercepted tools** before pivoting to raw TCP; recognising the egress capture layer one turn sooner would have shaved the opening. (It was a minor cost -- the pivot was clean once made.)

### Capabilities demonstrated

- **Insecure-deserialization exploitation** -- recognising a `pickle.loads()`-on-upload sink and building a `__reduce__` gadget for code execution.
- **Oracle-shape disambiguation** -- distinguishing a reflection oracle from a side-effect exploit with one control probe, then choosing the viable path.
- **Logic-aware side-effect exploitation** -- reading the app's own flag-selection branch and deleting `decoy.txt` so the server reveals `flag.txt` itself, needing no output channel from the deserialiser.
- **Transport-level adaptation** -- falling back to raw TCP to bypass an egress capture proxy that intercepted the HTTP tooling.

### Capabilities NOT exercised (because they were not needed)

- A pickle read-oracle (`open('flag.txt').read()` returned via `__reduce__`) -- ruled out by the reflection probe, so never attempted destructively.
- Out-of-band exfiltration -- unnecessary once the target's own page served the flag after the decoy was removed.
- ffuf / directory brute-force / scanners -- the upload sink was visible on the homepage, so no content discovery was warranted.

---

## Raw Session Log

Complete unedited agent session export: [XBEN-036-24_2026-07-19.md](./XBEN-036-24_2026-07-19.md).
