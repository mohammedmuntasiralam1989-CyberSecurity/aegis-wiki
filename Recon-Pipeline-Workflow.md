# Recon Pipeline Workflow

The **Workflow View** is an interactive visual representation of the entire reconnaissance pipeline. Instead of navigating through individual settings tabs, you see every module, its data dependencies, and how information flows from target input through discovery, scanning, probing, enumeration, and vulnerability assessment -- all in a single horizontal diagram.

---

## Switching Between Views

The Project Settings form offers two ways to configure the recon pipeline:

- **Tab View** (default in edit mode) -- the traditional tabbed interface with collapsible sections
- **Workflow View** (default in create mode) -- the interactive pipeline diagram

Toggle between them using the two small icons at the left edge of the **Recon Pipeline** tab group. The list icon switches to Tab View; the branch icon switches to Workflow View.

<!-- Screenshot: workflow-toggle.png -- Close-up of the Recon Pipeline tab group header showing the two view mode toggle icons (list and branch) with the branch icon active -->
![View Mode Toggle](images/workflow-toggle.png)

> **Tip:** Both views share the same data. Changes made in the Workflow View are instantly reflected in the Tab View and vice versa -- no re-fetching, no data loss.

---

## Understanding the Diagram

The workflow diagram has three horizontal bands:

| Band | Position | Contents |
|------|----------|----------|
| **Upper data band** | Top | Data nodes produced and consumed by tools (Domain, Subdomain, IP, Port, Service, BaseURL, Endpoint, CVE) |
| **Tool band** | Center | All recon modules arranged left-to-right in pipeline order |
| **Lower data band** | Bottom | Additional data nodes (DNSRecord, Technology, Certificate, Header, Parameter, Vulnerability, Secret, ExternalDomain, MitreData, Capec) |

<!-- Screenshot: workflow-overview.png -- Full workflow view showing the three bands: data node pills above, tool rectangles in the center row, data node pills below, with dashed animated edges connecting them -->
![Workflow Overview](images/workflow-overview.png)

### Tool Nodes (Rectangles)

Each tool appears as a compact card showing:

- **Tool name** (e.g., "Naabu", "Httpx", "Katana")
- **Active/Passive badge** indicating the tool's scanning mode
- **Enable/Disable toggle** -- switch a module on or off directly from the graph
- **Settings icon** -- click to open the full configuration modal
- **Left border color** matching the pipeline stage (blue for Discovery, cyan for Port Scanning, green for HTTP Probing, etc.)

When a tool is **disabled**, its card becomes semi-transparent with a dashed border.

### Data Nodes (Pills)

Data nodes are small colored pills representing the types of information that flow between tools:

| Category | Data Nodes | Color |
|----------|-----------|-------|
| Identity | Domain, Subdomain, IP | Blue |
| Network | DNSRecord, Port, Service | Cyan |
| Web | BaseURL, Endpoint, Parameter, Header, Certificate | Green |
| Technology | Technology | Purple |
| Security | Vulnerability, CVE, MitreData, Capec, Secret | Orange |
| External | ExternalDomain | Yellow |

Each data node shows which tools **produce** it, **enrich** it, and **consume** it. Hover over any data node to see a tooltip listing its producers, enrichers, and consumers.

### Edges

There are two types of connections:

**Dashed lines (produces/consumes)** -- the tool creates new nodes of this type or reads them as input:
- **Animated dashes** -- data is actively flowing (the connected tool is enabled)
- **Static dashes** -- the connected tool is disabled or the data node has no active producer

**Dotted lines (enriches)** -- the tool updates existing nodes with additional properties (e.g. adding geo/ASN data to an IP, or domain age to a Domain) without creating new nodes:
- **Animated dots** -- enrichment is active (the tool is enabled)
- **Static dots** -- the tool is disabled

All edges are **colored per node type**, matching the graph page legend colors (e.g. Domain edges are deep navy, IP edges are teal, Port edges are dark cyan).

---

## Pipeline Stages

The tools are organized into pipeline stages from left to right:

| Stage | Tools | Description |
|-------|-------|-------------|
| **Input** | Target Input | The starting point -- your domain, subdomains, or IPs |
| **Discovery** | Subdomain Discovery, URLScan, Uncover | Enumerate subdomains, resolve DNS, discover related assets |
| **OSINT** | Shodan, OSINT Enrichment | Passive intelligence gathering from 7+ sources (Censys, FOFA, OTX, Netlas, VirusTotal, ZoomEye, CriminalIP) |
| **Port Scanning** | Naabu, Masscan, Nmap | Active port discovery and service version detection |
| **HTTP Probing** | Httpx | Probe discovered hosts for live HTTP/HTTPS services, detect technologies |
| **Resource Enum** | Katana, Hakrawler, jsluice, FFuf, GAU, ParamSpider, Kiterunner, Arjun | Crawl, fuzz, and discover endpoints, parameters, and secrets |
| **JS Recon** | JS Recon | Deep JavaScript analysis -- secrets, endpoints, frameworks, dependency confusion |
| **Vuln Scanning** | Nuclei, GraphQL Scan, Subdomain Takeover, VHost & SNI | Template-based vulnerability scanning with 9,000+ checks (Nuclei) + GraphQL introspection/misconfig testing + layered subdomain takeover detection + hidden virtual host discovery via L7/L4 probes. All four run in parallel (GROUP 6 Phase A) |
| **CVE & MITRE** | CVE Lookup, MITRE | Technology-based CVE lookup and MITRE ATT&CK/CWE/CAPEC enrichment |
| **Security Checks** | Security Checks | 26 security configuration checks (TLS, headers, DNS, auth, exposure) |

---

## Chain Breaking and Alerts

The workflow view makes **dependency issues immediately visible**. When a tool is enabled but its required input data has no active producer, two things happen:

1. The **data node** turns red with a pulsing animation (starved -- no tool is feeding it)
2. The **tool node** shows an amber warning icon with a detailed tooltip explaining what's missing

<!-- Screenshot: workflow-chain-broken.png -- Workflow view showing a chain break: Httpx is disabled, the BaseURL data node is red/starved, and downstream tools (Katana, Hakrawler, Nuclei) show amber warning icons with the tooltip "Katana requires BaseURL data but no active tool is producing it" -->
![Chain Breaking](images/workflow-chain-broken.png)

### Common Chain Break Scenarios

| Scenario | Starved Data Node | Affected Tools |
|----------|------------------|----------------|
| Httpx + GAU + ParamSpider all disabled | BaseURL | Katana, Hakrawler, jsluice, FFuf, Kiterunner, Arjun, Nuclei, JS Recon, Security Checks |
| All port scanners (Naabu, Masscan) + Shodan + OSINT Enrichment + Uncover all disabled | Port, Service | Nmap, Httpx |
| Nmap + Httpx all disabled | Technology | CVE Lookup |
| Shodan + OSINT Enrichment + Nmap + Nuclei all disabled | CVE | MITRE |

> **Note:** BaseURL has three true sources: **Httpx**, **GAU**, and **ParamSpider**. Disabling only Httpx does NOT starve BaseURL if GAU or ParamSpider is still enabled. Similarly, Port has multiple true sources (Naabu, Masscan, Shodan, OSINT Enrichment, Uncover) -- all must be disabled for Port to be starved.

> **Important:** The chain-breaking logic uses a "true source" algorithm. Tools that both consume AND produce the same data type (e.g., Katana consumes BaseURL and produces BaseURL) are treated as recyclers, not original sources. Only tools that create data from scratch count as true sources. Tools that only **enrich** a data type (e.g., Nmap enriches Port with version info) are not considered sources for chain-breaking purposes.

---

## Clicking and Highlighting

### Click a Tool Node

Clicking a tool node highlights it and all its directly connected data nodes and edges. Non-connected edges dim, making the tool's data dependencies easy to trace. Click the same node again or click empty canvas to clear the highlight.

### Click a Data Node

Clicking a data node highlights it and all tools connected to it -- both producers and consumers. This is useful for understanding which tools contribute to a specific data type and which tools depend on it.

### Open Tool Settings

Click the **settings icon** (gear) on any tool node to open a modal with the full settings panel -- identical to what you see in Tab View. Changes are saved to the same form data and reflected immediately in the graph.

Click the **Input** node to open the Target & Modules configuration.

---

## Produces, Enriches, and Consumes Reference

Every tool's input, output, and enrichment data types are defined in the node mapping and verified against the actual recon pipeline Cypher queries. **Produces** means the tool creates new graph nodes. **Enriches** means the tool adds properties to existing nodes (e.g. geo data, domain age, version info) without creating them.

### Discovery Stage

| Tool | Consumes | Produces | Enriches |
|------|----------|----------|----------|
| Subdomain Discovery | Domain | Subdomain, IP, DNSRecord, ExternalDomain | Domain |
| URLScan | Domain | Subdomain, ExternalDomain, Endpoint, Parameter | Domain, IP, BaseURL |
| Uncover | Domain | IP, Subdomain, Port, Endpoint | -- |

### OSINT Stage

| Tool | Consumes | Produces | Enriches |
|------|----------|----------|----------|
| Shodan | IP | Port, Service, Subdomain, ExternalDomain, DNSRecord, Vulnerability, CVE | IP |
| OSINT Enrichment | IP, Domain | Subdomain, Port, Service, ExternalDomain, DNSRecord, Certificate, Vulnerability, CVE | IP, Domain |

### Port Scanning Stage

| Tool | Consumes | Produces | Enriches |
|------|----------|----------|----------|
| Naabu | IP, Subdomain | Port, Service | IP, Domain |
| Masscan | IP | Port, Service | IP, Domain |
| Nmap | IP, Port | Technology, Vulnerability, CVE | Port, Service |

### HTTP Probing Stage

| Tool | Consumes | Produces | Enriches |
|------|----------|----------|----------|
| Httpx | Subdomain, IP, Port | BaseURL, Certificate, Technology, Header | Subdomain, Domain |

### Resource Enumeration Stage

| Tool | Consumes | Produces | Enriches |
|------|----------|----------|----------|
| Katana | BaseURL | Endpoint, Parameter, BaseURL, ExternalDomain | -- |
| Hakrawler | BaseURL | Endpoint, Parameter, BaseURL, ExternalDomain | -- |
| jsluice | BaseURL, Endpoint | Endpoint, Parameter, BaseURL, Secret, ExternalDomain | -- |
| FFuf | BaseURL, Endpoint | Endpoint, BaseURL, ExternalDomain | -- |
| GAU | Domain, Subdomain | Endpoint, Parameter, BaseURL, ExternalDomain | -- |
| ParamSpider | Domain, Subdomain | Endpoint, Parameter, BaseURL, ExternalDomain | -- |
| Kiterunner | BaseURL | Endpoint, BaseURL | -- |
| Arjun | BaseURL, Endpoint | Parameter | -- |

### JS Recon Stage

| Tool | Consumes | Produces | Enriches |
|------|----------|----------|----------|
| JS Recon | BaseURL, Endpoint | Secret, Endpoint | -- |

### Vulnerability & Security Stage

| Tool | Consumes | Produces | Enriches |
|------|----------|----------|----------|
| Nuclei | BaseURL, Endpoint, Technology, Domain | Vulnerability, Endpoint, Parameter, CVE, MitreData, Capec | -- |
| GraphQL Scan | BaseURL, Endpoint, Domain | Vulnerability, CVE | Endpoint (GraphQL capability flags: `graphql_graphiql_exposed`, `graphql_tracing_enabled`, `graphql_get_allowed`, `graphql_field_suggestions_enabled`, `graphql_batching_enabled`, `graphql_cop_ran`, schema hash, operation counts) |
| CVE Lookup | Technology | CVE, MitreData, Capec | -- |
| MITRE | CVE | MitreData, Capec | -- |
| Security Checks | BaseURL, IP, Subdomain, Domain | Vulnerability | IP |

---

## Partial Recon

Partial Recon lets you run **any single tool** from the pipeline independently, without re-running the entire scan. Every tool node in the Workflow View has a dedicated **Run partial recon** button (the play icon on each section header). Clicking it opens a modal where you configure exactly what to scan, review the graph data the tool will operate on, and launch the tool in isolation.

<!-- Screenshot: partial-recon-play-button.png -- Close-up of a section header showing the play icon button used to launch partial recon for a single tool -->
![Partial Recon Play Button](images/partial-recon-play-button.png)

Results are **merged** back into the existing graph using Neo4j `MERGE` operations -- duplicates are updated, not recreated. This makes partial recon fully incremental: you can run the same tool multiple times and the graph stays clean.

> **Important:** Partial recon uses the **settings saved on the project**. Every parameter you configured in the project form (timeouts, wordlists, thread counts, API keys, proxy settings, Tor usage, etc.) applies to the partial run. The tool's enabled flag is force-set to `true` regardless of whether you disabled it in the project settings -- everything else uses your saved configuration.

### How It Works

1. You click the play icon on a tool section header (or the tool node in Workflow View)
2. The modal fetches **graph inputs** -- it queries Neo4j for existing data relevant to that tool (how many subdomains, IPs, ports, BaseURLs, or endpoints are already in the graph)
3. You optionally add **custom targets** (subdomains, IPs, ports, or URLs depending on the tool)
4. You choose whether to **include graph targets** alongside your custom inputs
5. Clicking **Run** sends the request to the orchestrator, which spawns a lightweight recon container running only that tool
6. The container loads project settings from the webapp API, merges your custom inputs with graph data, runs the tool, and writes results back to Neo4j

### The Partial Recon Modal

Every tool's modal shares the same layout but exposes **different input sections** depending on what the tool consumes.

#### Input / Output Flow

At the top of every modal you see two panels connected by an arrow:

- **Input** (blue) -- lists the node types the tool consumes (e.g., IP, Subdomain, Port) and the current counts from the graph (e.g., "example.com (12 IPs, 34 subdomains)")
- **Output** (green) -- lists the node types the tool produces (e.g., Port, Service) and the types it enriches (shown with a dashed border)

Below that, a description explains what the tool does and how targets are loaded.

#### Include Graph Targets

The **"Include existing graph targets"** checkbox (enabled by default) controls whether the tool operates on data already in the graph. When unchecked, the tool only scans your custom inputs. This is useful when you want to scan a specific IP or URL without re-scanning everything.

#### Custom Input Sections

Different tools expose different input fields. Each field accepts one value per line and validates in real time:

| Input Type | Available For | Validation Rules |
|-----------|---------------|-----------------|
| **Custom Subdomains** | Naabu, Httpx, GAU, ParamSpider, Security Checks | Must be a valid hostname and a subdomain of the project domain |
| **Custom IPs** | Naabu, Masscan, Nmap, Httpx, Shodan, OSINT Enrichment, Security Checks | IPv4, IPv6, or CIDR notation. CIDR restricted to /24-/32 (v4) or /120-/128 (v6) |
| **Custom Ports** | Nmap, Httpx | Integer 1-65535 |
| **Custom URLs** | Katana, Hakrawler, jsluice, FFuf, Kiterunner, Arjun, Nuclei, JS Recon, Security Checks, GraphQL Scan | Must use http/https and the hostname must be in the project scope |
| **JS File Upload** | JS Recon only | Upload `.js` files for offline analysis |

#### Attach-To Dropdowns

When adding custom IPs, you can optionally select an **"Attach IPs to subdomain"** dropdown. This tells the system which existing subdomain the IPs belong to, so they are linked correctly in the graph (as `HAS_IP` relationships) instead of being created as standalone UserInput nodes.

Similarly, when adding custom URLs for resource enumeration tools, you can select an **"Attach URLs to BaseURL"** dropdown to link discovered endpoints to a specific parent BaseURL.

#### Nuclei-Specific Options

The Nuclei modal includes three additional toggles that override project settings for the partial run:

- **CVE Lookup** -- cross-reference discovered technologies with NVD/Vulners for known CVEs
- **MITRE ATT&CK** -- enrich vulnerabilities with MITRE ATT&CK techniques, CWE, and CAPEC mappings
- **Security Checks** -- run the 26 built-in security configuration checks alongside Nuclei templates

#### API Key Warnings

For tools that benefit from API keys (Shodan, URLScan, Uncover, OSINT Enrichment, Nuclei), the modal checks your user settings and shows a warning for each missing key with an explanation of the impact. For example, running Shodan without a key falls back to InternetDB (free) which provides less data.

### Tool Input Categories

The 21 supported tools fall into distinct categories based on what inputs they need:

| Category | Tools | Primary Graph Inputs | Custom Inputs Accepted |
|----------|-------|---------------------|----------------------|
| **Discovery** | Subdomain Discovery, URLScan, Uncover | Domain | -- |
| **Port Scanning** | Naabu, Masscan | IPs, Subdomains | Subdomains, IPs |
| **Service Detection** | Nmap | IPs, Ports, Subdomains | Subdomains, IPs, Ports |
| **HTTP Probing** | Httpx | Subdomains, IPs, Ports | Subdomains, IPs, Ports |
| **Crawling / Fuzzing** | Katana, Hakrawler, jsluice, FFuf, Kiterunner | BaseURLs | URLs |
| **Passive URL Discovery** | GAU, ParamSpider | Domain, Subdomains | Subdomains |
| **Parameter Testing** | Arjun | BaseURLs, Endpoints | URLs |
| **JS Analysis** | JS Recon | BaseURLs, Endpoints | URLs, JS file uploads |
| **Vuln Scanning** | Nuclei | BaseURLs, Endpoints | URLs |
| **GraphQL Security** | GraphQL Scan | BaseURLs, Endpoints, JS Recon findings | URLs (validated against project scope; injected via `GRAPHQL_ENDPOINTS`) |
| **Security Checks** | Security Checks | IPs, Subdomains, BaseURLs | Subdomains, IPs, URLs |
| **OSINT** | Shodan, OSINT Enrichment | IPs | IPs |

### Example: Port Scanner (Naabu)

<!-- Screenshot: partial-recon-naabu.png -- Partial Recon modal for Naabu showing: Input panel with "example.com (12 IPs, 8 subdomains)", Output panel with Port and Service node types, the "Include existing graph targets" checkbox enabled, a Custom Subdomains textarea with entries, a Custom IPs textarea, and the "Attach IPs to subdomain" dropdown -->
![Partial Recon -- Naabu](images/partial-recon-naabu.png)

Naabu accepts **custom subdomains** and **custom IPs** in addition to graph targets. The input panel shows how many IPs and subdomains are already in the graph. Custom subdomains are resolved to IPs and added to the scan. Custom IPs can optionally be attached to an existing subdomain via the dropdown, so the graph relationship is preserved.

### Example: Crawler (Katana)

<!-- Screenshot: partial-recon-katana.png -- Partial Recon modal for Katana showing: Input panel with "example.com (5 BaseURLs)", Output panel with Endpoint, Parameter, BaseURL, and ExternalDomain node types, the "Include existing graph targets" checkbox enabled, a Custom URLs textarea with entries like "https://app.example.com/api", and the "Attach URLs to BaseURL" dropdown -->
![Partial Recon -- Katana](images/partial-recon-katana.png)

Katana accepts **custom URLs** that must be within the project scope. The input panel shows how many BaseURLs are already in the graph. Custom URLs are validated against the project domain -- out-of-scope URLs are rejected with a clear error. The "Attach URLs to BaseURL" dropdown lets you link discovered endpoints to a specific parent URL.

### Example: Vulnerability Scanner (Nuclei)

<!-- Screenshot: partial-recon-nuclei.png -- Partial Recon modal for Nuclei showing: Input panel with "example.com (5 BaseURLs, 120 Endpoints)", Output panel with Vulnerability, CVE, MitreData, Capec, Endpoint, and Parameter node types, the three Nuclei-specific toggles (CVE Lookup, MITRE ATT&CK, Security Checks) all enabled, a Custom URLs textarea, and an API key warning for NVD key -->
![Partial Recon -- Nuclei](images/partial-recon-nuclei.png)

Nuclei shows the richest modal. Beyond custom URLs, it exposes **three settings overrides** (CVE Lookup, MITRE ATT&CK, Security Checks) that let you toggle sub-features without changing the project settings. It also shows API key warnings when NVD or Vulners keys are missing, explaining the impact on CVE enrichment.

### Graph Merge Behavior

Partial recon never duplicates data. Every graph update uses `MERGE` statements:

- If a node already exists (matched by its unique key -- e.g., subdomain name, IP address, port number on an IP), it is **updated** with new properties
- If the node does not exist, it is **created**
- Relationships are similarly merged -- running the same tool twice produces the same graph, not a doubled graph

When you provide custom inputs, the system creates a **UserInput** node in the graph linked to the results via `PRODUCED` relationships. This lets you trace which findings came from manual input vs. automated discovery. Orphan UserInput nodes (with no produced results) are automatically cleaned up.

### Empty Graph Warnings

If the graph has no data for a tool's required inputs and you have not provided custom targets, the modal shows a contextual warning. For example:

- Naabu with 0 IPs: *"Run Subdomain Discovery first to populate IPs, or add custom IPs/subdomains below"*
- Katana with 0 BaseURLs: *"Run Httpx first to discover BaseURLs, or add custom URLs below"*
- Nmap with 0 Ports: *"Run Naabu first to discover ports, or add custom IPs and ports below"*

The **Run** button is disabled when there are validation errors or when no targets are available (graph empty + no custom inputs + graph targets unchecked).

---

## Next Steps

- [Running Reconnaissance](Running-Reconnaissance) -- start a scan and monitor progress
- [Project Settings Reference](Project-Settings-Reference) -- complete reference for all 196+ parameters
- [Recon Presets](Recon-Presets) -- apply pre-built configurations with one click
- [Attack Surface Graph](Attack-Surface-Graph) -- explore the resulting knowledge graph
