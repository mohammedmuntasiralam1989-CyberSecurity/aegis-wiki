<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/creating-a-project](https://www.redamon.org/docs/creating-a-project)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Creating a Project

Projects are the core organizational unit in RedAmon. Each project represents a single target — either a **domain** or a set of **IP addresses / CIDR ranges** — and contains all the configuration for how to scan, analyze, and test it. This page walks you through creating a project with the 16-tab configuration form.

---

## Starting a New Project

1. Make sure you have a **user selected** (see [Identity & Access Management](Identity-and-Access-Management))
2. On the **Projects** page, click the **"New Project"** button in the top-right area
3. You'll be taken to the **New Project** form at `/projects/new`

<!-- Screenshot: 03-create-project.png — The New Project form showing the Target & Modules tab with the project name, target domain, and scan module fields -->
![Create Project](images/03-create-project.png)

---

## The Project Form: 17 Tabs

The project form is organized into **17 tabs** across five groups (**Recon Pipeline**, **Scope**, **AI Agent**, **Remediation**, **Logs**), each controlling a different aspect of the scanning, analysis, and agent pipeline. Default values are loaded automatically from the server -- you only need to fill in the required fields and adjust what you want. Once the project exists, the same form opens from **Ops Config** in the top bar.

The **Recon Pipeline** group offers two views:

- **Tab View** -- the traditional tabbed interface with collapsible sections for each tool
- **Workflow View** -- an interactive visual pipeline diagram showing all modules, data flows, and dependencies

Toggle between them using the icons at the left edge of the Recon Pipeline group. See [Recon Pipeline Workflow](Recon-Pipeline-Workflow) for the full guide.

<!-- Screenshot: 04-project-form-tabs.png -- Close-up of the tab headers grouped as: Recon Pipeline (with view toggle, Recon Preset, Target & Modules, Discovery & OSINT, Port Scanning, HTTP Probing, Resource Enumeration, JS Recon, Vulnerability Scanning, CVE & MITRE, Security Checks), Other Scans, Scope (RoE), AI Agent (Agent Behaviour, Tool Matrix, Agent Skills), Remediation (CypherFix), Logs (Logging) -->
![Project Form Tabs](images/04-project-form-tabs.png)

> For the parameters explained, see the [Project Settings Reference](Project-Settings-Reference); the generated [Project Settings Registry](Project-Settings-Registry) lists every one.

---

### Tab 1: Engagement Record (Scope)

The engagement's **contract**: who the client is, who to call, the dates, the data-handling and communication terms, the compliance frameworks, and the uploaded document itself. You type it while creating the project, or let a document fill it. Afterwards the fields are read-only, because they record what was agreed rather than how the scan runs: only replacing or removing the document changes them.

Upload a Rules of Engagement document here (`.pdf`, `.txt`, `.md`, `.docx`, up to 9 MB) and the LLM turns what it says into a **proposed** set of changes across the whole form: this record, the engagement's limits in Target & Modules, the agent's denylists in Agent Behaviour, and any tool the document constrains. You see a diff of what it would change before anything is applied. While creating a project, applying the diff fills the form and nothing is saved until you create it.

The upload stays available after the project exists, here and on the **RoE** tab of the graph dashboard. On an existing project the tab shows the current document with **Download**, **History** and **Remove RoE**, and the upload button becomes **Replace RoE**. A new document replaces the old one rather than merging with it, a removal undoes what the document changed, and in both cases confirming the review saves at once. A document can never change the target, and some agent settings it may not set at all or only tighten.

> **The limits are NOT here, and they are not fixed at creation.** A rate ceiling, a never-touch host list and a scanning window are ordinary settings in **Target & Modules**, and the agent's forbidden tools and categories are in **Agent Behaviour**. Both stay editable for the life of the project and are reachable over the API in exactly the same way. Only the record is tied to the document.

> See [Rules of Engagement](Rules-of-Engagement) for the full guide, the reasoning behind the split, what a document may not change, and when a replaced document takes effect.

---

### Tab 2: Recon Preset

Instead of configuring each recon tab manually, click the **Recon Preset** tab (lightning bolt icon) to open the preset drawer. Choose from the **built-in presets** covering common scenarios (bug bounty, stealth recon, API audit, etc.), load a previously saved preset, or generate one with AI.

Clicking "Select" applies the preset's parameters across all recon tabs. Target fields (domain, subdomains, IPs) are preserved -- only recon tool settings are changed.

> See [Recon Presets](Recon-Presets) for the full guide, including the preset reference table and AI-generated presets.

---

### Tab 3: Target & Modules

This is the only tab with **required fields**. Everything else has sensible defaults.

#### Targeting Mode

At the top of this tab, choose one of **three** targeting modes. This choice is
**locked after project creation** - you cannot switch modes on an existing project.

| Mode | Target | Use it when |
|------|--------|-------------|
| **Single Domain** (default) | one root domain plus optional subdomain prefixes | you are assessing one domain or hostname |
| **IP / CIDR** | a list of IP addresses or CIDR ranges | you only have addresses, or a private/internal range |
| **Domain batch** | a list of hostnames spanning several domains | you have many hosts across different domains to scan in one go |

All three run the **same** pipeline; they differ only in how the target is named.
Domain batch is covered in its own section [below](#domain-batch-mode).

#### Single Domain Mode (default)

| Field | Description |
|-------|-------------|
| **Project Name** | A descriptive name for your assessment (e.g., "Example Corp Q1 2026") |
| **Target Domain** | The root domain to scan (e.g., `example.com`). RedAmon checks for conflicts with existing projects |

**Target Options:**

| Field | Default | Description |
|-------|---------|-------------|
| **Subdomain Prefixes** | (empty) | Specific subdomain prefixes to scan (e.g., `www`, `api`, `mail`). Leave empty to discover all subdomains automatically |
| **Include Root Domain** | true | Also scan the target name itself, not only its subdomains. Off, `example.com` is not scanned and only the names under it are; the form says which applies under the switch. Locked after creation |
| **Stealth Mode** | false | Forces passive-only techniques. Disables active scanning, brute force, and GVM |

**Domain Ownership Verification:**

Optional feature to prove you own the target domain before scanning:

| Field | Default | Description |
|-------|---------|-------------|
| **Verify Domain Ownership** | false | Require a DNS TXT record proof before scanning starts |
| **Ownership Token** | (generated) | The token to place in a TXT record. Left empty, a new project gets its own random token on save; a token you enter is kept. An existing project keeps its stored token: one still holding the old shared placeholder `your-secret-token-here` proves nothing (anyone can publish it), so the form warns until you enter a new one |
| **TXT Record Prefix** | `_redamon-verify` | The DNS record name prefix (e.g., `_redamon-verify.example.com`) |

The record may sit on the target itself or on its registrable domain: for a
target `api.example.com`, either `_redamon-verify.api.example.com` or
`_redamon-verify.example.com` holding the token passes. Each name is asked once
per scan; if the resolver cannot answer, the scan stops with the resolver's error
rather than asking you to add a record.

#### IP/CIDR Mode

When **"Start from IP"** is enabled, domain-specific fields are hidden and replaced with:

| Field | Description |
|-------|-------------|
| **Project Name** | A descriptive name for your assessment (e.g., "AWS EC2 Audit") |
| **Target IPs / CIDRs** | IP addresses and/or CIDR ranges to scan, comma or newline separated |

**Accepted formats:**
- Individual IPv4: `192.168.1.1`
- Individual IPv6: `2001:db8::1`
- CIDR ranges: `10.0.0.0/24`, `192.168.1.0/28` (max /24 = 256 hosts per CIDR)

**What happens in IP mode:**
- Subdomain discovery does not run, and every scanner reads the expanded target IPs (after the Rules of Engagement exclusions): no packet goes to an address outside the list
- Each IP carries a placeholder name (e.g., `192-168-1-1`) that ties its nodes together in the graph; it is never sent anywhere as a hostname
- What RedAmon does with the real hostnames on those IPs is set by **Hostnames on target IPs**, [below](#hostnames-on-target-ips). The default, **IP only**, makes the scan look up none
- A mock domain node (`ip-targets.{project_id}`) is created as the graph root
- **GAU** (passive URL archives) is automatically skipped — archives index by domain, not IP
- **Domain ownership verification** is not applicable and is skipped
- All other pipeline phases run normally: port scan → HTTP probe → resource enumeration → vulnerability scan → MITRE enrichment

> **Note:** CIDR ranges like `/30` produce fewer hosts than you might expect — Python's `ip_network.hosts()` excludes the network address and broadcast address. For example, `192.168.1.0/30` (4 IPs) yields only 2 scannable hosts: `.1` and `.2`.

**Stealth Mode** remains available in IP mode.

#### Hostnames on target IPs

One server often hosts several websites, and an HTTPS site usually answers only to
its own name, sent as the TLS SNI and the HTTP `Host` header. This block, shown
only in IP mode, says what RedAmon does with the hostnames it sees on your target
IPs. Pick one of four cards; the **?** button on each (*How '...' works*) opens a
window with a diagram of what that mode does and does not do.

![The Target tab of an IP project: the target addresses, then the four Hostnames on target IPs cards (IP only marked Default, Record + scan all marked Needs confirm) with Record + scan matching selected and its Include filter below](images/ip-hostnames-mode-cards.png)

| Mode | The scan looks up hostnames | Saves them in the graph | Scans them | Confirmation |
|------|--------------------|-------------------------|------------|--------------|
| **IP only** (default) | No | No | No | No |
| **Record hostnames** | Yes | Yes | No | No |
| **Record + scan matching** | Yes | Yes | Only the names matching your filters | No |
| **Record + scan all** | Yes | Yes | Every name found, except on CDN edges | Yes; refused on third-party engagements |

In every mode, packets go to your target IPs only.

The window gives the mode in one sentence, a diagram of what it discovers, decides
and scans, the graph it leaves, and where its traffic goes. **Compare all four
modes** shows this table, and **Use this mode** selects the card (it reads **In
use** when the project already has it).

![How 'Record + scan matching' works: the one-sentence summary, the Discover, Decide and Scan diagram with the passive search of *. filters, the graph it writes (a recorded ExternalDomain linked by SEEN_ON, a scanned Subdomain under its Domain), its traffic, and the Compare all four modes button](images/ip-hostnames-mode-info.png)

- **IP only**: the scan makes no reverse-DNS or passive-DNS lookup and sends no
  hostname as SNI or Host (VHost & SNI tries only the full hostnames of your own
  custom wordlist).
  Use it for network and infrastructure tests, when the client gave you addresses
  only, on shared hosting whose sites are not yours to test, and on private ranges
  (reverse DNS and passive sources see nothing there anyway). It is also the
  fastest run.
- **Record hostnames**: RedAmon collects the names seen on each IP (every
  reverse-DNS answer, the names in the certificates the IPs serve, redirect
  targets, and the passive DNS of the OSINT sources you enabled) and saves each one
  as a grey **ExternalDomain** linked to the IP it was seen on, with its sources
  and why it was not scanned. Only the IPs are scanned. Use it for a first run on a
  new engagement, for inventory, and for third-party engagements whose
  authorization covers addresses, not names.
- **Record + scan matching**: as Record hostnames, then also scans the names
  matching **Include** and no **Exclude** entry (exclude wins). The syntax is the
  Domain batch one: `*.example.com` matches the subdomains of `example.com` (not
  `example.com` itself), `example.com` matches that host only; no IP address, no
  public suffix, at most 200 entries each, and at least one include entry. Every
  include entry passes the permanent guardrail. **Also search subdomains of the
  filter domains (passive: public sources only)**, on by default, asks crt.sh,
  HackerTarget, Subfinder and, when its API key is set, urlscan for more names
  under each `*.` entry; a name found that way passes the same rule. Below the
  filters a preview lists the names the last run found and how many the edited
  filters would scan (DNS is checked at scan time, not in the preview). Use it
  when the client owns specific domains hosted on these IPs, e.g. `*.example.com`
  and `*.example.org`. An exclude entry stops a name from being scanned, not from
  being tried as `Host`/SNI on its own target IP while VHost & SNI is on (see the
  note below); the Rules of Engagement exclusions keep a name off the wire.
- **Record + scan all**: as Record hostnames, then scans every name found, except
  the names seen on an IP that [IP Attribution](Running-Reconnaissance#ip-attribution-after-group-4)
  identified as a shared CDN or hosting edge, and none at all when IP Attribution
  did not run. Saving it needs the checkbox **I confirm every site hosted on these
  IPs is in scope**; it is refused on a third-party engagement. Use it only for
  servers that are entirely yours.

![Record + scan matching: Include *.example.com and *.example.org, Exclude legacy.example.com, the passive search box ticked, and the preview of the last run's names, which would scan 3 of 7: three matching names marked scan (DNS checked at run time), the others with matches an exclude entry, points outside your IPs or matches no include entry](images/ip-hostnames-filters-preview.png)

**When a name is scanned.** In the two scanning modes a name must pass the
permanent guardrail, your Rules of Engagement exclusions and the mode's filters.
Then, right before the scan, its A and AAAA records are looked up: it is scanned
only when it resolves and **every** address is one of your target IPs. A name that
also points to a server outside your list is never scanned ("points outside your
IPs"). A scanned name is probed on its target IP with its own name, then crawled
and vulnerability-checked like the IPs, and appears in the graph as a Subdomain
under its domain (e.g. `example.com`), with URLs like `https://app.example.com`.
Every other name stays a grey ExternalDomain with its reason. **Advanced: per-run
limits** holds **Most hostnames scanned per run** (default 100, 1-2000) and, for
Record + scan matching, **Passive search: most names kept per run** (default 500,
1-10000). The pipeline step, the reasons and the logs are described in
[Running Reconnaissance](Running-Reconnaissance#hostnames-on-target-ips-ip-mode).

> **The DNS window.** The address check runs seconds before the scan, and the
> tools resolve the name again on their own. A name whose DNS changes inside that
> window can still receive packets at its new address. A probe answer from an
> address outside your list is discarded and the check repeats on every run; if
> even that window is too much, use **Record hostnames**.

> **One lookup in every mode, IP only included.** The [Target Guardrail](#target-guardrail)
> judges an IP project by the names of its public addresses: when the project is
> created, when its targets or hostname policy are saved, and when an agent session
> starts, the agent reverse-resolves the public target addresses (one lookup per
> entry, a range by its first address) through its own resolver. This is a safety
> check, not part of the scan: it sends no packet to the targets, and the names it
> gets are not recorded or scanned. It runs only while the guardrail is on.

> **VHost & SNI sends the recorded names.** VHost & SNI is off by default. Turned
> on, in all three recording modes it tries every recorded name, scanned or not,
> as the `Host` header and SNI on the target IP it was seen on (never on a shared
> CDN edge). Only names refused by the permanent guardrail, the Rules of
> Engagement or the hostname check are never sent. Packets stay on your target
> IPs; see [VHost & SNI Enumeration](VHost-and-SNI-Enumeration#ip-mode-and-hostnames-on-target-ips).

Credentials from an auth profile are sent to the target IPs only, never to a
hostname, in every mode. **Partial recon** follows the project's mode: a hostname
typed into the partial recon modal is refused in IP only and Record hostnames.

**Changing it later.** Unlike the targeting mode, the hostname policy can be
edited after creation, in the form or over MCP (`update_project_scope`). A save is
refused while a scan or a Scan Timeline activation runs. A change that scans more
(a mode further down the table, an include entry added, an exclude entry removed,
the passive search turned on, a limit raised; IP only to Record hostnames is not
one) is a widening: the form warns when the project has enabled schedules, and the
MCP tool pauses them and, on a third-party engagement, needs an authorization
record. A narrowing marks the names earlier runs scanned and the new policy no
longer admits: they stop being targets at once. Leaving Record + scan all clears
its confirmation, so returning to it asks again.

#### Domain Batch Mode

When **Domain batch** is selected, the single-target fields are replaced with a
**Hostnames** list. Paste or upload one hostname per line (comma, semicolon, and
space separators also work), then RedAmon groups them by domain and shows the
computed groups in a preview before you save.

| Field | Description |
|-------|-------------|
| **Project Name** | A descriptive name for your assessment |
| **Hostnames** | The list of hostnames to scan, one per line (or comma/space separated). Up to 500 hostnames across 50 domains. An entry may be a wildcard - see below |

![Domain batch: ten hostnames grouped into four scope groups across two registrable domains, each row with its scan root, domain (org), mode, hosts (a seeded host, a nested wildcard covered by a broader one) and Root box, and a refused *.co.uk line with its reason](images/target-domain-batch-wildcard.png)

The preview above is the approval surface: it shows the groups the rule produced,
with each group's **scan root**, its **domain (org)** (greyed "shared with #n" when
another group already has that org), its **mode**, its hosts (seeds and "covered
by" notes on an enumerated row), a **Root** checkbox on enumerated rows and, when
ownership verification is on, an **Ownership TXT** column naming both accepted
records. What you read there is what the pipeline runs.

![With Verify Domain Ownership on, the preview adds an Ownership TXT column: a scan root below its registrable domain accepts either of two record names](images/target-domain-batch-ownership.png)

With **Verify Domain Ownership** on, each row names the TXT records that pass it:
a scan root below its registrable domain (`api.example.com` under `example.com`)
accepts either `_redamon-verify.api.example.com` or `_redamon-verify.example.com`.

**How the list is grouped - by registrable domain.** Each hostname belongs to
its **registrable domain**, the name a registrant actually owns, read from the
[Public Suffix List](https://publicsuffix.org/) (its private section included).
So `suba.sub3.domain3.com` belongs to `domain3.com`, `www.acme.co.uk` to
`acme.co.uk` (not `co.uk`), and `foo.example.co.uk` to `example.co.uk`. The list
is split into **scope groups**, one pass of the pipeline each. The preview shows
each group's **scan root** (the name the pipeline runs on) and its **domain
(org)**. A group of listed hostnames is **EXACT**: its scan root is their
registrable domain, and it scans exactly those hosts. A wildcard makes a **FULL
ENUMERATION** group whose scan root is the wildcard's own name, at any depth:
`*.api.example.com` enumerates under `api.example.com`, and its org is
`example.com` (see below). One org can therefore have several groups.

| You enter | Group | Scan root | Mode | Hosts |
|-----------|-------|-----------|------|-------|
| `sub1.domain1.com` | 1 | `domain1.com` | exact | `sub1.domain1.com` |
| `sub2.domain2.it` | 2 | `domain2.it` | exact | `sub2.domain2.it` |
| `sub3.domain3.com` | 3 | `domain3.com` | exact | `sub3.domain3.com`, `suba.sub3.domain3.com` |
| `suba.sub3.domain3.com` | | | | |
| `www.acme.co.uk` | 4 | `acme.co.uk` | exact | `www.acme.co.uk` |

A group that is just a bare registrable domain (e.g. `example.com` on its own) is
valid and scans only that one host.

**What the list refuses.** Each refused line is shown in the preview with its
reason and is never saved:
- a public suffix itself (`co.uk`, `github.io`), where anyone can register names;
- a wildcard on a public suffix (`*.co.uk`, `*.github.io`, `*.com.vn`), which would
  enumerate everyone registered under it;
- an IP address (use IP mode);
- a malformed wildcard (`a*.example.com`) or a line that is not a hostname.

> **Upgrading from 7.1.0.** Older releases grouped by the last two labels, so a
> saved `foo.example.co.uk` sat in a `co.uk` group; it now groups under
> `example.co.uk`. The project's graph still holds the old `co.uk` domain, so
> partial recon refuses to run on it ("run a full recon first") until the next
> full recon rebuilds the graph. A saved list that the current rules refuse
> (a `*.co.uk` line, say) is never scanned: a scheduled scan of it is refused,
> the schedule is paused, and the Scans tab names the lines to fix.
>
> The graph now has one domain node per registrable domain, so a single-domain
> project on `api.example.com` gets `example.com` with `api.example.com` under
> it. Until the next full recon, partial recon, GVM and AI attack-surface scans
> refuse a graph whose domain nodes are named the old way, and a saved graph
> view that names an old domain is flagged in the views list with the name to
> use instead.

**What happens when you run a Domain batch:**
- It is **one scan**, not many. The batch takes a single row in the scan queue,
  one memory reservation and one container. Stopping it stops the whole batch.
- The graph is cleared **once**, before the first group, and only when at least
  one group's scan root passes the Rules of Engagement and ownership checks (a run
  where every root is refused ends failed and clears nothing). Each group then completes
  its whole pipeline and writes its results **before the next group starts**, so
  every group accumulates into a single graph. The run produces **one** new
  version covering every domain, exactly as a single-domain scan produces one.
- **Only the hostnames you list are scanned** - subdomain discovery is off for a
  batch, including for a bare-root group. The one exception is a **wildcard**.
- **Wildcards.** Write `*.example.com` (or `*example.com`) to enumerate that
  domain: it runs the same subdomain discovery a Single Domain project runs
  (crt.sh, Subfinder, Amass, Knockpy, puredns), and everything found is scanned.
  Every other line in the same list stays literal; a plain hostname under a
  wildcard is **seeded** into the wildcard's group instead of forming its own. A
  wildcard may sit below its registrable domain (`*.api.example.com` enumerates
  only under `api.example.com`); a wildcard under another one
  (`*.v1.api.example.com` beside `*.api.example.com`) is **covered by** the
  broader one and noted on its row. It may never be a public suffix like
  `*.co.uk` or `*.github.io`.
  - Tick **Root** on that row in the preview to scan the domain itself as well
    as its subdomains. Listing the bare domain by hand does the same thing.
  - A wildcard discovers hosts the list never names, so the hostname and domain
    limits stop bounding the run. Expect **hours**, and a much larger graph.
  - Turning **Subdomain Discovery** off leaves a wildcard group with nothing to
    enumerate, so the scan refuses to run it rather than reporting an empty
    group as a success.
- **Editing the list after creation.** The hostname list stays editable from the
  project form, and the next scan rebuilds the graph against it. Adding a domain
  re-runs both guardrails, and the edit is refused while a scan is running. When
  a save widens the scope (it admits a host the saved list did not) and the
  project has enabled schedules, the form warns "N scheduled scans will run the
  wider scope"; it never pauses them, so pause a schedule in the Scans tab if
  that is not intended. Narrowing or regrouping is not a widening. Over
  MCP, `update_project_scope` edits the list only with the `project:rescope`
  scope, which no token profile ticks; every listed host runs the permanent
  guardrail, and widening a third-party engagement needs an authorization record.
  A parsed Rules of Engagement document never re-points an existing engagement.
- **Recon re-checks the groups.** The recon container reads the groups the
  webapp derived and checks each scan root against its own copy of the Public
  Suffix List: a root that is a public suffix is dropped, and a batch left with no
  usable group refuses to run rather than scanning nothing. The recon log prints
  the list's version (`[*][PSL]`) and one `[*][Scope]` line per group.
- A **failing domain does not stop the batch**; the remaining groups still run and
  the failures are listed at the end. The run only fails outright if every group
  failed.
- The recon drawer shows **Group 2/3** alongside the usual phase progress, because
  the six phases restart for each group.
- A host that one group's scan finds under **another** group's scan root (a
  certificate name, a reverse-DNS record, an archived URL) is added to the graph
  under that group's domain, not recorded as an external domain. A host under no
  scan root is an external domain, even when it shares a registrable domain with
  a group.
- **The graph has one domain node per registrable domain.** `*.api.example.com`
  and `www.example.com` both hang off `example.com`; a deeper scan root that is
  a target is a subdomain of it, marked as a scan root. Registrar data, DNS
  email checks (SPF, DMARC, DNSSEC) and threat-intel domain reports are fetched
  once per registrable domain per scan.
- **Only the listed hosts, and the root only with Root.** An exact group never
  scans a sibling that a certificate or a JavaScript file reveals, and an
  enumerated group without **Root** never scans its own name.
- **Partial recon covers every domain of the batch** in one run, with each group
  keeping its own scope (literal or wildcard). See
  [Partial Recon - Domain-batch projects](Recon-Pipeline-Workflow#domain-batch-projects-several-roots).

**Limits:** 500 hostnames and 50 domains per project. A batch holds the project's
single scan slot until every group is done, so a long list is a long scan - for a
first end-to-end run, three or four groups is plenty to confirm sequencing.

> **[Running Reconnaissance - Domain batch](Running-Reconnaissance#domain-batch-scanning-many-domains-in-one-run)** covers what to watch while a batch runs.

#### Scan Modules

A hierarchical tree of modules you can enable/disable. Disabling a parent automatically disables all children:

```
Domain Discovery (root — always on)
  └── Port Scan
       └── HTTP Probe
            ├── Resource Enumeration (Katana, GAU, Kiterunner, Arjun, OpenAPI)
            └── Vulnerability Scanning (Nuclei)
```

#### General Options

| Field | Default | Description |
|-------|---------|-------------|
| **Update Graph Database** | true | Auto-import results into Neo4j |
| **Use Bruteforce for Subdomains** | true | Enable Knockpy active subdomain brute-forcing |
| **WHOIS Max Retries** | 3 | Retry attempts for WHOIS lookups |
| **DNS Max Retries** | 3 | Retry attempts for DNS resolution |

---

### Tab 4: Discovery & OSINT

Groups all passive and active discovery tools in a single section with three sub-panels:

- **Subdomain Discovery** — passive sources (crt.sh, HackerTarget, Subfinder, Amass, Knockpy Recon) and active discovery (Knockpy Bruteforce Mode, Amass Active/Brute), plus DNS settings (WHOIS/DNS max retries) and Puredns wildcard filtering. If Puredns is off, or fails (the report then lists it under Coverage Limitations), RedAmon's own wildcard control still drops names that answer only through wildcard DNS, as long as DNS Resolution is on. See [Running Reconnaissance > GROUP 1](Running-Reconnaissance#group-1-domain-discovery--whois--urlscan-parallel)
- **Shodan OSINT Enrichment** — passive internet-wide reconnaissance using the Shodan REST API. Four toggles: Host Lookup, Reverse DNS, Domain DNS, and Passive CVEs. Requires a Shodan API key in Global Settings. Falls back to the free InternetDB API when the paid API returns 403
- **URLScan.io Enrichment** — passive enrichment using URLScan.io historical scan data. Discovers subdomains, IPs, TLS metadata, server technologies, and external domains. Configurable max results (default: 500). Optional API key for higher rate limits

Each section header shows a **Node Info Tooltip** (waypoints icon) indicating which graph node types the tool **consumes** (input, blue pills) and **produces** (output, purple pills).

> See [Project Settings Reference > Subdomain Discovery](Project-Settings-Reference#subdomain-discovery), [Shodan OSINT Enrichment](Project-Settings-Reference#shodan-osint-enrichment), and [URLScan.io Enrichment](Project-Settings-Reference#urlscanio-enrichment) for all parameters.

---

### Tab 5: Port Scanning (Naabu)

Controls how open ports are discovered on target hosts using Naabu. Key settings include scan type (SYN vs. CONNECT), top-N port selection, rate limiting, thread count, CDN exclusion, and passive mode via Shodan.

> See [Project Settings Reference > Port Scanner](Project-Settings-Reference#port-scanner-naabu) for all parameters.

---

### Tab 6: HTTP Probing (httpx)

Controls what metadata is extracted from live HTTP services. Over 25 toggles for probe types: status codes, content analysis, technology detection, TLS/certificate inspection, favicon hashing, JARM fingerprinting, and more.

> See [Project Settings Reference > HTTP Prober](Project-Settings-Reference#http-prober-httpx) for all parameters.

---

### Tab 7: Resource Enumeration

Seven tools for discovering web endpoints and hidden parameters:

- **Katana** — active web crawling with configurable depth and URL limits
- **Hakrawler** — DOM-aware web crawling via Docker container
- **jsluice** — JavaScript analysis that downloads JS files from the target to extract URLs, endpoints, and secrets
- **FFuf** — directory/endpoint fuzzing using wordlists to discover hidden content (admin panels, backup files, configs, undocumented APIs). Supports built-in SecLists wordlists and custom `.txt` wordlist uploads per project
- **GAU** — passive URL discovery from web archives (disabled by default)
- **Kiterunner** — API endpoint brute-forcing with REST/GraphQL wordlists
- **OpenAPI** — imports the endpoints declared in OpenAPI/Swagger documents, without calling them
- **Arjun** — hidden HTTP parameter discovery testing ~25,000 parameter names against discovered endpoints. Supports multiple methods (GET/POST/JSON/XML) running in parallel (disabled by default)

> See [Project Settings Reference > Resource Enumeration](Project-Settings-Reference#web-crawler-katana) for all parameters.

---

### Tab 7b: JS Reconnaissance

Deep JavaScript analysis engine that runs after resource enumeration (GROUP 5b in the pipeline). Disabled by default -- enable it to unlock six parallel analysis modules:

- **Secret Pattern Scanning** -- 90+ regex patterns for cloud credentials, payment keys, auth tokens, and more
- **Secret Validation** -- live validation of discovered secrets against 21 service APIs
- **TruffleHog** (on by default for new projects) -- also run TruffleHog, in an isolated container, over local copies of the same files and merge its keys with JS Recon's; it checks the keys it finds with their providers only while Secret Validation is on, and has no network otherwise
- **Source Map Discovery** -- find exposed `.map` files via comment parsing, HTTP headers, and path probing
- **Dependency Confusion** -- detect scoped npm packages not registered on public npm
- **Endpoint Extraction** -- extract REST, GraphQL, WebSocket, router, and admin/debug endpoints from JS code
- **Framework & Security** -- framework detection (12 built-in), DOM XSS sinks (15 patterns), dev comments

Each module can be individually toggled. Custom extensions (patterns, keywords, package lists, framework signatures) can be uploaded per project. JS files can also be manually uploaded for standalone analysis.

> See [JS Reconnaissance](JS-Reconnaissance) for full documentation and [Project Settings Reference > JS Reconnaissance](Project-Settings-Reference#js-reconnaissance) for all parameters.

---

### Tab 8: Vulnerability Scanning (Nuclei)

Template-based vulnerability scanning with 9,000+ templates. Controls severity filters, DAST mode, Interactsh for blind vulnerability detection, and template management.

> See [Project Settings Reference > Vulnerability Scanner](Project-Settings-Reference#vulnerability-scanner-nuclei) for all parameters.

---

### Tab 9: CVE & MITRE

- **CVE Enrichment** — enrich findings with CVSS scores, descriptions, and references from NVD or Vulners
- **MITRE Mapping** — automatically map CVEs to CWE weaknesses and CAPEC attack patterns

> See [Project Settings Reference > CVE Enrichment](Project-Settings-Reference#cve-enrichment) for all parameters.

---

### Tab 10: Security Checks

25+ individual toggle-controlled checks grouped into six categories:

- **Network Exposure** — direct IP access, WAF bypass detection
- **TLS/Certificate** — certificate expiry warning
- **Security Headers** — missing Referrer-Policy, Permissions-Policy, COOP, CORP, COEP, Cache-Control, CSP unsafe-inline
- **Authentication** — login forms over HTTP, insecure session cookies, Basic Auth without TLS
- **DNS Security** — missing SPF, DMARC, DNSSEC, zone transfer
- **Exposed Services** — admin ports, databases, Redis, Kubernetes API, SMTP open relay

> See [Project Settings Reference > Security Checks](Project-Settings-Reference#security-checks) for all parameters.

---

### Tab 11: GVM Scan

Configure the GVM/OpenVAS network-level vulnerability scanner. Choose scan profiles (from Host Discovery to Full and very deep ultimate), target strategy, and timeout settings.

> See [Project Settings Reference > GVM Vulnerability Scan](Project-Settings-Reference#gvm-vulnerability-scan) and the [GVM Vulnerability Scanning](GVM-Vulnerability-Scanning) guide.

---

### Tab 12: Integrations

- **GitHub Secret Hunting** — configure GitHub API access for scanning repositories and gists for leaked secrets. Requires a Personal Access Token (configured in Global Settings).
- **Secret Multiscanner** - deep secret scanning across 14 sources (git hosts, container registries, Hugging Face, object storage, CI systems) with 1060 detectors and optional live API verification. Each source is added as its own card and becomes its own startable scan. It has its **own** per-source keys in Global Settings, separate from the GitHub Secret Hunt and Supply Chain tokens.

> See [GitHub Secret Hunting](GitHub-Secret-Hunting) and [Secret Multiscanner](Secret-Multiscanner) for step-by-step setup guides.

---

### Tab 13: Agent Behaviour

Configure the AI agent that performs autonomous pentesting:

- **LLM Model** — select from 400+ models across 12 providers
- **Phase Control** — enable/disable post-exploitation, choose statefull vs. stateless mode
- **Custom System Prompts** — inject custom instructions per phase
- **Payload Configuration** — LHOST, LPORT, bind port, HTTPS toggle
- **Agent Limits** — max iterations, trace memory, tool output truncation
- **Approval Gates** — require user confirmation before exploitation/post-exploitation
- **Kali Shell Library Installation** — allow/disallow runtime package installation, with whitelist/blacklist
- **Retries & Logging** — Cypher retries, log rotation settings
- **Guardrail Toggle** — enable/disable the LLM-based scope guardrail that verifies targets on agent startup (default: enabled)

> See [Project Settings Reference > Agent Behavior](Project-Settings-Reference#agent-behavior) for all parameters.

---

### Tab 14: Tool Matrix

A dedicated matrix controlling which tools the agent can use in each operational phase (Informational, Exploitation, Post-Exploitation). Each built-in tool, and each tool of your [MCP Tool Plugins](MCP-Tool-Plugins) (in a group of their own below the built-ins), can be independently toggled per phase. Tools that require an API key (web_search, shodan, google_dork) show a warning with a quick-add modal when enabled without a key configured.

The `tradecraft_lookup` row also decides the phases of `tradecraft_search` and `tradecraft_ask`: the three [Tradecraft](Tradecraft-Lookup) tools share it, as the row's note says.

> See [Project Settings Reference > Tool Phase Restrictions](Project-Settings-Reference#tool-phase-restrictions) for the default matrix.

---

### Tab 15: Agent Skills & Tradecraft

The tab is named **Agent Skills** until the project is saved. Configure agent skill settings:

- **Hydra Credential Testing** — threads, timeouts, extra checks, verbose output
- **Social Engineering Simulation** — SMTP configuration for phishing email delivery. A free-text textarea where you can specify SMTP host, port, username, password, sender address, and TLS settings. The agent reads this when the phishing attack path is active. Leave empty to have the agent ask at runtime.

- **Tradecraft Resources** — the owner's [Tradecraft](Tradecraft-Lookup) library in this project. A resource is used here when it is enabled in Global Settings → Tradecraft and on here; *Managed in Global Settings > Tradecraft. A resource is used in this project when it is enabled there and on here; a change applies from the next message.*

  ![A project's Tradecraft Resources accordion: 9 of 9 active, the librarian model, Turn all on and Turn all off, and one resource's details with Pages and Edit in Global Settings](images/tradecraft-project-accordion.png)

  - **The header**: **N of M active in this project**, and the librarian model (*Librarian model: &lt;model&gt;*, or *Librarian model not set*; others read *The owner hasn't chosen a librarian model*).
  - **Turn all on** / **Turn all off**: every resource you may change.
  - **Each row**: the switch (*&lt;name&gt; in this project*), the name, and for the owner the type (*mkdocs-wiki*, *docs*, *gitbook*, *github-repo*, *cve archive*, *pdf*, *website*), Live or Stored, the number of pages and when it was last refreshed. A resource turned off in Global Settings reads **Disabled in Global Settings** and its switch is locked; a resource with a site login reads **Owner only** (*A resource with a login is used only in its owner's own chats*) and is locked for anyone but the owner in their own session.
  - **Details** (the owner, from the row's arrow): URL, *Pages from* (*ingested by 2.0*, *converted from the map made before 2.0*…), *Stale* when it reads *Ingested with older settings*, Focus, Summary (*written by the owner* when hand-written), the full Report, *Ingested with* (each setting it was built with, *(changed)* where it differs from the default), Login (*Has a login* / *No login*) and the last error; then **Pages** (the [Map view](Tradecraft-Library#the-map-view), read-only) and **Edit in Global Settings** (opens the resource's form there).
  - **Who sees what**: a collaborator sees names and switches only (no type, pages, details or Pages), and changes switches only with write access that includes project settings. An administrator acting as the owner sees what the owner sees, except that a login resource is *Owner only* and locked and its summary reads *Not shown while acting as the owner: it was built from pages behind a login*.

  A change saves with the project and applies from the next message. The chat drawer's **Agent Skills & Tradecraft** window holds the same accordion, and the chat's phase bar counts the resources the next message will use (its tooltip lists them and warns when the librarian has no model). The full manual of the library is [Tradecraft Library](Tradecraft-Library).

> See [Project Settings Reference > Hydra Credential Testing](Project-Settings-Reference#hydra-credential-testing) for all parameters.

---

### Tab 16: CypherFix Settings

Configure CypherFix automated vulnerability remediation:

- **GitHub Token** — Personal Access Token with `repo` scope for repository access
- **Default Repository** — target repository in `owner/repo` format
- **Default Branch** — base branch for fix branches (default: `main`)
- **Branch Prefix** — prefix for auto-created branches (default: `cypherfix/`)
- **Require Approval** — pause before each code edit for human review
- **Triage review model** and **CodeFix model** — the models triage and CodeFix run on. They belong to your account, not the project: the same pickers are in Global Settings → LLM Providers → [Models by feature](Global-Settings#models-by-feature), and a change applies to all your projects
- **Priority Board: findings the AI reviews** — how many findings a triage run reviews with the AI; 0 needs no Triage review model

> See [CypherFix — Automated Remediation](CypherFix-Automated-Remediation) for the full usage guide, and [Project Settings Reference > CypherFix Configuration](Project-Settings-Reference#cypherfix-configuration) for all parameters.

---

### Tab 17: Logging

What the project saves to its logs folder, which the graph page's [Logs](Logs) tab lists. Each of the ten log groups (full recon, partial recon, GVM, GitHub hunt, TruffleHog, supply chain, AI attack surface, agent chat, Triage, CodeFix) has:

- **a switch**: off saves nothing of that group; the work itself runs as before
- **a level**: **Normal**, **Verbose** or **Debug** ([what each adds](Logs#what-each-level-adds)); Debug keeps raw tool output and model prompts, and redaction catches known secret shapes only
- **a retention** in days (30 by default; 0 keeps the logs forever)

It also holds the agent chat log's size and number of copies. The Logs tab's **Settings** button opens the same panel. On a shared project, turning a group off, raising a level or shortening a retention needs **Manage**.

> See [Logs](Logs) for the tab, and [Project Settings Reference > Logging](Project-Settings-Reference#logging) for every parameter.

---

## Preset Actions

At the top of the project form, two preset buttons are available alongside the standard actions:

- **Load Preset** -- opens a side drawer showing your previously saved user presets. Click one and confirm to replace the project's settings with the preset's; on an existing project they are saved straight away
- **Save as Preset** -- saves every project setting as a reusable preset (everything except the name, the target and scope, the RoE, uploaded files and credentials)

> See [Recon Presets](Recon-Presets) for the full guide on built-in presets, user presets, and AI-generated presets.

---

## Saving the Project

Once you've configured your settings:

1. Click the **"Create Project"** button at the bottom of the form
2. For domain-mode projects, RedAmon checks for domain conflicts (no two projects can target the same domain). IP-mode projects skip this check.
3. If successful, the project is created and you're redirected to the Projects page
4. Your new project appears as a card in the project grid

---

## Editing an Existing Project

To modify a project's settings after creation:

1. Go to the **Projects** page
2. Click on the project card you want to edit (or, with the project selected, click **Ops Config** in the top bar)
3. You'll be taken to the project settings page (`/projects/{id}/settings`)
4. Make your changes across any of the 17 tabs
5. Click **"Save"** to apply

On a project [shared with you](Sharing-Projects#what-a-collaborator-may-change-in-the-settings) the form says above its tabs what your access may change. A change your access does not allow is refused as you make it, naming the setting and what it needs (loosening a safety switch needs Manage, widening the scope is the owner's). The model, skill and MCP pickers list the owner's, by name; picking among them needs Manage, and key fields show *Owner's setting*.

---

## Conflict Detection

**Domain mode:** RedAmon prevents multiple projects from targeting the same domain. When you enter a target domain:

- The system checks against all existing projects (with a 500ms debounce)
- If a conflict is found, you'll see a warning message
- You cannot create or save a project with a conflicting domain

**IP mode:** No conflict checks are performed. The same IP address can exist in multiple projects because Neo4j constraints are tenant-scoped (unique per `user_id` + `project_id`). This allows you to scan the same infrastructure from different projects with different settings.

---

## Target Guardrail

RedAmon includes an LLM-based safety guardrail that blocks unauthorized targets. When you save a project, the target domain or IPs are evaluated by the AI to determine if they belong to a well-known public service you are unlikely authorized to test.

**What gets blocked:**
- Government and military domains (`.gov`, `.mil` and country variants)
- Major tech companies (Google, Amazon, Microsoft, Apple, Meta, etc.)
- Financial institutions, social media platforms, healthcare organizations
- Educational institutions (`.edu`), critical infrastructure, major news/media

**What gets allowed:**
- Custom or obscure domains belonging to small companies or individuals
- Internal/lab domains (`.local`, `.internal`, `.test`, `.lab`)
- Deliberately vulnerable platforms (HackTheBox, TryHackMe, VulnHub)

If blocked, a modal appears with the reason. For IP mode, public IPs are resolved via reverse DNS before checking — private/RFC1918 IPs are auto-allowed. These lookups happen in every [hostname mode](#hostnames-on-target-ips), **IP only** included: they are the guardrail's own check, made when the project is created, when its targets or hostname policy are saved and when an agent session starts, and nothing the recon scan sends. When an agent session starts, a Record + scan matching project also has its include entries judged, in a second check after the IPs.

The guardrail also runs when the AI agent starts a session (fail-closed), providing a second layer of protection.

> **Guardrail Toggle:** The agent-level guardrail can be disabled per project via the **Agent Behaviour** tab (`agentGuardrailEnabled`). When disabled, the agent skips the scope verification check on session start. The project-creation guardrail always runs regardless of this setting.

---

## Next Steps

With your project created, head to the **[Red Zone](Red-Zone)** to explore the main interface, then **[run your first reconnaissance](Running-Reconnaissance)**.

> **Tip:** Instead of configuring each tab manually, try a [Recon Preset](Recon-Presets) to configure all recon parameters with a single click.
