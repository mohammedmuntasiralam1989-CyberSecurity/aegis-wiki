<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/mcp-tool-plugins](https://www.redamon.org/docs/mcp-tool-plugins)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# MCP Tool Plugins

The **MCP Tool Plugins** section in Global Settings lets you plug any Model-Context-Protocol (MCP) server into RedAmon's agent — Shodan, GitHub, Burp, your own internal tools — without editing code, rebuilding containers, or running database migrations. Each MCP server you add becomes a *tool plugin* that extends the agent's tool arsenal. Add one in two clicks via Quick Add presets or a manual form. The tools the plugin exposes are auto-injected into the agent's system prompt and become available in every project's Tool Matrix.

> **Not the same as [Plugins](Plugins)**: RedAmon Plugins are optional features an admin installs from the signed plugin catalog on the **Plugins** page. MCP Tool Plugins, on this page, are MCP servers you connect to the agent from Global Settings.

> **Naming**: a *tool plugin* is, technically, a Model-Context-Protocol server that the agent connects to. The product term **MCP Tool Plugin** disambiguates these from the **5 baseline system MCP servers** that ship inside every person's Kali sandbox (`network_recon`, `nmap`, `nuclei`, `metasploit`, `playwright`) and back the agent's built-in pentest toolset.

> **Why this matters**: RedAmon's agent ships with a baseline toolset: the tools of the 5 system MCP servers wrapping Kali Linux, plus the tools built into the agent itself (graph queries, web search, Shodan, Google dorking, the project workspace and more). Beyond those, the offensive-security ecosystem has hundreds of MCP servers you can plug in — covering everything from CVE intel to cloud audit to reverse engineering. This page is the operator manual for adding them.

> **Looking for the technical deep dive?** See [docs/readmes/README.MCP.md](https://github.com/samugit83/redamon/blob/master/docs/readmes/README.MCP.md) for the protocol-level architecture, the Python schema, the prompt-rendering pipeline, and how runtime tool dispatch works.

---

## Concepts in 60 seconds

| Term | What it is |
|---|---|
| **MCP** (Model Context Protocol) | An open spec from Anthropic that lets LLMs call tools hosted outside the model. Think "OpenAPI for AI tools" — but designed around JSON Schema, streaming, and three transports (stdio / SSE / streamable_http). |
| **MCP server** | A process (or HTTP endpoint) that exposes one or more tools. Each tool has a name, description, and `inputSchema`. |
| **System MCP server** | One of the 5 baseline MCPs RedAmon ships inside every person's Kali sandbox: `network_recon`, `nmap`, `nuclei`, `metasploit`, `playwright`. Always available, can't be removed. |
| **User MCP server** | What you add via this page. Stored per-user in the database (`UserSettings.mcpServers` JSON). |
| **Transport** | How the agent talks to the server. `stdio` = subprocess, `streamable_http` = HTTP POST, `sse` = legacy HTTP streaming. |

---

## Where to find it

Open **Global Settings** (gear icon, top-right of the navbar) → **MCP Tool Plugins** tab.

You'll see three areas:

1. **Header** — title + the red **Add MCP** button (top right).
2. **Quick add** — 34 prefilled preset cards in a scrollable grid.
3. **Saved plugins table** — empty until you save your first plugin.

---

## Who can run what

- **HTTP servers** (`streamable_http`, `sse`) work for every user.
- **stdio servers are an admin's.** A stdio server runs its `command` inside the agent container, which holds every user's data and RedAmon's own keys, so only an account holding `platform:agent_mcp` (read from the database: every admin while `RBAC_PERMISSIONS_ENABLED` is off; with it on, an admin whose profile holds it or a member given it as an override, see [Identity & Access Management](Identity-and-Access-Management)) can save, test or load one. For anyone else, the stdio preset cards and the `stdio` transport are greyed out, and saving or testing one answers *"stdio servers run inside the agent with every user's data; ask an administrator"* (recorded in the audit log). A stdio server a member saved before the update stays in their list with that sentence and is never run; the update's preview and the admins' *What changed* card list those members.
- **`auth.token_env_var` is not accepted** on any server you add: it named one of the agent's own environment variables, whose value the agent then sent to your server's URL. Paste the token itself instead (the save answers *"auth.token_env_var names one of the agent's own environment variables and is not accepted: paste the token instead"*, and a server stored with one before the update loads without that header).
- **Your servers are yours.** An admin sees another account's servers with tokens and header values masked and cannot change them (a passwordless managed account excepted). The agent's own copy of your servers, tokens included, is never sent to a browser.
- **One set of user servers at a time.** The agent process serves every user, so it holds one user's MCP Tool Plugins at a time. A run starts once its owner's set is loaded; while another user's run on a different set is live, your run is refused with *"Another user's agent run is using a different set of MCP Tool Plugins. Start again when it has finished."* (a paused run waiting for an approval does not hold the agent), and an answer you give a paused run in that time is not applied: the chat shows the question again. A disabled server does not count, and a user with no servers has a set too (the empty one).

---

## Quick add — the easy path

The 34 preset cards cover the most useful MCP servers (i.e., MCP Tool Plugins) for pentest work, all verified live with correct install commands.

### Preset card anatomy

Each card shows:

- **Label** — short name (e.g. *Shodan*)
- **Category tag** — one of `OSINT`, `Research`, `Web/HTTP`, `Security`, `Utility` (top-right of the card)
- **Blurb** — one-line summary
- **Transport tag** — `stdio` or `streamable_http`
- **Auth tag** — appears in orange if the preset requires an API key
- **Already added tag** — appears in green if you've already saved this preset

Hover any card to see the full *"why this matters for RedAmon"* tooltip — the strategic pentest use case.

### Click → form opens prefilled

Click a card and the manual form opens with everything filled in **except the secret** (token / API key). You paste your key, click Test, and Save.

<!-- Screenshot: mcp-preset-clicked.png — The form open after clicking the GitHub preset, showing id, name, transport, url, auth fields prefilled with everything except the bearer token -->
![Preset prefilled into the form](images/mcp-preset-clicked.png)

### The 34 presets at a glance

#### Research / Reasoning (4)
| Preset | Auth | Pentest use |
|---|---|---|
| **DeepWiki** | none | Q&A over any public GitHub repo. Best 0-friction first test. |
| **Context7** | optional | Up-to-date library docs while planning attacks |
| **Hugging Face** | bearer | Security research papers, ML CVE-detection models |
| **Wikipedia** | none | Neutral context for OSINT background |

#### OSINT / Search (7)
| Preset | Auth | Pentest use |
|---|---|---|
| **GitHub** | bearer (PAT) | Code/PR/issue search across all of GitHub |
| **Brave Search** | env var | Independent OSINT search engine |
| **Tavily Search** | env var | LLM-tuned web search + extract + crawl |
| **Exa Search** | env var | Neural / semantic search by meaning |
| **DuckDuckGo Search** | none | Privacy-friendly, stealth-mode OSINT |
| **OSINT Toolkit** (badchars) | none + optional | 37 tools: DNS, WHOIS, crt.sh, GeoIP, BGP, Wayback, Hackertarget |
| **Hunter.io** | bearer | Email enumeration → phishing & AD-username discovery |

#### Security / Threat Intel (10)
| Preset | Auth | Pentest use |
|---|---|---|
| **Shodan** | env var | Internet-wide host / port / banner intel |
| **VirusTotal** | env var | File hash / URL / IP reputation analysis |
| **Censys Platform** | bearer + X-Org-ID | Internet asset map (alt to Shodan, strong on TLS/cert intel) |
| **HaveIBeenPwned (HIBP)** | env var | Credential breach lookup → predict valid passwords |
| **Threat Intel** | env vars | AbuseIPDB + GreyNoise + AlienVault OTX + abuse.ch |
| **CVE Intel (extended)** | none + optional | NVD + EPSS + CISA KEV + MITRE ATT&CK (27 tools) |
| **SecurityContext** | none | ProjectDiscovery's index: the CVEs of an exact product or package version, KEV / exploit flags, Nuclei template ids. Its 2 read tools come declared, so Save is enough |
| **Snyk** | env var | Open-source dependency vulnerability scanning |
| **OWASP ZAP** | bearer | Active web-app scanner driven by ZAP locally |
| **Trivy** | none | Container / IaC / OS-package / secret scanner |

#### Cloud (1)
| Preset | Auth | Pentest use |
|---|---|---|
| **Prowler** | env vars + Ship CLI | Multi-cloud (AWS/Azure/GCP) audit, 300+ checks |

#### Web / Browser (2)
| Preset | Auth | Pentest use |
|---|---|---|
| **Browserbase** | env vars | Cloud browser w/ residential proxies — bypass bot detection |
| **mitmproxy** | none | Intercept / modify / replay HTTP(S) traffic |

#### Utility / Reasoning / Reporting (7)
| Preset | Auth | Pentest use |
|---|---|---|
| **Memory** | none | Persistent knowledge graph across sessions |
| **Sequential Thinking** | none | Forces structured exploit-chain planning |
| **Filesystem** | none | Sandboxed file ops in `/app/logs/sandbox` |
| **SQLite** | conn-arg | Triage exfiltrated SQLite DBs (Chrome history, mobile apps, password mgrs) |
| **PostgreSQL** | conn-string | Post-SQLi DB schema / table enumeration |
| **Notion** | env var | Stream findings into engagement workspace |
| **Slack** | env vars | Notify team on confirmed vulns / phase transitions |

#### Reverse Engineering (3)
| Preset | Auth | Pentest use |
|---|---|---|
| **GhidraMCP** | none | Drive Ghidra for binary disassembly / decompile |
| **Stripe** | env var (test key) | Test-mode payment fraud / card testing scenarios |
| **Linear** | bearer | Convert each finding into a Linear issue automatically |

> **Note**: 4 presets need extra setup (`Trivy`, `Prowler`, `CVE Intel extended`, `GhidraMCP`) — flagged with a setup hint in their tooltip. Form fields are still pre-populated with the exact command/args that work after the documented setup runs.

---

## Manual Add MCP — full control

Click the red **Add MCP** button at the top right when you want to configure a server that isn't in the preset list (your internal MCP, a community fork, a custom build).

<!-- Screenshot: mcp-form-empty.png — The empty Add MCP form showing all fields: id, name, description, transport, default_phases, url/command depending on transport -->
![Manual Add MCP form (empty)](images/mcp-form-empty.png)

### Form fields

| Field | Required? | What it does |
|---|---|---|
| **id** | yes | Unique slug (`my-mcp`, `burp-internal`). Immutable after first save. |
| **name** | yes | Human-readable label shown in the saved-servers table and Tool Matrix. |
| **description** | no | One-line summary surfaced in the project Tool Matrix and tooltips. |
| **transport** | yes | `streamable_http` (recommended for new HTTP MCPs), `sse` (legacy HTTP), `stdio` (subprocess). |
| **enabled** | yes | Master kill-switch. Disabled servers don't load tools or appear in the Tool Matrix. |
| **default phases** | yes | Default phase availability for the server's tools (`informational`, `exploitation`, `post_exploitation`). Per-tool override is available later. |

### Transport-specific fields

When you pick **streamable_http** or **sse**:

| Field | Required? | Notes |
|---|---|---|
| `url` | yes | Full URL including scheme (`https://mcp.example.com/mcp`) |
| `connect_timeout` | optional, default 60s | TCP connect timeout |
| `read_timeout` | optional, default 600s | Idle / SSE read timeout |
| `auth` (bearer token) | optional | Paste the token directly. Stored masked in the DB; never re-displayed. |

When you pick **stdio**:

| Field | Required? | Notes |
|---|---|---|
| `command` | yes | Binary to launch — `npx`, `uvx`, `python`, `docker`, etc. |
| `args` | no, but usually yes | One per line. Often `-y @some/mcp-package` for npx. |
| `cwd` | no | Working directory for the subprocess |
| `env` | no | Key/value env vars passed verbatim to the subprocess. It starts with only these plus `PATH`, `HOME` and `LANG`: none of the agent's own environment, and no `${VAR}` expansion. |

Only admins can use the stdio transport (see [Who can run what](#who-can-run-what)).

### Auth: bearer token field (HTTP transports only)

- Paste the literal token (e.g. `ghp_abcd1234...`) into the password input.
- The token is **stored as-is in the DB** alongside your other API keys (`UserSettings.tavilyApiKey`, etc.) — same pattern.
- After Save, the form re-loads it as `••••••••<last4>` (masked). To rotate, type the new value over the mask.
- Extra Headers values are masked the same way.
- **Changing the server's URL asks for the token (and the header values) again**, and then for your own password: a masked secret is never sent to a URL it was not typed for, and your tool calls follow the URL. The form puts the message under the field to fill. For a stdio server, a new command, arguments or working directory asks for its `env` values again in the same way.

> **Security note**: never paste tokens into chat or commit them. They live only in your user row in Postgres — same trust boundary as Tavily/Shodan/SerpAPI keys you already store there.

---

## Discover and add new tools — the Test button

After filling the server connection details (transport + url/command + auth if needed), click the orange **Discover and add new tools** button at the top right of the form.

<!-- Screenshot: mcp-discover-button.png — The orange "Discover and add new tools" button at the top of the Add MCP form, alongside the gray Cancel and red Save buttons -->
![Discover and add new tools button](images/mcp-discover-button.png)

What it does:
1. Opens a one-off MCP session against your draft (does NOT touch any saved servers or running scans).
2. Calls the protocol-level `list_tools()` against the upstream MCP.
3. Returns within 30 seconds with the full list of tools the server exposes — name, description, and JSON input schema for each.
4. Renders a scrollable table below.

<!-- Screenshot: mcp-discovered-tools-table.png — The "Discovered tools (N)" panel below the form, showing a scrollable table with three columns (Tool, Description, Action) and an "Add all" button at the top right -->
![Discovered tools panel](images/mcp-discovered-tools-table.png)

### What the table shows

| Column | Content |
|---|---|
| **Tool** | The MCP tool name (e.g. `search_code`, `add_issue_comment`) |
| **Description** | The server-provided description, truncated to 160 chars |
| **Action** | One of: `+ Add` (small button), `already added` (green tag), `reserved` (orange tag — name collides with a built-in/system tool) |

### + Add (per-tool import) vs + Add all

- **+ Add** on a single row — imports just that tool into your form's Tools list.
- **+ Add all** at the top — imports every tool that isn't already added or reserved. One click.

Both paths populate **all four required strategic fields** automatically:

| Field | Populated from |
|---|---|
| `name` | MCP server's tool name |
| `description` | MCP server's full description |
| `purpose` | First sentence of description, truncated to 120 chars |
| `when_to_use` | First sentence of description, truncated to 200 chars (refine for tool-selection accuracy) |
| `args_format` | Auto-derived from the tool's JSON Schema — types, enums, defaults, min/max, format hints, per-property descriptions |

You can hit Save immediately. Or refine `when_to_use` to make it more strategic (this is the field the LLM weights heaviest when choosing which tool to call).

> **Test handles auth gracefully**: the masked-token placeholder (`••••••••XXXX`) is automatically swapped for the real saved token before the test request leaves the browser, so clicking Test on an already-saved server works the same as a freshly-pasted token.

---

## The Tools list — what the LLM sees

Each tool entry has 5 fields, all of which get injected into the agent's system prompt. Hover the **`→ injected in LLM prompt`** badge on each label for the exact prompt section it lands in.

<!-- Screenshot: mcp-tool-spec-form.png — A single tool spec block in the form, showing the five fields (name, purpose, when_to_use, args_format, description) each with its "injected in LLM prompt" badge -->
![Tool spec — all 5 LLM-injected fields](images/mcp-tool-spec-form.png)

| Field | Where in the prompt | When | Length guidance |
|---|---|---|---|
| `name` | `tool_name` enum (output schema constraint) | every iteration | identifier-style, lowercase_snake |
| `purpose` | Availability table column 2 | every iteration | ≤ 1 short sentence |
| `when_to_use` | Availability table column 3 | every iteration | strategic / comparative ("use when X, prefer over Y when Z") |
| `args_format` | `### Tool Arguments:` section, verbatim | every iteration | JSON-pair style, multi-line OK with `// description` comments |
| `description` | Detailed-guidance block | every phase where allowed | full operating manual, multi-line OK |

### `→ injected in LLM prompt` badge

Every LLM-bound field has a small blue badge next to its label. Hover for a tooltip that explains exactly which section of the system prompt the field lands in.

### Per-tool default_phases override

Below `description`, each tool has its own 3 phase checkboxes. By default a tool inherits the server's `default_phases`. Untick any to remove it from that phase only — useful when one tool of a multi-tool server is exploit-only while the rest are recon.

### Add Tool Manually

If the server's `list_tools()` doesn't expose everything (rare) or you want to declare a tool with custom strategic guidance, click **+ Add Tool Manually** in the right side of the *Tools* section header. A blank tool block appears for you to fill manually.

---

## Saving and what happens next

Click the red **Save** button at the top of the form. The webapp:

1. Re-validates the entire server with zod — strict; rejects half-filled tool specs with field-level errors.
2. Performs cross-server uniqueness checks (server `id`, tool names) against your existing saved servers.
3. Persists the row into `UserSettings.mcpServers` (a JSON column).
4. Asks the agent to reload **your** servers (a member's stdio servers are left out) and waits for its answer. If another user's run on a different set is using the agent, the save succeeds with the warning *"Your MCP Tool Plugins load at your next agent run: another user's run is using the agent now"*; if the set could not be loaded (a server unreachable), it warns too, and your next run tries again.

You return to the list view. Your new server appears in the saved-servers table with: name, transport pill, tool count, an **Enabled** toggle, and edit / delete buttons.

<!-- Screenshot: mcp-saved-plugins-table.png — The saved-plugins table with one or two user MCP Tool Plugins listed; columns: Name, Transport, Tools count, Enabled toggle, Edit / Delete actions -->
![Saved MCP Tool Plugins table](images/mcp-saved-plugins-table.png)

### What the LLM sees on the next chat message

Within ~1 second of Save, the next chat / scan message you send uses an updated system prompt that includes:

- Each declared tool name in the `tool_name` enum
- Each tool's `purpose` + `when_to_use` in the availability table
- Each tool's `args_format` in the args reference section
- Each tool's `description` in the detailed-guidance block (every phase where the tool is allowed)

Verify any time from the host (the agent's routes take the internal key):
```bash
curl -s -H "X-Internal-Key: $(grep -m1 '^INTERNAL_API_KEY=' .env | cut -d= -f2-)" \
  http://localhost:8090/mcp/manifest | python3 -m json.tool
```
The `servers[].tools[]` array shows what the agent currently has loaded (the set of the last owner whose run loaded it). From the browser, `GET /api/mcp/manifest` answers your own saved servers, masked.

---

## Editing and deleting

### Edit
Click the **pencil icon** in the Actions column. Form opens with all fields populated (auth token masked). Change anything except `id`. The masked token is preserved if you don't touch it; a fresh value is taken if you type over the mask.

### Toggle enabled
The switch in the **Enabled** column flips immediately — no form needed. A disabled server's tools are removed from the registry on the next reload.

### Delete
Click the **trash icon** → confirmation modal appears (themed, not the browser's gray dialog).
Confirm to remove. The agent reloads and the tools disappear from every project's Tool Matrix on next page load.

---

## How it shows up in your projects

### Project Tool Matrix

Every project's settings page has a **Tool Matrix** tab where you toggle each tool on/off per phase. After you add an MCP server here, its tools auto-appear in that matrix — no per-project setup needed.

<!-- Screenshot: mcp-project-tool-matrix.png — The Tool Matrix tab in a project's settings, showing built-in tools at the top followed by an "MCP Tools" header and a collapsible <details> group per user MCP server, each with rows of phase checkboxes -->
![User MCP tools in the project Tool Matrix](images/mcp-project-tool-matrix.png)

The matrix has two regions:
- **Built-in tools** — one row per hardcoded tool (query_graph, web_search, the system MCP-backed tools, etc.), listed flat.
- **MCP Tools** — a separate section with one collapsible `<details>` block per user MCP server you've saved. Tools inherit their default phases until you toggle them.

### Agent chat — wrench icon tooltip

The wrench icon next to the phase badge in the agent chat shows a live list of tools available in the current phase.

The tooltip is **interactive** — hover the wrench, then move your mouse onto the tooltip body to scroll through the full list. Two sections:
- **Phase Tools** — built-ins + tools you've explicitly toggled in the project's Tool Matrix.
- **MCP Tools** — user MCP tools whose default phases include the current phase.

The 300-px scroll cap keeps long lists (e.g. 41 GitHub tools) compact.

---

## Recommended testing order

If this is your first time setting up an MCP, work through the presets in this order to build confidence:

1. **DeepWiki** — no auth, just paste and click Test. Confirms the entire pipeline works end-to-end. ~10 seconds.
2. **Time** — stdio, no auth. Confirms the agent's `uvx` runtime works for Python stdio MCPs.
3. **GitHub** (with a real PAT) — exercises the bearer-token + masked-restore + 41-tool discovery path. Use **+ add all** to see the auto-fill in action across many tools.
4. **A Threat Intel preset** (Shodan, VirusTotal, or HIBP) — confirms env-var auth and that the discovered `args_format` carries enums + min/max + descriptions through to the prompt.
5. **A complex preset** (mitmproxy or Browserbase) — confirms multi-env-var stdio configs.

For each, watch `docker compose logs -f agent`, or the agent's system log `logs/system/agent/agent.log` beside the checkout (a reload deferred to your next chat lands in that chat's log instead, in the [Logs](Logs) tab), for:
```
INFO orchestrator | MCP manifest reload: N user server(s), M declared tool(s), K live tool(s) registered.
```

If `M > 0` but `K == M` plus your built-in count, you're good. If `K < M`, the upstream server didn't expose all tools you declared — check the **Test** button's discovered list against your Tools list to see the gap.

---

## Example: white-box pentest using the GitHub preset

Once you've added the **GitHub** preset and clicked **+ add all** in the Test panel to import its ~40 tools, you can drive a full white-box / gray-box pentest from the agent chat. The agent has both the source-side tools (from GitHub MCP) and the live-target tools (`execute_curl`, `execute_playwright`, `execute_nuclei`, `metasploit_console`, ...) in the same prompt — so it iterates freely between code analysis and live verification.

Two prerequisites:

1. The GitHub PAT you saved must have read access to the target repo.
2. Turn off the **Agent Guardrail** toggle in the project's Agent Behaviour settings (this sets `AGENT_GUARDRAIL_ENABLED = false`). Otherwise the agent may refuse to use the GitHub tools: the scope reminder injected into its prompt tells it to operate only against the project's configured `target_domain` / `target_ips`, and `github.com` is outside that scope. There is no per-repo allowlist to add instead, the scope is keyed on the live target, so the guardrail toggle is the switch to use.

Then drop this prompt into the agent chat — replace `<ORG>/<REPO>` with the source repo and `<TARGET_URL>` with the live-target URL already configured in the project:

```
White-box pentest on the live target.

Source: github.com/<ORG>/<REPO>
Target: <TARGET_URL>

Iterate freely between source analysis and live testing — don't linearize.
Read code with the GitHub tools to form hypotheses, then verify each
hypothesis against the live target with the existing pentest tools.
Whatever you find on the live side, go back to the code to understand
why and find adjacent variants.

Persist findings in the graph as you go. Stop when coverage plateaus.
```

What you'll see in the timeline:

- **`search_code` calls** with attacker-pattern queries (`SELECT.*FROM.*\$`, `eval(`, `dangerouslySetInnerHTML`, hardcoded secret regex, etc.) — fast, surgical, low token cost.
- **`get_file_contents` calls** when a hit needs context.
- **`execute_curl` / `execute_playwright` / `execute_nuclei` calls** verifying each candidate against the live target.
- **`query_graph` updates** as confirmed findings become `Vulnerability` nodes.

The same prompt-shape works for any source-aware MCP — swap in **GitLab MCP** or your **internal code-search MCP** the same way.

> **Note**: this is freeform white-box mode driven by your prompt. A dedicated `white_box_audit` skill (under [Agent Skills](Agent-Skills)) with a curated 5-phase methodology is a natural follow-up if you find yourself running this regularly.

---

## Troubleshooting

| Symptom | Cause + Fix |
|---|---|
| **Test → "Failed: ExceptionGroup..."** | Generic transport error. The agent now unwraps it on stdout — check the agent logs for the specific cause (DNS, 401, refused connection). |
| **Test → "Failed: schema validation failed"** | A tool spec has an empty required field. The Test button strips half-empty rows automatically; if you still see this, check that all 4 strategic fields per tool are filled. |
| **Test on saved server → "401 Unauthorized"** | Your saved token is wrong / expired. Type a new value over the masked placeholder and Test again. |
| **Test → "UnicodeEncodeError"** | Should not happen anymore. If it does, your auth token contains non-ASCII chars — paste a fresh token. |
| **`agent_tool_phase_map` orphaned keys after deletion** | When you delete an MCP server with tools, the project's per-tool phase overrides for those tools stay in the DB but are hidden in the UI. They self-heal if you re-add the server with the same id. No action needed. |
| **stdio MCP doesn't start** | The `command` binary must exist in the agent container. `uvx` (Python ecosystem) and `npx` (Node) are both pre-installed. Anything else needs an agent-image rebuild. |
| **Save warns "load at your next agent run"** | Another user's run on a different set of servers is using the agent. Nothing to do: your next run loads your set before it starts. |
| **Save warns the reload failed** | A server was unreachable, so the agent loaded no user tool for this set. Fix or disable that server and save again; your next run also retries. |
| **Chat says "Another user's agent run is using a different set of MCP Tool Plugins"** | Another user's run on a different set is live. Send again when it ends. |
| **Save refused: "stdio servers run inside the agent..."** | You are not an admin: use an HTTP server, or ask an admin to add the stdio one. |
| **Save refused: "auth.token_env_var ... is not accepted"** | Paste the token itself in the bearer field. |
| **Save asks for the token again, then your password** | You re-pointed a saved server (its URL, or a stdio server's command, arguments or working directory): type its secrets again or clear them, then confirm with your password. |

---

## Validation rules cheat sheet

zod (form / API route) and pydantic (agent) enforce identical rules — these will reject saves:

- `id` must match `^[a-zA-Z0-9_][a-zA-Z0-9_-]*$` and not collide with the 5 system server IDs.
- Tool names must not collide with built-in tool names (`query_graph`, `execute_nmap`, `kali_shell`, etc.) or with another tool name across your saved servers.
- HTTP transports require a non-empty `url`. stdio requires a non-empty `command`.
- All four tool fields (`name`, `purpose`, `when_to_use`, `args_format`, `description`) must be non-empty.
- `auth` (when present) must carry a literal `token`. `token_env_var` is refused (422 `token_env_var_refused`) on every server you add; only RedAmon's own system servers resolve one.
- `transport: stdio` is refused for a non-admin owner (403 `stdio_admin_only`).
- A changed `url` (or stdio `command`, `args`, `cwd`) with a masked secret is refused until it is typed again (400 `secret_reentry_required`); re-pointing a saved server then needs your password (403 `step_up_required`).

Cross-server uniqueness is enforced after individual schemas pass.

---

## Storage & security model

- **Where it lives**: `UserSettings.mcpServers` JSONB column in Postgres. Same trust boundary as your other API keys (`tavilyApiKey`, `shodanApiKey`).
- **Token at rest**: stored as plaintext in the DB — same trust boundary as your other API keys (Tavily / Shodan / SerpAPI). Headers and stdio env values are also stored as literal strings; no `${VAR}` substitution is performed.
- **Token in transit (within the stack)**: webapp → agent over the internal Docker network only. Never serialized into log lines.
- **Token at the boundary**: the agent forwards it as `Authorization: Bearer <token>` verbatim when calling the upstream MCP.
- **Display**: API responses always mask the token (`••••••••<last4>`). The mask never reaches the upstream MCP — the proxy substitutes it back from DB before forwarding.
- **Defense in depth**: the agent rejects bearer tokens containing non-ASCII chars (catches the masked placeholder ever leaking through, returns a clean error instead of crashing httpx).
- **stdio**: only an admin's stdio server ever runs, as root in the agent container, with a cleared environment (its own `env` plus `PATH`, `HOME`, `LANG`). Its command is trusted as the admin typed it.
- **Reloads**: only an admin can ask the agent to reload from the API (`POST /api/mcp/reload`), and the request body is never forwarded; a save reloads only its owner's own servers.

---

## See also

- **[AI Agent Guide](AI-Agent-Guide)** — chat interface, agent phases, where MCP tools surface in the timeline.
- **[Global Settings](Global-Settings)** — full Global Settings reference. The MCP Tool Plugins tab is one of seven; LLM Providers and API Keys live next door.
- **[Project Settings Reference](Project-Settings-Reference)** — every project parameter, including the Tool Matrix `agentToolPhaseMap` JSON column that user MCP tools surface in.
- **[Agent Skills](Agent-Skills)** — built-in workflows (CVE exploit, brute force, phishing) that use built-in tools. MCP tools complement skills — the LLM sees both in the same prompt.
- **[docs/readmes/README.MCP.md](https://github.com/samugit83/redamon/blob/master/docs/readmes/README.MCP.md)** — protocol-level architecture, schema, and runtime tool dispatch internals.

---

[← Back to Home](Home) | [→ Project Settings Reference](Project-Settings-Reference)
