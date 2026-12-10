<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/troubleshooting](https://www.redamon.org/docs/troubleshooting)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Troubleshooting

Common issues and their solutions when running RedAmon.

---

## Operating System Compatibility

RedAmon is fully Dockerized and runs on **any OS** that supports **Docker Engine 28.0.0 or newer** and Docker Compose v2+. Check the engine with `docker version --format '{{.Server.Version}}'`. Below are common issues and their fixes.

### Every OS

| Problem | Cause | Fix |
|---------|-------|-----|
| `RedAmon needs Docker Engine 28.0.0 or newer; this host runs <version>.` | The Docker Engine is older than 28.0.0. The plugin platform's isolated networks need a feature that older engines do not have, so `./redamon.sh install`, `update` and `up` stop before building anything | [Upgrade Docker Engine](https://docs.docker.com/engine/install/) (on macOS and Windows, update Docker Desktop), then run the command again. If `update` stopped after its pull, running `./redamon.sh update` again finishes it; until then `./redamon.sh up` warns that some images may be older than the code |
| `Could not read the Docker Engine version. Is the Docker daemon running?` | The Docker daemon is not running or not reachable | Start Docker (`sudo systemctl start docker`, or open Docker Desktop), then check with `docker version` |
| `The plugin platform cannot run on this host: <reason>.` | A check that runs before any RedAmon service is started or recreated failed. The reason names it: a weak or missing secret (`INTERNAL_API_KEY`, `PLUGIN_RUNNER_KEY`, `PLUGIN_CALL_TOKEN_SECRET`), an old Docker Engine, a plugin runner image that does not build, or Docker refusing the plugin networks, volume or containers | For a secret, delete its line from `.env` and run the command again: `./redamon.sh` generates a new value. For an old engine, upgrade Docker. For the runner image or the plugin networks, run the command the reason names. See [Plugins → Requirements and first start](Plugins#requirements-and-first-start) |

### Linux

| Problem | Cause | Fix |
|---------|-------|-----|
| Docker socket permission denied | User not in `docker` group | `sudo usermod -aG docker $USER` then log out and back in |
| `docker compose` not found | Old Docker version uses `docker-compose` (hyphen) | Install [Docker Compose V2 plugin](https://docs.docker.com/compose/install/) or use `docker-compose` |
| Port already in use (3000, 8010, etc.) | Another service occupies the port | Change ports in `.env` or stop the conflicting service |
| Containers killed (OOM) | Insufficient RAM | Increase swap or free memory — see the [sizing table](Deploying-to-a-Server#1-a-server) |
| Volume mount denied (SELinux) | Fedora / RHEL / CentOS enforce SELinux | Add `:z` suffix to volume mounts in `docker-compose.yml`, or run `sudo setsebool -P container_manage_cgroup on` |
| Firewall blocks container traffic | `firewalld` or `ufw` blocking Docker bridge | `sudo ufw allow in on docker0` or allow the Docker subnet in firewalld |
| DNS fails inside containers | `systemd-resolved` conflicts (Ubuntu 22.04+) | Add `{"dns": ["8.8.8.8", "8.8.4.4"]}` to `/etc/docker/daemon.json` and restart Docker |
| `/var/run/docker.sock` not found | Docker not running or rootless Docker uses a different path | `sudo systemctl start docker` or set `DOCKER_HOST` to the correct socket path |

### Windows

| Problem | Cause | Fix |
|---------|-------|-----|
| Docker socket unavailable | Windows uses named pipes, not Unix sockets | Use [Docker Desktop](https://www.docker.com/products/docker-desktop/) with **WSL2 backend** enabled |
| Line ending errors (`\r\n`) | Git auto-converts LF → CRLF on Windows | `git config --global core.autocrlf input` then re-clone the repo |
| Path too long errors | Windows 260-character path limit | `git config --global core.longpaths true` |
| Volume mount fails | Windows path format incompatible with Linux containers | Run from inside WSL2 filesystem (`~/redamon`), **not** from `/mnt/c/` |
| Extremely slow performance | Bind mounts across Windows ↔ WSL boundary | Store the project inside WSL2 home (`~/`), not on a Windows-mounted drive |
| Docker Desktop won't start | WSL2 or Hyper-V not enabled | Run `wsl --install` in PowerShell (admin), reboot, then install Docker Desktop |
| Socket permission error in WSL2 | Docker Desktop integration not enabled for your WSL distro | Docker Desktop → Settings → Resources → WSL Integration → enable your distro |

### macOS

| Problem | Cause | Fix |
|---------|-------|-----|
| Slow bind-mount performance | macOS filesystem sharing overhead | Upgrade to Docker Desktop 4.x+ and enable **VirtioFS** in Settings → General |
| Port 5000 conflict | macOS AirPlay Receiver uses port 5000 | Disable AirPlay Receiver in System Settings → General → AirDrop & Handoff, or remap the port in `.env` |
| `docker compose` not found | Docker CLI plugins not in PATH | Run `brew install docker-compose` or reinstall Docker Desktop |

---

## Container Issues

### Services won't start

Check the status of all containers:

```bash
docker compose ps
```

If a service is in "restarting" or "exited" state, check its logs:

```bash
docker compose logs <service-name>
```

Common services to check: `webapp`, `agent`, `recon-orchestrator`, `neo4j`, `postgres`

### No admin prompt at install / can't log in

The installer prompts you to create an admin account once the webapp is up. On a
heavy first boot (especially `--gvm`, or a small VM) the webapp can take a while
to start, so the automatic prompt may be skipped and you are left with no way to
log in.

Create the admin at any time once the stack is running:

```bash
./redamon.sh status        # confirm the webapp is up
./redamon.sh create-admin  # waits for the webapp, then prompts for name/email/password
```

`create-admin` is safe to re-run: a new email adds another admin, and an existing
admin's email resets that admin's password (and revokes its MCP Server tokens). An
existing **member's** email is refused (*"account exists as a member; set
FORCE_PROMOTE=1 to promote it"*): run `FORCE_PROMOTE=1 ./redamon.sh create-admin`
to promote that member on purpose. Use it (not `reset-password`) when no admin exists
yet: `reset-password` only updates a user that already exists and never promotes.
Both need a password of 12 characters to 72 bytes, and both sign the account out of
every browser and enable it again if it was disabled.

### Root's account is lost, or nobody can manage the admins

With `RBAC_IDENTITY_ENABLED` on, only a confirmed [Root](Identity-and-Access-Management#root) manages
other admins. If Root's account is lost, its password forgotten, or the banner says
*"This instance has no Root"*, or that Root was *chosen automatically* and nobody
confirmed it, fix it from the host:

```bash
docker compose exec webapp node scripts/check-root.mjs   # who is Root, confirmed or not, and the candidates
./redamon.sh set-root you@example.com                   # make that account the confirmed Root
```

`set-root` makes the account an admin and the confirmed Root, enables it if it was
disabled, signs it and the previous Root out and revokes the new Root's MCP Server
tokens. The account needs a password: set one first with `./redamon.sh reset-password`.
Confirming the current Root signs nobody out.

### "You must change your password" on every page

An admin set your password with **Require a change at first sign-in** (the default
with `RBAC_IDENTITY_ENABLED` on), or Root asks accounts with a short password for a
new one. Every page opens **My account** until you choose your own password; every
other API call answers 403 `must_change_password`.

### An RBAC switch set to `true` changes nothing

Signed in, open `http://localhost:3000/api/auth/me`: its `flags` show the switches the
web app has in force. When one you turned on still reads `false`, check in this order:

- **A second line for the same switch.** `./redamon.sh install`, `update` and `up` write
  `RBAC_IDENTITY_ENABLED=true` and `RBAC_PERMISSIONS_ENABLED=true` into `.env` when they are
  missing or blank, and with two lines for one switch the last one counts. Change the existing line instead of adding
  another (`grep -n '^RBAC_' .env` lists them).
- **Its requirement is off.** Each switch needs the one before it (identity, then
  permissions, then sharing, then write sharing; the IAM console needs permissions). One
  whose requirement is off reads off, and the web app logs a line saying so:
  `docker compose logs webapp | grep '\[rbac\]'`.
- **The container still has the old value.** `docker compose restart` does not read `.env`
  again; run `./redamon.sh up`. After flipping `RBAC_PERMISSIONS_ENABLED`, also run
  `docker compose restart agent`.

See [Identity & Access Management](Identity-and-Access-Management#identity-controls-rbac_identity_enabled) for what
each switch turns on.

### Out of memory

RedAmon with the full GVM stack requires significant resources. If containers are being killed:

1. Check Docker's memory allocation (Docker Desktop > Settings > Resources)
2. Increase to at least **8 GB RAM** (16 GB recommended for GVM)
3. Or run without GVM for a lighter footprint:
   ```bash
   ./redamon.sh install        # Production (first time)
   ./redamon.sh up             # Subsequent starts
   ```

**Build killed with `exit 137` / `Killed`.** If `install` or `update` dies while building images (usually during the `webapp` build), the host ran out of memory building multiple images at once. RedAmon already builds the RAM-heavy `webapp` image on its own and auto-caps build parallelism from the memory reported by `docker info`. On a tight machine you can force it lower:

```bash
REDAMON_BUILD_PARALLEL=1 ./redamon.sh update   # build one image at a time
```

Set `REDAMON_BUILD_PARALLEL=0` to disable the cap (unbounded). On macOS/Windows, raising Docker Desktop's memory (Settings > Resources) also helps; on Linux, adding swap does.

### KB build/refresh skips one feed ("sha256 does not match pinned")

RedAmon pins each knowledge-base feed to a fixed upstream commit and verifies it before ingesting. On a mismatch it skips **only that feed** and keeps the existing corpus intact, then continues. This usually means the upstream source changed and the pin has not been bumped yet; rerun once the pin is updated (`services/knowledge_base/curation/pins.py`). A wrong model pin can instead make `docker compose build agent` fail while fetching the pinned embedder/reranker revision. Likewise, an image build that fails on a `go install ...@<sha>` or a wordlist download is a **pinned build artifact** that moved - restore/bump the pin and rebuild.

### Internal service calls return 401 after enabling `INTERNAL_KEY_ALLOWLIST_ENFORCE`

By default the internal service key is accepted only on its known routes in **log-only** mode (nothing is blocked). If you set `INTERNAL_KEY_ALLOWLIST_ENFORCE=true` and a service starts failing with 401, an internal call hit a route outside the allowlist. Check the webapp logs for `[internal-key] BLOCKED off-allowlist` lines, then unset the variable (back to log-only) until that route is expected.

### Port conflicts

If a port is already in use on your host:

```bash
# Check what's using port 3000
lsof -i :3000
```

You can change ports in `.env`:
```env
WEBAPP_PORT=3001
NEO4J_HTTP_PORT=7475
POSTGRES_PORT=5433
```

---

### `./redamon.sh verify` reports a mismatch

`verify` compares the code, the built images and the running containers with the versions this release pins ([Pinned Versions](Pinned-Versions)).

- **A running service on another digest:** the container was created before the last update. `./redamon.sh up` recreates it from the pinned image.
- **A built image's packages differ from its lock:** the image was built from an older checkout. `./redamon.sh update` rebuilds what changed; to rebuild one image, `docker compose build <service>`.
- **Kali drift lines:** Kali Rolling keeps no old packages, so a Kali build installs that day's versions; the lines list what differs from the tested set. It is a report, not an error in the stack.

## GVM / OpenVAS Issues

### GVM takes forever on first start

The first GVM startup requires a **~30 minute feed synchronization** to download 170,000+ NVTs. This is normal and only happens once.

Monitor progress:
```bash
docker compose logs -f gvmd
```

### GVM scan button is disabled

The GVM scan button requires:
- Reconnaissance must have completed for the project (GVM needs IP/hostname data)
- The GVM stack must be running
- Stealth mode must be disabled (GVM generates active probes)

### GVM credentials

Default: `admin` / `admin` (auto-created on first start)

To change:
```bash
docker compose exec -u gvmd gvmd gvmd --user=admin --new-password='<new-password>'
```

---

## AI Agent Issues

### Agent not connecting

Check the WebSocket connection indicator in the AI Agent drawer:
- **Green WiFi icon** = connected
- **Red WiFi icon** = disconnected

If disconnected:
1. Check the agent container is running: `docker compose ps agent`
2. Check agent logs: `docker compose logs -f agent`
3. Try refreshing the page
4. Restart the agent: `docker compose restart agent`

### Agent not responding

If the agent seems stuck:
1. Click **Stop** to halt the current operation
2. Check agent logs for errors: `docker compose logs -f agent`, or the chat's own saved log in the graph page's **Logs** tab (group **Agent**), which keeps every step of that session
3. Click **Resume** to continue, or start a new conversation

### "An agent session is running", but none is

Activating a version, dispatching a queued full recon, and applying a preset or changing a target list over MCP all wait while an agent session is running on the project, because they would change or wipe the graph under it. RedAmon asks the agent which sessions it is really running, so a session left marked as running by an agent that restarted mid-run is cleared the next time one of these checks runs, and stops blocking.

If the message says *an agent session is marked running and the agent could not be reached to confirm it*, the agent container is down or not answering:
1. Check it: `docker compose ps agent`
2. Read its logs: `docker compose logs --tail=100 agent`
3. Start it again with `./redamon.sh up`, then retry.

### Model not available

If the model selector shows no models or specific providers are missing:
1. Check that API keys are set correctly in `.env`
2. Restart the agent container: `docker compose restart agent`
3. Check agent logs for API key errors: `docker compose logs agent | grep -i "error\|key\|auth"`

### A feature asks for a model, or says its model could not be used

Triage review, CodeFix, Multi mute, report narratives, RoE parsing, the recon preset generator, the command whisperer, the Tradecraft librarian and the skill names & descriptions writer each run on their own model, set once per account in [Global Settings → LLM Providers → Models by feature](Global-Settings#models-by-feature). A feature with none asks the first time you use it; the Tradecraft librarian asks when you add a Tradecraft resource or turn one on while Configure search → *Librarian use* is **Agent decides** (with **Search only** it needs no model).

- *Your model X could not be used*: the provider refused that model or key, or the provider was deleted. Choose another model in the picker that opens, or fix the provider. The provider's own error is in `docker compose logs agent`, with keys redacted.
- *The agent is older than the webapp: rebuild it*: the agent and webapp images come from different versions. Rebuild both (`./redamon.sh update`).
- *The agent failed while handling this request*: an error inside the agent, not a version mismatch. The traceback is in `docker compose logs agent`.
- *The model took too long, try again*: the model did not answer within the feature's time limit. Try again, or choose a faster model. For skill names & descriptions, every Generate request leaves one line in `docker compose logs agent | grep skill_metadata` with the model, the number of files, how many were written and how many failed, and the time taken; a request that ran out of time ends in `timeout`.
- *The project owner's model settings could not be loaded* (Triage review, CodeFix): the agent could not read the owner's settings or LLM providers from the webapp, so it did not start. Nothing was changed, and your model is still set: try again. If it keeps happening, `docker compose logs agent | grep "Failed to fetch user providers"` shows why.

### A Rules of Engagement upload fails or is refused

Nothing is written when an upload fails or a change is refused, so you can always try again. What each message means:

| Message | Cause and fix |
|---|---|
| *The file is larger than 9 MB* / *The PDF has N pages (max 200)* | The limits for a RoE document. Upload the part that holds the terms, or save a shorter PDF |
| *No text could be extracted from the document* | A scanned PDF has no text layer. Run it through OCR first |
| *The document could not be read* | A damaged, encrypted or unusually complex file. Save it again as PDF |
| *The model call failed. Try again in a moment.* | The provider refused the call for a reason other than the key or model, for example an exhausted balance or a rate limit. The provider's own error is in `docker compose logs agent \| grep roe_parse`, with keys redacted |
| *The model took too long, try again* | The model did not answer within 270 seconds. A long document on a slow model can do this; retry, or choose a faster model in [Models by feature](Global-Settings#models-by-feature) |
| *The agent was built from a different settings registry than this webapp* | The agent and webapp images come from different versions, so they disagree on what a document may set. Rebuild the agent: `docker compose build agent && docker compose up -d agent`, or `./redamon.sh update` |
| *The model proposed N setting changes from this document* | More than 60 changes is a failed parse, not a demanding document. Upload it again; if it keeps happening, try another model |
| *Cannot change the Rules of Engagement while …* (a scan of the project is running) | A running scan keeps the settings it started with. Stop it or wait for it; the review re-checks every ten seconds and enables the confirm button when it can |
| *The project changed while you were reviewing this RoE* | Something saved the project after the review was built. The review is rebuilt against the current project; check it and confirm again |
| *This change widens a third-party engagement* | Record an authorization for the new document with `attach_engagement_authorization` (`documentKind: roe_document`), then apply it again |

See [Rules of Engagement](Rules-of-Engagement#document-upload-and-parsing) for how uploading, replacing and removing work.

### The Kali sandbox cannot start, or stopped

Each person's Kali tools, terminal and MCP `kali_exec` commands run in their own [Kali sandbox](AI-Agent-Guide#your-kali-sandbox), started on first need. When it cannot be used, the chat drawer and the terminal show a window, and an MCP `kali_exec` job fails with the `errorCode` in brackets:

| Window | Why | What to do |
|---|---|---|
| *Not enough memory* (`ram`) | The instance's memory is in use by scans and other sandboxes; the window shows the governor's figures in GB | **Retry** once a scan or another sandbox has finished. See [Memory Management](Memory-Management#kali-sandboxes) |
| *Sandbox limit reached* (`hard`) | The operator's limit on running sandboxes (`KALI_SANDBOX_MAX_CONCURRENT`) is reached | **Retry** once another sandbox has stopped, or ask the operator to raise it |
| *Kali sandbox not available* (`sandbox_refused`) | You may not use the Kali sandbox on this project: your account holds none of the agent chat, MCP Kali commands and Kali terminal permissions, or the project is shared with you without **Use AI agent** or **Exploitation & shells** | Ask the project's owner for one of those toggles; retrying does not help |
| *Kali sandbox could not start* (`sandbox_error`) | The orchestrator could not start it (the Kali image is missing, the start failed, or it never became healthy) | **Retry** in a moment; if it keeps failing, an administrator reads `docker compose logs recon-orchestrator` |
| *Kali sandbox stopped* (`sandbox_stopped`) | It stopped while in use | **Retry** starts a new one; output printed before the stop is incomplete |

**The first command waits.** A sandbox takes a few seconds to start, and the first Metasploit command in a new one about 15-20 seconds more.

**Files in `/tmp`, installed packages, a session or a tunnel are gone.** The sandbox stopped: after 20 minutes without use (`KALI_SANDBOX_IDLE_MINUTES`), or 8 hours while it held a live session or tunnel; or it was stopped when you lost access to a project it mounts, at an emergency stop, or by an administrator. A new one starts empty, with your tunnel off. Keep files in the project workspace and turn the tunnel on again. The agent is told at its first Kali call in the new sandbox, and it gets the same reverse-shell port back within 24 hours of the stop (`KALI_SANDBOX_PORT_HOLD_HOURS`).

**No reverse-shell port: the port pool is full.** Every port of the operator's pool (`KALI_SANDBOX_PORT_POOL`) is in use by another sandbox or kept, for 24 hours after a stop, for the person who had it. Use your tunnel or a bind payload, or ask the operator for a larger pool or a shorter `KALI_SANDBOX_PORT_HOLD_HOURS`; the next start of your sandbox tries again.

**A handler did not start: the port is already in use.** All of your chats and projects share your sandbox's one reverse-shell port. The Metasploit output names the job that holds it (`jobs -k <id>` stops it, or reuse it) or the other process (a listener you started with `nc`, say). Your own sandbox's jobs are listed, and can be stopped, in the [Reverse Shell](Reverse-Shells#who-sees-which-session) tab.

**Tunnel status: Failed (chisel): remote port 4444 in use on the chisel server.** Another person's tunnel already uses your chisel server: each person needs their own chisel server.

**Triage ranks without CVE intelligence, or Tradecraft cannot render a page.** Both use the sandbox of the person who started them. An account that cannot have a Kali sandbox (one holding none of the agent chat, MCP Kali commands and Kali terminal permissions, such as one with only the triage permission) gets no refresh of the CVE intelligence cache, so CVEs it does not hold yet rank on their class priors, and no browser rendering in Tradecraft.

### A wordlist is missing or the agent cannot find one

The [wordlist catalog](Wordlist-Catalog) needs no setting; when a list seems missing, it is one of these:

| What you see | Cause and fix |
|---|---|
| The agent says the wordlist catalog has no index, or `wl tree` in the terminal says so | Your sandbox runs a Kali image from before the catalog. Run `./redamon.sh update`, which rebuilds the image; a running sandbox moves to it once its work ends, and the next one starts on it. |
| ffuf or hydra fails on a path that does not exist (hydra reports "0 valid passwords") | The agent typed a list from memory that the image does not ship: only lists up to 1 MiB, the starts, the recommended lists and the medium DirBuster list are in the image. Ask it to search the category (`wordlists`, or `wl search <category>` in the terminal) instead of guessing. |
| No `wordlists` calls at all in a phase | No tool that reads wordlists is on in that phase, or the Rules of Engagement forbid every one of them. Turn one on in the Tool Matrix (`kali_shell` is on in every phase by default). |
| Your own list is not offered | It must sit in a category folder of the project's `wordlists` folder (for example `/workspace/<projectId>/wordlists/web/dirs/`) with a name of letters, digits, `.`, `_` and `-`. The search says how many files it skipped and why. Lists of another project are never offered, by design. |
| Every list a search returns is small | Stealth mode keeps searches to lists of at most 5,000 lines. Ask the agent for a bigger list by name or size. |

---

## Tradecraft Issues

The library's own problems (a card that reads *Failed (&lt;code&gt;)*, a crawl that stops early, the librarian model)
are in [Tradecraft Library → Troubleshooting](Tradecraft-Library#troubleshooting) and
[Error codes](Tradecraft-Library#error-codes); what the agent does with it, in
[Tradecraft Lookup → Troubleshooting](Tradecraft-Lookup#troubleshooting). Operator cases:

| Problem | Cause | Fix |
|---|---|---|
| After an update, resources of the previous version never read *Ingested before 2.0*, and `docker compose logs agent \| grep tradecraft` shows only `[tradecraft] recovery skipped error=…` lines | The agent started before the webapp created the new tables, and stopped retrying after about 13 minutes | `docker compose restart agent`; then expect `[tradecraft] convert sweep code= users=N resources=M` |
| The update warns *The old Tradecraft page cache (volume redamon_tradecraft_cache) is still in use; it is removed at the next update.* | A container still used the old cache volume | Once no container uses it: `docker volume rm redamon_tradecraft_cache`, then `touch .tradecraft-cache-removed` |
| Every card reads *Saved, but the ingestion did not start (agent_unreachable)*, or *Failed (agent_unreachable)* | The webapp could not reach the agent | Check `docker compose ps agent` and `docker compose logs agent`, then **Refresh** |
| A collaborator's chat cannot read a private GitHub resource | Only the owner's own chats use a GitHub token | The owner makes the resource Stored |

---

## Reconnaissance Issues

### Recon scan hangs

If the reconnaissance scan appears stuck:
1. Check the recon orchestrator logs: `docker compose logs -f recon-orchestrator`
2. Check if the recon container is running: `docker compose ps`
3. Some phases (especially Nuclei and Katana) can take a long time on large targets

### No nodes appearing in graph

After running recon, if the graph is empty:
1. Verify the target domain is accessible
2. Check the recon JSON output exists: `ls recon/output/`
3. Verify "Update Graph Database" is enabled in project settings
4. Check Neo4j is running: `docker compose logs neo4j`

---

## Logs

Two kinds of logs, in two places:

- **Each project's logs** (every scan run, agent chat, triage run and CodeFix session) are saved in
  `logs/projects/<project>/` beside the checkout and listed in the graph page's **Logs** tab: see
  [Logs](Logs). Look there first for what a scan or a chat did.
- **The services' own console logs** (the orchestrator, the agent, the webapp, the databases) are
  Docker's: `docker compose logs <service>`. Each keeps at most three files of 10 MB, so older lines
  roll away; a recreate empties them.

| Problem | Cause | Fix |
|---|---|---|
| `logs/` is owned by root, and its files cannot be deleted without `sudo` | The stack was started with plain `docker compose up` before `logs/` existed, so Docker created it as root | Start with `./redamon.sh up`, which creates `logs/` as you first. The orchestrator also gives a root-owned `logs/` back to the checkout's owner when it starts. By hand: `sudo chown -R "$(id -u):$(id -g)" logs` |
| The orchestrator or agent logs once *could not give … to the logs folder's owner* | Docker Desktop's file sharing or rootless Docker refused the change of owner | Nothing to fix: the files still open from your account |
| On Fedora, RHEL or CentOS nothing is saved in `logs/` and the Logs tab says the logs are unavailable | SELinux refuses the unlabelled bind mount | Add `:z` to the two `./logs:/redamon-logs:rw` mounts in `docker-compose.yml` (recon-orchestrator and agent), then `./redamon.sh up` |
| No chat, triage or CodeFix log appears in `logs/` | The agent could not write to `logs/`, so it saves no log file at all (it still prints to its console) | Run `docker logs redamon-agent` and look for the ERROR line *The logs root /redamon-logs is missing or not writable*. Check that `logs/` exists, that the agent's `./logs:/redamon-logs:rw` mount in `docker-compose.yml` is as shipped (on Fedora, RHEL or CentOS see the row above), then run `./redamon.sh up`, which creates `logs/` |
| The Logs tab says *The log archive is not available on this server* | The orchestrator runs more than one worker (`WEB_CONCURRENCY`), so it saves no new scan log | Run one worker; `docker compose logs recon-orchestrator \| grep '\[logs\]'` says why |
| Every Logs tab request fails with `logs_unavailable` | The orchestrator was started without its `./logs` mount | Recreate it from the shipped `docker-compose.yml` (`./redamon.sh up`) |
| A scan set to Verbose or Debug saved no detail | The orchestrator could not tell the host path of `logs/` and ran it at Normal (it logs this at most once a minute) | Add `LOGS_PATH: <host path of logs/>` to the recon-orchestrator's `environment:` block in `docker-compose.yml` (the orchestrator has no `env_file`, so a value in `.env` alone never reaches it), then recreate it: `docker compose up -d --force-recreate recon-orchestrator` |
| On Docker Desktop for Mac, a chat's log is missing from the tab and its lines are in `logs/system/agent/agent.log` | Two chat session ids that differ only in letter case would share one folder on a case-insensitive disk, so the second one's log goes to the system log instead | Expected: one person's log never lands in another's folder |
| Logs disappear before their retention | The instance quota (`LOGS_QUOTA_GB`, 20 GB by default) deleted the oldest logs of the project using the most space | Raise `LOGS_QUOTA_GB` in `.env` (0 for no quota), or lower the projects' log levels |

The limits are set in `.env` (see `.env.example`): `LOGS_QUOTA_GB`, `LOGS_MAX_FILE_MB` (one saved
scan log, 256 MB), `LOGS_DETAIL_MAX_FILE_MB` and `LOGS_DETAIL_MAX_RUN_MB` (one Verbose/Debug detail
file and one run's detail folder, 32 and 512 MB).

---

## Database Issues

### PostgreSQL connection errors

```bash
docker compose logs postgres
```

If corrupt or needs reset:
```bash
docker compose down
docker volume rm redamon_postgres_data
docker compose up -d
```

> **Warning:** This deletes all users, projects, and settings.

### Neo4j connection errors

```bash
docker compose logs neo4j
```

Verify the password in `.env` matches what Neo4j expects. If Neo4j was initialized with a different password, you may need to reset the volume:

```bash
docker compose down
docker volume rm redamon_neo4j_data
docker compose up -d
```

> **Warning:** This deletes all graph data (recon results, exploit records, etc.).

---

## Python Service Changes Not Taking Effect

Python services (`agent`, `recon-orchestrator`) have source code volume-mounted but cache modules at import time. After modifying `.py` files:

```bash
docker compose restart agent              # AI agent
docker compose restart recon-orchestrator  # Recon orchestrator
```

The MCP tool servers (`mcp/servers/*.py`) need no restart: every Kali sandbox mounts them read-only, and a running one notices changed files within a minute and is replaced at its next use, once the work that holds it ends.

---

## Webapp Not Reflecting Changes

For the Next.js webapp in **production mode**, you need to rebuild:

```bash
docker compose build webapp
docker compose up -d webapp
```

For **development mode** (hot-reload), create the override file first:
```bash
cp docker-compose.dev.yml docker-compose.override.yml
docker compose up -d
```

---

## Full Reset

To completely reset RedAmon and start fresh:

```bash
# Remove containers + images, keep data
./redamon.sh clean

# Remove EVERYTHING including all data
./redamon.sh purge
```

Then reinstall:
```bash
./redamon.sh install            # Without GVM
./redamon.sh install --gvm      # With GVM
```

> **Warning:** `purge` destroys ALL data -- users, projects, graph data, scan results, and conversations.

---

## Getting Help

- **GitHub Issues:** [github.com/samugit83/redamon/issues](https://github.com/samugit83/redamon/issues) — report bugs or request features
- **Service logs:** `docker compose logs -f <service>` — always check logs first
- **Docker status:** `docker compose ps` — verify all containers are healthy
