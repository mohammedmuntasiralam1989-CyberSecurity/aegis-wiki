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

Each data node shows which tools **produce** it and which tools **consume** it. Hover over any data node to see a tooltip listing its producers and consumers.

### Edges (Dashed Lines)

All connections are **dashed lines** flowing from left to right:

- **Animated dashes** -- data is actively flowing (the connected tool is enabled)
- **Static dashes** -- the connected tool is disabled or the data node has no active producer
- **Colored by category** -- edges inherit the color of their data node category

The animation direction shows the data flow: from a tool to the data node it produces, and from a data node to the tool that consumes it.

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
| **Vuln Scanning** | Nuclei | Template-based vulnerability scanning with 9,000+ checks |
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
| All port scanners (Naabu, Masscan) + Shodan + OSINT Enrichment + Uncover + Httpx all disabled | Port, Service | Nmap, Httpx |
| Nmap + Httpx + Shodan + OSINT Enrichment all disabled | Technology | CVE Lookup |
| Shodan + OSINT Enrichment + Nmap + Nuclei all disabled | CVE | MITRE |

> **Note:** BaseURL has three true sources: **Httpx**, **GAU**, and **ParamSpider**. Disabling only Httpx does NOT starve BaseURL if GAU or ParamSpider is still enabled. Similarly, Port has multiple true sources (Naabu, Masscan, Shodan, OSINT Enrichment, Uncover, Httpx) -- all must be disabled for Port to be starved.

> **Important:** The chain-breaking logic uses a "true source" algorithm. Tools that both consume AND produce the same data type (e.g., Katana consumes BaseURL and produces BaseURL) are treated as recyclers, not original sources. Only tools that create data from scratch count as true sources.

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

## Produces and Consumes Reference

Every tool's input and output data types are defined in the node mapping and verified against the actual recon pipeline code. Here is the complete reference:

### Discovery Stage

| Tool | Consumes | Produces |
|------|----------|----------|
| Subdomain Discovery | Domain | Domain, Subdomain, IP, DNSRecord, ExternalDomain |
| URLScan | Domain | Domain, Subdomain, ExternalDomain, IP, Endpoint, Parameter |
| Uncover | Domain | IP, Subdomain, Port, Endpoint |

### OSINT Stage

| Tool | Consumes | Produces |
|------|----------|----------|
| Shodan | IP | IP, Port, Service, Subdomain, ExternalDomain, DNSRecord, Technology, Vulnerability, CVE |
| OSINT Enrichment | IP, Domain | IP, Domain, Subdomain, Port, Service, ExternalDomain, DNSRecord, Technology, Certificate, Vulnerability, CVE |

### Port Scanning Stage

| Tool | Consumes | Produces |
|------|----------|----------|
| Naabu | IP, Subdomain | Port, Service |
| Masscan | IP | Port, Service |
| Nmap | IP, Port | Port, Service, Technology, Vulnerability, CVE |

### HTTP Probing Stage

| Tool | Consumes | Produces |
|------|----------|----------|
| Httpx | Subdomain, IP, Port | BaseURL, Certificate, Technology, Header, ExternalDomain |

### Resource Enumeration Stage

| Tool | Consumes | Produces |
|------|----------|----------|
| Katana | BaseURL | Endpoint, Parameter, BaseURL, ExternalDomain |
| Hakrawler | BaseURL | Endpoint, Parameter, BaseURL, ExternalDomain |
| jsluice | BaseURL, Endpoint | Endpoint, Parameter, BaseURL, Secret, ExternalDomain |
| FFuf | BaseURL, Endpoint | Endpoint, BaseURL, ExternalDomain |
| GAU | Domain, Subdomain | Endpoint, Parameter, BaseURL, ExternalDomain |
| ParamSpider | Domain, Subdomain | Endpoint, Parameter, BaseURL, ExternalDomain |
| Kiterunner | BaseURL | Endpoint, BaseURL |
| Arjun | BaseURL, Endpoint | Parameter, ExternalDomain |

### JS Recon Stage

| Tool | Consumes | Produces |
|------|----------|----------|
| JS Recon | BaseURL, Endpoint | Secret, Endpoint, Parameter, Subdomain, ExternalDomain, Technology |

### Vulnerability & Enrichment Stage

| Tool | Consumes | Produces |
|------|----------|----------|
| Nuclei | BaseURL, Endpoint, Technology, Domain | Vulnerability, Endpoint, Parameter, CVE, MitreData, Capec |
| CVE Lookup | Technology | CVE, MitreData, Capec |
| MITRE | CVE | MitreData, Capec |
| Security Checks | BaseURL, IP, Subdomain, Domain | Vulnerability |

---

## Next Steps

- [Running Reconnaissance](Running-Reconnaissance) -- start a scan and monitor progress
- [Project Settings Reference](Project-Settings-Reference) -- complete reference for all 196+ parameters
- [Recon Presets](Recon-Presets) -- apply pre-built configurations with one click
- [Attack Surface Graph](Attack-Surface-Graph) -- explore the resulting knowledge graph
