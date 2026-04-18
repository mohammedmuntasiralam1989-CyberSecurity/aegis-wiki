# Chat Skills

Chat Skills are on-demand reference documents you inject into the AI agent's context during a live pentest session using the `/skill` command or the skill picker button. Unlike [Agent Skills](Agent-Skills) (which drive classification, phase routing, and tool selection end-to-end), Chat Skills are tactical -- tool playbooks, vulnerability theory, framework-specific notes -- that give the agent instant expertise exactly when you need it.

<!-- Screenshot: chat-skills-global-settings.png -- The Global Settings page showing the Chat Skills tab with Import from Community button, Upload button, and skill cards with category badges -->
![Global Settings -- Chat Skills Tab](images/chat-skills-global-settings.png)

---

## Table of Contents

1. [Agent Skills vs Chat Skills](#agent-skills-vs-chat-skills)
2. [Managing Chat Skills](#managing-chat-skills)
   - [Import from Community](#import-from-community)
   - [Uploading Custom Chat Skills](#uploading-custom-chat-skills)
   - [Editing and Deleting Skills](#editing-and-deleting-skills)
3. [Using Chat Skills in the Agent Chat](#using-chat-skills-in-the-agent-chat)
   - [The /skill Command](#the-skill-command)
   - [The Skill Picker Button](#the-skill-picker-button)
   - [Inline Skill Activation](#inline-skill-activation)
   - [Active Skill Badge](#active-skill-badge)
   - [Removing the Active Skill](#removing-the-active-skill)
4. [Writing a Chat Skill File](#writing-a-chat-skill-file)
5. [Default Chat Skills Library](#default-chat-skills-library)
6. [Community Chat Skills](#community-chat-skills)
7. [Complete Skill System Comparison](#complete-skill-system-comparison)

---

## Agent Skills vs Chat Skills

RedAmon has two distinct skill systems designed for different purposes. Understanding the difference is key to getting the best results from the agent.

| | Agent Skills | Chat Skills |
|---|---|---|
| **What they are** | Attack workflows with phase-structured steps | Reference docs with tactical knowledge |
| **How activated** | Automatically -- the Intent Router classifies your request and selects the best matching skill | Manually -- you type `/skill <name>` or click the skill picker in the chat |
| **Phase aware** | Yes -- different prompts for informational, exploitation, and post-exploitation phases | No -- the full document is injected as-is regardless of phase |
| **Affects classification** | Yes -- skills compete as classification candidates; the agent picks the best match | No -- classification is unaware of Chat Skills |
| **Tool routing** | Yes -- each skill enables/disables specific tools (sqlmap, hydra, metasploit, etc.) | No -- no impact on tool availability |
| **RoE integration** | Yes -- skills are excluded when Rules of Engagement forbid them | No -- always available regardless of RoE |
| **Persistence** | Active for the entire session (all iterations of the think loop) | Active until you change or remove it |
| **Token cost** | Efficient -- only the classified skill is injected | Efficient -- only injected when you activate it |
| **Best for** | Complete attack methodologies: "Here is exactly how to exploit XSS step by step" | Quick reference: "Here is how ffuf flags work" or "Here are SSRF test vectors" |

**Rule of thumb**: If your skill defines a step-by-step attack procedure with phases, upload it as an **Agent Skill**. If it is a reference doc, cheat sheet, or conceptual guide, upload it as a **Chat Skill**.

> For full details on Agent Skills (built-in and user), see [Agent Skills](Agent-Skills).

---

## Managing Chat Skills

Chat Skills are managed from **Global Settings** (gear icon in the top bar) under the **Chat Skills** tab.

### Import from Community

RedAmon ships with 36 reference skills covering vulnerabilities, tools, scan modes, frameworks, technologies, and protocols. To add them to your library:

1. Navigate to **Global Settings > Chat Skills**
2. Click **Import from Community**
3. A confirmation dialog shows how many skills will be imported
4. Skills with the same name as existing ones are automatically skipped (no duplicates)

The library starts empty -- click Import from Community to populate it.

### Uploading Custom Chat Skills

1. Navigate to **Global Settings > Chat Skills**
2. Click **Upload Skill (.md)**
3. Select your Markdown file
4. Enter a **name**, optional **description**, and select a **category** from the dropdown (general, vulnerabilities, tooling, scan_modes, frameworks, technologies, protocols, coordination)
5. Click **Upload**

The skill is immediately available via `/skill <name>` in all your sessions.

### Editing and Deleting Skills

Each skill card in the Chat Skills tab shows:
- Skill **name** and **category** badge
- **Description** (or "No description" placeholder)
- **Upload date**

Actions:
- **Pencil icon** -- edit the skill's description
- **Download** -- download the `.md` file
- **Trash icon** -- delete the skill from your library

---

## Using Chat Skills in the Agent Chat

<!-- Screenshot: chat-skills-in-chat.png -- The agent chat showing the skill picker button (lightning bolt), the autocomplete dropdown with skills grouped by category, and the active skill badge above the input -->
![Chat Skills in the Agent Chat](images/chat-skills-in-chat.png)

### The /skill Command

Type `/skill` followed by the skill name in the chat input:

```
/skill ssrf
/skill ffuf
/skill nuclei
```

The skill activates immediately. A badge appears above the input showing the active skill name and category.

You can also combine a skill activation with your message in a single command:

```
/skill ssrf test for SSRF on the API endpoints
```

This activates the SSRF skill AND sends "test for SSRF on the API endpoints" as your message -- the agent receives both the skill context and your question together.

Other `/skill` commands:

| Command | What it does |
|---------|-------------|
| `/skill <name>` | Activate a skill by name (partial matching, case-insensitive) |
| `/skill <name> <message>` | Activate skill AND send message in one shot |
| `/skill list` | Show all available Chat Skills grouped by category |
| `/skill remove` | Deactivate the current active skill |

### The Skill Picker Button

Click the **lightning bolt button** (next to the send button) to open a dropdown showing all your Chat Skills grouped by category. Click any skill to activate it instantly.

The dropdown also includes two action buttons at the top:
- **Import from Community** -- bulk-import the 36 shipped reference skills (same as in Global Settings)
- **Upload .md** -- upload a new skill file directly from the chat (no need to go to Settings)

### Inline Skill Activation

You can type `/skill` anywhere in your message -- not just at the beginning. The autocomplete dropdown will appear as soon as you type `/s`:

```
test for /skill ssrf on the login endpoint
```

When you select a skill from the dropdown, the `/skill ssrf` part is removed from the text and replaced by the skill activation. Your message becomes:

```
test for on the login endpoint
```

With the SSRF skill badge now active above the input.

### Active Skill Badge

When a skill is active, a small badge appears above the chat input:

```
[lightning bolt] SSRF Testing Guide  vulnerabilities  [X]
```

This badge tells you:
- Which skill is currently active
- Its category
- Click the **X** to remove it

The active skill **persists across messages** -- once activated, the skill context is included with every message you send until you change or remove it.

### Removing the Active Skill

Three ways to remove the active skill:
1. Type `/skill remove` in the chat
2. Click the **X** button on the active skill badge
3. Activate a different skill (replaces the current one)

---

## Writing a Chat Skill File

Chat Skill files are simpler than Agent Skill files. They do not need phase-structured workflows or classification keywords. Write clear, actionable reference content:

```markdown
---
name: ffuf
description: ffuf fuzzing syntax with matcher/filter strategy and non-interactive defaults.
---

# ffuf CLI Playbook

Canonical syntax:
ffuf -w <wordlist> -u <url_with_FUZZ> [flags]

High-signal flags:
- -u <url> target URL containing FUZZ
- -w <wordlist> wordlist input
- -mc <codes> match status codes
- -ac auto-calibration
- -noninteractive disable interactive console mode

Agent-safe baseline:
ffuf -w wordlist.txt -u https://target.tld/FUZZ -mc 200,301,302,403 -ac -t 20 -noninteractive

Common patterns:
- Basic path fuzzing: ffuf -w wordlist.txt -u https://target.tld/FUZZ -mc 200,301,403 -ac
- Vhost fuzzing: ffuf -w vhosts.txt -u https://target.tld -H 'Host: FUZZ.target.tld' -fs 0
```

**Key differences from Agent Skill files:**
- No phase structure needed (no "Phase 1: Reconnaissance", "Phase 2: Exploitation")
- No classification keywords needed (no "When to Classify Here" section)
- Optional YAML frontmatter with `name` and `description`
- Focus on reference material: flags, patterns, examples, test vectors

---

## Default Chat Skills Library

These skills ship with RedAmon and can be loaded via the **Import from Community** button in Global Settings > Chat Skills or directly from the skill picker in the chat.

### Vulnerabilities (15 skills)

| Skill | `/skill` command | Description |
|-------|-----------------|-------------|
| Authentication & JWT | `/skill authentication_jwt` | JWT attacks, session hijacking, auth bypass |
| Broken Function-Level Authorization | `/skill broken_function_level_authorization` | BFLA detection and exploitation |
| Business Logic | `/skill business_logic` | Logic flaws, workflow bypass, price manipulation |
| CSRF | `/skill csrf` | Cross-site request forgery testing |
| IDOR | `/skill idor` | Insecure direct object reference testing |
| Information Disclosure | `/skill information_disclosure` | Sensitive data exposure, debug endpoints |
| Insecure File Uploads | `/skill insecure_file_uploads` | Upload bypass, web shell deployment |
| Mass Assignment | `/skill mass_assignment` | Parameter pollution, hidden field injection |
| Open Redirect | `/skill open_redirect` | URL redirection abuse |
| Path Traversal / LFI / RFI | `/skill path_traversal_lfi_rfi` | File inclusion and directory traversal |
| Race Conditions | `/skill race_conditions` | TOCTOU, concurrency exploits |
| RCE | `/skill rce` | Remote code execution vectors |
| SQL Injection | `/skill sql_injection` | SQLi theory and test vectors |
| SSRF | `/skill ssrf` | Server-side request forgery, cloud metadata |
| Subdomain Takeover | `/skill subdomain_takeover` | Dangling DNS, unclaimed resources |
| XSS | `/skill xss` | Cross-site scripting -- reflected, stored, DOM |
| XXE | `/skill xxe` | XML external entity injection |

### Tooling (9 skills)

| Skill | `/skill` command | Description |
|-------|-----------------|-------------|
| ffuf | `/skill ffuf` | Fuzzing syntax, matcher/filter strategy |
| httpx | `/skill httpx` | HTTP probing, fingerprinting, automation output |
| katana | `/skill katana` | Web crawling and URL discovery |
| naabu | `/skill naabu` | Port scanning syntax and patterns |
| nmap | `/skill nmap` | Network scanning flags and scripts |
| nuclei | `/skill nuclei` | Template-based vulnerability scanning |
| semgrep | `/skill semgrep` | Static analysis rules and patterns |
| sqlmap | `/skill sqlmap` | SQL injection automation flags |
| subfinder | `/skill subfinder` | Subdomain enumeration |

### Scan Modes (3 skills)

| Skill | `/skill` command | Description |
|-------|-----------------|-------------|
| Deep Scan | `/skill deep` | Thorough, slow scan methodology |
| Quick Scan | `/skill quick` | Fast reconnaissance approach |
| Standard Scan | `/skill standard` | Balanced scan methodology |

### Frameworks (3 skills)

| Skill | `/skill` command | Description |
|-------|-----------------|-------------|
| FastAPI | `/skill fastapi` | FastAPI-specific attack surfaces |
| NestJS | `/skill nestjs` | NestJS-specific attack surfaces |
| Next.js | `/skill nextjs` | Next.js-specific attack surfaces |

### Technologies (2 skills)

| Skill | `/skill` command | Description |
|-------|-----------------|-------------|
| Firebase / Firestore | `/skill firebase_firestore` | Firebase misconfigurations |
| Supabase | `/skill supabase` | Supabase-specific attack surfaces |

### Protocols (1 skill)

| Skill | `/skill` command | Description |
|-------|-----------------|-------------|
| GraphQL | `/skill graphql` | GraphQL introspection, injection, DoS |

### Coordination (1 skill)

| Skill | `/skill` command | Description |
|-------|-----------------|-------------|
| Root Agent | `/skill root_agent` | Multi-agent coordination patterns |

---

## Community Chat Skills

A growing collection of ready-to-use Chat Skill reference files contributed by the community. Each one is a reference doc you can upload via **Global Settings > Chat Skills** and inject on demand with `/skill <name>`.

| Skill | Author | Category | Focus |
|-------|--------|----------|-------|
| **[Authentication & JWT](https://github.com/samugit83/redamon/blob/master/agentic/skills/vulnerabilities/authentication_jwt.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Vulnerabilities | JWT attacks, session hijacking, auth bypass |
| **[Broken Function-Level Authorization](https://github.com/samugit83/redamon/blob/master/agentic/skills/vulnerabilities/broken_function_level_authorization.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Vulnerabilities | BFLA detection and exploitation |
| **[Business Logic](https://github.com/samugit83/redamon/blob/master/agentic/skills/vulnerabilities/business_logic.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Vulnerabilities | Logic flaws, workflow bypass, price manipulation |
| **[CSRF](https://github.com/samugit83/redamon/blob/master/agentic/skills/vulnerabilities/csrf.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Vulnerabilities | Cross-site request forgery testing |
| **[IDOR](https://github.com/samugit83/redamon/blob/master/agentic/skills/vulnerabilities/idor.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Vulnerabilities | Insecure direct object reference testing |
| **[Information Disclosure](https://github.com/samugit83/redamon/blob/master/agentic/skills/vulnerabilities/information_disclosure.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Vulnerabilities | Sensitive data exposure, debug endpoints |
| **[Insecure File Uploads](https://github.com/samugit83/redamon/blob/master/agentic/skills/vulnerabilities/insecure_file_uploads.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Vulnerabilities | Upload bypass, web shell deployment |
| **[Mass Assignment](https://github.com/samugit83/redamon/blob/master/agentic/skills/vulnerabilities/mass_assignment.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Vulnerabilities | Parameter pollution, hidden field injection |
| **[Open Redirect](https://github.com/samugit83/redamon/blob/master/agentic/skills/vulnerabilities/open_redirect.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Vulnerabilities | URL redirection abuse |
| **[Path Traversal / LFI / RFI](https://github.com/samugit83/redamon/blob/master/agentic/skills/vulnerabilities/path_traversal_lfi_rfi.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Vulnerabilities | File inclusion and directory traversal |
| **[Race Conditions](https://github.com/samugit83/redamon/blob/master/agentic/skills/vulnerabilities/race_conditions.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Vulnerabilities | TOCTOU, concurrency exploits |
| **[RCE](https://github.com/samugit83/redamon/blob/master/agentic/skills/vulnerabilities/rce.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Vulnerabilities | Remote code execution vectors |
| **[SQL Injection](https://github.com/samugit83/redamon/blob/master/agentic/skills/vulnerabilities/sql_injection.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Vulnerabilities | SQLi theory and test vectors |
| **[SSRF](https://github.com/samugit83/redamon/blob/master/agentic/skills/vulnerabilities/ssrf.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Vulnerabilities | Server-side request forgery, cloud metadata |
| **[Subdomain Takeover](https://github.com/samugit83/redamon/blob/master/agentic/skills/vulnerabilities/subdomain_takeover.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Vulnerabilities | Dangling DNS, unclaimed resources |
| **[XSS](https://github.com/samugit83/redamon/blob/master/agentic/skills/vulnerabilities/xss.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Vulnerabilities | Cross-site scripting -- reflected, stored, DOM |
| **[XXE](https://github.com/samugit83/redamon/blob/master/agentic/skills/vulnerabilities/xxe.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Vulnerabilities | XML external entity injection |
| **[ffuf](https://github.com/samugit83/redamon/blob/master/agentic/skills/tooling/ffuf.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Tooling | Fuzzing syntax, matcher/filter strategy |
| **[httpx](https://github.com/samugit83/redamon/blob/master/agentic/skills/tooling/httpx.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Tooling | HTTP probing, fingerprinting, automation output |
| **[katana](https://github.com/samugit83/redamon/blob/master/agentic/skills/tooling/katana.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Tooling | Web crawling and URL discovery |
| **[naabu](https://github.com/samugit83/redamon/blob/master/agentic/skills/tooling/naabu.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Tooling | Port scanning syntax and patterns |
| **[nmap](https://github.com/samugit83/redamon/blob/master/agentic/skills/tooling/nmap.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Tooling | Network scanning flags and scripts |
| **[nuclei](https://github.com/samugit83/redamon/blob/master/agentic/skills/tooling/nuclei.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Tooling | Template-based vulnerability scanning |
| **[semgrep](https://github.com/samugit83/redamon/blob/master/agentic/skills/tooling/semgrep.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Tooling | Static analysis rules and patterns |
| **[sqlmap](https://github.com/samugit83/redamon/blob/master/agentic/skills/tooling/sqlmap.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Tooling | SQL injection automation flags |
| **[subfinder](https://github.com/samugit83/redamon/blob/master/agentic/skills/tooling/subfinder.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Tooling | Subdomain enumeration |
| **[Deep Scan](https://github.com/samugit83/redamon/blob/master/agentic/skills/scan_modes/deep.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Scan Modes | Thorough, slow scan methodology |
| **[Quick Scan](https://github.com/samugit83/redamon/blob/master/agentic/skills/scan_modes/quick.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Scan Modes | Fast reconnaissance approach |
| **[Standard Scan](https://github.com/samugit83/redamon/blob/master/agentic/skills/scan_modes/standard.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Scan Modes | Balanced scan methodology |
| **[FastAPI](https://github.com/samugit83/redamon/blob/master/agentic/skills/frameworks/fastapi.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Frameworks | FastAPI-specific attack surfaces |
| **[NestJS](https://github.com/samugit83/redamon/blob/master/agentic/skills/frameworks/nestjs.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Frameworks | NestJS-specific attack surfaces |
| **[Next.js](https://github.com/samugit83/redamon/blob/master/agentic/skills/frameworks/nextjs.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Frameworks | Next.js-specific attack surfaces |
| **[Firebase / Firestore](https://github.com/samugit83/redamon/blob/master/agentic/skills/technologies/firebase_firestore.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Technologies | Firebase misconfigurations |
| **[Supabase](https://github.com/samugit83/redamon/blob/master/agentic/skills/technologies/supabase.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Technologies | Supabase-specific attack surfaces |
| **[GraphQL](https://github.com/samugit83/redamon/blob/master/agentic/skills/protocols/graphql.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Protocols | GraphQL introspection, injection, DoS |
| **[Root Agent](https://github.com/samugit83/redamon/blob/master/agentic/skills/coordination/root_agent.md)** | [@blackkhawkk](https://github.com/blackkhawkk) | Coordination | Multi-agent coordination patterns |

**How to use:** Click any skill above, download the `.md` file, then go to **Global Settings > Chat Skills** and upload it. Or simply click **Import from Community** in the Chat Skills tab (or from the skill picker in the chat) to import all 36 at once.

**How Chat Skills differ from Community Agent Skills**: The [Community Agent Skills](Agent-Skills#community-skills) section lists phase-aware attack **workflows** (step-by-step procedures the agent follows end-to-end). Community Chat Skills listed here are **reference docs** -- tool guides, vulnerability theory, framework notes -- designed for on-demand injection, not classification-driven workflows.

See [Agent Skills > Community Skills](Agent-Skills#community-skills) for workflow-style community contributions.

### Share Your Chat Skills with the Community

Built a useful reference doc? Share it!

**How to contribute:**

1. Create your `.md` file following the [Writing a Chat Skill File](#writing-a-chat-skill-file) format
2. Test it in your RedAmon instance by uploading it via Global Settings > Chat Skills
3. Fork the repo and add your `.md` file to `agentic/skills/<category>/`
4. Open a Pull Request with a short description

---

## Complete Skill System Comparison

RedAmon has three types of skills. This table compares all three across every dimension:

| Aspect | Built-in Agent Skills | User Agent Skills | Chat Skills |
|--------|----------------------|-------------------|-------------|
| **Count** | 6 fixed (CVE, SQLi, XSS, Brute Force, Phishing, DoS) | Up to 20 per user | Up to 50 per user + 36 defaults |
| **Storage** | Python code + prompt templates | Postgres (`UserAttackSkill` table) | Postgres (`UserChatSkill` table) + `.md` files on disk |
| **Creation** | Developer adds code | User uploads `.md` via Global Settings > Agent Skills | User uploads `.md` via Global Settings > Chat Skills, or imports defaults |
| **Activation** | Always active (toggled per project) | Toggled per project in Agent Skills tab | On demand via `/skill <name>` or skill picker in chat |
| **Classification** | Yes -- classifier picks skill as `attack_path_type` | Yes -- classifier picks as `user_skill:<id>` | No -- classifier is unaware |
| **Phase-aware** | Yes -- different prompts per phase (informational / exploitation / post-exploitation) | Yes -- same pipeline via `_resolve_user_skill()` | No -- full content injected as-is regardless of phase |
| **Tool routing** | Yes -- each skill enables/disables specific tools | Partial -- uses generic exploitation tools | No -- no tool impact |
| **RoE awareness** | Yes -- excluded when RoE forbids them (e.g. DoS blocked if `ROE_ALLOW_DOS=false`) | Inherited (classification respects RoE) | No -- always available |
| **Persistence** | Entire session (all think loop iterations) | Entire session | Until changed or removed by the user |
| **Token cost** | Efficient (only classified skill injected) | Efficient (only classified skill injected) | Efficient (only injected when user activates) |
| **Content type** | Multi-template (tools + payloads + workflow + verification steps) | Free-form attack workflow with phase steps | Reference doc (flags, theory, test vectors, patterns) |
| **Best for** | Core attack methodologies with deep tool integration | Custom attack procedures the agent follows step by step | Quick reference, tool syntax, vulnerability guides, framework notes |
| **Injection point** | `get_phase_tools()` in `prompts/__init__.py` -- inside the ReAct system prompt | Same pipeline -- `_resolve_user_skill()` | Guidance queue via WebSocket (`SKILL_INJECT`) or prepended to query text |
| **Settings key** | `ATTACK_SKILL_CONFIG.builtIn` | `ATTACK_SKILL_CONFIG.user` + `USER_ATTACK_SKILLS` | N/A (user-scoped, on demand) |
| **Prisma model** | `attack_skill_config` (JSON field on Project) | `UserAttackSkill` table | `UserChatSkill` table |
| **Where managed** | Project Settings > Agent Skills | Global Settings > Agent Skills | Global Settings > Chat Skills |
| **Community folder** | N/A | `agentic/community-skills/` | `agentic/skills/` |
| **Workflow example** | Phase 1: Identify injection surfaces. Phase 2: Run sqlmap with configured level/risk. Phase 3: Extract data, attempt OS shell. | User-written phases and steps tailored to a specific technique | Here are the ffuf flags, here is the syntax, here are common patterns |

### When to use which

| Scenario | Use |
|----------|-----|
| "Test for XSS on this web app" | **Agent Skill** -- the agent needs a full workflow with phases |
| "What ffuf flags should I use for vhost fuzzing?" | **Chat Skill** -- quick reference for tool syntax |
| "Exploit SSRF to access cloud metadata" | **Agent Skill** -- step-by-step exploitation workflow |
| "The target uses Next.js, load the framework guide" | **Chat Skill** -- framework-specific knowledge |
| "Run a deep scan on this target" | **Chat Skill** -- scan mode reference |
| "Try SQL injection on the login form" | **Agent Skill** -- built-in SQLi workflow handles this |
| "I need to test for race conditions" | Upload as **Agent Skill** if you have a full workflow; use **Chat Skill** for quick theory reference |

---

## Next Steps

- **[Agent Skills](Agent-Skills)** -- full guide to built-in and user attack workflows
- **[AI Agent Guide](AI-Agent-Guide)** -- the AI agent chat interface, phases, and tools
- **[Global Settings](Global-Settings)** -- configure LLM providers, API keys, and skills
