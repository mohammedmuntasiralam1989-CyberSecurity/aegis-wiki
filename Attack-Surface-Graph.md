<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/attack-surface-graph](https://www.redamon.org/docs/attack-surface-graph)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Attack Surface Graph

RedAmon uses a **Neo4j graph database** as the single source of truth for every finding. The graph stores the complete topology of the target's attack surface as an interconnected knowledge graph, enabling both visual exploration in the webapp and intelligent querying by the AI agent.

---

## Node Types

The node types below are grouped into eight categories. Every node label, with the key a write dedupes on, is declared in `graph_db/schema_keys.py`; the agent's attack-chain nodes are described on the [EvoGraph](EvoGraph-Attack-Chain-Evolution) page.

### Infrastructure Nodes

Represent the network topology:

| Node | Key Properties | Description |
|------|---------------|-------------|
| **Domain** | name, registrar, creation_date, expiration_date, WHOIS data, recon coverage record, `is_wildcard_zone`, `wildcard_ips` | The registrable (organisation) domain, with its WHOIS information; one per registrable domain, however many scan roots sit under it. A deeper scan root that is a target is a `Subdomain` with `is_scan_root: true`. `is_wildcard_zone` is true when random names under it resolved (wildcard DNS), with the addresses they got in `wildcard_ips`; false when they did not; absent when no check ran |
| **Subdomain** | name, has_dns_records, status, status_codes, http_live_url_count, `ai_service_hint` | Discovered hostname with HTTP liveness (status: "resolved", "unverified", "no_http", or HTTP code like "200", "404"). "unverified" means nobody resolved the name: it was written with DNS Resolution off, or by a passive source (Uncover, passive DNS); it is never counted as resolved. A Subdomain that is itself a checked zone (a deeper scan root) carries `is_wildcard_zone` and `wildcard_ips` as on Domain. `ai_service_hint` is set when TXT/NS records reveal an AI provider tenancy -- see [Adversarial AI Recon](Adversarial-AI-Recon). A hostname an IP-mode run scanned on its target IPs has `source: 'ip_hostname_selection'` and `ip_hostname_reason` (`scanned`, or `out_of_policy` once a narrowed hostname policy no longer admits it); its org Domain carries `ip_hostname_org: true`. |
| **IP** | address, version, is_cdn, cdn_name, asn, `ownership`, `ownership_reasons`, `default_cert_names`, `current_dns_names` | Resolved IP address with CDN/ASN metadata and its [ownership tag](#ip-ownership) |
| **Port** | number, protocol, state | Open port on an IP |
| **Service** | name, product, version, banner, `ai_runtime_version` | Running service with version info. `ai_runtime_version` is set when Nmap's `-sV` product/version matches a known AI runtime (ollama, vllm, litellm, tgi, triton, llama.cpp) -- see [Adversarial AI Recon](Adversarial-AI-Recon). |
| **ExternalDomain** | domain, sources, redirect_from_urls, redirect_to_urls, status_codes_seen, times_seen, `ip_hostname_reason`, `ip_hostname_org`, `ip_hostname_evaluated_at` | Out-of-scope domain encountered during recon (redirects, crawling, historical scans). In IP mode also every hostname seen on a target IP and not scanned: a grey recorded name, linked by `SEEN_ON` to each IP it was seen on, with why it was not scanned in `ip_hostname_reason` and its registrable domain in `ip_hostname_org`. A recorded name is never a target; see [Hostnames on target IPs](Running-Reconnaissance#hostnames-on-target-ips-ip-mode) |

### IP ownership

[IP Attribution](Running-Reconnaissance#ip-attribution-after-group-4) runs after the HTTP probe and tags every IP once:

| Property | Meaning |
|---|---|
| `ownership` | `shared_edge` (a CDN edge serving many companies), `dedicated` (the certificate it presents without SNI covers a target domain) or `unknown` (neither could be shown). Never "not the target's". Absent on an IP no scan has attributed yet: read it as not checked |
| `ownership_reasons` | Why, e.g. `in a published CDN edge range`, `default certificate covers example.com`, `default certificate not checked (stealth mode)` |
| `default_cert_names` | The CN and SANs of the certificate the IP presents to a client that sends no SNI; absent when no handshake read one |
| `current_dns_names` | How many of the scan's DNS names resolve to the IP; 0 means none does any more (says nothing for an IP-mode target, listed by address) |

`is_cdn` is set by naabu, tlsx, httpx and a shared-edge tag (`cdn_source` names the tool when it was not naabu). A cloud label in `cdn_name` (aws, google) is not a shared edge. In the [node drawer](#graph-visualization), an IP shows an **Ownership** line such as "Shared edge (Cloudflare): default certificate covers no target domain; in a published CDN edge range", or "not checked yet".

A `RESOLVES_TO` link Shodan created from its reverse DNS or DNS records carries `source: 'shodan_rdns'` / `'shodan_dns'`: a PTR record does not say the name points at that IP today, so partial recon and the Priority Board's "gone host" check skip it.

### Web Application Nodes

Represent the application layer:

| Node | Key Properties | Description |
|------|---------------|-------------|
| **BaseURL** | url (scheme://host:port), scheme, host, source, coverage stamps (`js_recon_*`, `nuclei_*`) | One per HTTP service. Identifies the service location; per-path response data lives on `Endpoint`. The stamps say what JS Recon and Nuclei did on it ([below](#coverage-stamps-on-baseurl)). |
| **Endpoint** | path, method, baseurl, status_code, title, server, response_time_ms, resolved_ip, has_parameters, is_form, source, `is_ai_framework_detected`, `ai_framework_name`, `ai_frontend_product_guess` | Discovered URL path with HTTP method + full response metadata. AI-surface annotations live here -- see [Adversarial AI Recon](Adversarial-AI-Recon). |
| **Parameter** | name, position (query/body/header/path), is_injectable | Input parameter, flagged when vulnerable |

Several tools write the same Endpoint and Parameter, and a tool that did not observe a fact keeps the stored one: `has_parameters` only turns true, a parameter count of 0 (a tool such as FFuf or Kiterunner counts none) keeps the stored count, a Parameter's `input_type` and `required` stay when the tool states none, and `source` is the first writer's.

An Endpoint with `quarantined: true` came from an archived URL (urlscan, GAU, ParamSpider) that carried a leaked one-time link, a secret, a state-changing value or a web-shell trace. **It is never a request target**: no tool, agent or MCP client requests it, it has no `full_url`, its Parameters hold no value and a path token is stored as `{token}`. urlscan's own URLs are stored masked (`***` values) where scanners read them, and urlscan Parameters keep no sample value; the full link is kept for the operator in `unmasked_url` / `unmasked_urls`, which opens from the node and which no tool requests.

### Coverage stamps on BaseURL

"No Secret on app.example.com" can mean that JS Recon read the host's JavaScript and found nothing, that it was switched off, that the crawler handed it no JavaScript, or that the file cap cut the host. To tell those apart, a module that works per web host stamps every `BaseURL` it looked at in its run with five properties. Today [JS Recon](JS-Reconnaissance) (`js_recon_*`) and Nuclei (`nuclei_*`) do:

| Property | Meaning |
|---|---|
| `<module>_status` | `complete`: it checked everything it had. `partial`: part was cut. `no_input`: a live host with nothing to check (no JavaScript, for JS Recon). `failed`: nothing could be checked. |
| `<module>_reason` | Why the status is not `complete`: `file cap`, `host unreachable`, `analyzer failed or timed out`, `fatal: <error>` for JS Recon; `runtime cap`, `nuclei exited <code>`, `Docker not found`, `nuclei templates unavailable`, `no Nuclei templates selected` for Nuclei. Several are comma-separated. A JS Recon host of any status can also carry `trufflehog <status>: <reason>`: its [TruffleHog run](JS-Reconnaissance#the-trufflehog-sidecar) did not complete, which leaves the status as it was. |
| `<module>_inputs` | What it had for the host: JS files read, or URLs sent to Nuclei. |
| `<module>_outputs` | The findings it reported for the host. |
| `<module>_at` | When that run of the module started. |

A `BaseURL` without a module's stamp was **not scanned by it** when other BaseURLs of the project carry that stamp. When no BaseURL carries it at all, the project was scanned before stamps existed or never ran the module, and the honest reading is **coverage not recorded**, never "not scanned". A full recon rebuilds every BaseURL, so the stamps describe the latest full run plus any partial JS Recon or Nuclei run since; the [Recon Delta](Scan-Timeline) ignores them, since every run rewrites them.

In the graph, the [node drawer](#graph-visualization) shows them as a **Coverage** section on any BaseURL, one line per module ("JS analysis: complete, 12 files, 0 findings", "Nuclei: partial (runtime cap), 4 URLs, 1 finding", "not scanned by this module", "coverage not recorded"). [`graph_summary`](MCP-Server#which-hosts-were-actually-checked-coverage) counts them for external agents, the in-app agent reads the same counts, and the [report's JavaScript section](Pentest-Reports#javascript-reconnaissance-conditional) states them.

### Technology & Security Nodes

Represent detected software and security posture:

| Node | Key Properties | Description |
|------|---------------|-------------|
| **Technology** | name, version, categories, confidence, detected_by, known_cve_count | Framework, library, or server. `detected_by` is a comma-joined list of every tool that detected it (`httpx,wappalyzer,gvm`), with `gvm` always last; a later detection adds to the list rather than replacing it. `category` values starting with `ai-` (`ai-runtime`, `ai-vector-db`, `ai-framework`, `ai-proxy`, `ai-frontend`, `ai-sdk-client`) flag AI-surface technologies; `detected_by` values starting with `httpx-ai-` or `*-ai-port` identify the AI signal channel -- see [Adversarial AI Recon](Adversarial-AI-Recon). |
| **Header** | name, value, is_security_header | HTTP response header |
| **Certificate** | subject_cn, issuer, not_after, san, tls_version | TLS certificate details |
| **DNSRecord** | type (A/AAAA/MX/NS/TXT/SOA), value, ttl | DNS record |

### Vulnerability & Exploitation Nodes

Represent security findings and successful attacks:

| Node | Key Properties | Description |
|------|---------------|-------------|
| **Vulnerability** | id, name, severity (lowercase), source (nuclei/gvm/security_check/nmap_nse/graphql/subdomain_takeover/vhost_sni/cache_poisoning/serialized_scan/route_exposure/urlscan_leak/agent), curl_command | Scanner finding with evidence, or (`source='agent'`) one the [AI agent](AI-Agent-Guide#what-the-agent-adds-to-the-priority-board) recorded itself. Cache-poisoning findings add `confidence_tier`, `cache_header`, `cache_impact`, `cache_buster`, `poc_link`. [Serialized Object Detection](Serialized-Object-Detection) candidates (`source='serialized_scan'`) add `needs_agent_confirmation` (an `info` lead until the agent confirms it) plus `deser_language`, `deser_format`, `deser_transport`, `deser_location`, `deser_encoding_layers`, `deser_magic`, `evidence_snippet` |
| **CVE** | id, cvss, severity (uppercase), description, published | Known vulnerability from NVD |
| **MitreData** | cve_id, cwe_id, cwe_name, abstraction | CWE weakness mapping |
| **Capec** | capec_id, name, likelihood, severity, execution_flow | Common attack pattern |
| **ChainFinding** | finding_type, severity, title, evidence, confidence | EvoGraph: agent discovery (replaces legacy Exploit node) — see [EvoGraph](EvoGraph-Attack-Chain-Evolution) |

### JS Reconnaissance Nodes

Represent analyzed JavaScript files and their findings (hierarchical structure):

| Node | Key Properties | Description |
|------|---------------|-------------|
| **JsReconFinding** (js_file) | id, finding_type='js_file', title, source_url, is_uploaded | Analyzed JS file -- parent node for all findings from that file |
| **JsReconFinding** (finding) | id, finding_type, severity, confidence, title, evidence | Individual finding. `finding_type` ∈ {dependency_confusion, source_map_exposure, dom_sink, framework, dev_comment, email, internal_ip, object_reference, cloud_asset, external_domain}. Type-specific extras: dependency_confusion -> package_name/package_scope/npm_exists (absent when the registry gave no answer)/recommendation/source_urls (the first five importing files, sorted; the finding hangs off the first of them); cloud_asset -> cloud_provider/cloud_asset_type; external_domain -> times_seen/sample_urls; object_reference -> potential_idor (UUID v4 heuristic, not actual IDOR detection) |
| **JsReconFinding** (ai-sdk-*) | id, finding_type, severity, confidence, sdk_name, ai_provider, sample, byte_offset, detection_method | **Phase 6 — Adversarial AI**. `finding_type` ∈ {ai-sdk-client, ai-sdk-key-literal, ai-sdk-browser-allowed, ai-frontend-detected, ai-provider-url}. AI/LLM SDK signals discovered inside JS bundles by `match_ai_sdk()`. `sdk_name` is the canonical vendor product name (OpenAI, Anthropic, LangChain Core, Pinecone, Open WebUI, etc.). `sample` is a redacted form of the captured key (first 6 + "..." + last 4 — never the full secret). `byte_offset` makes the node id stable across re-scans for idempotent MERGE. See [Adversarial AI Recon → JS Recon AI SDK Detection](Adversarial-AI-Recon#js-recon-ai-sdk-detection). |
| **Secret** (JS Recon) | source_url, matched_text, validation_status, **detection_method**, **line_number**, **alternate_names**, validation_info | `detection_method` is `regex`, or `trufflehog` for a key only JS Recon's TruffleHog engine found. `line_number` is the key's line in its file. `alternate_names` lists the other rules that matched the same key, and `TruffleHog:<Detector>` when TruffleHog found it too; `validation_info.trufflehog` holds what TruffleHog said. See [the TruffleHog engine](JS-Reconnaissance#the-trufflehog-engine) |
| **Secret** (AI-enriched) | source_url, matched_text, validation_status, **ai_provider**, **ai_finding_id** | Existing Secret node gets two extra properties when a Phase 6 `ai-sdk-key-literal` finding's captured value overlaps. `ai_provider` carries the AI vendor name (e.g. `"OpenAI SDK constructor"`, `"Langfuse Secret Key"`). `ai_finding_id` is the foreign key into the matching `JsReconFinding` for full provenance. Enrichment is gated on the Secret's `matched_text` starting with a known AI-key prefix (`sk-`, `hf_`, `lsv2_`, `gsk_`, `r8_`, `pcsk_`, `pplx-`, `xai-`, `csk-`, `tgp_`, `pa-`, `AIzaSy`, `co_`, `rpa_`, `pk-lf-`, `fw_`) so Stripe/Slack/AWS literals are never wrongly enriched. Existing "all leaked secrets" queries gain AI context automatically: `MATCH (s:Secret) WHERE s.ai_provider IS NOT NULL`. |

> Each JS file becomes a `JsReconFinding` node with `finding_type='js_file'`. All findings, secrets, and endpoints from that file are linked to it -- not directly to Domain/BaseURL. Secrets and endpoints reuse the existing **Secret** and **Endpoint** node types with `source='js_recon'`. `external_domain` findings are the exception: they link directly to `Domain` since they have no single parent JS file. Phase 6 AI SDK findings ride on the existing `JsReconFinding` label with new `finding_type` values prefixed `ai-` — no new node labels, no parallel taxonomy.

### Secret Multiscanner Nodes

Represent findings from the [Secret Multiscanner](Secret-Multiscanner). One scan node per **project + source**, so a Docker scan and a GitHub scan of the same project are two independent subgraphs:

| Node | Key Properties | Description |
|------|---------------|-------------|
| **MultiscannerScan** | id, source, source_label, run_id, target, verification_enabled, scan_start_time, scan_end_time, duration_seconds, status, total_findings, validated_findings, assets_scanned | Scan metadata and statistics, one per project + source |
| **MultiscannerRepository** | id, name, source, asset_kind, scan_id | A scanned repository (sources: git, github, github deleted commits, gitlab) |
| **MultiscannerImage** | id, name, source, asset_kind, scan_id | A scanned container image, `namespace/image:tag` (source: docker) |
| **MultiscannerModel** | id, name, source, asset_kind, scan_id | A scanned model, space or dataset (source: huggingface) |
| **MultiscannerBucket** | id, name, source, asset_kind, scan_id | A scanned object-storage bucket (sources: s3, gcs) |
| **MultiscannerEndpoint** | id, name, source, asset_kind, scan_id | A scanned service or scan root (sources: jenkins, elasticsearch, postman, circleci, travisci, filesystem) |
| **MultiscannerFinding** | detector_name, validation_status, source, asset, location, finding_kind, redacted, commit, line, link, timestamp, extra_data | One deduplicated secret. `validation_status` ∈ {validated (confirmed live), unvalidated (API rejected it), verify_error (the verify call failed), unverified (verification was off)}. `finding_kind='image_history'` marks a secret baked into a Dockerfile `RUN`/`ENV` directive, whose path exists in no filesystem |

> Asset nodes are grouped by **shape**, not one label per source, so 14 sources produce 5 asset labels instead of 14. Findings are deduplicated on source + asset + location + line + detector, so the same secret found by two sources stays two findings: the second source's context is a separate fact.


### Supply-Chain Nodes

Represent dependencies discovered by [Supply-Chain Scanning](Supply-Chain-Scanning) and their malicious/suspicious verdicts. Shared by all three layers (L1 SBOM/repo audit, L2 live-target harvest, L3 agent tools), so the same package deduplicates onto one node no matter how it was found:

| Node | Key Properties | Description |
|------|---------------|-------------|
| **Package** | purl, ecosystem, name, version, source, source_path | A discovered dependency. Merge key `(purl, user_id, project_id)`. `version` is nullable (a black-box L2 sighting may not know it, which makes the package `unverdictable`). `source` ∈ {sbom, lockfile, dir, sourcemap, retirejs, import, wappalyzer, osv, finding} |
| **MalPackageFinding** | finding_id, verdict, source_tool, advisory_id, severity, confidence, title, soft_error, aliases, incident_* | A verdict about a package. `verdict` ∈ {malicious (OSV `MAL-`), suspicious (GuardDog / typosquat)}; `source_tool` ∈ {osv, guarddog, typosquat}. `soft_error=true` means the behavioural pass produced no verdict (rendered as *not analysed*, not a clean result). The seven `incident_*` properties carry the supply-chain incident write-up when the offline catalog matched; all NULL means "not in the catalog **or** never synced", never "safe". Merge key `(finding_id, user_id, project_id)` |
| **SbomDocument** | id, name | The parent of every package read out of an uploaded SBOM / lockfile (`id: sbom-<user>-<project>-<filename>`). A GitHub-repo L1 scan uses `GithubRepository` as the anchor instead |

> The `CVE` / `GHSA` half of an OSV verdict reuses the existing **Vulnerability** label with `source='osv'` (not a new node type), and a repository L1 scan anchors to the existing **GithubRepository** node shared with GitHub Secret Hunt. So only three labels are genuinely new.

---

## Relationship Chain

The graph connects nodes through directed relationships that mirror real infrastructure:

```
Domain ──HAS_SUBDOMAIN──> Subdomain
Domain ──HAS_EXTERNAL_DOMAIN──> ExternalDomain
ExternalDomain ──SEEN_ON──> IP    [IP mode: a hostname recorded on a target IP, with its sources and dates]
Subdomain ──RESOLVES_TO──> IP
IP ──HAS_PORT──> Port
Port ──RUNS_SERVICE──> Service
Port ──SERVES_URL──> BaseURL
Service ──POWERED_BY──> BaseURL
BaseURL ──HAS_ENDPOINT──> Endpoint
Endpoint ──USES_TECHNOLOGY──> Technology    [http_probe — incl. AI signatures]
Endpoint ──HAS_HEADER──> Header
Endpoint ──HAS_CERTIFICATE──> Certificate
Endpoint ──HAS_PARAMETER──> Parameter
Technology ──HAS_KNOWN_CVE──> CVE
CVE ──HAS_CWE──> MitreData
MitreData ──HAS_CAPEC──> Capec
Vulnerability ──FOUND_AT──> Endpoint
Vulnerability ──AFFECTS_PARAMETER──> Parameter
Vulnerability ──HAS_CVE──> CVE
IP/Subdomain/Domain ──HAS_VULNERABILITY──> Vulnerability

Nmap enrichment (service detection + NSE scripts):
Service ──USES_TECHNOLOGY──> Technology
Port ──HAS_TECHNOLOGY──> Technology
Vulnerability ──AFFECTS──> Port
Vulnerability ──FOUND_ON──> Technology
IP ──HAS_VULNERABILITY──> Vulnerability        [host-level NSE script: host_level=true, port 0]

JS Reconnaissance (hierarchical: parent -> file -> findings):
BaseURL ──HAS_JS_FILE──> JsReconFinding(js_file)     [pipeline-crawled JS]
Domain  ──HAS_JS_FILE──> JsReconFinding(js_file)     [uploaded JS files]
JsReconFinding(js_file) ──HAS_JS_FINDING──> JsReconFinding
JsReconFinding(js_file) ──HAS_SECRET──> Secret        [source='js_recon']
JsReconFinding(js_file) ──HAS_ENDPOINT──> Endpoint    [source='js_recon']
Domain ──HAS_JS_FINDING──> JsReconFinding(external_domain)   [no single parent JS file]

Secret Multiscanner (one scan per project + source):
Domain ──HAS_MULTISCANNER_SCAN──> MultiscannerScan
MultiscannerScan ──HAS_ASSET──> MultiscannerRepository | MultiscannerImage | MultiscannerModel | MultiscannerBucket | MultiscannerEndpoint
<asset node> ──HAS_FINDING──> MultiscannerFinding

Supply-Chain scanning (L1 SBOM/repo audit + L2 live-target harvest):
Domain ──HAS_SBOM_DOCUMENT──> SbomDocument       [L1 upload anchor, when a Domain exists]
Domain ──HAS_REPOSITORY──> GithubRepository       [L1 repo anchor; GitHub Hunt reaches the same node via GithubHunt]
SbomDocument ──DEPENDS_ON──> Package               [L1 uploaded SBOM/lockfile]
GithubRepository ──DEPENDS_ON──> Package           [L1 cloned repo]
BaseURL ──DEPENDS_ON──> Package                    [L2 live target serves this dependency]
Package ──FLAGGED_AS──> MalPackageFinding          [malicious (OSV MAL-) / suspicious (GuardDog, typosquat)]
Package ──HAS_VULNERABILITY──> Vulnerability       [source='osv'; the CVE/GHSA half]
BaseURL ──CONTACTS_MALICIOUS_HOST──> ThreatPulse   [target contacted a host a published incident names]

EvoGraph bridges (attack chain → recon graph):
AttackChain ─ ─CHAIN_TARGETS─ ─> IP / Subdomain
ChainStep ─ ─STEP_TARGETED─ ─> IP / Port
ChainStep ─ ─STEP_EXPLOITED─ ─> CVE
ChainFinding ─ ─FOUND_ON─ ─> IP / Subdomain
ChainFinding ─ ─FINDING_RELATES_CVE─ ─> CVE
ChainFinding ─ ─EVIDENCES─ ─> Vulnerability       [source='agent': the agent's own finding this sighting became or re-saw]
```

### Vulnerability Source Differences

Vulnerabilities connect differently depending on their source:

| Source | Connection Pattern |
|--------|-------------------|
| **Nuclei** (web application) | Linked via `FOUND_AT` to the Endpoint and `AFFECTS_PARAMETER` to the vulnerable Parameter |
| **GVM** (network level) | Linked via `HAS_VULNERABILITY` directly to IP and Subdomain nodes |
| **Nmap NSE** (service level) | Linked via `AFFECTS` to Port, `FOUND_ON` to Technology, and `HAS_CVE` to CVE. A host-level script result (`<hostscript>`, e.g. `smb-vuln-ms17-010`) has no port: it carries `host_level: true` and `port_number` 0, is linked via `HAS_VULNERABILITY` from its IP, and keeps the `HAS_CVE` link |
| **Security checks** (DNS/email/headers) | Linked via `HAS_VULNERABILITY` to Subdomain or Domain |
| **Route exposure** (`route_exposure`) | Leads linked via `HAS_VULNERABILITY` from their Endpoint and BaseURL; signature findings (exposed files, consoles, debug pages) from the BaseURL only, since an exposed file never becomes an Endpoint. See [Route Exposure Scan](Route-Exposure-Scan) |
| **urlscan history** (`urlscan_leak`) | Linked via `HAS_VULNERABILITY` from the host's Subdomain (the Domain for the org's own name). A public record of what urlscan visits showed (leaked one-time links, sensitive files, open redirects, problem pages, deleted-service pages kept after the HTTP probe), "seen on urlscan", never confirmed by RedAmon and at most high. Secrets found in those URLs are `Secret {source: 'urlscan'}`, keyed by an HMAC of the value, with the value and the full URL kept for display, from `(Subdomain)-[:HAS_SECRET]->`. The same records from the web archives' URLs (GAU, ParamSpider) are `source: 'url_archive'`. The addresses visits recorded are `(Subdomain)-[:HISTORICALLY_RESOLVED_TO {source: 'urlscan', first_seen, last_seen}]->(IP)`: history, not current DNS |
| **Web cache poisoning** (`cache_poisoning`) | Linked via `HAS_VULNERABILITY` to the Endpoint and its BaseURL (both MERGEd on the fly so the finding always lands in a connected subgraph). See [Web Cache Poisoning](Web-Cache-Poisoning#graph-schema) |
| **The RedAmon agent** (`agent`) | A weakness the [AI agent](AI-Agent-Guide#what-the-agent-adds-to-the-priority-board) recorded in a chat. Exactly one `HAS_VULNERABILITY` parent, the most specific recon node it was found on (BaseURL, Port, IP, Subdomain, or the apex Domain), plus at most one `FOUND_AT` Endpoint and one `AFFECTS_PARAMETER` Parameter, and an `EVIDENCES` link from each chat sighting. Recon never creates or deletes it: after a scan rebuilds the assets it is re-attached, and a finding whose host left recon hangs off the organisation's Domain. Its own facts carry an `agent_` prefix (`agent_proven`, `agent_confidence`, `agent_anchor_state`, ...) |

---

## Multi-Tenant Design

Every node includes `user_id` and `project_id` properties. All queries are automatically scoped to the current user and project — the AI agent never generates tenant filters itself, preventing accidental cross-project data access.

### Query Pattern

```cypher
MATCH (d:Domain {user_id: $userId, project_id: $projectId})
-[:HAS_SUBDOMAIN]->(s:Subdomain)
-[:RESOLVES_TO]->(ip:IP)
-[:HAS_PORT]->(p:Port)
RETURN d, s, ip, p
```

To start from a target name, match its **registrable** domain and filter the
subdomains: a project scoped to `*.api.example.com` has `Domain {name: 'example.com'}`,
and `MATCH (d:Domain {name: 'api.example.com'})` finds nothing.

```cypher
MATCH (d:Domain {user_id: $userId, project_id: $projectId, name: 'example.com'})
      -[:HAS_SUBDOMAIN]->(s:Subdomain)
WHERE s.name = 'api.example.com' OR s.name ENDS WITH '.api.example.com'
RETURN s
```

A saved graph view whose query names a Domain the current scope no longer has
(for example a view written before the graph moved to registrable domains) is
flagged in the views list, with the name it should use now.

A saved view's query runs read-only and is checked against a short list of what
it may contain before it runs: plain ASCII outside string literals and quoted
names, no `\uXXXX` escape anywhere (type the character itself), Neo4j's
built-in functions only (no `apoc`, `db.*` or plugin calls),
`:Label` in node patterns (not the `IS Label` form, `%` or a dynamic label), no
parameter but `$projectId`, no variable-length or quantified path, and one
statement. A query outside it answers 400 naming what to change, for example a
pasted non-breaking space or a Unicode dash: retype it in ASCII.

---

## How the AI Agent Uses the Graph

Before taking any offensive action, the agent queries the graph to build situational awareness:

1. **Attack surface mapping** — queries the Domain → Subdomain → IP → Port → Service chain
2. **Technology-CVE correlation** — traverses Technology → CVE relationships, prioritizing by CVSS score
3. **Injectable parameter discovery** — queries Parameter nodes flagged as `is_injectable: true`
4. **Exploit feasibility assessment** — cross-references ports, services, and CVEs to find matching Metasploit modules
5. **Post-exploitation context** — after exploiting, creates a `ChainFinding(exploit_success)` in the [EvoGraph](EvoGraph-Attack-Chain-Evolution), bridged to the target IP and CVE

The text-to-Cypher system includes 25+ example query patterns and automatically retries with error context on failure (up to 3 attempts).

---

## Graph Visualization

The graph is visualized on the [Red Zone](Red-Zone):

- **2D mode** — force-directed layout with pan, zoom, and node selection
- **3D mode** — WebGL rendering with rotation for large graphs
- **Render off** — a persistent per-project switch that stops the graph being fetched or drawn at all, for projects large enough to slow the browser down; the data stays readable in the table views
- **Color coding** — each node type has a distinct color. A Vulnerability the RedAmon agent recorded itself keeps the vulnerability colour and gets a ring in the ChainFinding orange, and the `EVIDENCES` links from its chat sightings are drawn in the attack-chain link colour
- **Filtering** — use the bottom bar to show/hide specific node types
- **Node drawer** — click any node to see all properties, copy an LLM-ready context brief, or [start an agent session from it](AI-Agent-Guide#starting-a-session-from-a-graph-node). On a BaseURL it adds a **Coverage** section: what JS Recon and Nuclei did on that host ([coverage stamps](#coverage-stamps-on-baseurl)). On a finding the RedAmon agent recorded it adds **Agent evidence**: demonstrated or the agent's claim, how often it was seen, the chats that saw it (with **Open chat** on your own), and any scanner finding it may duplicate

![Node drawer on a Vulnerability the RedAmon agent recorded in a lab project: Basic Info, then Agent evidence with the agent's claim, how often it was seen, where it is attached and the chat that saw it, with Open chat](images/node-drawer-agent-evidence.png)

---

## EvoGraph Bridge

The recon graph is connected to RedAmon's **EvoGraph** (Evolutive Attack Chain Graph) through bridge relationships. EvoGraph tracks everything the AI agent does during exploitation sessions — every tool execution, finding, decision, and failure — and bridges back to the recon graph nodes they relate to.

| Relationship | From (EvoGraph) | To (Recon Graph) | Purpose |
|-------------|-----------------|-------------------|---------|
| `CHAIN_TARGETS` | AttackChain | IP / Subdomain / Port / CVE / Domain | Attack chain's target |
| `STEP_TARGETED` | ChainStep | IP / Subdomain / Port | Step's target infrastructure |
| `STEP_EXPLOITED` | ChainStep | CVE | CVE this step attempted to exploit |
| `STEP_IDENTIFIED` | ChainStep | Technology | Technology identified during this step |
| `FOUND_ON` | ChainFinding | IP / Subdomain | Where the finding was discovered |
| `FINDING_RELATES_CVE` | ChainFinding | CVE | CVE related to the finding |
| `CREDENTIAL_FOR` | ChainFinding | Service / Port | Service/port the credential works on |
| `EVIDENCES` | ChainFinding | Vulnerability (`source: "agent"`) | The agent's own finding this sighting became, or was seen again as; its live chats are read through it, so a deleted chat drops out by itself |

This means you can traverse from any recon graph node to see all attack chain activity that targeted it — enabling cross-session intelligence queries like "what has been tried against this IP?" or "which CVEs have been successfully exploited?".

> **Full details:** See [EvoGraph — Attack Chain Evolution](EvoGraph-Attack-Chain-Evolution) for the complete attack chain graph schema, node types, and cross-session learning.

---

## Next Steps

- **[Red Zone](Red-Zone)** — learn how to explore the graph visually
- **[AI Agent Guide](AI-Agent-Guide)** — see how the agent queries the graph
- **[EvoGraph — Attack Chain Evolution](EvoGraph-Attack-Chain-Evolution)** — understand the attack chain graph that bridges to the recon graph
- **[Scan Timeline](Scan-Timeline)** — snapshot this graph as a version, activate past versions, and diff two scans (Recon Delta)
- **[Data Export & Import](Data-Export-and-Import)** — export graph data
