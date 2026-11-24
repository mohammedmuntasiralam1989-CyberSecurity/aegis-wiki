<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/trafficmind](https://www.redamon.org/docs/trafficmind)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# TrafficMind

**TrafficMind** is RedAmon's AI-aware HTTP capture layer. It records every HTTP
request and response that your reconnaissance tools and your AI agent send to a
target, tags each one with the scan run and tool that produced it, and gives you a
searchable history you can browse, export, and hand to the agent. What sets it
apart from a plain proxy log is the mind: the same captured corpus is wired into
the AI agent through **proxy_brain**, a single code tool, so it can reason over the traffic,
search and diff responses, and even replay and fuzz requests. Think of it as a
built-in HTTP history that turns itself on with a toggle, attributes
every request to its source, and is queryable, and actionable, by the agent
itself.

> **Operator guide vs. technical whitepaper.** This page is the **operator-facing
> guide**: what the feature does, how to turn it on, what each setting means, and
> how to use the `/traffic` view and the agent's traffic tools. If you want the
> **architectural deep dive** (the credential-free capture proxy, the signed
> context tag, the append-only spool, the trusted ingest worker, the database
> schema, the full trust model, and every code reference) read the
> **[TrafficMind: Technical Reference](https://github.com/samugit83/redamon/blob/master/docs/readmes/README.TRAFFIC.md)**
> in the project repository.

---

## What it does

When capture is on, RedAmon routes your offensive tools through an internal
man-in-the-middle proxy. For every transaction the proxy records:

- **The full request**: method, URL, headers, and body.
- **The full response**: status, headers, body (up to a size cap), and timing.
- **Attribution**: which project, which scan run or agent session, and which tool
  produced it (recon or agent, katana / nuclei / curl / httpx / playwright, and so
  on).
- **Passive findings, for free**: reflected parameters (an XSS / SSTI / open-redirect
  lead), missing security headers, cookie-flag problems, and whether the request
  carried authentication.

Everything lands in a **TrafficMind** view you reach from the top navigation, where you
can filter, inspect, export, and delete. The same corpus is exposed to the AI
agent through **proxy_brain** so it can review, hunt, and even replay
requests without leaving the platform.


```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#64748b','primaryTextColor':'#ffffff','primaryBorderColor':'#475569','lineColor':'#8b949e','textColor':'#737b85','edgeLabelBackground':'#475569','clusterBkg':'transparent','clusterBorder':'#8b949e','titleColor':'#737b85'},'flowchart':{'padding':14,'nodeSpacing':36,'rankSpacing':58}}}%%
flowchart LR
    TOOLS["your tools<br/>(recon crawlers + agent)"] --> PROXY["capture proxy"]
    PROXY --> TARGET["target"]
    TARGET --> PROXY
    PROXY --> STORE[("TrafficMind store")]
    STORE --> UI["TrafficMind view<br/>(you)"]
    STORE --> AGENT["proxy_brain<br/>(the agent)"]

    classDef step fill:#64748b,stroke:#475569,color:#ffffff
    classDef store fill:#0f766e,stroke:#134e4a,color:#ffffff
    classDef actor fill:#1d4ed8,stroke:#1e3a8a,color:#ffffff
    classDef ai fill:#6d28d9,stroke:#4c1d95,color:#ffffff
    class TOOLS,TARGET step
    class PROXY step
    class STORE store
    class UI actor
    class AGENT ai
```

---

## Turning it on

Capture uses a **two-level switch**. Both levels must be on for a project to be
recorded. This lets you keep the machinery running once while choosing capture
project by project.

### 1. Master switch (TrafficMind page → Settings)

Open the **TrafficMind** page and click the **⚙ Settings** button on the
top-right of the toolbar (next to *Delete all matching*). This button is
**admin-only** (`platform:traffic_capture`) and opens the **TrafficMind settings**
dialog right there, a centered modal that scrolls vertically. Flip the master toggle on to start the capture proxy and
ingest containers, or off to stop them, then click **Apply** to commit the change
(the master switch, like every other setting in the dialog, takes effect on Apply
— see [Settings reference](#settings-reference)).

When enabled, the container config, body-storage policy, egress guard, and
per-project routing matrix appear in the dialog.

![TrafficMind settings dialog — container config](images/traffic-settings-general.png)

### 2. Per-project routing (settings matrix)

Routing is decided **per project**: it controls whether *this project's* traffic
is sent through the running proxy. Enable or disable it per project in the
**Per-project routing** matrix at the bottom of the TrafficMind settings dialog:
a matrix of all your projects, each with its own toggle. It appears when the
master switch is on, and is **admin-only** (like the rest of the dialog).

The **TrafficMind page top bar** shows the current project's capture status
(**Enabled** / **Disabled**). Beside it, whoever may change the capture gets an
**Enable** / **Disable** button that does exactly what that project's switch in the
matrix does, without opening the dialog. Anyone else reads the status only, and is
told to ask an administrator when it is off.

![TrafficMind top bar: a project with capture off and its Enable button, and one with capture on and its Disable button, next to Settings](images/traffic-capture-status.png)

Changes apply immediately and take effect on the project's next session.

> **Rule of thumb:** the master switch runs the proxy; the per-project toggle
> decides which projects use it. If you enable a project but the master switch is
> off, nothing is captured.

---

## Settings reference

All settings live in the **TrafficMind settings** dialog, opened from the
**⚙ Settings** button on the TrafficMind page toolbar. The button and dialog are
**admin-only**: hidden from non-admin operators, and the API rejects
capture-config writes from non-admins (defense in depth).

> **These are global settings.** There is a single shared capture proxy serving
> every user and every project, so the master switch, container config, and egress
> guard **propagate to all of them**. A change here applies to everyone, and the
> last save wins. The one exception is the **per-project routing** matrix, which is
> per-project (see below).
>
> With `RBAC_IDENTITY_ENABLED` on they are stored as **instance settings**, no longer
> in the account of the admin who saved them last: the update copied the values in
> force (from the admin account saved most recently), and an admin who acts as a
> member saves them for the instance, never into that member's account. See
> [Identity Controls](Identity-and-Access-Management#identity-controls-rbac_identity_enabled).
>
> With the [IAM console](Identity-and-Access-Management#instance) on as well, the settings stay here: the
> **⚙ Settings** button opens this same dialog, and the console's Instance page has no
> TrafficMind panel.

| Setting | Default | What it controls |
|---|---|---|
| **TrafficMind** (master) | Off | Starts / stops the capture proxy and ingest containers. |
| **Listen port** | 8888 | The port the proxy listens on. Change only if 8888 conflicts. |
| **Scope** | Recon + Agent | Which producers route through the proxy: `Recon + Agent`, `Recon only`, or `Agent only`. |
| **Inline body cap (KB)** | 64 | Text bodies at or below this size are stored inline in the database; larger text and all binary go to disk. A DB-vs-disk *routing* threshold, not a size limit — nothing is dropped by it. |
| **Max store (MB)** | 5 | Hard ceiling: any body larger than this keeps only its size + hash, regardless of family policy. `0` = unlimited. This is the real size cap that keeps multi-MB blobs off disk. |
| **Retention (days)** | 14 | How long transactions are kept before the maintenance job purges them. Set to `0` (or less) to keep forever. See the retention note below. |
| **Hosts to ignore for incident matching** | the 5 OAST providers | Captured requests are compared against the offline supply-chain incident catalog. That catalog legitimately lists OAST / interaction-server providers (`oastify.com`, `oast.fun`, `mburpcollab.com`, `canarytokens.com`, `pipedream.net`) as indicators, so without this list your own OAST callbacks would be flagged on every engagement. Comma-separated. **Clearing the box restores the shipped list** rather than disabling suppression: to see OAST hits, replace it with a host you never use. Per-user, not per-project. |
| **Store bodies** | On | Master switch for body content. When off, only sizes and hashes are kept, never the body itself. |
| **Store request bodies** | On | Keep request bodies (independent of responses). |
| **Store response bodies** | On | Keep response bodies (independent of requests). |
| **Redact secrets** | On | Replaces sensitive header values (Authorization, Cookie, Set-Cookie, API keys) with a salted hash before storage, so identical secrets still correlate without keeping the plaintext. |
| **Passive detections** | On | Computes the reflected-parameter / security-header / cookie-flag signals on each response. Turn off to reduce processing on very high-volume scans. |

The per-project routing toggle (in the **Per-project routing** matrix at the
bottom of the dialog) has no sub-options: it is purely the on/off routing gate for
that project. The **TrafficMind** page top bar shows the current project's routing
status (Enabled / Disabled), with an **Enable** / **Disable** button for whoever may
change the capture: the same change as the matrix's switch for that project.

### Body storage

The **Body storage** section decides *where* each captured body goes, per
content-type **family**. Every family maps to one **policy**:

| Policy | What's kept | Body bytes |
|---|---|---|
| `auto` | size-based: small text → database, else disk | kept |
| `inline` | forced into the database column | kept |
| `disk` | full bytes offloaded to the content-addressed blob store | kept |
| `meta` | only size + sha256 | dropped |

Pick a **preset** with the segmented control, or set any family individually in
the matrix:

- **Minimal** — text and JSON only; everything else `meta`.
- **Recommended** (default) — keep text / JSON / scripts, drop media noise
  (images, fonts, video, audio) as `meta`, and offload leak-worthy downloads
  (documents, archives, binaries) to disk.
- **Everything** — keep every family (media to disk).

The **Max store (MB)** ceiling above overrides `disk`/`inline` for oversized
bodies (they fall back to `meta`). Fonts and images served as
`application/octet-stream` are reclassified by their filename extension, so a
mislabeled `.woff2` is still treated as a font.

![TrafficMind settings dialog — body storage policy](images/traffic-settings-body-storage.png)

### Egress guard

The capture proxy is a new outbound path, so it ships with an **egress guard**
that stops it being abused as an [SSRF](https://owasp.org/www-community/attacks/Server_Side_Request_Forgery)
pivot into RedAmon's own internal network (its database, the cloud metadata
endpoint, etc.). Any request the guard refuses gets a synthetic `403` and is
never forwarded; the attempt is still recorded for the audit trail.

The **Egress guard** section (shown in the TrafficMind settings dialog when the
master switch is on) exposes each block condition as its own toggle. **Every
toggle defaults to block**: out of the box the guard blocks every internal class.
Turn one off only to deliberately allow that class of destination. Each toggle
carries an info tooltip explaining precisely what it refuses.

![TrafficMind settings dialog — egress guard](images/traffic-settings-egress.png)

| Toggle | Default | Blocks (when on) |
|---|---|---|
| **Private IPs (RFC1918)** ⚠ | Block | `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, IPv6 ULA. **Turn off to reach an internal / lab target on a private network** (e.g. a container on a `172.x` Docker bridge). See the warning below. |
| **Link-local IPs** | Block | `169.254.0.0/16`, `fe80::/10`. Includes the cloud metadata endpoint `169.254.169.254`, a classic credential-theft SSRF target. |
| **Loopback IPs** | Block | `127.0.0.0/8`, `::1` (the proxy host itself). |
| **CGNAT (100.64/10)** | Block | `100.64.0.0/10` carrier-grade NAT space. |
| **Reserved ranges** | Block | IANA-reserved address ranges. |
| **Multicast** | Block | `224.0.0.0/4`, `ff00::/8`. |
| **Unspecified (0.0.0.0 / ::)** | Block | The unspecified addresses. |
| **Sensitive hostnames** | Block | `.gov` / `.mil` / `.edu` / `.int` domains + the built-in hard-guardrail denylist. |
| **Unresolvable hosts** | Block | Hosts that do not resolve / have a bad IDNA label. *Structural:* with no IP there is nothing to connect to, so these are never forwarded regardless. |
| **Empty host** | Block | Requests with no `Host`. *Structural*, as above. |
| **Fail closed on guard error** ⚠ | Block | If the guard itself errors, refuse (safe). Turning this **off** makes it *fail-open*: a request or connection whose check itself errors is forwarded without vetting or IP pinning. A check that ran still applies, and a name the proxy could not look up in time is refused either way. Dangerous; leave on. |

> **⚠ Security: the private-IP toggle.** The guard cannot tell an *authorized*
> private target (a lab box on `172.x`) from RedAmon's *own* services on the same
> ranges. When you turn off **Private IPs**, the proxy can reach any private
> address it can resolve, including RedAmon's database and other internal
> services. Before relaxing it, pin RedAmon's own service IPs in the environment
> denylist `CAPTURE_BLOCKED_IPS` (that denylist is **always enforced**, regardless
> of these toggles), so unblocking private targets can never turn the proxy into
> an SSRF pivot into RedAmon itself. Relax the narrowest set of checks you need,
> and turn them back on when the engagement is done.

**What the guard checks.** It judges the address the proxy really dials, not what the
client claims: every connection, a `CONNECT` tunnel and a DNS lookup sent through the
proxy included, is checked when it is opened, against every address the target resolves
to, and the dial is pinned to the checked address, so a name that re-resolves elsewhere
cannot slip past. A request is also checked by name against the hard guardrail before its
body is read, with every `Host` header, the HTTP/2 `:authority` and the TLS SNI it carries; a `Host` naming
another host does not change where it goes, and it is recorded under its real target.
Raw TCP after a `CONNECT` is off.

**The proxy and the Kali sandboxes.** The agent's tools run in each person's own Kali
sandbox, on that person's own Docker network, and the proxy joins every one of those
networks so their tools can reach it. It forwards no packets between them
(`net.ipv4.ip_forward=0`), and its always-enforced `CAPTURE_BLOCKED_IPS` always holds the
sandbox range `10.214.0.0/16`, so one person's sandbox can never reach another's through
it, whatever the toggles say. Captured traffic reaches a guinea-pig lab by its address on
`redamon_pentest-net`, never by an address on a sandbox network.

The whole global config is batched behind a single **Apply** button. Editing any
control (the master toggle, number fields, selects, switches, body-storage
presets, egress toggles) changes it **locally only** and marks the dialog
*Unsaved changes*. Nothing reaches the running proxy until you click **Apply**,
which saves every pending change in one request. The orchestrator then recreates
the proxy + ingest containers **once** with the new policy (a few seconds of
capture downtime) — no matter how many settings you touched. This replaces the
old save-on-every-change behaviour, which respawned the proxy once per click.

- **Apply** is enabled only when something is dirty; it persists all changes and
  triggers the single respawn.
- **Revert** appears while dirty and drops every pending edit back to the saved
  state without touching the proxy.
- **Close** dismisses the dialog. If you have unsaved changes it asks you to
  confirm first, so edits are never lost silently.

> The **per-project routing** matrix at the bottom is the exception: it is
> per-project, does **not** respawn the shared proxy, and still applies
> immediately (see below).

### Per-project routing

Choose which projects route their traffic through the proxy. Each project has its
own toggle in the **Per-project routing** matrix at the bottom of the dialog
(shown when the master switch is on). This is the second half of the two-level
switch: the master switch runs the shared proxy, and this decides *which
projects* actually send their traffic through it.

Changes **apply immediately** and take effect on the project's **next session**.
Unlike the global settings above, this toggle is **per-project**, not shared.

![TrafficMind settings dialog — per-project routing matrix](images/traffic-project-routing.png)

---

## Using the TrafficMind view

Open **TrafficMind** from the top navigation. You get a paginated, proxy-style table of
every captured transaction for the current project.

![The TrafficMind table view with filters, source badges, and status colors](images/traffic-table.png)

### Columns

Time, Source (a `recon` or `agent` badge), Tool, Method, Host, Path, Status
(colored by class, or `BLK` if the proxy blocked it), Length, response Time, and
Flags (chips for reflected input, set-cookie, replay, out-of-scope, and **ioc** - the request went to a host a published supply-chain incident names; it links to the write-up when the catalog supplied one). See [Supply-Chain Scanning](Supply-Chain-Scanning#the-incident-catalog-threat-intel).

### Filters

- **Date range** (From / To)
- **Source**: both, recon, or agent
- **Tool** and **Host** (populated from what you actually captured)
- **Method** and **Status class** (2xx / 3xx / 4xx / 5xx)
- **Run**: narrow to a single scan run
- **Search URL** (`q`): substring match on the URL
- **Search bodies** (`bodyq`): substring match inside response bodies
- **Set-Cookie** and **5xx only** checkboxes

### Inspecting a transaction

Click any row to open a detail drawer with the full request and response (headers
and body). Response bodies are always rendered as inert text, never as live HTML,
because they come from the target and are untrusted. Use **Copy as curl** to grab a
reproducible command for the request.

### Exporting

Export the current filtered set as **CSV** or **JSON**. Exports are capped (50,000
rows) and the file is marked if it was truncated, so you always know whether you
have the whole set. CSV values are guarded against spreadsheet formula injection.

### Deleting

Delete selected rows, or delete everything matching your current filters. Deleting
a transaction also cleans up its offloaded body blobs (reference-counted, so a body
shared by another kept transaction is not removed).

---

## How routing works

When capture is active for a project, RedAmon adds a proxy setting plus a signed
attribution tag to each supported tool. The tag identifies the tenant and is
verified before anything is stored, so a target can never forge or read it.

**Recon tools routed:** katana, nuclei, ffuf, hakrawler, kiterunner, arjun, OpenAPI document fetches.

**Agent tools routed:** `execute_curl`, `execute_httpx`, `execute_playwright`,
`execute_nuclei`, `execute_katana`, `execute_ffuf`, `execute_arjun`,
`execute_wpscan`. So when the agent crawls, fuzzes, or scans a target, that
traffic is captured too, and becomes searchable and replayable through the
`proxy_brain` tool. OSINT and passive tools (subfinder, naabu, gau, web search, graph
queries) are not routed and produce no traffic records, by design.

**Not captured:** `kali_shell` and `execute_code` run arbitrary commands or code,
so the platform cannot force their traffic through the proxy. If you need a
request captured, prefer a first-class tool (`execute_curl`, `execute_httpx`,
`execute_nuclei`, and so on) over a raw shell command.

**Fail-open:** if the proxy is enabled but unreachable, tools run directly against
the target and simply are not captured. A scan is never blocked or slowed by
capture. The tradeoff is that an unreachable proxy is a silent gap in the record,
not an error, so if you expect capture and see nothing, check that the master
switch is on and the proxy is running.

**HTTPS:** the proxy intercepts TLS with its own certificate authority. Most
offensive tools skip certificate verification against arbitrary targets, so
interception works out of the box.

---

## The agent's traffic tool: proxy_brain

The AI agent works the captured corpus through a single, code-native tool:
**[proxy_brain](Proxy-Brain)**. Instead of a fixed menu, the agent writes Python and
a pre-imported SDK called `redamon` is its only door to the traffic: it reads,
searches, diffs, decodes, and (in the exploitation phase) replays, fuzzes, and races
requests, all composed in code. Think of it as a built-in web-hacking toolkit the agent
programs: Repeater, Intruder, Comparer, Sequencer, Decoder, JWT Editor and Autorize
are all a few lines of `redamon.*`.

> `proxy_brain` replaces the ten former `proxy_*` tools (`proxy_search`, `proxy_get`,
> `proxy_sitemap`, `proxy_params`, `proxy_grep`, `proxy_diff`, `proxy_to_curl`,
> `proxy_query`, `proxy_replay`, `proxy_fuzz`). Everything they did is now one line of
> `redamon.*`.

You do not call it directly; you ask the agent in plain language and it reads its
manual and writes the code. It is on the project **Tool Matrix** like any other tool
(flagged dangerous, since it can emit live traffic).

- **Read / decode** (`redamon.search / get / sitemap / params / grep / diff /
  to_curl / query / decode / jwt`) work in any phase and are strictly scoped to your
  project and user, so the agent can never read another tenant's traffic.
- **Active sends** (`redamon.replay / batch / fuzz`) are **host-pinned to the origin
  request**, allowed only in the exploitation and post-exploitation phases, restricted
  in stealth mode, and bounded by a per-session send budget. Each send goes back
  through the capture proxy, so it is egress-guarded and re-captured with a replay flag
  just like any other traffic.
- **Browser** (`redamon.browser(id)`) launches a real Chromium **pinned to the origin
  transaction's host, port and scheme**, again exploitation-phase only and bounded by a
  per-session action budget, to confirm bugs that only surface after JavaScript runs
  (DOM-based XSS, single-page-app routes, JS-minted CSRF). Everything it fetches is
  re-captured as `tool=proxy_brain_browser`, so browser-driven traffic is as searchable
  and auditable as any replay.

See the dedicated **[proxy_brain](Proxy-Brain)** page for the full SDK, the
capability map, the security model, and worked examples.

![The proxy_brain traffic tool in the project Tool Matrix](images/traffic-tool-matrix.png)

### Example chat prompts

> "Show me every 500 response we captured against the target."

> "Search the captured bodies for anything that looks like an API key or a stack
> trace."

> "List the distinct parameters we've seen and flag the ones that look like object
> IDs."

> "Replay transaction <id> without the session cookie and tell me if we still get a
> 200."

> "Fuzz the `id` parameter on transaction <id> with the values 1 through 20 and
> show me which ones return different lengths."

> "Diff the response of transaction A against transaction B."

---

## Security and privacy

- **The proxy holds no secrets.** The target-facing proxy has no database access
  and no signing key. It only forwards and records. Attribution is verified by a
  separate trusted component before anything is stored.
- **Tenant isolation is enforced everywhere.** The TrafficMind view, the API, and every
  agent tool are locked to your project and user; there is no way to read across
  tenants.
- **Secret redaction** is on by default (see settings). Sensitive header values are
  hashed, not stored in the clear.
- **Bodies are attacker-controlled.** They are always displayed as text, never
  rendered, and the agent's tools never build raw database queries from body
  content.
- **Scope safety.** The proxy refuses to reach internal or private addresses, and
  agent replays are locked to the original target host, so capture cannot become a
  pivot into your own infrastructure or a way to hit an out-of-scope host.

---

## Retention and storage

Transactions are kept for the **Retention (days)** you set (default 14). Set it to
`0` to keep them indefinitely. Bodies larger than the inline cap are stored once in
a shared, hash-addressed blob store and reused across identical bodies to save
space.

> **Important:** the retention and per-project size-cap cleanup runs as a
> maintenance job that must be triggered on a schedule. If your deployment does not
> yet have that trigger wired, the retention setting has no effect and the corpus
> grows until you delete rows manually from the TrafficMind view. Deleting from the UI
> always works and reclaims blob storage immediately. This is a known operational
> gap noted in the
> [technical reference](https://github.com/samugit83/redamon/blob/master/docs/readmes/README.TRAFFIC.md).

---

## Troubleshooting

### I enabled capture but the TrafficMind view is empty

Check both levels of the switch: the **master toggle** in the TrafficMind
settings dialog (**⚙ Settings** on the page toolbar) must be on (it starts the
proxy), and the **per-project routing** must be on for that project. Flip it in
the **Per-project routing** matrix in the same dialog (admin-only), or with
**Enable** beside the status in the **TrafficMind** page top bar. If only one level
is on, nothing is captured.

### Some tools show up but others do not

Only specific tools are routed (see [How routing works](#how-routing-works)). OSINT
and passive tools are intentionally not captured. Also check the **Scope** setting:
`Recon only` or `Agent only` will exclude one side.

### Capture stopped mid-scan

The feature fails open: if the proxy becomes unreachable, tools continue directly
against the target and are not captured. The scan still completes. Re-check that
the proxy container is running.

### Bodies are missing on some rows

Either **Store bodies** is off (only sizes and hashes are kept), or the body was
larger than the inline cap and offloaded. Offloaded bodies are still available in
the TrafficMind view detail drawer; the agent's `redamon.get` reports when a body was
offloaded rather than inlined.

### The agent will not replay or fuzz

The active tools are phase-gated (exploitation and post-exploitation only) and
restricted in stealth mode. Confirm the project is in a phase that allows them and
that stealth mode is not blocking `proxy_brain` active sends (redamon.replay/fuzz/batch).

---

## Technical reference

For the full architecture (the credential-free proxy, the HMAC context tag, the
append-only spool, the trusted ingest worker with an insert-only database role, the
complete schema, the trust-boundary model, and every code reference), read the
**[TrafficMind: Technical Reference](https://github.com/samugit83/redamon/blob/master/docs/readmes/README.TRAFFIC.md)**.

## Related pages

- [Authenticated Session Recording](Authenticated-Session-Recording): record a login through this proxy so recon and the agent scan as an authenticated user
- [Global Settings](Global-Settings): other operator-level settings (the TrafficMind master switch, runtime options, and per-project routing matrix live in the **⚙ Settings** dialog on the TrafficMind page)
- [Project Settings Reference](Project-Settings-Reference): the Tool Matrix (where `proxy_brain` is enabled per phase)
- [AI Agent Guide](AI-Agent-Guide): how the agent uses tools like `proxy_brain`
- [proxy_brain](Proxy-Brain): the agent's code-native traffic tool in full
- [Rules of Engagement (RoE)](Rules-of-Engagement): scope enforcement that also governs captured traffic
- [Running Reconnaissance](Running-Reconnaissance): the recon runs that generate captured traffic
