<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/tls-certificate-grab](https://www.redamon.org/docs/tls-certificate-grab)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# TLS Certificate Grab

The **TLS Certificate Grab** module opens a single TLS handshake on every open port that speaks TLS but not HTTP, and captures the certificate the server presents along with the negotiated posture.

It fills a real gap. The HTTP probe only grabs certificates on the five HTTPS ports it dials, so a certificate sitting on SMTPS 465, IMAPS 993, POP3S 995, LDAPS 636, FTPS 990 or any odd TLS port the port scan found was never seen. Those ports were discovered open, labelled from a static IANA table, and never inspected again.

It runs as **GROUP 3.6**, after port scanning and **before** the HTTP probe, so hostnames found inside a certificate can become probe targets in the same scan. It is **on by default** and deliberately quiet: one round trip per already-open port.

---

## What tlsx is

The module wraps **[tlsx](https://github.com/projectdiscovery/tlsx)**, an open-source TLS grabber from [ProjectDiscovery](https://github.com/projectdiscovery), the same authors as `nuclei`, `httpx`, `naabu`, `katana` and `subfinder`, several of which RedAmon already uses.

tlsx performs the TLS handshake and reports what it saw: the full certificate chain detail, the negotiated version and cipher, and optional fingerprints. RedAmon runs it as a pinned container image through the filtered Docker broker, exactly like every other ProjectDiscovery tool in the pipeline, so it inherits the same sandboxing and image allow-listing.

One consequence worth knowing up front: tlsx is written in Go, and Go's TLS client has dropped RC4 and 3DES. A server offering **only** weak ciphers will refuse to complete a handshake with it, which shapes what the cipher checks can and cannot see. See [Results that look wrong but are not](#results-that-look-wrong-but-are-not).

---

## Why a certificate is worth grabbing

A TLS certificate is a rich, free source of attack-surface data, paid for by a handshake that has already been made:

- **Service identification on non-HTTP ports.** A certificate names the service and its owner directly, rather than guessing from the port number. Port 465 is registered to IANA as `urd`, but the thing listening is almost always SMTPS, and only the handshake can tell you that.
- **New hostnames.** A certificate's Subject Alternative Name (SAN) list routinely names hosts that DNS never advertised, internal names, and retired names still on the certificate. In-scope names are fed back into the same scan as fresh targets.
- **Posture, for free.** Expired, self-signed, hostname-mismatched and overbroad wildcard certificates are all visible from the handshake alone, with no extra traffic.
- **Shared infrastructure.** Two hosts presenting the same certificate are the same deployment, whatever their DNS says. This drives the Red Zone shared-infrastructure clustering.
- **Takeover evidence.** A valid certificate naming a host proves the SaaS edge is serving the legitimate customer. An absent certificate on a dangling host is a positive takeover signal.
- **CDN attribution.** The issuer often names the CDN outright, which classifies an IP without an address-range lookup.

---

## Settings

![TLS Certificate Grab settings](images/tlsx-settings.png)

### Coverage

| Setting | Default | What it does |
|---|---|---|
| **Enabled** | on | Runs the grab. Turning it off does not disable the certificate *checks*: those fall back to whatever certificates the HTTP probe captured on 443. |
| **Feed SAN hostnames back into the scan** | on | In-scope SAN names become probe targets for the rest of the scan. Foreign names are still recorded, but never scanned. See [Scope containment](#scope-containment). |
| **Include HTTP/HTTPS ports** | off | Also grabs certificates on the ports the HTTP probe already covers. Off by default because it pays a second handshake for data you already have. Turn it on when you want tlsx's richer certificate parsing on 443 as well. |

### Performance and limits

| Setting | Default | What it does |
|---|---|---|
| **Concurrency** | 50 | Concurrent handshakes. tlsx's own default is 300; 50 is chosen to be quieter on the target. |
| **Handshake timeout (s)** | 5 | Per-handshake connect timeout. Raise it for slow or rate-limited hosts, lower it to move faster through a large address space. |
| **Max targets** | 2000 | Hard cap on `ip:port` pairs scanned in one run. Protects against a port scan that returned thousands of open ports. Setting it to `0` scans nothing. |
| **Max SAN hostnames injected** | 200 | Cap on in-scope SAN names merged back as scan targets. A single wildcard certificate can name hundreds of hosts; without a cap one certificate could redefine the scope of the scan. |

### Deeper probes (louder OPSEC)

All four are **off by default**. Each costs extra connections per target and is therefore much more visible to the other side. Turn them on deliberately.

| Setting | What it does | Cost |
|---|---|---|
| **JARM / JA3 fingerprints** | JARM actively fingerprints the server's TLS stack by sending ten deliberately varied handshakes and hashing the responses. Identical JARM hashes across unrelated IPs is strong evidence of the same underlying platform, which is how you spot a shared CDN, a common load balancer, or malware infrastructure. JA3 records the client-side handshake fingerprint. | ~10 extra handshakes per target |
| **Enumerate supported TLS versions** | Reconnects once per TLS version to find everything the server still *accepts*, not just what it negotiated. A server can negotiate TLS 1.3 with a modern client and still accept TLS 1.0 from an old one, which is exactly the finding a single handshake misses. | one connection per version |
| **Enumerate weak ciphers** | Asks the server which weak ciphers it still accepts. Read the caveat in [Results that look wrong but are not](#results-that-look-wrong-but-are-not) before relying on this one. | extra connections per target |
| **Reverse-PTR SNI for bare IPs** | When scanning an IP with no known hostname, derives a name from a reverse-DNS lookup and presents it as the SNI. On a shared frontend this is the difference between the default certificate and the real one. | one extra DNS lookup per bare IP |

Presets that are meant to be passive turn the grab off entirely, because it sends packets to the target. In stealth mode the grab stays on but the four deeper probes are forced off and concurrency is throttled.

---

## Where tlsx is used in the recon pipeline

The grab itself is one phase, but the certificate it captures is read in many places. This is the full list.

**Producing the data**

| Point | What happens |
|---|---|
| **GROUP 3.6, domain mode** | Runs after the port scan and before the HTTP probe. |
| **GROUP 3.6, IP mode** | Same phase in the IP-targeting pipeline. |
| **Partial recon** | The grab can be re-run on its own from the workflow graph, taking targets from the existing graph or from IPs and ports you type in. |

**Consuming the data, in the same scan**

| Point | What it uses the certificate for |
|---|---|
| **SAN hostname feedback** | In-scope SAN names are merged into the target list so the HTTP probe, the crawler and everything downstream treat them as discovered hosts. |
| **Virtual host / SNI enumeration** | SAN names become SNI candidates, so a shared frontend can be asked for each certificate it holds. |
| **Subdomain takeover scoring** | A certificate naming the host is evidence the provider is serving the real customer; its absence raises the takeover score. |
| **TLS hygiene checks** | Six checks derive findings from certificate data already in memory, at zero extra network cost. They read tlsx's certificates when present and the HTTP probe's 443 certificates otherwise. |
| **CDN attribution** | The issuer is matched against known CDN certificate authorities to classify the IP. |
| **Service enrichment** | The negotiated version, cipher and a service hint are added to the existing Service node as advisory properties. |

**Consuming the data, after the scan**

| Point | What it uses the certificate for |
|---|---|
| **Attack Surface Graph** | `Certificate` nodes, their link to the IP, and their `COVERS_HOST` edges are browsable and queryable. |
| **Red Zone shared infrastructure** | Certificates are clustered by SAN overlap to reveal hosts that share a deployment. |
| **Report** | A TLS Certificate Posture section summarises the population and lists the worst offenders first. |
| **Export and import** | Certificates survive a graph export and restore with their identity intact. |

---

## What lands in the graph

| Node / edge | Meaning |
|---|---|
| `Certificate` | issuer, subject, SAN list, validity dates, serial, SHA-256 fingerprint, and posture booleans (expired, self-signed, mismatched, wildcard, revoked, untrusted). With the deeper probes on, also JARM and JA3. |
| `(IP)-[:HAS_CERTIFICATE]->(Certificate)` | the certificate observed on that host |
| `(Certificate)-[:COVERS_HOST]->(Subdomain)` | each in-scope hostname the certificate names, which makes the SAN list traversable in the graph |
| `Service` TLS properties | `tls`, negotiated version and cipher, a service hint, and the supported-version list when enumeration is on |

Certificates are identified by their **fingerprint**, not by their subject name. Two scanners that observe the same certificate converge on one node, and two different certificates that happen to share a common name stay separate, which matters because a re-issued certificate and its predecessor usually share a name.

---

## Scope containment

A certificate's SAN list is chosen by the machine being scanned, so it is treated as untrusted input. This is the important one: a hostile host could otherwise list any name it liked and have your scanner attack it.

Before a SAN hostname becomes a scan target it must:

1. Pass the **apex allow-list**: it equals the project domain or ends with `.<domain>`. Foreign names are recorded but never scanned.
2. Pass the Rules of Engagement exclusion list.
3. Be a syntactically valid hostname.
4. Resolve to a routable address. A name resolving to a private or loopback address is dropped, which blocks an SSRF-style redirect of the scanner into internal space.

The number of injected names is capped, and the whole path **fails closed** when there is no in-scope apex to test against. That is why an IP-mode scan produces no `COVERS_HOST` edges at all: there is no root domain to test a name against, so nothing is promoted.

---

## What it does not do

- It never re-grabs certificates on ports the HTTP probe already covers, unless you ask it to, so there are no duplicate handshakes.
- It never renames a service. The service name is part of that node's identity, so a "correction" would orphan the node the port scan created and silently duplicate the service. TLS detail is added alongside it instead.
- It never promotes a hostname it cannot place inside your scope.

---

## Results that look wrong but are not

**No `COVERS_HOST` edges in IP mode.** Expected. SAN promotion fails closed without a root domain to test against, and an IP-mode scan has none. Scan by domain and the edges appear.

**Findings are empty although certificates are present.** The six TLS checks sit behind the **Security Checks master toggle**. With it off you get certificates and zero findings, which looks identical to a broken check.

**A weak cipher is never reported.** tlsx cannot negotiate one. A server offering only 3DES fails the handshake outright, a server offering both negotiates the strong one, and the weak-cipher enumeration can only enumerate what it is able to negotiate. Weak *version* detection is unaffected and works normally.

**A service is named `urd` on port 465.** That is the IANA registration for the port. The service hint carries the observed value, `smtps`, without overwriting the name. This is the static-label problem the module exists to solve, visible in one row.

**A certificate names hosts but the scan did not probe them.** Check whether they were in scope. Foreign names are recorded so you can see them, and deliberately not scanned.

---

## Partial recon

TLS Certificate Grab can be run on its own from the workflow graph, with the play button on its node or the **Run partial recon** button in its settings panel. It reads IPs and their open ports from the existing graph, optionally merged with IPs and ports you type in, grabs the certificates, and merges the results back through the same code path the full pipeline uses.

This is the quickest way to refresh certificate data after a re-issue, or to grab certificates on a host you added by hand, without re-running a whole scan.

---

## Verifying it end to end

The repository ships a purpose-built target that exercises every branch of this module against real TLS handshakes rather than fixtures:

```bash
cd testing/guinea_pigs/tls_target && docker compose up -d --build
```

It serves four certificates on four non-HTTP ports: a self-signed multi-SAN certificate including one deliberately out-of-scope name, an expired one, one served over TLS 1.0 only, and an overbroad wildcard naming 23 hosts. Point an IP-mode project at `192.88.98.10` with ports `993,636,995,465` and you should see four certificates, four services with their hints, and eight findings.

The target's `README.md` documents what each port proves and why. It serves no HTTP at all on purpose, so every certificate in the graph after a run demonstrably came from this module.
