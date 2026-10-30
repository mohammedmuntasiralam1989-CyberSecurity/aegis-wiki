<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/route-exposure-scan](https://www.redamon.org/docs/route-exposure-scan)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Route Exposure Scan

The Route Exposure scan is RedAmon's active check for **routes that answer without
authentication** and **files a web server should never serve**. It requests the routes the
earlier recon stages found, plus routes it generates, once without credentials and once
logged in where your authentication profile covers the host, and compares what comes back.

It runs in **GROUP 6 Phase A**, beside Nuclei, GraphQL, Subdomain Takeover, VHost & SNI,
Web Cache Poisoning and Origin Discovery, whenever active scanning runs. **Active and
disabled by default.** Enable it in the project settings, tab **Vulnerability Scanning**,
section **Route Exposure**.

## What it looks for

| What | How it is found | Written as |
| --- | --- | --- |
| An internal, admin, export or debug API that answers anonymously | the route answers 2xx without credentials although something says it should not: the OpenAPI document declares security, its siblings answer 401/403, a newer version is locked, the logged-in answer varies on the session, or a discovery tool saw it denied | a **lead** (`anonymous_access`) |
| Too much data in a response | sensitive key names (`password_hash`, `reset_token`, `apiKey`, `role`...) or three or more other people's e-mails or phones, in an anonymous OR a logged-in answer | a **lead** (`sensitive_data`) |
| An older API version left open | `/api/v1/x` answers anonymously while `/api/v2/x` is locked | a lead with `version_locked` |
| Uploaded files open to anyone | a file under an uploads folder answers anonymously | a lead, route class `uploaded_content` |
| Exposed version control and env files | `.git/HEAD`, `.git/config`, `.svn`, `.hg`, `.env*`, `web.config` with their real content; for `.git` a bounded walk from HEAD to its ref and commit object proves a real repository (`git_walk_proof: head>ref>commit`) without ever fetching a tree or a file | a **finding** (high / medium) |
| Backup and temporary files | `name.bak`, `name~`, `.name.swp`, `backup.zip`, `db.sql`... whose first kilobyte is an archive, a dump or PHP source | a finding (medium) |
| Debug consoles and endpoints | a Werkzeug debugger, Laravel Ignition with command execution, a Symfony profiler, Spring actuator `env`, Go pprof, Apache server-status | a finding (high / medium) |
| Detailed error pages | Django `DEBUG = True`, Rails, ASP.NET and Spring stack traces, `phpinfo()` (a real one answers 500, and is still found) | a finding (low; `phpinfo` medium) |
| Route catalogs | actuator mappings, the Rails route table, an API specification that lists internal routes | a finding (low) |
| Secrets in a response | the JS Recon secret matcher fires on an anonymous answer | a finding (medium) |
| An API hidden only by the browser | the same JavaScript bundle defines a client-side router page and calls the API under that page's first segment (`/admin/dashboard` → `/api/admin/stats`), and the API answers anonymously | a lead, route class `client_gated` |
| A credentialed CORS hole | a personalised logged-in answer that carries a leak signal echoes a hostile `Origin` (reflected, `null`, suffix or prefix variants) with `Access-Control-Allow-Credentials: true` | a **lead** (`cors_misconfig`), with `cors_variants` |
| Logged-in content a cache serves to others | a personalised logged-in answer is cacheable by a shared cache (public caching, an `Age` or a cache HIT, no `Vary` on the session) | a **lead** (`auth_cacheable`) |

**Leads** carry `needs_agent_confirmation: true` and severity `info`: they sit at the bottom of
the Priority Board (T4), and reports and Insights leave them out, until the agent's Access
Control skill confirms one and promotes it. **Findings** are proven by their own content and
carry their real severity.

## Safety

- **GET and HEAD only.** A route seen only as POST, PUT or DELETE is skipped. A path whose
  segments name a state change (`logout`, `delete`, `reset`, `cancel`, `revoke`, `pay`...) is
  never requested, and neither is a login or other authentication flow.
- **Backups are never downloaded**: HEAD, then the first kilobyte with a `Range` request.
- **No redirect is followed**, bodies are read up to 256 KiB, and no cookie set by an answer is
  ever sent again, so an anonymous request can never carry a session.
- **Scope**: the run's own hosts follow the pipeline's address rule (private addresses are
  scanned, cloud metadata is not); a host named only in a JavaScript bundle must be in scope
  AND pass the stricter rule for attacker-influenced URLs. RoE-excluded hosts are never
  requested; the RoE time window is re-checked and fails closed.
- **One clock** paces every request, control request and logged-in comparison, capped to the
  engagement ceiling. The load on a target adds to the other Phase A scanners'.
- **Personal data** is stored as its kinds and one count, never a value. Evidence snippets are
  masked (e-mails, long digit runs and tokens replaced) and, for JSON, are the key names only.

## How a run flows

1. **Harvest** every route recon holds: resource enumeration (crawl, ffuf, kiterunner, arjun,
   OpenAPI with its security and tags), the JS Recon endpoints, and the probed base URLs.
2. **Generate** routes next to them: seed paths, version-control and env files, backup
   variants, older API versions, **siblings** of each API route (`/export`, `/all`, `/list`,
   the collection, an inserted `admin` or `internal` segment), and **framework paths** from the
   host's detected technologies (Spring actuator endpoints, Laravel Ignition, Django and Rails
   debug routes; a heap dump only ever with HEAD). Each generator has its own switch and a
   per-host cap.
3. **Rank** with a deterministic score whose reasons become `auth_expected_by`; routes scoring 5
   or more and every version-control guess always get a request; then per-host and total
   budgets, hosts taking turns.
4. **Request** each route anonymously, then logged in where the profile covers the host
   (whatever the anonymous answer was), and send a **control request** to a made-up path next
   to every 2xx. A route that answers like the made-up path (an SPA shell, a JSON
   "not found" with status 200) is dropped as a catch-all; a login page, an error page or an
   empty holding page is dropped as a wall.
5. **One follow-up round, never recursive**: the routes an open catalog lists (actuator
   mappings, an OpenAPI document, the Rails route table; templated routes skipped), and, with
   **Cross-host** on, the paths that hit tried on the sibling hosts that share the page title or
   the technology set, with the source route's request shape.
6. **Ride along** on each personalised logged-in 2xx that carries a leak signal: the CORS check
   (four hostile origins) and the cache check (shared-cache headers).
7. **Assess**: signatures first, then the lead rules, then the neighbour hints.
8. **Write** to the graph: `Endpoint.anon_status` on the routes recon had, new Endpoints for
   generated routes that answered with content (never an exposed file), and one Vulnerability
   per finding, linked from its Endpoint and BaseURL.

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| Route Exposure (`routeExposureEnabled`) | off | runs the scan |
| Seed paths | on | internal, admin and debug paths, at most 60 per host |
| Version control and env files | on | `.git`, `.svn`, `.hg`, `.env`, `web.config` at each host and top-level folder, at most 30 per host |
| Backup file variants | on | backup copies of server-side files and root archives, at most 40 per host |
| Older API versions | on | version-down variants, at most 3 per route |
| Sibling routes | on | from API routes only, at most 6 per route and 100 per host |
| Framework paths | on | from the host's technologies, at most 30 per host |
| Follow route catalogs | on | one follow-up round over open catalogs, at most 500 routes |
| Git walk proof | on | HEAD → ref → commit object, bounded inflate, no tree or blob |
| Cross-host | **off** | the paths that hit, tried on similar sibling hosts, at most 50 |
| Cross-origin (CORS) | on | the credentialed CORS check on personalised logged-in answers |
| Cacheable logged-in content | on | the shared-cache check on the same answers |
| Compare with the logged-in answer | on | the logged-in request; needs an authentication profile |
| Personal data detection | on | PII kinds and one count |
| Requests per second | 5 | 1-50, capped to the engagement ceiling |
| Workers | 4 | 1-16 |
| Timeout | 10 s | 2-60 |
| Routes per host / total | 300 / 3000 | per scope group of a Domain batch |

### Second opinions from Jev (shadow)

Three hooks ask [TypeSafe Jev](TypeSafe-Jev) about the scan's own decisions. Each needs **AI in
Pipeline** on, its own switch on (in this section or the AI in Pipeline panel of the Target tab,
one field), and a Jev token on the project owner's account; all three are off by default.

| Hook | Asks | Bounds |
| --- | --- | --- |
| Rank routes with Jev (`routeExposureJevRank`) | per route: is it meant only for logged-in, internal or administrative callers? (its path, method, closed category and four flags) | 400 routes per scan |
| Spot disguised login walls with Jev (`routeExposureJevWallCheck`) | per HTML lead: is the page really a login form, an error page or a placeholder? (the page-type item, body masked) | 100 pages, 60 s |
| Assess leads with Jev (`routeExposureJevAssess`) | per lead: which kind of route is it, and how sensitive is its answer? (evidence only: statuses, content class, masked key names, closed hints; never the route class or a value) | 200 leads, 60 s |

All three ship in **shadow**: they change no request, no lead and no node. Each answer is recorded
next to the deterministic decision in the recon output (`jev_shadow.<hook>`), and a Jev failure
records a fallback; the scan never waits on it.

The scan also runs from **partial recon** (the section's Run partial recon button or the
workflow node), against the graph's BaseURLs and Endpoints and any URLs you type.

## What the agent does with them

Three existing attack skills gain steps while this scan is on, with no new skill to enable:

- **Access Control** confirms or rejects each lead with an anonymous and a logged-in request,
  then hands exposed files and consoles to the next two. It proves the browser leads its own
  way: a CORS lead with the logged-in request once per hostile origin and a proof-of-concept page
  written to the sandbox (never served); a cache lead with a unique cache-buster, logged in then
  anonymously on the same URL; a client-gated lead by finding the hidden pages recon read from the
  same bundle, rendering them without the session, then the anonymous / logged-in pair on the
  API they call.
- **Path Traversal** proves the exposed files with the minimum read; reconstructing a `.git`
  and validating the secrets found are two more switches, off by default.
- **RCE** proves each debug console's real state without exploiting it; analysing an exposed
  heap dump is a switch, off by default.

A proof is recorded against the finding's id and moves it to T1. Bodies stay in files in the
Kali sandbox, so no value reaches the conversation. Each step is described in
[Agent Skills](Agent-Skills#broken-access-control). With Access Control off, this section of
the project form shows a **Half a cycle** alert: the scan would write leads nothing confirms.

## Where the results show

- **Graph**: `Vulnerability {source: 'route_exposure'}` nodes; the Endpoint drawer shows `anon_status`.
- **Red Zone > Route Exposure**: every lead and finding, pending leads badged, with filters and exports. See [Red Zone](Red-Zone).
- **Priority Board**: findings classed (`source_disclosure`, `credential_exposure`, `rce` for an open console...), the same exposed path on several hosts grouped as one fix.
- **Reports**: findings labelled "Route Exposure"; leads only once confirmed.

The lab that validates every row of this page is `testing/guinea_pigs/route_exposure_lab`.
