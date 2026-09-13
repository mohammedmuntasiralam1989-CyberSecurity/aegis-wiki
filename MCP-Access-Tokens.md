<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/mcp-access-tokens](https://www.redamon.org/docs/mcp-access-tokens)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# MCP Access Tokens

**MCP Access Tokens** let an AI agent you control connect *into* RedAmon and drive recon on your behalf. Your own Claude Code session, an internal agent, a nightly script — anything that speaks the Model Context Protocol — can list your projects, kick off a full recon pipeline, read the attack-surface graph in natural language, and adjust recon tuning. It acts as **you**, inside **your own projects**, limited to the permissions you tick.

> **Two MCP tabs, opposite directions.** [MCP Tool Plugins](MCP-Tool-Plugins) is **outbound**: RedAmon's agent connecting *out* to tools you register. **MCP Access Tokens** is **inbound**: other agents connecting *in* to RedAmon. Same protocol, opposite roles.

> **Looking for the technical deep dive?** See [docs/readmes/README.MCP.SERVER.md](https://github.com/samugit83/redamon/blob/master/docs/readmes/README.MCP.SERVER.md) for the security model, the settings allowlist, the rate limits and the nginx wiring.

---

## Why you might want this

RedAmon's own agent is good at driving an engagement from inside the product. But plenty of work happens *outside* it: a nightly job that rescans a portfolio, a triage assistant that already has your ticketing context, a research agent you have taught your own methodology. Those agents have everything they need except the recon data — and no safe way to ask for it.

A token gives them a narrow, revocable way in. They ask "what did the last scan find on this domain" in plain English and get rows back. They start a scan when something changes. They never see another user's data, never touch your credentials, and never change what RedAmon is pointed at.

---

## The nine tools

| Tool | What the agent gets |
|---|---|
| `list_projects` | Your projects. The only way it discovers a project id — and it cannot see anyone else's. |
| `get_recon_status` | Whether a scan is running and its phase. |
| `get_recon_settings` | The tuning values it is allowed to change, so it can diff before writing. |
| `graph_summary` | A count per node type, plus whether the graph is settled right now. |
| `graph_schema` | What the graph *means* — node types, properties, relationships. Reads no data. |
| `query_graph` | "Which subdomains have an open admin panel?" Ask in English; it handles the schema. |
| `start_recon` | Start the full recon pipeline. |
| `stop_recon` | Stop a scan it started. |
| `update_recon_settings` | Change recon tuning (rate limits, threads, timeouts, which phases run). |

**Not exposed, deliberately:** the agent chat, Kali and exploitation tools, partial recon, creating or deleting projects, your API keys, the target and scope fields, Rules of Engagement, guardrails, the other scanners, and any *write* to the graph.

### Why `graph_summary` exists

If an agent asks "list malicious dependencies" and gets nothing back, two very different things could be true: the supply-chain scan ran and your project is clean, or it never ran at all. An agent that cannot tell them apart writes "no malicious dependencies found" — a **false negative in a security tool**.

`graph_summary` settles it. If the node type is missing entirely, that surface was never scanned. The tool descriptions teach the agent to check it before concluding anything is absent.

---

## Turning it on

The server is **off by default**. An operator has to switch it on:

```bash
# in .env
MCP_SERVER_ENABLED=true
```

then `docker compose up -d webapp`.

RedAmon refuses to enable it if `INTERNAL_API_KEY` is missing or still `changeme` — in that state the agent's own authentication is disabled, so the isolation this feature depends on would not actually be running. `./redamon.sh install` generates the secrets.

---

## Minting a token

**Global Settings → MCP Access Tokens → New token.**

1. **Name it** for the agent that will hold it (`CI nightly rescan`, `triage assistant`).
2. **Pick an expiry.** 30 / 60 / 90 days, 1 year, or never. Default 90 days.
3. **Tick permissions.** Only *read recon + graph* is on by default. Each write permission says what it allows.
4. **Confirm your password.**
5. **Copy the token.** It is shown once, with the ready-to-paste client config beside it. Afterwards you only ever see the first 8 characters.

### The permissions

| Permission | Lets the agent | Default |
|---|---|---|
| `recon:read` | List projects, read status and settings, query the graph | **on** |
| `recon:scan` | Start a scan (saving the current graph first), and stop one | off |
| `recon:overwrite` | Start a scan that **discards** the current graph instead of saving it | off |
| `recon:settings` | Change allowlisted recon tuning | off |
| `graph:cypher` | Send raw read-only Cypher instead of a question | off |

**`recon:overwrite` is split from `recon:scan` on purpose.** Discarding the current graph is the only thing on this surface you cannot undo. The graph is full of text scraped from live targets — page titles, headers, JS comments — and an agent reading that text can be talked into acting on it. Making destruction a separate, off-by-default permission means the containment is a code check, not a line in a prompt.

---

## Connecting your client

Paste the snippet the mint dialog gives you:

```json
{
  "mcpServers": {
    "redamon": {
      "url": "https://your-redamon-host/api/mcp-server",
      "headers": { "Authorization": "Bearer rdmn_mcp_..." }
    }
  }
}
```

For Claude Code:

```bash
claude mcp add --transport http redamon https://your-host/api/mcp-server \
  --header "Authorization: Bearer rdmn_mcp_..."
```

Support for a static bearer header on a remote MCP server varies between clients and changes between releases, so **test yours end to end** before you rely on it in a pipeline.

---

## Managing tokens

The list shows every token with its name, masked prefix, permissions, creation date, expiry and last use.

- **Revoke** kills a token immediately — the agent's next call fails, not its next reconnect.
- **Rename** is the only thing you can change. Permissions and expiry are fixed for a token's life; rotating means minting a new one and revoking the old.
- **Expired and revoked tokens stay listed**, flagged. "Why did my agent stop working" is the common question, and hiding the answer makes it harder. They are pruned after 90 days.
- **Changing your password revokes every token**, including when an administrator resets it for you. A reset that left live credentials behind would not really lock the account.

An administrator can list and revoke your tokens during an incident, but **cannot mint one on your account** — not even while viewing your settings. A token minted that way would outlive their session, need no further authentication, and be indistinguishable from your own calls.

---

## What a token can never do

This is the part worth reading twice.

**It cannot change what RedAmon is pointed at.** Not the target domain, not the IP list, not the subdomain seed list, not the domain batch, not the scope guardrail. Not the Rules of Engagement — the time windows, excluded hosts, forbidden tools. Not which container images get spawned. Not the other scanners' targets. Not the wordlists, templates, custom headers or out-of-band callbacks. Not `stealthMode` or any other intrusiveness toggle. Not one credential.

The reason is blunt: if a token could set `targetDomain` and switch off the guardrail, then "let my agent rescan my own projects" would quietly become "let my agent scan anyone, with the safety off". That is the boundary the whole product's legal posture rests on, so it is enforced by a positive allowlist of about 126 tuning fields rather than by a list of things we remembered to exclude. Anything not on that list is refused **by name** — never silently dropped, so your agent always knows a setting did not apply. A test asserts every one of the 700-plus project columns is explicitly classified, so a field added next month is unreachable until someone deliberately classifies it.

**It cannot reach another user's data.** A token is one user. A project id that is not yours returns "not found" — the same answer as a project id that does not exist, so the tool cannot be used to discover what exists. Beyond that, every row that comes back is re-checked against your tenant on the way out; anything that fails drops the entire response and raises an audit record.

**It cannot quietly spend your money.** Natural-language queries use your configured LLM provider, so each token gets its own daily budget and its own rate limits on top of the account-wide cap.

---

## What it deliberately refuses to do

- **Start a scan while you are working.** If you have the in-app agent open on that project, or a triage run going, `start_recon` refuses. A full scan rebuilds the graph from scratch and would pull it out from under you. The button in the UI allows this, because you can see both; an unattended agent cannot.
- **Change settings mid-scan.** Recon reads its settings once, when the scan container starts. A change made afterwards would do nothing, so the tool says so instead of reporting a success that is not one.
- **Answer "nothing found" when it means "could not ask".** If the orchestrator is unreachable, status comes back as *unknown*, never *not running*. If the graph cannot be read, that is an error, never an empty result.

---

## Audit

Every call is recorded: which tool, which project, which token, and what happened. **Failures too** — a revoked token being presented, a permission denied, a project id that was not yours. That is the only way a brute-force attempt or a leaked-then-revoked token becomes visible.

A scan started over MCP shows up in the Scan Timeline exactly like a manual one, attributed to you.

There is no audit-log viewer in the product yet; reading it is a SQL query against the `audit_log` table.

---

## Related pages

- [MCP Tool Plugins](MCP-Tool-Plugins) — the outbound direction
- [Attack Surface Graph](Attack-Surface-Graph) — what the graph tools query
- [Scan Timeline](Scan-Timeline) — versions, and what `new` vs `overwrite` means
