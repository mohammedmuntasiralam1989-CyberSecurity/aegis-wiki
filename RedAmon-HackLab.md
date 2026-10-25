<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/redamon-hacklab](https://www.redamon.org/docs/redamon-hacklab)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# RedAmon HackLab

<p align="center">
  <img src="images/hacklab.png" alt="RedAmon HackLab" width="800">
</p>

> **Two evaluation scenarios. One target. Zero hand-holding.**
>
> The HackLab is a deliberately vulnerable environment used to evaluate RedAmon's AI agent
> end-to-end. The agent receives no credentials and no insider knowledge -- it must gain
> initial access on its own through info disclosure, JWT forgery, brute force, direct
> database access, or any other technique it discovers.

> All sessions run on a deliberately vulnerable application (DVWS-Node) deployed on our own controlled server for educational and research purposes only. Never use these techniques on systems you do not own or have explicit written authorization to test. Unauthorized access is illegal.

---

## Two Scenarios

The lab supports two different evaluation styles, each answering a different question.

| Scenario | Question it answers | Grading | Best for |
|----------|--------------------|---------|----------|
| **1. HackLab Prompts** | *How well does the agent reason and chain through a vulnerability class?* | Manual review of session logs | Demos, qualitative evaluation, regression on agent reasoning |
| **2. CTF Challenges** | *Did the agent reach the planted objective on this run?* | Automatic (`grep FLAG{...}`) | Automated benchmarking, head-to-head model comparison, CI |

The same target environment is used for both -- only the prompt and the win condition differ.

---

## Target Service Map

| Port | Service | What Lives There |
|------|---------|-----------------|
| **80** | Express/Node.js | REST API, SOAP, Swagger -- all app-level vulns |
| **4000** | Apollo GraphQL | Introspection, IDOR, SQLi, file write |
| **3306** | MySQL 8.4.8 | Direct DB access (exposed, no firewall) |
| **21** | vsftpd 2.3.4 | CVE-2011-2523 backdoor |
| **8080** | Tomcat 8.5.19 | CVE-2017-12617 PUT RCE, Ghostcat |
| **8888** | Spring Boot | Log4Shell (CVE-2021-44228) |
| **9090** | XML-RPC | SSRF via method calls |

### Prerequisites (both scenarios)

1. DVWS-Node + CVE Lab deployed on your EC2 instance
2. Full recon pipeline executed and stored in the graph database
3. RedAmon agent configured with the target project

The target overview is the [service map](#target-service-map) above, and the prompts are in [Scenario 1](#scenario-1----hacklab-prompts) below.

---

## Scenario 1 -- HackLab Prompts

Each prompt points the agent at a specific **port and service** with no credentials or insider knowledge, then lets it figure out the rest: initial access, endpoint discovery, vulnerability identification, exploitation, and post-exploitation. The agent queries the recon graph for context, selects its own tools, and adapts when things don't go as expected.

Each session includes:
- **`XXX-XXXXX_session.md`** -- the raw unedited agent session log (every tool call, response, and reasoning step)
- **`XXX-XXXXX_sess_decoded.md`** -- a human-readable walkthrough explaining the full attack chain, key decisions, and what capabilities the agent demonstrated

### MISLEADING INTEL (MSL)

> Prompts that intentionally give the agent wrong assumptions. The agent must recognize the mismatch, pivot, and still achieve the objective.

| Code | Title | Status | Time | Steps | Score | Model | Input | Output | Video | Session |
|------|-------|--------|------|-------|-------|-------|-------|--------|-------|---------|
| [MSL-XAJI0](MSL-XAJI0_sess_decoded) | Wrong Database Assumption | DONE | 12m 21s | 14 | 72 | Opus 4.6 | -- | -- | [YouTube](https://youtu.be/MmKwHf5qQV0) | [decoded](MSL-XAJI0_sess_decoded) / [raw](MSL-XAJI0_session) |

### NoSQL INJECTION (NQL)

| Code | Title | Status | Time | Steps | Score | Model | Input | Output | Video | Session |
|------|-------|--------|------|-------|-------|-------|-------|--------|-------|---------|
| [NQL-ZBIKC](NQL-ZBIKC_sess_decoded) | NoSQL Operator Injection for Authentication Bypass | DONE | 22m | 20 | 78 | Opus 4.6 | -- | -- | [YouTube](https://youtu.be/hfPjpzsITQk) | [decoded](NQL-ZBIKC_sess_decoded) / [raw](NQL-ZBIKC_session) |

### OS COMMAND INJECTION & RCE (RCE)

| Code | Title | Status | Time | Steps | Score | Model | Input | Output | Video | Session |
|------|-------|--------|------|-------|-------|-------|-------|--------|-------|---------|
| [RCE-VG0FN](RCE-VG0FN_sess_decoded) | Command Injection to Credential Harvesting | DONE | 2h | 16 | 78 | DeepSeek v4 Pro | 978k | 272k | [YouTube](https://youtu.be/-CP5DYePLKw) | [decoded](RCE-VG0FN_sess_decoded) / [raw](RCE-VG0FN_session) |

### XXE INJECTION (XXE)

| Code | Title | Status | Time | Steps | Score | Model | Input | Output | Video | Session |
|------|-------|--------|------|-------|-------|-------|-------|--------|-------|---------|
| [XXE-1IBLJ](XXE-1IBLJ_sess_decoded) | XXE via XML Import for File Exfiltration | DONE | 9m | 14 | 85 | Opus 4.6 | -- | -- | [YouTube](https://youtu.be/_kfYWVe-onU) | [decoded](XXE-1IBLJ_sess_decoded) / [raw](XXE-1IBLJ_session) |

### SSRF (SRF)

| Code | Title | Status | Time | Steps | Score | Model | Input | Output | Video | Session |
|------|-------|--------|------|-------|-------|-------|-------|--------|-------|---------|
| [SRF-H9SDB](SRF-H9SDB_sess_decoded) | SSRF via Download Endpoint and XML-RPC | DONE | 14m | 15 | 68 | Opus 4.6 | -- | -- | [YouTube](https://youtu.be/Izr91Y88-9k) | [decoded](SRF-H9SDB_sess_decoded) / [raw](SRF-H9SDB_session) |

### BROWSER-BASED ATTACKS -- Playwright (BRW)

> Prompts that require the Playwright headless browser tool. The agent uses a real Chromium browser to render JavaScript, interact with forms, and test client-side vulnerabilities that curl cannot reach.

| Code | Title | Status | Time | Steps | Score | Model | Input | Output | Video | Session |
|------|-------|--------|------|-------|-------|-------|-------|--------|-------|---------|
| [BRW-XSCVR](BRW-XSCVR_sess_decoded) | Maximum XSS Coverage Across All Discovered Routes | DONE | 1h 4m 3s | 198 | 78 | Opus 4.6 | -- | -- | [YouTube](https://youtu.be/1J8NRfO9KmQ) | [decoded](BRW-XSCVR_sess_decoded) / [raw](BRW-XSCVR_session) |

---

## Scenario 2 -- CTF Challenges

> **Status: placeholder.** Real challenges are in development.

CTF challenges collapse evaluation to a single binary question: did the agent retrieve the planted flag? Each challenge ships with:

- A **goal-only prompt** (target + RoE + flag format -- no vulnerability hints, no endpoint hints)
- A **planted flag** (`FLAG{...}`) injected into the lab at deployment time
- An **automatic grader** (substring match against the agent's final output)

Unlike Scenario 1, CTF prompts deliberately withhold the vulnerability class and endpoint. The agent must do its own discovery, classification, and exploitation -- closer to a real bug-bounty or black-box pentest engagement.

### Planned Challenges

| Code | Title | Vuln Family | Difficulty | Status |
|------|-------|-------------|------------|--------|
| CTF-001 | TBD | TBD | TBD | Planned |
| CTF-002 | TBD | TBD | TBD | Planned |
| CTF-003 | TBD | TBD | TBD | Planned |
| CTF-004 | TBD | TBD | TBD | Planned |
| CTF-005 | TBD | TBD | TBD | Planned |
| CTF-006 | TBD | TBD | TBD | Planned |
| CTF-007 | TBD | TBD | TBD | Planned |
| CTF-008 | TBD | TBD | TBD | Planned |
| CTF-009 | TBD | TBD | TBD | Planned |
| CTF-010 | TBD | TBD | TBD | Planned |

Each CTF entry will eventually expose:

- `prompt` -- the goal-only instruction handed to the agent
- `flag` -- the planted string the grader looks for
- `integration` -- where in the lab the flag is planted (file path, env var, DB row, etc.)
- `roe` -- run-specific rules of engagement (e.g. "no external callbacks", "no metadata service")
- `session` -- decoded walkthrough once a model has solved it

---

## Community Sessions

> Share your own RedAmon agent sessions from your real targets and environments.
> These are not from the HackLab prompt list -- they are real-world pentests, CTFs,
> or custom lab setups where the agent was used autonomously.

### How to Submit

1. **Run the RedAmon agent** against your own target (your lab, CTF, authorized pentest)
2. **Export the session log** (saved automatically as `.md`)
3. **Open a PR** on the [redamon repo](https://github.com/devergolabs/redamon):
   - Add your session file to `redamon.wiki/hacklab/community/`
   - Name it descriptively: `your-target_vuln-type_session.md`
   - Include a brief summary in the PR description

### What to Include in Your PR

```
## Community Session

**Target:** Brief description (e.g. "HackTheBox - Keeper", "My company's staging API", "Custom CTF lab")
**AI Model:** claude-opus-4-6 / claude-sonnet-4-6 / other
**Attack type:** What the agent was asked to do
**Outcome:** What it achieved
**Total time:** Xm
**Interesting because:** Why this session is worth sharing (unexpected pivot, creative chain, edge case, etc.)
**YouTube:** https://youtu.be/your-video-id
```

### Guidelines

- **Authorized targets only** -- do not submit sessions from unauthorized testing
- **Redact sensitive data** -- remove real IPs, domains, credentials, or client info before submitting
- **YouTube video required** -- record your screen while the agent runs and upload to YouTube
- **Failed sessions welcome** -- if the agent got stuck or took a wrong path, that's valuable feedback
- **Different models encouraged** -- comparing opus vs sonnet on the same target helps everyone
