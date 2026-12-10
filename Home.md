<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs](https://www.redamon.org/docs)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# RedAmon Wiki

> **Legal Disclaimer**: This tool is intended for **authorized security testing**, **educational purposes**, and **research only**. Never use this system to scan, probe, or attack any system you do not own or have explicit written permission to test. Read the [full disclaimer](../DISCLAIMER.md).

Welcome to the **RedAmon** user guide — a comprehensive, step-by-step reference for getting started with and mastering every feature of the RedAmon AI-powered red team framework.

> **New here?** Start with [Getting Started](Getting-Started) to install and launch RedAmon, then follow the guide sequentially.

> **Want the deep technical view?** This wiki is the **operator-facing user guide**. For the architectural deep dive — the Scatter-Gather ReAct (SG-ReAct) pattern, every node of the agent state machine, the four-layer guardrail stack, the EvoGraph schema, the fireteam fan-out internals, and an impartial code-verified benchmark against other ai pentesting repos — read the **[RedAmon Agentic System — Technical Whitepaper](https://github.com/samugit83/redamon/blob/master/docs/readmes/README.AGENTIC_SYSTEM.md)** in the project repository.

> 🏆 **Flagship result:** RedAmon solves **101 / 104 (97.1%)** of the XBOW web-security benchmark **fully black-box**. It also **backs every single solve with a complete, unedited raw agent session and a reproducible, step-by-step walkthrough**: open any row and read exactly how the flag was recovered, tool call by tool call. A benchmark number with no runnable evidence is a claim; RedAmon's is auditable line by line. See the **[XBOW Validation Benchmark scorecard](XBOW-Validation-Benchmark)**.

> 📊 **Where RedAmon stands against the full bug-bounty taxonomy:** the **[Bug Bounty Coverage — The Full Taxonomy Audit (PDF, 127 pages)](https://raw.githubusercontent.com/wiki/samugit83/redamon/docs/RedAmon_Bug_Bounty_Coverage.pdf)** audits all **397** classes of web bug-bounty finding, one line at a time, against what the codebase actually does — naming the exact module, skill or scanner behind every verdict, and measuring the recon pipeline and the agentic system separately. It is deliberately a *self-critical* document: it records what is missing as plainly as what is covered, and it scores each half against its own **remit** (the classes that half should own: 163 for recon, 273 for the agent) rather than against the whole taxonomy, because a class one half was never meant to cover is not a gap in it. Four parts: the measured position, the taxonomy in full, the class-by-class gap with its owning component, and one explicit build decision for every class — **157** already complete, **187** forming the backlog, **44** deliberately not built.

---

## Quick Navigation

### Getting Started

| Page | What You'll Learn |
|------|-------------------|
| [Getting Started](Getting-Started) | Prerequisites, installation, environment setup, first launch |
| [Deploying to a Server](Deploying-to-a-Server) | Put a full instance on a public Linux server (EC2, DigitalOcean, Hetzner) over HTTPS with one command |
| [Pinned Versions](Pinned-Versions) | Every image, tool and dependency is pinned: what `install` and `update` build, `./redamon.sh versions` and `verify`, what cannot be pinned |
| [Identity & Access Management](Identity-and-Access-Management) | Accounts, roles and the IAM Console in one page, step by step with screenshots: signing in, inviting people, resetting credentials, disabling and deleting accounts, managing administrators and their profiles, giving permission sets, acting as a user, My account; the console's screens (each account's page, permission sets and admin profiles, every project and share, live operations, the audit log with export and retention, every Instance panel: security and sharing policy, audit retention, AI Navigator, quotas, instance LLM providers, Nuclei templates) and per-browser sessions; and every one of the 103 permissions explained |
| [Sharing Projects](Sharing-Projects) | Share a project with colleagues at Read or Read & Write (raw data and files; scans, the agent and shells with your consent), step by step with screenshots; change, revoke, leave, expiry, transfer, shared conversations, the project activity, admin oversight and break-glass |
| [Creating a Project](Creating-a-Project) | Setting up a target (single domain, IP/CIDR with what happens to the hostnames on those IPs, or a Domain batch of many hostnames grouped into scope groups by registrable domain, wildcards at any depth), configuring scan modules, the 16-tab project form |
| [Recon Presets](Recon-Presets) | Built-in presets, user-saved presets, AI-generated presets -- configure the whole recon pipeline in one click |
| [Global Settings](Global-Settings) | LLM providers, the model each AI feature runs on ([Models by feature](Global-Settings#models-by-feature)), tool API keys (Tavily, Shodan, SerpAPI), agent skill management |

### Core Workflow

| Page | What You'll Learn |
|------|-------------------|
| [Red Zone](Red-Zone) | Main interface tour -- toolbar, 2D/3D graph, data table, node details, bottom bar |
| [Recon Pipeline Workflow](Recon-Pipeline-Workflow) | Interactive visual pipeline diagram -- data flow, chain breaking, tool dependencies, produces/consumes reference |
| [Inside the Recon Pipeline](https://www.redamon.org/how-the-recon-pipeline-works) | The interactive walkthrough on redamon.org -- watch one scan run, then take the pipeline apart: stages and parallelism, scope and Rules of Engagement, how results land in the graph, AI in the pipeline, presets, versions and schedules |
| [Running Reconnaissance](Running-Reconnaissance) | Starting scans, real-time logs, the parallelized fan-out/fan-in pipeline, downloading results |
| [Scan Timeline](Scan-Timeline) | Versioned recon graphs -- keep each scan as a snapshot, view/activate any version, compare two scans (Recon Delta), Version Manager, and the **Scans** tab (schedules, the live scan queue and run history) |
| [AI Agent Guide](AI-Agent-Guide) | Chat interface, agent phases, Wave Runner (parallel tools), approval workflows, guidance, reports, starting a session from a graph node |
| [Anatomy of a Think Step](Anatomy-of-a-Think-Step) | The exact prompt the agent receives and the exact decision JSON it returns — every system-prompt section (purpose, logic, as-received text), the human message, and every field of the `LLMDecision` schema, with one full worked step |
| [Inside RedAmon Agent](https://www.redamon.org/how-the-agent-works) | The interactive walkthrough on redamon.org -- watch one engagement run, then take the agent apart: the state machine, the think step, tool gates, memory, stall detection, Deep Think, exploit-path search, fireteams and every human-in-the-loop control |
| [Fireteam — Parallel Specialists](Fireteam-Parallel-Specialists) | Fan-out the agent into N specialist sub-agents on independent angles; per-member panels, per-member tool approvals, every project parameter explained |
| [Exploit-Path Search (LATS)](Exploit-Path-Search-LATS) | Optional value-guided tree search over exploit probes during exploitation; fans out attack paths, scores each probe, prunes WAF/403 dead ends, live tree card + expandable modal, every parameter explained |
| [Agent Workspace](Agent-Workspace) | Per-project filesystem the agent + your Kali sandbox + you all share — drag-and-drop drawer with file, folder and archive upload and import from a URL (GitHub and other git hosts, archives, files, website copies), 24 `fs_*` tools, 5 `job_*` background-job tools, auto-offload of huge tool outputs |
| [Wordlist Catalog](Wordlist-Catalog) | About a thousand described wordlists in your Kali sandbox (directories, files, parameters, virtual hosts, subdomains, usernames, passwords, `user:pass` default logins per product, cracking rules): the agent's read-only `wordlists` tool picks the right one, `wl` searches them in the terminal, and each project can add its own lists |
| [Reverse Shells](Reverse-Shells) | Live session interaction, Command Whisperer, meterpreter/shell management, session upgrade |
| [RedAmon Terminal](Red-Zone#redamon-terminal) | Direct interactive Kali sandbox shell via xterm.js — fullscreen, auto-reconnect, all pentesting tools |

### Scanning & OSINT

| Page | What You'll Learn |
|------|-------------------|
| [AI in the Recon Pipeline](AI-in-the-Recon-Pipeline) | How RedAmon threads AI through the recon pipeline in small, auditable doses instead of one autonomous black box — where each LLM hook sits and what it decides |
| [TypeSafe Jev](TypeSafe-Jev) | A typed decision model as a second engine for four recon AI hooks (FFuf extensions, Nuclei tags, WAF classification, takeover disambiguation), and eight Jev-only hooks (page-type labels, FFuf base-path ranking, Hakrawler seed order, tool health, serialized-object ranking, and the Route Exposure Scan's route ranking, login-wall check and lead assessment), reached directly at TypeSafe or through OpenRouter with the Jev provider each project selects -- what Jev is asked, the floors and closed answer sets that contain its answers, setup, fallbacks, cost and MCP |
| [Jev Meets the Recon Pipeline](https://www.redamon.org/jev-meets-the-recon-pipeline) | The animated 19-slide walkthrough of the same idea on redamon.org -- how Jev plugs into the pipeline, what each hook decides and gains, and how to switch it on |
| [Adversarial AI Recon](Adversarial-AI-Recon) | AI-surface signal extraction inside the standard recon pipeline -- DNS provider hints, AI port catalog, runtime-version regex, HTTP header/title/favicon signatures, endpoint AI classifier (`ai_interface_type`, `is_ai_rag_ingest`, prompt-injectable params), and JS Recon AI SDK detection (vendor SDK imports, hard-coded provider keys, dangerouslyAllowBrowser opt-in, AI-frontend product markers in JS bundles) across LLM runtimes, vector DBs, frontends, proxies, and SDK clients |
| [AI Gauntlet](AI-Gauntlet) | Offensive AI testing -- runs the discovered LLM endpoints through garak, PyRIT, Giskard, and promptfoo; every probe family explained, every UI parameter, graph in / findings out, the Red Zone AI Gauntlet Vulnerabilities table, and the report section; deterministic and zero-egress (local Ollama judge) |
| [JS Reconnaissance](JS-Reconnaissance) | Deep JavaScript analysis -- secrets (regex rules plus the TruffleHog engine), endpoints, dependency confusion, source maps, DOM sinks, framework detection, AI SDK detection (Phase 6 of the Adversarial AI rollout) |
| [GraphQL Security Testing](GraphQL-Security-Testing) | Dedicated GraphQL scanner -- endpoint discovery, introspection leaks, schema extraction, sensitive-field detection, 12 graphql-cop misconfig checks |
| [Subdomain Takeover Detection](Subdomain-Takeover-Detection) | Layered takeover scanner -- Subjack + Nuclei takeover templates + BadDNS (AGPL-3.0 isolated sidecar), dedup across tools, confidence scoring, verdicts |
| [VHost & SNI Enumeration](VHost-and-SNI-Enumeration) | Hidden virtual host discovery via L7 (HTTP Host header) + L4 (TLS SNI) probes per candidate hostname; reveals reverse-proxy / k8s ingress / Cloudflare routing |
| [TLS Certificate Grab](TLS-Certificate-Grab) | Grabs the certificate off every open non-HTTP TLS port (SMTPS, IMAPS, LDAPS, FTPS, odd ports) with a single `tlsx` handshake; hostnames found inside a cert become probe targets in the same scan |
| [Web Cache Poisoning](Web-Cache-Poisoning) | Active web cache poisoning + deception scanner -- WCVS breadth sweep then a RedAmon-native 5-phase confirmation (cache oracle, isolated cache-buster, framework hypotheses, baseline&rarr;poison&rarr;clean persistence, confidence scoring); reflected + non-reflective detection, benign canaries, every UI parameter explained |
| [Route Exposure Scan](Route-Exposure-Scan) | Active check for routes that answer without authentication and files a server should never serve -- requests found and generated routes anonymously and logged in, writes leads the agent confirms (open internal/admin/export APIs, excessive data, PII, credentialed CORS, cacheable logged-in content, APIs hidden only by the browser) and findings a signature proves (exposed .git/.env/backups, debug consoles, debug pages); GET/HEAD only |
| [Serialized Object Detection](Serialized-Object-Detection) | Insecure-deserialization capability in two halves -- a passive, in-memory recon scan flags serialized-object signatures (native Java, polymorphic JSON/XML/YAML, PHP, Python pickle, .NET BinaryFormatter/ViewState, Ruby Marshal, Hessian) as info candidates (never deserializes, bomb-safe decoder), and the built-in Insecure Deserialization agent skill confirms the one that matters with a non-destructive out-of-band oracle and promotes it |
| [Origin Discovery](Origin-Discovery) | Unmasks the real origin server behind a CDN/WAF -- gathers candidate IPs from non-CDN subdomains, SPF/MX, crt.sh, favicon hash, Shodan/Censys/FOFA/ZoomEye, OTX/VirusTotal, and SecurityTrails/ViewDNS DNS history, then confirms each with a weighted HTML+cert+header similarity probe (fail-closed SSRF gate, per-scan search budget); writes IP + HAS_ORIGIN + a waf_bypass Vulnerability |
| [GVM Vulnerability Scanning](GVM-Vulnerability-Scanning) | Network-level scanning with OpenVAS, scan profiles, viewing results |
| [GitHub Secret Hunting](GitHub-Secret-Hunting) | Creating a GitHub token, configuring and running secret scans |
| [Secret Multiscanner](Secret-Multiscanner) | Deep secret scanning across 14 sources with 1060 detectors and live API verification |
| [Supply-Chain Scanning](Supply-Chain-Scanning) | Detect known-malicious (`MAL-`) and known-vulnerable (`CVE` / `GHSA`) packages, fully offline against a local OSV database -- an SBOM/repo audit (Other Scans), a live-target harvest in recon, and two agent tools (OSV-Scanner + GuardDog + retire.js) |

### AI & Automation

| Page | What You'll Learn |
|------|-------------------|
| [AI Navigator](AI-Navigator) | A read-only chat on every page that answers how RedAmon works (from this documentation, citing the exact section) and what the selected project contains (graph, findings, scans, triage, workspace files), on your own model; it never acts, keeps your conversations private, and needs the owner's opt-in on a shared project |
| [AI Model Providers](AI-Model-Providers) | Setting up OpenAI, Anthropic, Gemini, DeepSeek, GLM, Kimi, Qwen, xAI, Mistral, OpenRouter, AWS Bedrock, OpenAI-Compatible (Ollama, vLLM, …), plus the [TypeSafe Jev](TypeSafe-Jev) providers (TypeSafe or OpenRouter) for the recon AI hooks |
| [MCP Tool Plugins](MCP-Tool-Plugins) | Plug any Model-Context-Protocol server into the agent as a tool plugin — 34 prefilled presets (Shodan, GitHub, Hugging Face, Censys, mitmproxy, …), Test/Discover button, phase-aware Tool Matrix integration |
| [MCP Server](MCP-Server) | RedAmon as an MCP server: let YOUR AI agent connect in and drive recon as you (the opposite direction from Tool Plugins). Start and stop scans, query the attack-surface graph in natural language or raw Cypher, tune recon. Read-only by default, scoped to your own projects, editable and revocable at any time |
| [MCP API Reference](MCP-API-Reference) | Every tool the MCP server exposes, generated from the server itself: arguments, types and limits, the permission each one needs, whether it is read-only or destructive, an example call and the JSON Schema |
| [Agent in the Loop](Agent-in-the-Loop) | Your own Claude Code or Codex as the brain of a RedAmon chat: it answers each reasoning step over the MCP server while RedAmon keeps the tools, the gates and the graph, and every approval stays with you. Setup for both clients, the security model, limits |
| [Knowledge Base & Web Search](Knowledge-Base-Web-Search) | Offline, RAG-enhanced search for the agent — a local FAISS + Neo4j index of curated security data that `web_search()` queries first, skipping or merging with Tavily by confidence |
| [Agent Skills](Agent-Skills) | Built-in skills (CVE, SQLi, XSS, brute force, phishing, DoS), user-defined agent skills, classification badge, skill authoring |
| [Chat Skills](Chat-Skills) | On-demand reference injection via `/skill` command -- tool playbooks, vulnerability guides, framework notes |
| [White-Box Mode](White-Box-Mode) | Attach the target's source code to a project (a workspace folder or a GitHub repository at one commit) and switch a conversation to white-box: the agent reads the code with twelve code tools and a Code Intelligence Brief, tests each hypothesis live, and adds the root cause in code and a fix to every exploited finding. Snapshots, the brief, the coverage ledger, permissions, limits |
| [Tradecraft Library](Tradecraft-Library) | What Tradecraft is and why it helps (a library the agent consults by itself, like an advanced skill system), then the operator manual of Global Settings → Tradecraft: adding a site from 105 presets or by URL with Check URL, Live or Stored, the ingestion focus, site logins, the resource card and its report, Configure ingestion and Configure search with all 95 settings, the Map view (pin, block, rename, restore), who sees what on a shared project, error codes and limits |
| [Tradecraft Lookup](Tradecraft-Lookup) | Your own library of trusted offensive-security sites (HackTricks, PayloadsAllTheThings, PoC archives, docs, PDFs), ingested in the background; the agent searches it, reads the exact section it needs mid attack chain, asks its librarian when the need is vague, and sees Library now, the pages that fit each step |
| [How Tradecraft works](https://www.redamon.org/how-tradecraft-works) | The interactive walkthrough on redamon.org -- the agent's own library at a glance: the seven kinds of source, a site becoming a library step by step, Live or Stored, and a replay of an attack where the agent reads the exact passage it needs |
| [CVE Intel](CVE-Intel) | Structured CVE intelligence for the agent — exploitability scoring, KEV status, EPSS, public PoC links, and Nuclei template availability via the `vulnx` CLI (the structured query axis that semantic search can't answer) |
| [Playwright Browser Automation](Playwright-Browser-Automation) | The agent drives a real headless Chromium (the `execute_playwright` MCP tool) to test SPAs and JS-heavy pages where `curl` only returns empty loader HTML |
| [CypherFix — Automated Remediation](CypherFix-Automated-Remediation) | Vulnerability triage, remediation dashboard, CodeFix agent, diff review, PR creation |
| [Priority Board](Priority-Board) | Deterministic ranking of every finding by exploitability and exposure, and muting so noise is hidden from the graph, reports and the AI agent; [Multi mute](Muted-Nodes#multi-mute) finds the findings like the one you mute and groups them for you to confirm |
| [Rules of Engagement (RoE)](Rules-of-Engagement) | Document upload, replace and remove, LLM parsing, what a document may not set, enforcement layers, RoE viewer, settings reference |

### Plugins

Optional features an admin installs from the signed [RedAmon plugin catalog](https://github.com/samugit83/redamon-plugins). Each plugin has its own page.

| Page | What You'll Learn |
|------|-------------------|
| [Plugin Platform](Plugins) | Optional features an admin installs from the signed RedAmon plugin catalog (not the same as MCP Tool Plugins): what the server needs (Docker Engine 28.0.0+) and why a start can refuse, installing, updating, disabling and uninstalling |
| [Skiller](Plugin-Skiller) | The first plugin: reads a finished chat session and proposes a better, session-agnostic version of a skill the agent used, a built-in one or, since 1.1.0, one of your own, for you to review and approve. How it works, step by step |
| [Building a Plugin](Building-a-Plugin) | Build your own plugin and propose it without write access: fork, build and test, open a pull request, then an administrator reviews, merges and releases it to every RedAmon |

### HackLab

| Page | What You'll Learn |
|------|-------------------|
| [RedAmon HackLab](RedAmon-HackLab) | A self-contained vulnerable target environment for evaluating the agent — two scenarios (guided and open-ended), the target service map, and the prerequisites to run each |

### Analysis & Reporting

| Page | What You'll Learn |
|------|-------------------|
| [Insights Dashboard](Insights-Dashboard) | What is proven, what still needs validation and where to look next — the disposition cards, the finding flow, the worklist and its evidence drawer, CVE evidence grades, the attack surface, agent chains, and a portfolio across projects, all counted the way the client report counts |
| [TrafficMind](TrafficMind) | AI-aware HTTP capture proxy that records every request/response your recon tools and agent send, attributes each to its source, and exposes the captured traffic to the operator and the [AI agent](AI-Agent-Guide) |
| [proxy_brain](Proxy-Brain) | The agent's code-native web-hacking tool over the TrafficMind corpus: it writes Python against the `redamon` SDK to search, replay, fuzz, decode, forge and race the traffic — and drive a real browser for DOM-based bugs |
| [Authenticated Session Recording](Authenticated-Session-Recording) | Give recon and the agent one logged-in identity per project, recorded by driving your own browser through the capture proxy or entered by hand, so the post-login surface is crawled and tested |
| [Pentest Reports](Pentest-Reports) | Report generation, templates, export formats |
| [Attack Surface Graph](Attack-Surface-Graph) | Neo4j graph schema -- node types by category, 20+ relationships |
| [Surface Shaper](Surface-Shaper) | Define focused attack surfaces from the full graph using natural language and AI-generated Cypher queries |
| [EvoGraph — Attack Chain Evolution](EvoGraph-Attack-Chain-Evolution) | Evolutive attack chain graph — 5 node types, bridge relationships, cross-session learning |
| [Data Export & Import](Data-Export-and-Import) | Exporting projects, downloading scan data, Excel export |
| [Logs](Logs) | Every scan's, agent chat's, triage run's and CodeFix session's saved log, per project: the Logs tab, reading and following a log, downloads, deleting, the switch, level and retention of each log group, who sees which logs, and the files in `logs/` |

### Contributing

| Page | What You'll Learn |
|------|-------------------|
| [AI-Assisted Development](AI-Assisted-Development) | Ship perfect PRs using AI coding agents — integration prompts, iterative review workflow, Claude Code setup |

### Reference & Help

| Page | What You'll Learn |
|------|-------------------|
| [Project Settings Reference](Project-Settings-Reference) | The project parameters explained, section by section; the generated [Project Settings Registry](Project-Settings-Registry) lists every one |
| [Memory Management](Memory-Management) | The memory governor that watches free RAM and keeps parallel scans from exhausting the single host — what you see in the UI, how many scans you can run, and the knobs to tune it |
| [XBOW Validation Benchmark](XBOW-Validation-Benchmark) | Evaluation of the RedAmon agent on the 104 XBOW web targets — 101/104 (97.1%) solved fully black-box, every solve backed by an unedited session transcript and a reproducible walkthrough |
| [Troubleshooting](Troubleshooting) | Common issues, container management, GVM feed sync |

---

## What is RedAmon?

RedAmon is an open-source, self-hosted AI penetration testing framework that maps your attack surface into a graph, autonomously exploits it from a Kali sandbox with human approval gates, and opens pull requests that fix what it finds. It is MCP-native both ways: plug any MCP server in as a tool, or drive RedAmon from Claude Code or your own agent. Everything runs inside Docker containers: no security tools needed on your host machine.

**Key capabilities:**

- **Automated Reconnaissance** - parallelized fan-out/fan-in scanning pipeline that maps an entire attack surface from a domain, IP/CIDR targets (looking up no hostname by default, or recording the sites hosted on them and scanning the ones you choose, only on your IPs), or a Domain batch of many domains scanned in turn
- **AI-Powered Pentesting** — autonomous agent that reasons, selects tools, executes exploits, and runs independent tools in parallel via Wave Runner
- **White-Box Mode** — attach the target's source code to a project and switch a conversation to white-box: the agent reads the code (routes, auth model, sinks, a Code Intelligence Brief written once per snapshot) to decide what to test, proves every hypothesis on the live target, and reports the root cause in code with a suggested fix; black-box conversations never see it ([White-Box Mode](White-Box-Mode))
- **Tradecraft** — your own library of trusted offensive-security sites (HackTricks, PayloadsAllTheThings, CVE PoC archives, tool docs, PDFs), ingested in the background and kept Live or Stored as you choose; the agent searches it with no model call, reads the exact section it needs mid attack chain, asks a librarian for vague needs, and sees *Library now*, the pages that fit its next steps ([Tradecraft Lookup](Tradecraft-Lookup), [Tradecraft Library](Tradecraft-Library))
- **AI Navigator** — a read-only chat on every page that answers how RedAmon works, citing the exact documentation section, and what your project contains (hosts, ports, findings, scans, triage, workspace files), on your own model and with only what you may read
- **Network Vulnerability Scanning** — GVM/OpenVAS integration with 170,000+ NVTs
- **GitHub Secret Hunting** — discover leaked credentials and API keys
- **Secret Multiscanner** - 1060 secret detectors across 14 sources, with optional live API verification
- **Supply-Chain Scanning** -- detects known-malicious (`MAL-`) and known-vulnerable (`CVE` / `GHSA`) packages fully offline against a local OSV database; three layers (SBOM/lockfile or GitHub-repo audit in Other Scans, a black-box live-target harvest inside recon, and two agent tools) share one engine (OSV-Scanner + GuardDog + retire.js) and one graph model
- **TypeSafe Jev in the recon pipeline** -- a typed decision model you can switch on per hook instead of the LLM for FFuf extensions, Nuclei tags, WAF classification and takeover disambiguation, plus eight Jev-only hooks (page-type labels, FFuf base-path ranking, Hakrawler seed order, tool health, serialized-object ranking, and the Route Exposure Scan's route ranking, login-wall check and lead assessment), on TypeSafe directly or through OpenRouter with one Jev provider selected per project; its answers are confined to closed sets with code-enforced floors, it never removes a finding, and any failure falls back to the static behaviour
- **Adversarial AI Recon** -- AI-surface signal extraction inside the standard recon pipeline; finds local model runtimes, vector DBs, AI frontends, AI proxies, and SDK clients via DNS hints, port catalog, Nmap regex, and HTTP header/title/favicon signatures -- all black-box, no API keys
- **AI Gauntlet** -- offensive AI testing that runs the discovered LLM endpoints through garak, PyRIT, Giskard, and promptfoo; deterministic and zero-egress (local Ollama judge), with findings written back to the graph as OWASP-LLM-mapped vulnerabilities
- **JS Reconnaissance** -- deep JavaScript analysis with 90+ secret patterns, an optional TruffleHog engine whose keys merge with them, source map discovery, dependency confusion detection, and endpoint extraction
- **GraphQL Security Testing** -- dedicated scanner for GraphQL APIs with introspection detection, schema extraction, sensitive-field flagging, and 12 graphql-cop misconfig checks
- **Subdomain Takeover Detection** -- three-engine layered scanner (Subjack + Nuclei takeover templates + BadDNS AGPL-3.0 sidecar) with cross-tool dedup, 12+ auto-exploitable providers, and confidence-scored verdicts
- **VHost & SNI Enumeration** -- finds hidden virtual hosts on every target IP by probing each candidate at both the HTTP Host header (L7) and the TLS SNI (L4); reveals admin panels, k8s ingress backends, staging environments, and proxy-routing inconsistencies that DNS doesn't expose
- **Web Cache Poisoning** -- active two-engine cache poisoning + deception scanner: the WCVS breadth sweep finds suspects across 10+ technique classes, then a RedAmon-native 5-phase confirmation engine re-proves each one with a safe baseline-poison-clean-persistence sequence using benign canaries and isolated cache buckets; reflected and non-reflective (differential) detection, confidence-scored findings written back as `cache_poisoning` Vulnerability nodes
- **TrafficMind** -- AI-aware HTTP capture proxy that records all traffic from your recon tools and the AI agent, attributes each request to its source, and exposes the corpus to the operator and the agent
- **proxy_brain** -- the agent's code-native web-hacking tool over the captured corpus: it writes Python against the `redamon` SDK (search / replay / fuzz / decode / JWT forge / race), and can drive a real browser to confirm DOM-based XSS and other post-JavaScript bugs
- **Attack Surface Graph** -- Neo4j knowledge graph of the target's attack surface + EvoGraph evolutionary attack chain tracking
- **Scan Timeline** -- version history for the recon graph: keep each scan as an immutable snapshot, view or activate any past version, diff two scans field-by-field with Recon Delta (new/removed/changed/relationships/security lenses/graph overlay), and schedule scans to run automatically
- **Recon Presets** -- built-in reconnaissance configurations plus AI-generated custom presets for instant project setup
- **Project Settings** — fine-grained control over every tool and behavior
- **400+ AI Models** — support for 12 providers (OpenAI, Anthropic, Gemini, DeepSeek, GLM, Kimi, Qwen, xAI, Mistral, OpenRouter, Bedrock, OpenAI-Compatible) plus local models via Ollama, and a model of your choice for each AI feature ([Models by feature](Global-Settings#models-by-feature))
