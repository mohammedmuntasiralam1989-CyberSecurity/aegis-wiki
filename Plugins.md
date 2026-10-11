# Plugins

Plugins are optional features that an administrator installs into RedAmon from the signed
RedAmon plugin catalog, on demand, without a RedAmon update. The first one is **Skiller**, which
learns from a finished chat session and proposes a better version of the built-in skill the
agent used.

Plugins are not the same thing as [MCP Tool Plugins](MCP-Tool-Plugins), which connect MCP servers
to the agent from Global Settings. This page is about Plugins only.

The plugin platform is **off by default**. While it is off, there is no Plugins button, the
`/plugins` page does not exist, and RedAmon behaves exactly as without it.

- [What you need](#what-you-need)
- [Turning the platform on and off](#turning-the-platform-on-and-off)
- [Installing a plugin](#installing-a-plugin)
- [Disabling, enabling, updating](#disabling-enabling-updating)
- [Uninstalling](#uninstalling)
- [Skiller: improve a skill from a chat](#skiller-improve-a-skill-from-a-chat)
- [When something goes wrong](#when-something-goes-wrong)

## What you need

- **Docker Engine 28.0.0 or newer** on the host. Check with
  `docker version --format '{{.Server.Version}}'`. The plugin runner's networks use a Docker
  feature that older engines do not have.
- A RedAmon installed or updated with `./redamon.sh` (it builds the plugin runner image and
  writes the two plugin secrets into `.env`).
- For the official catalog, outbound HTTPS from the server to `raw.githubusercontent.com`,
  `github.com` and `release-assets.githubusercontent.com`. Without it, plugins can still be
  installed from files (below).
- For a plugin that calls a model, such as Skiller: an LLM provider in
  [Global Settings](Global-Settings#llm-providers).

## Turning the platform on and off

Whoever runs the server decides.

**On.** Set `PLUGINS_ENABLED=true` in `.env`, then run `./redamon.sh up`. This starts the plugin
runner (the container that runs plugin code, with no access to RedAmon's database, secrets or the
internet) and the small proxy in front of it, and recreates the webapp. A plain restart is not
enough: only `./redamon.sh up` loads the plugin settings.

If the host cannot run the platform, `./redamon.sh up` prints why and starts everything else
with plugins off, and `./redamon.sh status` repeats the reason. The usual causes: a Docker Engine
older than 28.0.0, an `INTERNAL_API_KEY` left as `changeme`, a missing plugin secret, a runner
image that does not build, or too little memory for the runner.

Once it is on, every signed-in user sees a **Plugins** button on the right of the top bar. Only
**admins** can install, update, enable, disable and uninstall plugins, because these put code on
the host. Other users see each plugin's state, read-only.

**Off.** Set `PLUGINS_ENABLED=false` and run `./redamon.sh up`. The Plugins button, plugin menu
items and the plugin runner disappear, and approved skill versions stop applying from the next
agent message (a run already going keeps the text it started with). Installed plugins, their data
and approved versions stay, and come back when you turn the platform on again.

**Before going back to an older RedAmon.** A RedAmon release from before the plugin platform
deletes the plugin tables, with every installed plugin, its data and approved skill versions, the
first time it starts. Export each plugin's data first (the plugin's **Details** → **Export data**).

## Installing a plugin

1. Open **Plugins** and find the plugin's card. The page shows whether the catalog is the
   official one.
2. Click **Install**. A consent prompt lists what the plugin may do, permission by permission.
   "Read chat sessions" means the plugin's code sees the target data of the sessions it is run
   on. Tick the box to allow it for every user of this RedAmon, then click **Install**.
3. The card shows **Ready** when the plugin runs, or **Failed** with the reason.

RedAmon installs the newest release of the plugin that works with its own version. The archive
is checked before anything is written: the catalog's signature, the archive's checksum, and
what the archive contains. A refused install changes nothing except the reason shown on the
card.

### Install from file

When the catalog cannot be reached (an offline host), or to try a plugin you are developing, an
admin can click **Install from file** and give three files: the plugin archive (`.tar.gz`), the
`catalog.json` that lists it, and its signature `catalog.json.sig`. The same checks apply as for
a download. A catalog signed with a key that is not RedAmon's own is accepted only when the
server operator added that key to `PLUGINS_EXTRA_TRUSTED_KEYS`, and the page then says it is a
custom catalog. The three files together may be up to 10 MiB; a larger plugin installs from the
catalog. An archive of a plugin that is already installed updates it: the dialog says so, marks
the permissions it adds and warns when its data moves to a new format.

## Disabling, enabling, updating

- **Disable** stops the plugin for everyone: its actions and screens disappear and the skill
  versions it produced stop applying from the next agent message. Its code and data stay, so
  **Enable** brings everything back. **Retry** on a failed plugin tries to start it again.
- **Update** appears when a newer release is available. If it asks for new permissions, the
  prompt marks them and you consent again. The old version keeps working while the update
  runs. If the update moves the plugin's data to a new format and the new release ships no way
  back, you will not be able to roll back afterwards; the prompt warns you.
- **Details** (admins) shows the last error, the versions on disk, the permissions granted, how
  much data the plugin stores, its log, an export of its data, and **Roll back** to the
  previous version when that is possible.

## Uninstalling

Click **Uninstall** and choose:

- **Keep its data** (the default): the code is removed; the plugin's data and the skill versions
  it produced stay unused, and come back if you install it again (RedAmon asks whether to
  restore those versions). To delete them later, click **Delete kept data** on the plugin's
  card: it asks for the same export download and typed id.
- **Delete all data for every user and project**: first download the export of the plugin's
  data, then type the plugin's id. This cannot be undone.

## Skiller: improve a skill from a chat

Skiller reads one finished chat session, works out what would have made the agent's built-in
skill (for example SQL injection) work better or faster, and proposes a new version of that
skill's playbook. It never adds anything specific to the session's target: a playbook runs
against every future target. Nothing changes until you approve the proposal.

1. **Install it** (admin): Plugins → Skiller → **Install**, and accept its three permissions
   (read chat sessions, call the model each user chooses, propose new text for built-in skills).
2. **Choose its model** (each user, once): [Global Settings → LLM Providers → Models by
   feature](Global-Settings#models-by-feature) → the **Skiller** tile. It starts as **Not set**;
   if you skip this, Skiller asks for a model the first time you run it. Its calls count against
   Skiller's own daily limit, not your other features'.
3. **Run it on a finished chat**: open the chat, then the gear menu at the top of the chat →
   **Improve skill from this session** (in the Skiller group, under Agent Skills). Skiller refuses
   while the agent is still working in that session: wait until it stops. The job window names
   the skill it chose and the version the agent runs now (v1 is the factory text), shows its
   progress, and opens the review window when the proposal is ready.
4. **Review and approve**: the review window shows the current text and the proposed text side
   by side, part by part, with risky lines flagged. **Approve v*N*** makes it your version of that
   skill for every project you own; **Reject** discards it. The agent follows it from the next
   message or resume; a run already going keeps the text it started with.
5. **Run it again** on another chat to propose the next version: approving v2 then v3, and so on.
6. **Versions**: gear menu → **Skill versions** (or **Versions** on the skill in a project's
   Agent Skills settings) lists the factory text and every version; you can view, delete old
   versions, or **Reset to factory**.

More on reviewing, versions and who can decide: [Agent Skills → Plugin skill
versions](Agent-Skills#plugin-skill-versions).

## When something goes wrong

- If the plugin runner is down, the page says that plugin actions are unavailable. Skill
  versions that were already approved keep applying.
- If the webapp stops in the middle of an install, update or uninstall, RedAmon finishes or
  undoes it on its own, usually within a quarter of an hour.
- If the catalog revokes the installed version, within about ten minutes the plugin stops, its
  approved skill versions stop applying, and its card shows the reason. Update it when the card
  offers a release that is not revoked, or uninstall it.
- If a plugin action fails, the message comes from the plugin. An admin finds the details in the
  plugin's log (**Details** on its card).
