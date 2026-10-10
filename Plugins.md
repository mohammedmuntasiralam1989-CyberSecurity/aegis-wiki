# Plugins

> **Draft.** This page describes the plugin platform as built so far; it is completed with the
> rest of the plugin documentation before the platform is released.

Plugins are optional features that RedAmon installs from the RedAmon plugin catalog. They are
not the same thing as [MCP Tool Plugins](MCP-Tool-Plugins), which connect MCP servers to the
agent from Global Settings.

The plugin platform is **off by default**. While it is off, there is no Plugins button, the
`/plugins` page does not exist and RedAmon behaves exactly as without it.

## Turning the platform on

Whoever runs the server decides. Set `PLUGINS_ENABLED=true` in `.env`, then run
`./redamon.sh up`. This starts the plugin runner (the container that runs plugin code, with no
access to RedAmon's database, secrets or the internet) and recreates the webapp. If the host
cannot run it (for example a Docker Engine older than 28.0.0), `./redamon.sh up` says why and
starts RedAmon with plugins off.

Once it is on, every signed-in user sees a **Plugins** button on the right of the top bar.
Only **admins** can install, update, enable, disable and uninstall plugins, because these put
code on the host. Other users see each plugin's state, read-only.

## Installing a plugin

1. Open **Plugins** and find the plugin's card.
2. Click **Install**. A consent prompt lists what the plugin may do, permission by permission.
   "Read chat sessions" means the plugin's code sees the target data of the sessions it is run
   on. Tick the box to allow it for every user of this RedAmon, then click **Install**.
3. The card shows **Ready** when the plugin runs, or **Failed** with the reason.

RedAmon installs the newest release of the plugin that works with its own version. The archive
is checked before anything is written: the catalog's signature, the archive's checksum, and
what the archive contains. A refused install changes nothing except the reason shown on the
card.

### Install from file

When the catalog cannot be reached (an offline host, or before the catalog is published), an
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

## When something goes wrong

- If the plugin runner is down, the page says that plugin actions are unavailable. Skill
  versions that were already approved keep applying.
- If the webapp stops in the middle of an install, update or uninstall, RedAmon finishes or
  undoes it on its own, usually within a quarter of an hour.
- If the catalog revokes the installed version, the plugin stops and its card shows the reason;
  uninstall it, or update it when a fixed release is out.
