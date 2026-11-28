<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/recon-presets](https://www.redamon.org/docs/recon-presets)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Recon & Project Presets

<a href="https://www.redamon.org/how-the-recon-pipeline-works"><img height="30" src="https://img.shields.io/badge/%E2%96%B6_Interactive_Walkthrough-Inside_the_Recon_Pipeline-A01025?style=for-the-badge&labelColor=000000" alt="Interactive walkthrough: Inside the Recon Pipeline"/></a>

RedAmon has two preset systems that let you skip manual configuration:

1. **Built-in Recon Presets** -- curated recon pipeline configurations covering common scenarios from quick bug bounty scans to full-scale network audits. These configure only recon tool parameters (the settings on the Recon Pipeline tabs)
2. **My Project Presets** -- save your entire project configuration (recon pipeline, agent behavior, tool matrix, agent skills, CypherFix, and all other settings) as a reusable preset, then load it on any future project. Includes AI-generated presets via natural language

---

## Quick Start

1. Open a project form (a new one, or an existing one from **Ops Config** in the top bar) and click the **Recon Preset** tab (lightning bolt icon) in the Recon Pipeline tab group
2. Browse the **Built-in Recon Presets** grid and click a preset card
3. Click **Select** and confirm -- all recon tabs update instantly, and on an existing project the change is saved straight away. Target fields (domain, IPs, subdomains) are preserved

<!-- Screenshot: recon-preset-tab.png -- Project form tab bar showing the "Recon Preset" tab with lightning bolt icon, plus "Load Preset" and "Save as Preset" buttons -->
![Recon Preset Tab](images/recon-preset-tab.png)

---

## Built-in Presets

The built-in library is a card grid, one card per preset in the [reference table](#built-in-preset-reference) below. Each card shows an icon, name, and short description. Click a card to see the full description with detailed sections explaining the goal, target audience, what the preset enables/disables, and how it works.

<!-- Screenshot: recon-preset-builtin.png -- The built-in presets drawer showing preset cards with icons, names, and short descriptions -->
![Built-in Presets](images/recon-preset-builtin.png)

### How Built-in Presets Work

- **Click a card** to view its full description in the detail panel
- **Click "Select"** to apply the preset to the current project form
- A confirmation dialog appears first: the project's current settings are **discarded** and replaced with the preset's
- The preset overwrites all recon tool settings (modules, thresholds, toggles); every setting it does not define goes back to its default. It **never touches** target-specific fields (domain, subdomains, IP list, and an IP project's [Hostnames on target IPs](Creating-a-Project#hostnames-on-target-ips) policy)
- **A preset never sets Hostnames on target IPs.** That policy is scope, so an IP project keeps its mode whatever preset you load, and a preset's Shodan reverse DNS or vhost graph-candidate toggles stay forced off while the mode forbids them. Two built-in IP presets count on hostnames found on the target IPs: **Internal Network & Active Directory** and **Network Perimeter - Large Scale**. Loaded into an IP project set to **IP only** (the default), they look up no hostname, and the drawer says so (MCP `apply_recon_preset` returns the same note). To get the names, choose **Record hostnames** or a scanning mode in the Target section
- On an existing project the new settings are **saved immediately** -- there is no need to click Update Settings. On a new project they are saved when you create it
- An **"Applied"** badge appears on the project form showing which preset is active
- You can still override any individual setting after applying a preset
- JS analysis is switched on by a preset's **JS Recon** toggle (`jsReconEnabled`), never by a scan module: no preset lists `js_recon` in its scan modules. A preset or project saved earlier with that entry still loads and saves; the entry simply does nothing


### Built-in Preset Reference

| # | Preset | Focus |
|---|--------|-------|
| 1 | **Full Pipeline - Active Only** | Every active tool maxed out, all passive sources disabled. Maximum noise, maximum coverage |
| 2 | **Full Pipeline - Passive Only** | Zero packets to target. Maximum intelligence from third-party sources, archives, and passive databases only |
| 3 | **Full Pipeline - Maximum** | Every tool enabled with every parameter pushed to the limit. The longest, most thorough scan possible |
| 4 | **Bug Bounty - Quick Wins** | Fast, lightweight scan for low-hanging fruit. Get actionable results in under 15 minutes |
| 5 | **Bug Bounty - Deep Dive** | Thorough single-target assessment. Deep crawling, JS analysis, all Nuclei severities, balanced to avoid IP bans |
| 6 | **API Security Audit** | Focused on REST/GraphQL API surface. Kiterunner, OpenAPI auto-discovery, Arjun, ffuf with API extensions, Nuclei API tags |
| 7 | **GraphQL Recon** | Laser-focused on GraphQL endpoints. Native scanner + graphql-cop (12 checks), JsRecon for JS-extracted endpoints, introspection + mutation + DoS probes |
| 8 | **Infrastructure Mapper** | Network perimeter mapping. Full port scanning, service detection, banner grabbing, Shodan enrichment, CVE lookup |
| 9 | **OSINT Investigator** | Maximum passive intelligence from all 10 OSINT providers, archives, and public databases. No active scanning |
| 10 | **Web App Pentester** | Web application focused. Aggressive crawling, directory fuzzing with recursion, parameter discovery, Nuclei DAST with all severities |
| 11 | **JS Secret Miner** | Deep JS analysis pipeline. Maximize JS file discovery, extract secrets, endpoints, and source maps |
| 12 | **Subdomain Takeover Hunter** | Maximize subdomain discovery and detect takeover opportunities. All subdomain tools at high limits, httpx CNAME probing, Nuclei takeover templates |
| 13 | **Stealth Recon** | Minimal detection footprint. Passive tools preferred, extremely low rate limits on active probes |
| 14 | **CVE Hunter** | Find known CVEs through port scanning, service detection, Nuclei templates, and passive CVE sources |
| 15 | **Red Team Operator** | Balanced stealth with targeted active validation. Connect scan, throttled probes, critical-only Nuclei, full OSINT enrichment |
| 16 | **Directory & Content Discovery** | Maximize hidden content discovery. ffuf with deep recursion, Kiterunner for API routes, deep crawling, GAU historical URLs |
| 17 | **Cloud & External Exposure** | Cloud-focused security assessment. OSINT providers for cloud-exposed services, TLS probes, security checks for cloud misconfigs |
| 18 | **Compliance & Header Audit** | Security posture validation. httpx with all header probes, TLS analysis, SPF/DMARC/DNSSEC checks, Nuclei misconfig scanning |
| 19 | **Secret & Credential Hunter** | Go beyond JS -- find secrets everywhere. Deep JS analysis, GAU for historical files, ffuf with sensitive extensions, Nuclei exposure/token detection |
| 20 | **Parameter & Injection Surface** | Maximize parameter discovery for injection testing. Arjun all methods, ParamSpider, GAU, Katana paramsOnly, Nuclei DAST with injection tags |
| 21 | **DNS & Email Security** | DNS infrastructure and email security audit. Full subdomain enumeration, WHOIS, SPF/DMARC/DNSSEC checks, zone transfer detection, SMTP open relay testing |
| 22 | **Network Perimeter - Large Scale** | Large-scale network scanning. Masscan at 10k pps, Naabu verification, Nmap service detection, banner grabbing, Shodan + Censys enrichment |
| 23 | **Internal Network & Active Directory** | Local/private network reconnaissance (RFC1918, Active Directory). Port scan tuned to AD and internal service ports (SMB/LDAP/Kerberos/RDP/WinRM/DB), Nmap NSE service + script scan, banner grabbing. Public OSINT and subdomain enumeration are off because they return nothing for private IPs |
| 24 | **AI / LLM Surface Recon** | Full pipeline with every AI/LLM/MCP signal turned on, plus the active AI Surface Recon module at full coverage. Maps the entire AI attack surface |
| 25 | **Web Cache Poisoning** | Laser-focused on web cache poisoning and deception. WCVS breadth sweep + native 5-phase confirmation (reflected + non-reflective differential), framework packs (Next.js/Nuxt/Remix), behavioral silent-cache detection |
| 26 | **Supply Chain Audit** | Laser-focused on malicious and vulnerable dependencies. Black-box harvest of the package set the target actually serves (source maps, imports, detected technologies), verdicted against the offline OSV database. No manifest needed, no extra traffic |


**OpenAPI import in the built-in presets.** OpenAPI is on by default with
Auto-discover off. Six presets turn Auto-discover on, so they also look for
specification documents on live hosts: Full Pipeline - Maximum, Bug Bounty -
Deep Dive, API Security Audit, Web App Pentester, Directory & Content Discovery,
and AI / LLM Surface Recon. Eleven presets turn OpenAPI off because they send no
traffic to web applications or focus elsewhere: Full Pipeline - Passive Only,
Stealth Recon, OSINT Investigator, DNS & Email Security, Infrastructure Mapper,
Network Perimeter - Large Scale, Internal Network & Active Directory, Cloud &
External Exposure, Subdomain Takeover Hunter, Compliance & Header Audit, and
Supply Chain Audit. The others keep the defaults.

**JS Recon's TruffleHog engine in the built-in presets.** Every preset sets the
[TruffleHog switch](JS-Reconnaissance#the-trufflehog-engine) explicitly. Seven
presets turn JS Recon on and TruffleHog with it: Full Pipeline - Active Only,
Full Pipeline - Maximum, Bug Bounty - Deep Dive, GraphQL Recon, JS Secret Miner,
Secret & Credential Hunter, and AI / LLM Surface Recon. Supply Chain Audit runs
JS Recon with its secret rules and TruffleHog off, since it is not a secret hunt.
The other eighteen leave JS Recon off, so TruffleHog is off there too.

---

## My Project Presets (User-Saved)

Unlike built-in presets which only configure recon tools, **user project presets save your entire project configuration** -- recon pipeline, agent behavior, tool matrix, agent skills, CypherFix settings, and everything else. This lets you create and reuse complete project templates across different targets.

Presets are stored per-user in the database and available across all your projects.

### Saving a Preset

1. Configure a project form with all the settings you want (recon, agent, skills, etc.)
2. Click **"Save as Preset"** in the form header bar
3. Enter a **name** (required) and optional **description**
4. Click **Save**

<!-- Screenshot: recon-preset-save.png -- The "Save as Preset" modal with name and description fields -->
![Save as Preset](images/recon-preset-save.png)

**What gets saved:** every project setting in the settings registry (about 630 of them) -- recon pipeline configuration, agent behavior, tool matrix, agent skills, CypherFix settings, GVM scan config, integration settings, and everything else in the form -- minus the excluded classes below. A setting the form has not loaded yet is saved at its default, so a preset saved while creating a project is as complete as one saved from an existing project.

**What is excluded:** these classes of column never ride along in either direction -- a preset never CAPTURES them and never APPLIES them, so a preset saved before this rule shipped cannot carry them either.

| Class | Why |
|---|---|
| **The scope and uploaded files** -- target domain, subdomain list, IP mode, target IPs, an IP project's hostname policy (`ipHostname*`), the domain batch, domain-ownership verification, the target guardrail, the other scans' targets (GitHub org, GVM targets, supply-chain repository / org and input mode), project name and description, every uploaded wordlist, template and document | A preset that carried them would point a second project at the first one's scope, or at a file only the first one uploaded |
| **The whole engagement** -- its LIMITS (the rate ceiling, the never-touch hosts, the scanning window, the agent's denylists), its RECORD (the client name, the contacts, the dates, the document text), its kind and its identity header | A limit belongs to ONE engagement, not to a reusable configuration. Loading a preset from project A into project B used to overwrite B's rate ceiling and exclusion list with A's, and copy A's client contact details across |
| **Credentials** -- the CypherFix GitHub token, the GraphQL auth value, the phishing SMTP config, the ownership token | A per-target credential applied to another project would be sent to a target it was never issued for |
| **The project row itself** -- id, owner, timestamps, activation state | Not settings. A preset carrying the project id made the receiving project's next save try to rewrite its key |
| **Switches that are not scan configuration** -- *Allow MCP Sandbox Commands* and *Update Graph DB* | A preset resets every setting it does not name to its default, and both default to ON. When presets carried them, loading ANY preset silently switched the MCP sandbox back on for a project where you had turned it off |

The excluded set is built from **registry queries**, not a list of column names. That distinction is load-bearing: these columns are still called `roe*` and will stay called that, but they no longer mean "the RoE block" -- fifteen of them became ordinary settings and the rest became the contract. A guard written as a name-prefix match would survive that reclassification by accident, so reclassifying a field or renaming a column moves this boundary with it automatically.

### Loading a Preset

There are two ways to load a saved preset:

- **"Load Preset" button** in the form header bar -- opens a side drawer listing your saved presets
- **"My Recon Presets" tab** in the Recon Preset modal -- shows your presets alongside the built-in library

Click a preset to load it. RedAmon reads the preset first, then asks: the confirmation dialog warns that the project's current settings will be discarded and replaced, and, when the project has a [Rules of Engagement](Rules-of-Engagement) document, names every setting the document set that this preset would change. Replacing or removing the document later keeps those settings as the preset left them, because they were changed after the document applied. On confirm, every setting takes the preset's value, and any setting the preset does not store (one added after it was saved, or one an AI-generated preset left out) goes back to its default, so the result never depends on what was configured before. Both recon and non-recon tabs are updated; the excluded classes above are left exactly as they were.

On an existing project the loaded settings are **saved immediately**. Only the preset's settings are written: an unsaved edit to the target or the RoE stays unsaved. On a new project they are saved when you create it. The save is checked against the project's version like **Update Settings** below: if a RoE was replaced, or an MCP agent wrote a setting, since you opened the page, the preset is loaded into the form but **not saved**, and the alert says so. Reload, then load the preset again.

If something else changed the project while you had the settings page open (an MCP agent, or you in another tab), **Update Settings** stops with *This project changed since you opened it (possibly by an MCP agent). Reload to see the current settings.* instead of overwriting that change with the values your page loaded. Reload, then make your edit again. Uploading a file from inside the form does not trigger it.

While the project's saved settings still match the loaded preset, a **Preset applied** badge with a check mark and the preset's name shows at the right end of the tab bar. Change any preset setting and save (Update Settings, a workflow toggle, or an MCP write) and the badge disappears; the target, the RoE and the project name do not count, because they are not part of a preset.

The badge follows the preset it names. Rename one of your presets and the badge on every project that loaded it shows the new name; delete it and those badges go away, while the projects keep their settings. Changing a preset's values leaves the badge where it is: it says the project still holds what loading that preset produced. A badge from before this release keeps the name it was written with, and one that disappeared when two settings left presets (the MCP sandbox switch and graph writes) shows again.

<!-- Screenshot: recon-preset-my-presets.png -- The "My Recon Presets" tab showing saved presets with name, description, date, and the "Generate with AI" button -->
![My Recon Presets](images/recon-preset-my-presets.png)

### Presets an agent wrote

An MCP agent holding *Manage your recon preset library* can create, change and delete your presets, and one holding *Apply a recon preset to a project* can load a preset into a project the way the form does (see [MCP Server](MCP-Server#recon-presets-list-create-update-delete-and-apply_recon_preset)). A preset an agent wrote last shows an **Edited by an MCP agent** badge, with the token's prefix, in both lists, until a person saves over it. Check what such a preset holds before you load it.

With more than 10 saved presets, both lists show a **Filter by name** box, and the most recently changed preset is listed first.

### Deleting a Preset

Click the **trash icon** on any user preset card. A confirmation dialog appears before the preset is permanently deleted. Projects that loaded it keep their settings and lose only its **Preset applied** badge.

---

## AI-Generated Presets

Describe your scanning goals in natural language and let an LLM generate a validated recon configuration for you. The AI generates **recon pipeline parameters only** (not agent or CypherFix settings). Once saved, the generated preset is stored in your My Project Presets collection and can be loaded like any other user preset.

This feature requires at least one [AI Model Provider](AI-Model-Providers) configured in Global Settings. It runs on your **Recon preset generator** model, chosen once for your account in [Models by feature](Global-Settings#models-by-feature) and run on your own keys; the first time you press **Generate**, you are asked to choose one. AWS Bedrock models cannot be used here and are not offered.

### Step 1: Describe Your Goals

1. Open the **My Recon Presets** tab in the Recon Preset modal
2. Click **"Generate with AI"** (sparkle icon)
3. Type a natural language description of what you want to scan and how

The badge above the text box reads **Model: X · Change**: your Recon preset generator model, with a link to switch it. Example prompts:

- *"Fast passive scan focused on subdomain discovery and OSINT, no active probing"*
- *"Deep web app pentest with full crawling, directory fuzzing, and Nuclei on all severities"*
- *"Stealth mode: minimal noise, only passive tools, no port scanning"*
- *"API-focused scan: enable Kiterunner, Arjun on all methods, ffuf with API extensions, disable crawling and OSINT"*
- *"Bug bounty quick scan for a single target -- subdomain enum, httpx, Katana shallow crawl, Nuclei critical+high only, finish in under 15 minutes"*
- *"Cloud exposure audit: all OSINT providers maxed out, httpx with ASN and CDN detection, TLS analysis, security header checks, Nuclei cloud and misconfig templates"*
- *"Secret hunting: enable JS recon with all modules, GAU for historical URLs, ffuf with sensitive file extensions (.env, .bak, .conf), Nuclei exposure and token templates"*
- *"Large network perimeter scan for /24 CIDR: Masscan at high rate for port discovery, Naabu verification, Nmap service detection, banner grabbing, Shodan and Censys enrichment, CVE lookup"*

<!-- Screenshot: recon-preset-generate-describe.png -- AI generation modal on the Describe step with textarea and model badge -->
![Generate Preset - Describe](images/recon-preset-generate-describe.png)

### Step 2: Review & Save

After generation, a review screen shows:

- **Enabled tools** (green tags) -- tools the preset turns on
- **Disabled tools** (grey tags) -- tools explicitly turned off
- **Tuned parameters** -- count of numeric/threshold parameters adjusted

Enter a **name** (required) and optional **description**, then click **"Save Preset"** to add it to your My Project Presets collection. Click **"Regenerate"** to go back and try a different description.

<!-- Screenshot: recon-preset-generate-review.png -- Review step showing enabled/disabled/tuned summary with name and description fields -->
![Generate Preset - Review](images/recon-preset-generate-review.png)

### Validation

All AI-generated presets are validated through a strict pipeline:

1. The LLM output is parsed as JSON (markdown fences are stripped automatically)
2. Every parameter is validated against a **Zod schema** covering every recon-pipeline parameter
3. Unknown keys are stripped to prevent prompt injection
4. Type coercion handles numbers and booleans from the LLM response
5. If validation fails, the error details are shown so you can adjust your prompt

---

## How Presets Work

- **Built-in recon presets** store a partial configuration covering only recon pipeline parameters. Any parameter not in the preset keeps its server default. They are read-only and ship with the application
- **User project presets** store all project settings (recon + agent + skills + CypherFix + everything else), minus target identity, uploaded files and the entire engagement. They are stored per-user in PostgreSQL and can be created, loaded, and deleted at any time
- **AI-generated presets** produce recon-only parameters (validated against a 328-parameter Zod schema), then get saved into the user preset collection like any manually saved preset
- **Loading merges** preset values over server defaults, then applies to the form. Target fields and the engagement are never overwritten, at capture OR at apply
- `extractPresetSettings()` strips the excluded columns before saving; `stripExcludedOnApply()` strips them again when a preset is loaded. Both, not either: the first stops new presets carrying them, the second neutralises every preset saved before the rule existed
- **The engagement's own defaults never reach the form either.** `/api/projects/defaults` deliberately emits no engagement limit, because a limit is a property of one engagement rather than of the installation. Applying a preset resets every field that appears in that payload, so a default there would zero a configured rate ceiling and empty an exclusion list on every preset apply

---

## Next Steps

- [Creating a Project](Creating-a-Project) -- full project form walkthrough
- [Running Reconnaissance](Running-Reconnaissance) -- the parallelized scanning pipeline
- [Project Settings Reference](Project-Settings-Reference) -- the project parameters explained, section by section; the generated [Project Settings Registry](Project-Settings-Registry) lists every one
- [AI Model Providers](AI-Model-Providers) -- set up LLM providers for AI-generated presets
