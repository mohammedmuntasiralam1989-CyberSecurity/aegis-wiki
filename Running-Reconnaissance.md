# Running Reconnaissance

The reconnaissance pipeline is RedAmon's core scanning engine — a fully automated, multi-phase process that maps your target's entire attack surface. This page explains how to launch a scan, monitor its progress, and understand the results.

---

## Before You Start

Make sure you have:

1. A **user** selected (see [User Management](User-Management))
2. A **project** created with a target domain **or IP/CIDR targets** configured (see [Creating a Project](Creating-a-Project))
3. The **Graph Dashboard** open with your project selected (see [The Graph Dashboard](The-Graph-Dashboard))

---

## Step 1: Start the Reconnaissance

1. On the **Graph Dashboard**, locate the **Recon Actions** group (blue) in the toolbar
2. Click the **"Start Recon"** button

A **confirmation modal** appears showing:
- Your project name and target domain
- Current graph statistics (how many nodes of each type already exist, if any)

<!-- Screenshot: 10-recon-confirm.png — The Recon Confirmation Modal showing the project name, target domain, node count summary, and Confirm/Cancel buttons -->
![Recon Confirmation Modal](images/10-recon-confirm.png)

3. Click **"Confirm"** to start the scan

The "Start Recon" button changes to a **spinner** while the scan is running.

---

## Step 2: Monitor Real-Time Logs

Once the scan starts, a **Logs** button (terminal icon) appears in the Recon Actions group.

1. Click the **Logs** button to open the **Logs Drawer** on the right side
2. Watch the real-time output as each phase progresses

<!-- Screenshot: 11-recon-logs.png — The Logs Drawer during an active reconnaissance showing phase progress and streaming log messages -->
![Recon Logs Drawer](images/11-recon-logs.png)

The logs drawer shows:
- **Current phase** with phase number (e.g., "Phase 3: HTTP Probing")
- **Log messages** streaming in real-time as the scan progresses
- A **Clear** button to reset the log display

---

## Step 3: Watch the Graph Build

While the reconnaissance runs, the graph canvas **auto-refreshes every 5 seconds**. You'll see nodes appearing and connecting in real-time:

- First, **Domain** and **Subdomain** nodes appear (Phase 1)
- Then **IP** nodes connect to subdomains (Phase 1)
- **ExternalDomain** nodes appear from OSINT enrichment (Phase 1b)
- **Port** nodes attach to IPs (Phase 2)
- **BaseURL**, **Service**, and **Technology** nodes appear (Phase 3)
- **Endpoint** and **Parameter** nodes branch out (Phase 4)
- **Vulnerability** and **CVE** nodes connect to affected resources (Phase 5-6)

---

## Step 4: Download Results

When the scan completes:

1. The spinner stops and the "Start Recon" button reappears
2. A **Download** button (download icon) appears in the Recon Actions group
3. Click it to download the complete results as a JSON file (`recon_{projectId}.json`)

---

## The Six Phases

Each phase builds on the previous one's output. You can control which modules run via the **Scan Modules** setting in your project configuration.

### Domain Mode vs. IP Mode

The six phases below describe the **domain mode** pipeline (the default). When a project uses **IP/CIDR mode** ("Start from IP" enabled), Phase 1 is replaced:

| | Domain Mode | IP/CIDR Mode |
|---|---|---|
| **Phase 1** | Subdomain discovery (CT logs, HackerTarget, Subfinder, Amass, Knockpy) + DNS resolution + WHOIS | CIDR expansion → Reverse DNS (PTR) per IP → IP WHOIS |
| **Graph root** | Real Domain node | Mock Domain node (`ip-targets.{project_id}`) |
| **GAU** | Available | Skipped (archives index by domain) |
| **Phases 2-6** | Unchanged | Unchanged |

In IP mode, each target IP is resolved via PTR to discover its hostname. When no PTR record exists, a mock hostname is generated (e.g., `192-168-1-1`). The remaining phases (port scan through MITRE enrichment) run identically.

---

### Phase 1: Domain Discovery

**Purpose:** Map the target's subdomain landscape.

**Techniques used:**
- **Certificate Transparency** via crt.sh — finds certificates issued for the domain
- **HackerTarget API** — passive DNS lookup
- **Subfinder** — passive subdomain enumeration using 50+ online sources (certificate logs, DNS databases, web archives)
- **Amass** — OWASP Amass subdomain enumeration using 50+ data sources (certificate logs, DNS databases, web archives, WHOIS). Supports optional active mode (zone transfers, certificate grabs) and DNS brute forcing
- **Knockpy** — active subdomain brute-forcing (if `useBruteforceForSubdomains` is enabled)
- **WHOIS Lookup** — registrar, dates, contacts, name servers
- **DNS Resolution** — A, AAAA, MX, NS, TXT, CNAME, SOA records for every discovered subdomain

**Output:** Domain, Subdomain, IP, and DNSRecord nodes in the graph.

> If a specific `subdomainList` is configured, the pipeline skips active discovery and only resolves those subdomains.
> In **IP mode**, this phase is replaced by reverse DNS lookups and IP WHOIS — see above.

---

### Phase 1b: OSINT Enrichment (Shodan + URLScan)

**Purpose:** Enrich discovered domains and IPs with passive intelligence from internet-wide scan databases. Runs after domain discovery, before port scanning.

**Shodan enrichment** (when enabled):
- **Host Lookup** — OS, ISP, organization, geolocation, and known vulnerabilities per IP
- **Reverse DNS** — discover hostnames missed by standard enumeration
- **Domain DNS** — subdomain enumeration via Shodan's DNS records (paid plan required)
- **Passive CVEs** — extract known CVEs from host data without active scanning

**URLScan.io enrichment** (when enabled):
- Queries historical scan data from URLScan.io's Search API
- Discovers subdomains, IP addresses, URL paths, TLS metadata, server technologies, and domain age
- Collects external domains encountered in historical scans for situational awareness
- Works without API key (public results) or with key (higher rate limits)

**Output:** Enriched IP nodes (OS, ISP, geolocation), additional Subdomain and DNSRecord nodes, and Vulnerability and CVE nodes (from Shodan passive CVEs).

> **ExternalDomain nodes:** Throughout the pipeline, multiple modules collect out-of-scope domains (URLScan historical data, HTTP probe redirects, Katana/GAU crawling). At the end of the pipeline, these are aggregated, deduplicated, and stored as ExternalDomain nodes linked to the root Domain.

> Both modules are independently toggleable in the **Discovery & OSINT** tab of project settings. If URLScan enrichment runs, the `urlscan` provider is automatically removed from GAU to avoid duplicate data.

---

### Phase 2: Port Scanning (Naabu)

**Purpose:** Discover open ports on all resolved IP addresses.

**Capabilities:**
- SYN scanning (default) with CONNECT fallback
- Top-N port selection (100, 1000, or custom ranges)
- CDN/WAF detection (Cloudflare, Akamai, AWS CloudFront)
- Passive mode via Shodan InternetDB (no packets sent)
- IANA service name mapping (15,000+ entries)

**Output:** Port nodes linked to IP nodes.

---

### Phase 3: HTTP Probing & Technology Detection

**Purpose:** Determine which services are live and what software they run.

**httpx probing:**
- Status codes, content types, page titles, server headers
- TLS certificate inspection (subject, issuer, expiry, ciphers, JARM)
- Response times, word counts, line counts

**Technology detection (dual engine):**
- httpx built-in fingerprinting for major frameworks
- **Wappalyzer** second pass (6,000+ fingerprints) for CMS plugins, JS libraries, analytics tools

**Banner grabbing:**
- Raw socket connections for non-HTTP services (SSH, FTP, SMTP, MySQL, Redis)
- Protocol-specific probe strings for version extraction

**Output:** BaseURL, Service, Technology, Certificate, Header nodes.

---

### Phase 4: Resource Enumeration (Parallel)

**Purpose:** Discover every reachable endpoint. Three tools run simultaneously.

| Tool | Type | Description |
|------|------|-------------|
| **Katana** | Active | Web crawler following links to configurable depth, optionally with JavaScript rendering |
| **GAU** | Passive | Queries Wayback Machine, Common Crawl, AlienVault OTX, URLScan.io for historical URLs |
| **Kiterunner** | Active | API brute-forcer testing REST/GraphQL route wordlists |

Results are merged, deduplicated, and classified:
- **Categories:** auth, file_access, api, dynamic, static, admin
- **Parameter typing:** id, file, search, auth_param

**Output:** Endpoint and Parameter nodes linked to BaseURL nodes.

---

### Phase 5: Vulnerability Scanning (Nuclei)

**Purpose:** Test discovered endpoints for security vulnerabilities.

**Capabilities:**
- **9,000+ community templates** for known CVEs, misconfigurations, exposed panels
- **DAST mode** — active fuzzing with XSS, SQLi, RCE, LFI, SSRF, SSTI payloads
- **Severity filtering** — scan for critical, high, medium, and/or low findings
- **Interactsh** — out-of-band detection for blind vulnerabilities
- **CVE enrichment** — cross-references findings against NVD for CVSS scores

**30+ custom security checks** (configurable individually):
- Direct IP access, missing security headers (CSP, HSTS, etc.)
- TLS certificate expiry, DNS security (SPF, DMARC, DNSSEC, zone transfer)
- Open services (Redis no-auth, Kubernetes API, SMTP open relay)
- Insecure form actions, missing rate limiting

**Output:** Vulnerability and CVE nodes linked to Endpoints and Parameters.

---

### Phase 6: MITRE Enrichment

**Purpose:** Map every CVE to its corresponding CWE weakness and CAPEC attack patterns.

- Uses the CVE2CAPEC repository (auto-updated with 24-hour cache TTL)
- Provides attack pattern classification for every vulnerability found

**Output:** MitreData (CWE) and Capec nodes linked to CVE nodes.

---

## Scan Duration Estimates

Duration varies based on target size, network conditions, and scan settings:

| Target Type | Approximate Duration |
|-------------|---------------------|
| Small (1-5 subdomains, few ports) | 5-15 minutes |
| Medium (10-50 subdomains) | 15-45 minutes |
| Large (100+ subdomains) | 1-3 hours |
| IP mode (single IP) | 5-10 minutes |
| IP mode (CIDR /24 = 254 hosts) | 30-90 minutes |

Key factors affecting duration:
- **Bruteforce for subdomains** adds significant time for large domains
- **Katana depth > 2** increases crawling time exponentially
- **DAST mode** doubles vulnerability scanning time
- **GAU with verification** adds 30-60 seconds per domain

---

## After Reconnaissance

Once the scan is complete, you can:

1. **Explore the graph** — click nodes to inspect their properties, filter by type using the bottom bar
2. **Switch to Data Table** — view all findings in a searchable, sortable table with Excel export
3. **Run GVM scan** — complement web-layer findings with network-level vulnerability testing (see [GVM Vulnerability Scanning](GVM-Vulnerability-Scanning))
4. **Run GitHub Hunt** — search for leaked secrets (see [GitHub Secret Hunting](GitHub-Secret-Hunting))
5. **Use the AI Agent** — ask the agent to analyze findings, identify attack paths, and exploit vulnerabilities (see [AI Agent Guide](AI-Agent-Guide))

---

## Next Steps

- **[GVM Vulnerability Scanning](GVM-Vulnerability-Scanning)** — add network-level vulnerability testing
- **[AI Agent Guide](AI-Agent-Guide)** — let the AI analyze and act on your findings
