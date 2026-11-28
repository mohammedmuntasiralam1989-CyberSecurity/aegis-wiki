<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/origin-discovery](https://www.redamon.org/docs/origin-discovery)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Origin Discovery (CDN/WAF unmasking)

The **Origin Discovery** module finds the real origin server hiding behind a CDN or WAF (Cloudflare, Akamai, Fastly, CloudFront, Imperva, Sucuri, and friends), and proves it is reachable directly, without the shield.

It runs as a **GROUP 6 Phase A** scanner (parallel with Nuclei, GraphQL Security, Subdomain Takeover, VHost & SNI, Web Cache Poisoning and Route Exposure). It is **disabled by default**. Enable it in the project settings under the **Discovery & OSINT** tab, or run it on demand from the workflow graph (see [Partial recon](#partial-recon)).

Badge: **both**. It mixes *passive* source queries (public catalogues and DNS) with a small amount of *active* validation traffic to the candidate servers.

---

## The core concept

Think of a company that never publishes its office address. All its mail goes to a PO box, and the post office quietly forwards it to the real building. The PO box is the CDN/WAF. The real building is the **origin server**. When anyone looks up the site, they only ever see the PO box; every protection (the firewall, the bot filtering, the DDoS defence, the rate limiting) lives at the PO box.

If an attacker learns the real building's address and knocks on its door directly, they walk straight past every one of those protections. The origin usually serves the *same application* as the fronted site, but with none of the edge controls in front of it. So the whole game is: **find the hidden building.**

You can never simply *ask* for the hidden address. But the origin keeps leaving the same fingerprints in public places, and there are giant public catalogues of "every server on the internet and what it looks like" (Shodan, Censys, FOFA, ZoomEye) plus historical records of where names used to point (passive DNS, DNS history, certificate transparency). Origin Discovery pivots on each fingerprint to gather *candidate* origin IPs, then **confirms** each one by knocking on its door and comparing what comes back to the real site.

---

## Why the origin leaks (the fingerprints)

Every discovery source exploits one way the origin gives itself away:

| Fingerprint | Why it leaks | Sources that use it |
|-------------|--------------|---------------------|
| **The favicon** | People change where DNS points when they add a shield, but they almost never change the site's little tab icon. Its hash is indexed by the internet scanners. | Shodan, FOFA, ZoomEye |
| **The TLS certificate** | To serve HTTPS the origin presents a certificate naming the real domain; every cert is publicly logged. | crt.sh, Censys, Shodan, FOFA, ZoomEye |
| **The past** | Before the shield existed, the domain pointed straight at the origin. DNS-history archives preserve that address, and origins rarely move. | SecurityTrails, ViewDNS, OTX, VirusTotal |
| **The neighbours & the mail** | Side-doors like `mail.`, `ftp.`, `dev.`, `staging.`, `cpanel.` often skip the shield, and a domain's SPF/MX records literally list the IPs its mail infrastructure uses. | non-CDN subdomain probing, SPF/MX email records |

None of these *proves* anything on its own; each yields **suspects**. Confirmation is a separate, deliberate step ([the validator](#the-weighted-similarity-validator)).

---

## Pipeline position

```
GROUP 4  HTTP probing (httpx)  -> per host: is_cdn / cdn name / favicon_hash / server / status
GROUP 5  Resource enumeration
GROUP 6 Phase A  (parallel fan-out)
         Nuclei || GraphQL || Subdomain Takeover || VHost & SNI || Web Cache Poisoning || ORIGIN DISCOVERY
```

Origin Discovery is a **post-HTTP-probe active scanner**. It needs two things httpx produces in GROUP 4:

1. the **CDN classification** (`is_cdn`, the CDN name) so it knows *which* hosts are fronted and worth unmasking, and
2. the **favicon hash** for the Shodan/FOFA/ZoomEye favicon pivots.

Every Phase A tool is handed one deep copy of the shared recon result, taken before the first one starts, and its `_isolated` wrapper (`run_origin_discovery_enrichment_isolated`) copies it again, so no tool reads the dict while finished answers are merged into it. In **IP-mode** scans the security-checks producer runs sequentially *before* Phase A, so Origin Discovery and `check_waf_bypass` never overlap; in **domain-mode** they run as sibling Phase A threads and their graph writes are serialised through a single-worker executor.

---

## How a scan flows (the macro view)

```
1. SELECT fronted hosts   from http_probe.by_url: is_cdn flag, or the edge IP sits in a known CDN range
       |
2. GATHER candidates      per fronted host, from every enabled source (never-raise, per-target cache):
       keyless : non-CDN subdomains ; SPF/MX email IPs ; crt.sh SANs ; favicon mmh3
       scanners: Shodan (favicon + cert-CN + hostname) ; Censys/FOFA/ZoomEye (cert + favicon) ; OTX/VT passive DNS
       passive : SecurityTrails ; ViewDNS  (DNS history)
       |
3. FILTER (fail-closed)    drop non-routable/internal/metadata IPs (SSRF gate) ; drop CDN-range IPs ;
                           drop the host's CURRENT DNS resolution (that's the edge) ; drop RoE-excluded ;
                           cap at ORIGIN_DISCOVERY_MAX_CANDIDATES
       |
4. CONFIRM                 fetch the fronted host (reference) + each candidate IP directly and via a forged
                           Host header ; score HTML 60% + cert 25% + headers 15% (± status) ; confirm > threshold
       |
5. WRITE                   IP node (+ origin provenance) ; Subdomain-[:HAS_ORIGIN]->IP ; Vulnerability(waf_bypass)
```

---

## Discovery sources

Sources are organised into three groups, each independently toggleable. A source with no key configured is skipped silently; a source that errors records a soft marker and logs `[-][OriginDiscovery] host: source 'x' failed …`; it never sinks the run (the **never-raise** contract).

### Keyless group (`originDiscoveryKeyless`, default on)

Works with **zero API keys**; this is what keeps the module useful out of the box.

- **Non-CDN subdomain probing.** Resolves 44 origin-leaking subdomain names against the target domain (`mail`, `webmail`, `smtp`, `pop`, `imap`, `ftp`, `sftp`, `cpanel`, `whm`, `plesk`, `webmin`, `direct`, `origin`, `origin-www`, `direct-connect`, `dev`, `staging`, `stage`, `test`, `qa`, `uat`, `api`, `backend`, `admin`, `panel`, `old`, `legacy`, `backup`, `bak`, `ns1`, `ns2`, `dns`, `vpn`, `remote`, `gateway`, `mx`, `mx1`, `mx2`, `mailgw`, `autodiscover`, `autoconfig`, `portal`, `intranet`, `internal`). Any that resolve to a **routable, non-CDN** IP become candidates. This is the highest-yield keyless technique.
- **SPF / MX email records.** Parses the domain's `TXT` SPF record for `ip4:` / `ip6:` entries (expanding CIDRs up to /24), and resolves `MX` hosts to IPs, **skipping managed mail vendors** (`google`, `outlook`, `microsoft`, `mimecast`, `proofpoint`, `barracuda`, `pphosted`) whose IPs are never the origin.
- **crt.sh certificate transparency.** Queries crt.sh for every certificate naming the domain, extracts the SAN hostnames, and resolves them to off-CDN IPs (reuses RedAmon's `query_crtsh`). When crt.sh gives no answer, the hostnames come from crt.name instead, once per domain per run.
- **Favicon hash.** Read from the httpx probe when available; otherwise the module self-fetches `/favicon.ico` (SSRF-guarded, rate-limited) and computes the hash itself. Feeds the scanner favicon pivots below.

### Scanner group (`originDiscoveryScanners`, default on)

Reuses the internet-wide scanner keys you already store in Global Settings. Each source is skipped if its key is absent.

| Source | Query | Key reused |
|--------|-------|------------|
| **Shodan** | `http.favicon.hash:<mmh3>`, `ssl.cert.subject.cn:<host>`, `hostname:<host>` via `/shodan/host/search` | `shodanApiKey` |
| **Censys** | `cert.names: <host>` (Platform search) | `censysApiToken` + `censysOrgId` |
| **FOFA** | `cert="<host>"`, `icon_hash="<mmh3>"` | `fofaApiKey` |
| **ZoomEye** | `ssl.cert.subject.cn="<host>"`, `iconhash="<mmh3>"` | `zoomEyeApiKey` |
| **AlienVault OTX** | passive-DNS A/AAAA history for the domain | `otxApiKey` (optional) |
| **VirusTotal** | `domains/<domain>/resolutions` (passive DNS) | `virusTotalApiKey` |

> **Key delivery (important).** These keys are normally only loaded into the scan when *their own* enrichment tool is enabled. Origin Discovery widens that gate: with **Origin Discovery + its scanner group on**, the stored Shodan/Censys/FOFA/ZoomEye/OTX/VT keys are delivered *even if those tools' own toggles are off*, so the favicon/cert pivots actually fire. (Without this widening they would silently no-op; internally tracked as fix **G10**.)

### Passive-DNS group (`originDiscoveryPassiveDns`, default on)

Historical A records that reveal the pre-CDN origin. These use two **net-new** keys.

| Source | Endpoint | Key |
|--------|----------|-----|
| **SecurityTrails** | `GET /v1/history/<domain>/dns/a` (key in the `APIKEY` header) | `securitytrailsApiKey` |
| **ViewDNS** | `GET /iphistory/?domain=&apikey=&output=json` (key in the query string; the URL is never logged) | `viewdnsApiKey` |

### urlscan group (`originDiscoveryUrlscan`, default on)

Two clues from [urlscan.io](Project-Settings-Reference#urlscanio-enrichment). urlscan only **proposes** suspects; the filter and the live check below decide. It runs **first**, so the candidate cap never pushes its suspects out.

![The fourth Origin Discovery source switch, urlscan history and file fingerprint, with its description and the urlscan key line](images/origin-discovery-urlscan-source.png)

| Clue | Where it comes from | Cost |
|------|---------------------|------|
| **Old addresses** (`origin_source: urlscan_history`, method `ip_history`) | The IPs public urlscan visits recorded for exactly this host, from the visits the URLScan module already downloaded in GROUP 1: newest first, CDN ranges, this scan's CDN flags and the host's current addresses removed, at most 5 per host. Before a site moved behind the CDN, its visits recorded the real server | no search, no request |
| **The same file** (`urlscan_hash` / `urlscan_filename`, methods `file_hash` / `file_name`) | The host's own build JavaScript file, found in the reference page's `<script src>` (then in the crawler's JS list): on the fronted host or another in-scope host, with a build code (`app.8f3a91c2.js`, `index-BXy7a9Qe.js`) and not a shared framework file (`framework`, `webpack`, `runtime`, `vendor`, `jquery`, `react`…). It is downloaded once (no redirect followed, up to 20 MB), fingerprinted (SHA256 of the uncompressed body, what urlscan indexes) and searched: `hash:<sha256>`, then `filename:"<name>"` only when the hash search found nothing. A visit whose page is a bare IP or an in-scope host gives its `page.ip`; other domains are only counted, never stored or probed, and a file more than 5 other domains loaded is ignored as shared | 1 download and 1 search per distinct file, at most **3 searches per scan**, counted against the URLScan section's *Max urlscan searches per scan* and this module's search budget |

The query holds only the fingerprint or the file name: urlscan is not told the target's domain, and RedAmon never submits a urlscan scan. **URLScan off means neither the URLScan module nor Origin Discovery contacts urlscan**, whatever this switch says (the form greys it out; presets and the API are checked in code). Without a urlscan key both clues see only the last 30 days. The hash search has its own circuit breaker (`urlscan:hash`): a refused search does not switch the main urlscan search off, while a rate limit pauses every urlscan call, as the provider asks.

---

## The favicon hash

The favicon fingerprint is the Shodan/FOFA/ZoomEye standard: **MurmurHash3 over the MIME-wrapped base64 of the raw icon bytes** (base64 with a newline every 76 characters), cast to a signed 32-bit int. RedAmon's httpx probe already computes this exact value and stores it per host, so the module reuses it directly; it only recomputes (self-fetching `/favicon.ico`) when httpx did not run the favicon probe (for example under stealth mode, which disables it). The self-fetch is an extra active request to the target, so it is routed through the module's rate limiter and only performed when the host passes the SSRF safety check.

---

## Candidate filtering (fail-closed)

Every candidate IP comes from **untrusted** third-party data (SPF ranges, Shodan/Censys results, passive DNS) or from the target itself, so each is filtered *before* it is ever probed or recorded. This is the module's most important safety control. A candidate is dropped, and counted under `candidates_meta[host].dropped`, if it is:

1. **Non-routable / internal / metadata (the SSRF gate).** `is_non_routable_ip` rejects RFC-1918 private, loopback, link-local, CGNAT (`100.64.0.0/10`), IETF-reserved, multicast and unspecified addresses (including `169.254.169.254` and IPv4-mapped IPv6 forms), and **fails closed** on anything it cannot parse. Without this, the weighted validator (which blindly connects to `https://<ip>`) would be an SSRF pivot into the internal network or cloud metadata.
2. **A CDN/WAF edge IP.** Checked against the published edge prefixes every recon module shares (`recon/helpers/cdn_ranges.py`: Cloudflare, Fastly, CloudFront, Azure Front Door, Imperva and Sucuri, each list with its source and date) *and* against this run's CDN flags: an IP naabu, httpx or tlsx (from the certificate issuer; a Cloudflare Origin CA issuer marks an origin and tags nothing) tagged with an edge CDN is dropped, and so is an IP [IP Attribution](Running-Reconnaissance#ip-attribution-after-group-4) tagged `shared_edge` (a partial run reads that tag from the IP node): a shared edge is never anyone's origin. A plain cloud-hosting label (`aws`, `azure`, `gcp`) is not an edge, since real origins run there. Akamai has no prefix list: its address space now mixes CDN edges with Akamai's compute cloud, so a prefix cannot tell an edge from a customer's server; an Akamai edge is caught by its response headers and by the default-certificate check below.
3. **The host's current DNS resolution.** The address the name resolves to today is the edge, not a find.
4. **On the engagement's excluded-hosts list.** Honoured via the shared exclusion filter.

Whatever survives is capped at `ORIGIN_DISCOVERY_MAX_CANDIDATES` (default 25) per fronted host.

---

## The weighted-similarity validator

Confirmation reproduces `unwaf`'s model. For each surviving candidate the module first does a **fast TCP connect** to each of the web ports `[80, 443, 8080, 8443, 8000, 8008, 8888, 9443]` and skips any that are closed or filtered (so a firewalled port never costs a full HTTP + TLS timeout). For each open port it fetches the candidate **two ways** (a direct request, and a request carrying a forged `Host:` header for the fronted domain) and scores each response against the **reference** (the fronted host fetched once up front):

```
overall = 0.60 · HTML_similarity
        + 0.25 · TLS_cert_match      (0.50 serial + 0.25 CN + 0.25 SAN overlap)
        + 0.15 · header_match        (Server + X-Powered-By exact, Set-Cookie name overlap)
        ± status_code_adjustment     (equal & ≥400: −0.10 ; equal & OK: +0.05 ; OK/error mismatch: −0.20)
```

- **HTML similarity** is a `difflib` ratio over the extracted *text* of each page (tags stripped), capped at 64 KB per side to bound cost.
- The result is clamped to `[0, 1]`, multiplied by 100, and the candidate is **confirmed when the score exceeds `ORIGIN_DISCOVERY_THRESHOLD`** (default 60).
- A response is discarded before scoring if it is a 5xx or **still carries WAF/CDN response headers** (`cf-ray`, `x-amz-cf-id`, `x-sucuri-id`, `x-served-by: cache-…` (Fastly), `x-cache` or `via` naming CloudFront, `via: 1.1 varnish`, `via: 1.1 google`, any `x-akamai-*` header, a `cloudflare`/`akamai`/… `Server` value, …), which means the request went through the edge, so it is not a bypass. The signatures live in the shared `recon/helpers/cdn_ranges.py`. A generic header such as `x-cache: HIT` alone does not count: an origin's own cache sets it too.
- **Empty-body / API fronted hosts:** when the fronted host serves no comparable HTML (a JSON API, a 204, an empty redirect target), the 60% HTML weight is unavailable and the score can never reach the threshold. In that case an **exact TLS match** (cert component ≥ 0.5: a serial match, or matching CN plus all SANs) is treated as a definitive same-server signal and confirms the origin on its own. Without this, origins behind non-HTML front-ends would be silently missed.

### The own-file check (every source)

When the fronted host has its own build file, the attempt with the best page score (passing or not) also asks the suspect for that file, once: `GET https://<ip>:<port>/assets/app.8f3a91c2.js` with the file's host in `Host`, no redirect followed. The **same bytes confirm the origin at 85 or more** (`file_match: true`), even when the page differs a little (a cookie banner, another language) and even for a single-page app whose reference page has no text to compare. A missing or different file leaves the page score to decide (`file_match: false`). A response with WAF headers is no file, and the default-certificate check below still caps a shared edge at 79. This helps every source (crt.sh, Shodan, passive DNS…), not only urlscan, and costs one request per suspect, only for hosts with an own file.

### The default-certificate check (shared edge or dedicated origin)

An edge IP outside the known CDN list, asked with the brand's `Host` and SNI, serves the brand's page **and** certificate, so it scores like the origin (HTML ≈ 1 and certificate 1, about 100: High). What it answers a client that names **no** host tells the two apart: a dedicated origin presents its own certificate, a shared edge a generic one or another tenant's.

So each candidate that passes the score gets **one TLS handshake without SNI**, on the matched port when it is a TLS port, else 443:

| The default certificate | Effect |
|---|---|
| covers the target's domain (CN or a SAN equal to it or under it, wildcards included) | the score stands; the evidence says "default certificate belongs to the target" |
| does not | likely a shared edge: the confidence is **capped below 80, so Medium at most**, and the evidence says "default certificate does not belong to the target". The empty-body certificate path is capped the same way |
| could not be fetched (port closed, timeout, TLS error, host marked unreachable) | **no cap**; the evidence says `default certificate: not checked (<reason>)`. A failed side check is never evidence either way |

No PTR or whois-organisation match is required: real origins on AWS or GCP have generic reverse DNS and an "Amazon" or "Google" whois owner.

The handshake obeys the same limits as the rest of the module: it re-checks the address with the SSRF guard immediately before dialling, skips an RoE-excluded IP, waits on `ORIGIN_DISCOVERY_RATE` (capped by the RoE ceiling, 1 rps in stealth mode), goes through host health, sends no SNI and follows nothing. It runs only when the module's active probing runs.

Origin Discovery's validator (`_score_candidate`) is a **standalone scorer**: it does *not* reuse the security-checks `check_waf_bypass` routine, and it carries **no AI/LLM classifier step** (internally **G4**), so a scan never fires an LLM call per candidate; confirmation is purely the weighted HTML/cert/header score above. It still *converges in the graph* with any `check_waf_bypass` finding for the same exposure; see [Deduplication and tenant isolation](#deduplication-and-tenant-isolation).

---

## Search budget and per-target cache

- **Per-target cache.** Every per-domain search (favicon hash, cert-CN, passive DNS, crt.sh, SPF/MX, subdomain probing) is memoised for the run by `(source, domain/host)`. So N fronted subdomains of one domain hit each API (and each 500-name crt.sh resolution) **once**, not N times. Only *non-empty* results are cached, so a transient failure on one host does not blank the source for the rest.
- **Search budget.** A per-scan `ORIGIN_DISCOVERY_MAX_SEARCH_CALLS` budget (default 50) is decremented only on a genuine, non-cached **keyed scanner search**. When it reaches zero the remaining keyed sources are skipped and a soft marker is recorded; this stops Origin Discovery from starving the sibling Shodan/Censys modules of query credits. Cached hits never draw the budget down.
- **A host it could not fully search keeps its findings.** A host is recorded as not fully checked when the budget refused one of its keyed searches, a candidate source did not answer (a urlscan file search past the three-per-scan cap included), the fronted host did not answer the reference fetch the candidates are compared against (or that fetch was stopped at a redirect hop: one into a host the Rules of Engagement exclude, one into an internal or metadata address on another host, or a sixth redirect; see the trust boundaries below), a candidate check failed, or processing the host failed. It gets a coverage gap under source `origin_discovery` naming the reason, and the end-of-run prune keeps its earlier Origin Discovery findings; every other module's findings on it prune as usual. A Domain batch shares one budget across its groups, so if the budget always runs out at the same group, the later groups' hosts keep their findings until a run searches them.

---

## Concurrency, rate, and safety model

- **Concurrency.** Fronted hosts are processed one at a time; within a host, candidate validation fans out through a bounded `ThreadPoolExecutor` sized by `ORIGIN_DISCOVERY_WORKERS` (default 10).
- **Rate.** All active traffic (the TCP port checks, the validation fetches, the TLS handshakes of the certificate comparison, subdomain resolution, the favicon self-fetch) passes through a per-module rate limiter (`ORIGIN_DISCOVERY_RATE`). The fronted host's reference certificate is dialled once per host and port per run, not once per candidate. Under **Rules of Engagement** with a global RPS cap, the module's rate key is capped alongside Naabu/httpx/Nuclei by the same governor. Under **stealth mode** the workers drop to 1, the rate to ~1 rps, and the loud keyed scanner searches are turned off.
- **Trust boundaries.** The dangerous crossing is *recon container → candidate IP*: target- and third-party-controlled data becomes a probe destination. That crossing is gated by the fail-closed SSRF filter above. Candidate probes **never follow redirects** (a 3xx could point at an internal host the IP filter never saw); only the in-scope reference fetch follows its canonical redirects (apex to `www`, `http` to `https`), and it follows them by hand, hop by hop, in every run, at most 5 redirects. Each hop, the first URL included, is checked before it is sent: against the [Rules of Engagement](Rules-of-Engagement#never-touch-hosts) exclusions, when there are any, and, for a hop to another host, against the SSRF rule: that host must resolve to public addresses only (no cloud metadata such as `169.254.169.254` or `metadata.google.internal`, no RFC 1918 address, no loopback), unless the operator typed that host or address as a target. The recon container runs on the host network, so a fronted host answering 302 to an internal address would otherwise have it fetched from inside the stack. The fronted host's own hops pass: it is one of the run's targets, and its address passed the pipeline's rule before it was selected. Each hop waits on the module's rate and the RoE clock, and a cookie a hop sets rides on to the next hop on the same domain. A refused hop leaves the host with no reference, so it is recorded as not fully checked and keeps its earlier Origin Discovery findings; the log names the reason: `[-][OriginDiscovery] reference fetch stopped at redirect hop N (roe_excluded): the host keeps its earlier findings`, with `unsafe` for the SSRF rule and `too_many_redirects` past 5. Origin Discovery does not run in IP mode (`[-][OriginDiscovery] skipped in IP mode: the origins it would probe are not targets`). IPv6 candidates are bracketed so their URLs are well-formed. Third-party responses are treated as untrusted: bodies are byte-capped, cert SANs are stored via parameterised Cypher (never interpolated), and no untrusted content reaches an LLM prompt.
- **Secrets.** The SecurityTrails and ViewDNS keys live in per-user Global Settings, ride the existing config path into the scan, and are never logged or sent to the frontend; the ViewDNS URL (which embeds the key) is never written to a log line.

---

## Full parameter reference

Set these in **Discovery & OSINT → Origin Discovery**. The name triad is Prisma `originDiscovery*` / Python `ORIGIN_DISCOVERY_*`.

### Master toggle & source groups

| Setting | Default | Meaning |
|---------|---------|---------|
| `originDiscoveryEnabled` | `false` | Master switch. |
| `originDiscoveryKeyless` | `true` | Subdomain probing + SPF/MX + crt.sh + favicon. No key needed. |
| `originDiscoveryScanners` | `true` | Shodan/Censys/FOFA/ZoomEye/OTX/VT favicon & cert pivots (each still needs its own key). |
| `originDiscoveryPassiveDns` | `true` | SecurityTrails + ViewDNS DNS history. |
| `originDiscoveryUrlscan` | `true` | urlscan history and file fingerprint (above). Skipped while URLScan is off. |

### Tuning

| Setting | Default | Meaning |
|---------|---------|---------|
| `originDiscoveryThreshold` | `60` | Weighted-similarity score (0-100) required to confirm an origin. |
| `originDiscoveryMaxCandidates` | `25` | Cap on candidate IPs probed per fronted host. |
| `originDiscoveryMaxSearchCalls` | `50` | Per-scan budget of keyed scanner-search calls. |
| `originDiscoveryWorkers` | `10` | Parallel source + validation workers. |
| `originDiscoveryTimeout` | `10` | Per-probe HTTP timeout (seconds). |

An internal `ORIGIN_DISCOVERY_RATE` (rps ceiling, `0` = unlimited) is not surfaced in the form; it exists so the engagement rate ceiling can cap the module's active traffic. Note that `0` here means UNLIMITED, which is why the ceiling rewrites it downward rather than leaving it alone.

### Keys (Global Settings)

`securitytrailsApiKey`, `viewdnsApiKey` are net-new. Shodan/Censys/FOFA/ZoomEye/OTX/VirusTotal keys are the ones you already configure for those enrichment tools and are reused here.

---

## Output structure

The module writes one entry to the recon result:

```jsonc
"origin_discovery": {
  "confirmed": [
    {
      "type": "waf_bypass",
      "severity": "high",
      "name": "Origin Server Exposed (CDN Bypass)",
      "subdomain": "www.example.com",
      "matched_ip": "203.0.113.42",
      "url": "https://203.0.113.42:443",
      "origin_discovery_method": "favicon_hash",   // subdomain | email_record | cert_san | favicon_hash | passive_dns | ip_history | file_hash | file_name
      "origin_source": "shodan",                    // shodan | censys | fofa | zoomeye | otx | virustotal | securitytrails | viewdns | crtsh | dns | urlscan_history | urlscan_hash | urlscan_filename
      "confidence_score": 91.0,
      "cdn_fronting": "cloudflare",
      "port": 443,
      "match_method": "host-header",                // direct | host-header
      "html_similarity": 94.2,
      "cert_match": 100.0,
      "header_match": 66.7,
      "status_code": 200,
      "evidence": "www.example.com → 203.0.113.42:443 (shodan, host-header, score 91.0%)",
      "source": "origin_discovery"
    }
  ],
  "candidates_meta": {
    "www.example.com": {
      "candidates": ["203.0.113.42", "..."],
      "methods": ["favicon_hash", "cert_san", "passive_dns"],
      "dropped": { "ssrf": 3, "cdn": 5, "current_resolution": 1, "roe": 0 },
      "errors": { "shodan": "invalid key (401)" }
    }
  }
}
```

`candidates_meta` is your audit trail: which sources ran, how many candidates each drop-reason removed, and which sources failed and why.

---

## Graph schema

Origin Discovery **reuses the existing `IP` and `Vulnerability` labels** (no new node type) plus one new relationship, `HAS_ORIGIN`. Writer: `graph_db/mixins/osint_mixin.py::update_graph_from_origin_discovery`. See also [Attack Surface Graph](Attack-Surface-Graph).

### Consumed (input)

- **Subdomain** / **IP**: CDN-fronted hosts carrying an `is_cdn` flag or a favicon hash from a prior HTTP probe.

### Produced / enriched

**IP** node (tenant-keyed `{address, user_id, project_id}`) gains:

| Property | Meaning |
|----------|---------|
| `origin_confirmed` | `true`, validated as the origin. |
| `is_origin_candidate`, `origin_discovery_enriched` | provenance markers. |
| `origin_discovery_method` | `subdomain` / `email_record` / `cert_san` / `favicon_hash` / `passive_dns` / `ip_history` / `file_hash` / `file_name`. |
| `origin_source` | the specific source that produced it. |
| `origin_confidence` | 0-100 score. |
| `origin_for` | the fronted host it belongs to. |
| `cdn_fronting` | the CDN name in front. |
| `first_seen` / `last_seen` / `created_at` / `updated_at` | timestamps (stamped like the sibling recon mixins, so Recon Delta diffs correctly). |

**Vulnerability** node: `type: "waf_bypass"`, `source: "origin_discovery"`, with `matched_ip`, `hostname`, canonical `url`/`matched_at` = `https://<ip>`, the specific `probe_url`, `port`, `confidence_score`, `html_similarity`/`cert_match`/`header_match`, `status_code`, `cdn_fronting`, `evidence`; when the host has its own build file, `file_match` (the suspect served it byte for byte) and `own_file` (its path); for a urlscan source, `urlscan_seen_at` (the date of the visit that showed it). The Priority Board gives a `file_match` origin a confidence of 0.9 ("served the site's own build file byte for byte"), above a page-only match.

### Relationships

- `(:Subdomain)-[:HAS_ORIGIN {method, confidence, origin_source, discovered_at}]->(:IP)`
- `(:IP)-[:HAS_VULNERABILITY]->(:Vulnerability)`
- `(:Subdomain)-[:WAF_BYPASS_VIA {evidence, discovered_at}]->(:IP)`, the existing WAF-bypass edge.

### Deduplication and tenant isolation

The Vulnerability `id` is a **deterministic, tenant-scoped** hash of `(type, url, ip, user_id, project_id)`. Consequences:

- **Idempotent**: re-running a scan MERGEs onto the same node, never duplicates.
- **Converges with the security-check producer**: an origin exposure that `check_waf_bypass` also finds for the same `(type, https://ip)` lands on **one** Vulnerability node in the same project, so reports do not double-count it.
- **Never leaks across tenants**: two projects that discover the same origin IP get separate nodes (the tenant is in the hash), so one project's finding can never overwrite another's.

A project wipe (`clear_project_data`) removes the origin nodes and the `HAS_ORIGIN` edge with no per-type code, because every node carries the tenant key.

---

## Engagement limits

The limits are enforced in code, not just prose. The excluded-hosts list drops any candidate IP or subdomain that matches it, and the global RPS cap governs the module's active probes alongside every other active tool.

The MECHANISM is unchanged; what changed is where the fields live and who may write them. `roeGlobalMaxRps` and `roeExcludedHosts` are ordinary project settings now, in **Target & Modules**, editable at any time and writable over the API like any other field. They are not a separate block with its own rules. What makes that safe is the same thing that always made the cap real: it is applied at scan start to every rate field, including `ORIGIN_DISCOVERY_RATE`, whatever the per-tool value says.

See [Rules of Engagement](Rules-of-Engagement).

---

## Recon presets

Origin Discovery is enabled in intent-appropriate [presets](Recon-Presets): **bug-bounty-deep**, **cloud-exposure**, **red-team-operator**, and **infrastructure-mapper**. **bug-bounty-deep** and **infrastructure-mapper** leave URLScan off, so the urlscan group is skipped there; turn URLScan on to use it. It is explicitly **off** in **full-passive-scan** and **stealth-recon**, which avoid the active validation probing (stealth-recon can still be customised to run it throttled; see below).

---

## Stealth mode

Under stealth mode the module stays enabled (unmasking is the point of a stealth engagement) but its active footprint is clamped hard: `ORIGIN_DISCOVERY_WORKERS = 1`, `ORIGIN_DISCOVERY_RATE = 1` rps, and the keyed scanner searches (`originDiscoveryScanners`) are turned off. The keyless and passive-DNS sources (which do not send loud direct-IP traffic) stay on.

---

## Partial recon

Origin Discovery can be run on its own from the workflow graph without a full scan. See [Recon Pipeline Workflow: Partial Recon](Recon-Pipeline-Workflow#partial-recon).

- **Inputs.** It reads the **CDN-fronted hosts already in the graph**: a Subdomain or IP that a prior HTTP probe classified as fronted (the Endpoint carries `is_cdn` or a favicon hash, or the host resolves to a CDN IP). If the project has no such hosts and you enter no subdomain, the modal blocks the run with a hint to run an HTTP-probe scan first (there is nothing to unmask).
- **Manual entry.** You may type a **Subdomain** to unmask (it is marked as fronted and processed). **IP is graph-sourced only**: a discovered origin IP is an *output* of this tool, never a manual input, so the modal offers no IP field.
- **Scope.** The apex-domain toggle (`Include Root Domain`) is honoured identically to the full pipeline, so a partial run never writes apex nodes the engagement's scope excludes.
- **The urlscan group.** Old addresses come from an earlier URLScan run's `(Subdomain)-[:HISTORICALLY_RESOLVED_TO {source: 'urlscan'}]->(IP)` (never from a current `RESOLVES_TO`), for the graph's fronted hosts and the subdomains you type; the backup file list comes from JS Recon's `js_file` nodes inside the run's scope. A typed subdomain never scanned has no old addresses, so only the file clue can work for it.

---

## Reporting

A confirmed origin flows into the [pentest report](Pentest-Reports) through the existing WAF-bypass path (it is a `Vulnerability` of type `waf_bypass`, severity `high`, attached to the origin IP) and contributes to the risk score like any other high finding. Because the id converges with the security-check producer, the same exposure is counted once.

---

## Known limitations (be honest)

- **HTML-similarity relies on a comparable page.** The primary signal is the page body. A fronted host that serves an empty or non-HTML front-end is confirmed only via an exact TLS match; a host with neither comparable HTML nor a matching certificate can be missed.
- **Needs a prior HTTP probe.** The module unmasks hosts that GROUP 4 already classified as CDN-fronted. A brand-new project with no HTTP-probe data has nothing to work on (partial recon states this explicitly).
- **Registrable domain from the Public Suffix List.** The domain used for SPF/crt.sh/passive-DNS queries is the host's registrable domain, read from the full Public Suffix List (the one recon pins, `publicsuffixlist`), so `www.acme.co.uk` queries `acme.co.uk` and `x.acme.bet.br` queries `acme.bet.br`. An IP literal, or a name that is itself a public suffix, has no registrable domain: only the host-keyed sources (favicon and certificate pivots on the scanner APIs) run for it.
- **Keyless-only coverage is narrower.** With no scanner or passive-DNS keys, discovery leans on subdomain/SPF/crt.sh; the favicon and cert-search catalogues (the strongest pivots) need keys.
- **`/24` neighbour expansion is out of scope** for this module (it belongs to a separate ASN/CIDR-expansion feature).

---

## Reference and provenance

The mechanism is a faithful Python re-implementation of **[`unwaf`](https://github.com/mmarting/unwaf)** (Go), studied at commit `c8302eb`. RedAmon does **not** ship or run the `unwaf` binary and vendors none of its Go code; it reproduces the *behaviour* (the source set, the exact scoring weights and default threshold, and the favicon hashing) in Python, adding RedAmon's SSRF/RoE/budget/AI-off guards on top. The reason for re-implementing rather than wrapping the binary is control of the active probing: every connection to a candidate must sit behind RedAmon's own SSRF filter and RoE scope, which a sealed binary cannot guarantee.

---

## Test coverage

- `recon/tests/test_origin_discovery_fp.py`: false-positive regressions: plain cloud hosting is not fronted, deny walls are not bypasses, severity follows confidence, and the default-certificate check (brand → High kept, generic → Medium, a failed fetch changes nothing, RoE and SSRF guards before the handshake).
- `recon/tests/test_cdn_edge_list.py`: the shared CDN list: one sample address per provider, edge ASNs (never a generic cloud ASN), every header signature, and a scanner-flagged edge dropped as a candidate.
- `recon/tests/test_origin_discovery.py`: source parsing, the SSRF/RoE/CDN/current-resolution filter, weighted-scoring confirm/reject, the WAF-header rejection, the empty-reference cert path, IPv6 bracketing, the per-domain cache, budget, never-raise, and the isolated-wrapper no-mutate contract.
- `recon/tests/test_origin_discovery_settings.py`: the settings cascade, the reused-key delivery gate, and the stealth-mode throttle.
- `recon/tests/test_regression_origin_discovery_probe_rate.py`: every TCP connect and TLS handshake waits on the module's rate limiter, and the reference certificate is dialled once per fronted host and port.
- `recon/tests/test_partial_recon.py::TestRunOriginDiscovery`: the partial-recon entry, force-enable, graph-fronted injection, and IP-input rejection.
- `recon/tests/test_regression_origin_discovery_unchecked_hosts.py`: a host the run could not fully search (budget refused, a source with no answer, no reference page, a failed candidate check, a crash) is noted as a coverage gap for `origin_discovery` alone and keeps its findings, while a host checked to the end prunes as before.
- `tests/test_origin_discovery_graph_live.py`: a live-Neo4j proof of the graph write: node creation, idempotent re-run, cross-tenant isolation, convergence with the security-check producer, orphan-free project wipe, and the fronted-host count.

---

## Related pages

- [VHost & SNI Enumeration](VHost-and-SNI-Enumeration): the sibling Phase A active scanner.
- [Rules of Engagement](Rules-of-Engagement) · [Recon Presets](Recon-Presets) · [Recon Pipeline Workflow: Partial Recon](Recon-Pipeline-Workflow#partial-recon)
- [Attack Surface Graph](Attack-Surface-Graph) · [Pentest Reports](Pentest-Reports)
