<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/admin-console](https://www.redamon.org/docs/admin-console)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Admin Console

The admin console is where administrators run the instance from one place: the accounts, the permission sets and admin profiles, every project and share, what is running right now, the audit trail, and the instance-wide settings. It also brings quotas, per-plugin allowlists, per-browser sessions and LLM providers that the whole instance shares.

Each section opens only for whoever holds its permission, so a User manager sees the accounts and nothing else, a Platform operator the operations view and the platform tools, a Security auditor the audit log and every project. See [User Management](User-Management#permissions-rbac_permissions_enabled) for what permissions, sets and profiles are.

---

## Turning it on

The console is behind its own switch, **on by default**, and needs the identity and permissions switches. `./redamon.sh install`, `update` and `up` write the lines below into `.env` when they are missing or blank and keep any value you set; if you set one to `false`, change that line back rather than adding a new one:

```bash
RBAC_IDENTITY_ENABLED=true
RBAC_PERMISSIONS_ENABLED=true
RBAC_GOVERNANCE_ENABLED=true
```

After changing one, run `./redamon.sh up` (after turning the permissions switch on or off, also run `docker compose restart agent`).

With the switch off, everything is as before: there is no `/admin` page and the Users page stays under Global Settings; no quota is enforced; plugin allowlists are ignored; per-browser sessions are neither written nor checked; instance LLM providers are not offered; audit retention deletes nothing. What you configured stays stored and counts again when the switch is back on. One thing to know before turning it off: a project whose model is an instance LLM provider stops running its agent (*instance_provider_unavailable*) until its owner picks another model. It is never sent to another provider instead.

---

## Opening the console

Whoever holds at least one console permission sees **Admin** in the header, where **Users** used to be. `/admin` shows a card per section; the left navigation lists the sections and opens the ones you may use. A section you may not open says which permission it needs. **Settings → Users** now takes a user-directory reader to **Admin → Users** (other console users to `/admin`); members stay where they are, and **Change Password** in the user menu works as before.

| Section | Opens with | What it holds |
|---|---|---|
| **Users** | `users:read` | Accounts, invitations, status, permission sets and sign-ins |
| **Permission sets** | `roles:manage` | The sets members hold, their holders, the default for new members |
| **Admin profiles** | `admin_profiles:manage` (the confirmed Root only) | What each kind of administrator may do |
| **Projects** | `projects:oversee` | Every project, with its owner and its shares |
| **Shares** | `users:read`, with [sharing](Sharing-Projects) on and Root's **Administrators see every share** | Every share between accounts, with its level and expiry |
| **Operations** | `platform:operations` | Agent runs, scans, triage runs and shell sessions running or queued now |
| **Audit** | `audit:read` (export: `audit:export`) | Who did what and when, with filters, export and retention |
| **Instance** | `instance:settings`, `instance:quotas` or any `platform:` permission | Security and sharing policy, audit retention, quotas, LLM providers, tunnel, TrafficMind, Nuclei templates |

*Full admin* (every administrator without a profile) opens every section but Admin profiles, which is Root's. *User manager* opens Users (and Shares); *Platform operator* Operations and the platform panels of Instance; *Security auditor* Users, Projects and Audit.

---

## Users

**Admin → Users** lists every account: search by name or email, filter by **Status**, **Type** (Root, admin, member) and permission **Set** (the filter is kept in the address, so `?set=builtin:recon-operator` lists who holds *Recon operator*), and **Load more** at the bottom. Each row offers the actions you may take on that account and nothing else, decided by the server: **Edit**, **Permissions**, **Reset credentials**, **Sign out everywhere**, **Disable** / **Enable**, **Act as** and **Delete**. **Invite user** (with `users:create`) and **Transfer Root** (Root) sit above the list, and the legacy-grant review cards stay at the top until every grant is decided.

Opening an account shows its **Profile**, its **Permissions** (or why you cannot change them), its **Projects** (with sharing on, also its shares, unless Root hides shares from administrators), its **MCP tokens** with **Revoke** (recorded), its **Device sessions**, its **Quota**, and its **Recent activity**: the last 20 audit rows it wrote or that name it, if you hold `audit:read`.

The console has no form to create an account with a temporary password, nor to set a password directly. **Invite user** creates the account; **Reset credentials** with **Set a temporary password** gives an existing account one.

## Permission sets and admin profiles

**Permission sets** lists the built-in member sets (read-only; **Clone** makes an editable copy) and your custom ones (**Edit**, **Clone**, **Delete**), each with its permissions by area and how many people hold it. The editor offers only the permissions you hold yourself; a permission you lack is shown disabled with the reason. The holders count opens the list of holders (the first 100, and a link to Users filtered by that set). Deleting a set someone holds is refused and lists them; so is deleting a set a plugin allowlist or an instance LLM provider names. The set tagged **Default for new members** is chosen on the Instance page.

**Admin profiles** is the confirmed Root's alone: Root clones *Security auditor* or another built-in profile, edits and deletes profiles, each time with Root's password. A profile an administrator holds cannot be deleted.

## Projects and shares

**Projects** lists every project with its owner, its live share count and its last activity, with filters. With sharing on, **Open read-only** opens the project through oversight (recorded once a day and shown to the owner, see [Sharing Projects](Sharing-Projects#oversight-and-break-glass)). The confirmed Root also has **Break-glass** and **Delete**: after a confirmation and Root's password, the project is deleted exactly as its owner would delete it, and recorded as a forced deletion.

**Shares** lists every share with its project, owner, collaborator, level, raw data and expiry (an expired one is marked). The confirmed Root can **Revoke** one after a confirmation and Root's password: the share is removed, the person's open connections to the project are closed, and the revoke is recorded as forced. While Root's sharing policy has **Administrators see every share** off, the section is hidden from everyone, Root included.

While you act as someone, **Projects** offers no **Open read-only** or **Break-glass**; Root's **Delete** and **Revoke** are recorded with the account you act as.

## Operations

**Operations** shows what runs now, refreshed every 10 seconds: **Agent runs**, **Scans running**, **Queued scans**, **Triage runs** and **Shell sessions**, each with its project, its owner and the person who started it (and the administrator behind an act-as). **Stop** on an agent run ends it after a confirmation; it needs `platform:emergency_stop` too and is recorded. Scans and triage runs are stopped by their owners' own controls; shell sessions show no target or connection details. A source that cannot be reached (the agent, the orchestrator) is named in its section; the others still show.

## Audit

**Audit** reads three tables in tabs: **Audit log**, **Act-as** and **Fireteam settings**. Filter by actor (email or id, so a deleted account is still found by the email it had), the account an administrator acted as, target, target type, project, action (exact, or a prefix such as `project.share.*`), kind, and a date range; the filters stay in the address. Rows name each person with their email and account type. **Details** opens one row with its before and after, credentials withheld.

**Export CSV** and **Export JSON** (with `audit:export`) download what the filters select, at most 100,000 rows, written before the export started; each export is itself recorded (`audit.exported`), and when that record cannot be written nothing is exported. Reading the viewer is not recorded. No screen or route deletes an audit row: only retention does.

## Instance

**Instance** gathers the instance-wide settings in panels, each shown to whoever holds its permission:

| Panel | Who changes it |
|---|---|
| **Security policy** (password minimum, session and link lifetimes, act-as rules) and **Public address** | The confirmed Root, with Root's password |
| **Sharing policy** (with the sharing switch on) | The confirmed Root, with Root's password |
| **Audit retention** | The confirmed Root, with Root's password (below) |
| **Defaults for new members** | The confirmed Root |
| **Instance LLM providers** | The confirmed Root only (other administrators do not see it) |
| **Quotas** | `instance:quotas` (*Full admin*, Root) |
| **Tunnel** | `platform:tunnels` |
| **TrafficMind and egress policy** | `platform:traffic_capture` ([TrafficMind](TrafficMind)) |
| **Nuclei templates** | `platform:nuclei_templates` (list, **Make instance**, delete) |
| **Plugins** | `platform:plugins` (a link to the [Plugins](Plugins) page) |

Root's panels show their values to the other administrators read-only, with *"Only Root changes these settings."* On an instance whose Root the host has not confirmed yet, they say to confirm Root first (`./redamon.sh set-root`). With the console on, Global Settings' **Tunneling** section offers whoever may change the tunnel a link to this page instead of the fields; members keep the tunnel status.

### Quotas

Every quota is unlimited until set, so nothing is refused after turning the console on. The panel sets a value for everyone, per permission set, and per account:

| Quota | What it limits |
|---|---|
| **Projects owned** | Creating or importing a project (also over MCP `create_project`), counted on the owner |
| **Scans at once** | Scans running at the same time, counted on the person who starts them (the server's own per-user cap still applies) |
| **Agent runs at once** | Opening another agent chat while that many runs are in progress; reopening the chat of a running run is never refused |
| **MCP tokens** | Live MCP tokens an account holds |
| **Longest MCP token lifetime** | The token form then offers only the presets within it and no *No expiry*; an existing token cannot be extended past it |
| **Model calls a day (instance providers)** | Calls to instance LLM providers per person per day (UTC) |

An account's own value wins; otherwise the most permissive value among the sets it holds; otherwise the value for everyone. An empty value is unlimited, `0` refuses the first. Root is never limited. A refusal says *"Quota reached: your limit is …"* and is logged (`[rbac] quota_exceeded`). When RedAmon cannot read an account's quota or the agent's run count, it refuses rather than guess; the daily model-call budget is the exception (an unreadable budget lets the call through and logs `[rbac] llm_budget_unreadable`), and a stored quota setting that cannot be parsed counts as unlimited, logged. **My account** and the account's page in Users show a **Quota** table with the limits and the current use.

### Instance LLM providers

Root adds providers the whole instance shares (any chat provider type of [AI Model Providers](AI-Model-Providers), not Jev), each with Root's password, and assigns each to permission sets: member sets or admin profiles. Whoever holds an assigned set finds its models in every model picker as **Instance: &lt;name&gt;**, even without the right to add providers of their own, and Global Settings lists them under **Provided by your administrator**. Root uses every instance provider. Their keys are masked on every screen and never shown again; scan containers never receive them.

On a project shared with you, the owner's assignments decide. A project on an instance model never falls back to another provider: if the provider is deleted, no longer assigned, or the console is turned off, the run stops with *instance_provider_unavailable* until the owner picks another model. **Model calls a day (instance providers)** is the daily budget: the stricter of the limit of the person running the call and the project owner's refuses it with *llm_budget_exhausted*. With **Only accounts allowed to add their own providers keep them**, an account without the permission to add providers no longer has its own providers used.

### Audit retention

By default audit rows are kept forever. Root sets a number of days (from 90) or **Forever**, with Root's password. Every change waits 7 days before it applies (**Change waiting**, which Root can cancel), so a deletion is never immediate; the request, the cancel and the moment it comes into force are each recorded. The deletion runs every 5 minutes, only with the console on, and only on the audit log: act-as and Fireteam settings rows are kept. RedAmon keeps the rows it reads back itself whatever their age (the upgrade's markers, the legacy-grant decisions and their conversion, the permission changes of legacy-grant holders, the Root assignment, the *What changed in this update* dismissal). The Audit page says which retention is in force and which change waits.

---

## Device sessions

With the console on, every sign-in from a browser is a **session**: **My account → Sessions and tokens** lists yours, each with its browser, address, when it was last active and its state, and marks **This device**. **Revoke** on another one signs that browser out at its next click; it also closes every open agent and terminal connection of your account (the other browsers reconnect by themselves). Signing out ends the session of that browser. An administrator holding `users:revoke_sessions` revokes them from the account's page in Users (another administrator's ask for a password; Root's are refused). A session's address and browser are kept while it lives and for 30 days after. Sessions from before the switch keep working until they expire.

## Per-plugin allowlists

Whoever manages plugins can limit a plugin to chosen permission sets from its details: see [Plugins](Plugins#who-may-use-a-plugin).

## Forwarding the audit log

`AUDIT_FORWARD=stdout` in `.env` (then `./redamon.sh up`) prints every audit row once, as JSON after `[audit-forward]`, in the webapp's container log, so the log can be shipped to a store nobody holding the database can rewrite. It is independent of the console switch and off by default.

## What is recorded

Besides the actions of [User Management](User-Management) and [Sharing Projects](Sharing-Projects#what-is-recorded): `audit.exported`; `instance.audit_retention_requested`, `_cancelled` and `_activated`; `instance.settings_changed` naming the quota keys changed; `instance.llm_provider_created`, `_updated`, `_deleted` and `instance.llm_policy_changed` (never a key or an endpoint); `user.session_revoked`; `plugin.access_rules_changed`; `project.delete` and `project.share.revoke` marked forced for Root's actions; `agent.run_stop` for a run stopped from Operations.

---

## Next Steps

- **[User Management](User-Management)**: roles, Root, invites, permissions and acting as someone
- **[Sharing Projects](Sharing-Projects)**: read sharing, oversight and break-glass
- **[Plugins](Plugins)**: installing plugins and limiting who may use one
