<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/user-management](https://www.redamon.org/docs/user-management)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# User Management

RedAmon includes a built-in authentication system with two roles: **Admin** and **Standard**. Users log in with email and password, and the admin controls who can access the platform. With the identity switch on, one admin is the instance's **Root**, and accounts gain a status, invite links, credentials resets and shorter admin sessions (see [Identity Controls](#identity-controls-rbac_identity_enabled)).

---

## First-Time Setup: Creating the Admin

When you run `./redamon.sh install` (or `./redamon.sh up` / `./redamon.sh update` for the first time), the script automatically detects that no admin account exists and prompts you in the terminal:

```
[WARN] No admin user found. Let's create one.

  Admin name: Your Name
  Admin email: admin@example.com
  Admin password: ********
  Confirm password: ********
```

| Field | What it is |
|-------|------------|
| **Admin name** | Display name shown in the UI header and user list. Can be anything (e.g. `Admin`, your real name). |
| **Admin email** | The email you use to sign in at `http://localhost:3000/login`. Must be unique; letter case does not count (`Admin@example.com` and `admin@example.com` are the same account). |
| **Admin password** | At least 12 characters (at most 72 bytes). Stored as a bcrypt hash in the PostgreSQL database. |

After this step, open `http://localhost:3000` and you will see the login page. This first admin is the instance's [Root](#root).

---

## Logging In

Navigate to `http://localhost:3000`. If you are not logged in, you are redirected to the login page.

Enter the email and password you configured during setup and click **Sign In**. After a successful login, you land on the Red Zone (`/graph`) page. The welcome/disclaimer modal still appears on first login, as before.

Sessions last 7 days (with the identity switch on: 7 days for members, 12 hours for admins, who are also signed out after 60 minutes without activity). After expiry, you are redirected back to the login page. Your role and your account are checked on every request, not only at sign-in: an admin who is demoted loses admin powers at once, and a deleted account is signed out at its next request.

After 5 failed attempts within 15 minutes, sign-in for that email is locked for 15 minutes (`LOGIN_MAX_ATTEMPTS`, `LOGIN_LOCKOUT_SECONDS` in `.env`). A wrong password takes as long to refuse as an unknown email, so the page does not tell whether an account exists.

---

## Roles

RedAmon has two user roles. With the [permissions switch](#permissions-rbac_permissions_enabled) on, what each account may do is also narrowed (or, for a member, widened with an override) by its permissions; the lists below are the defaults.

### Admin

Admins have full control over the platform:

- **Switch users (impersonation)** -- use the user dropdown in the header to act as any user, including users without a password. Switching to another **admin** asks for your own password. While you are simulating a user, RedAmon scopes you to **exactly that user's data**: their projects, graph, conversations, scans, reports and settings, and nothing else. Opening a URL for a project that belongs to a *different* user returns "not found" while you are simulating someone. Impersonation is enforced server-side (a short-lived signed cookie set when you switch), not just a client-side view, and it is cleared when you log out. Switch back to yourself (or pick your own name) to return to your own data. Each switch and its end is recorded in the audit log, naming the account you acted as. With the permissions switch on, switching asks for a reason, a duration and your password, and some actions stay with the person (see [Acting as a user, with the switch on](#acting-as-a-user-with-the-switch-on)). With [sharing](#sharing-oversight-and-break-glass-rbac_sharing_enabled) on, the projects shared with that user are included, read-only, and an administrator holding oversight can read any project without switching.
- **Read, not change, another account's settings** -- while you act as a user who can sign in, their Global Settings, model providers, agent skills, MCP Tool Plugins and tradecraft are shown with every secret masked, and a save is refused (*"Only the account itself can change this"*). A passwordless managed account stays editable through act-as, since nobody else can configure it. You can still delete or narrow another account's MCP Server token.
- **Create users** -- from the **Users** page (`/settings/users`), create new accounts with a name, email, optional password, and role.
- **Set or change passwords** -- set or reset a member's password without knowing their current one. Resetting another **admin's** password asks for your own password. Any password change also revokes that account's [MCP Server](MCP-Server) tokens.
- **Delete users** -- remove any user except themselves; deleting another **admin** asks for your own password. Deleting a user deletes each of their projects exactly as a project delete does (see [Deleting a User](#deleting-a-user)).
- **Change roles** -- there is no role control on the Users page. An admin changes a role through the API: `PUT /api/users/<id>` with `{"role": "admin"}` or `{"role": "standard"}` (demoting another admin also needs `"stepUpPassword": "<your password>"`), or makes an admin from the host with `FORCE_PROMOTE=1 ./redamon.sh create-admin`. The last admin with a password cannot be demoted or deleted: promote another account first. With the identity switch on, [Root](#root) changes roles from the Users page instead (**Make admin** / **Make member** on the account's row, with Root's password).
- **Review legacy access** -- decide whether members keep the shared tools they had before the update (see [Shared Tools and Legacy Access](#shared-tools-and-legacy-access)).
- **Access the Users page** -- the "Users" link in the header navigation is visible only to admins (with the [permissions switch](#permissions-rbac_permissions_enabled) on, to whoever holds `users:read`).
- **Install and manage plugins** -- on the **[Plugins](Plugins)** page, install, update, enable, disable, roll back and uninstall plugins, read their logs and export their data. These actions are instance-wide (they affect every user), and RedAmon re-reads your role from the database on each one, so an admin who is demoted loses them immediately even though their login lasts up to seven days. With the [permissions switch](#permissions-rbac_permissions_enabled) on they belong to whoever holds `platform:plugins`.
- **Use the shared tools** -- the Kali terminal, every user's shell sessions, the tunnel settings, the instance-wide emergency stop and every Nuclei template (see [Shared Tools and Legacy Access](#shared-tools-and-legacy-access)).

Everything an admin does to accounts is recorded in the audit log with the admin as the actor: creating, editing, promoting or demoting, deleting, and setting passwords (your own change and another account's reset are told apart).

### Standard

Standard users have limited permissions:

- **Log in** -- only if the admin has set a password for them.
- **Use the app** -- create projects, run scans, interact with the AI agent, and view reports within their own scope. With [sharing](Sharing-Projects) on they also share their projects and read the ones shared with them.
- **Change their own password** -- via the user dropdown > "Change Password". Requires entering the current password; the new one needs at least 12 characters.
- **Use only their own share of the shared tools** -- a member's emergency stop stops only their own agent runs, they see the shell sessions of their own projects, and they replace and delete only their own Nuclei templates (selecting their own and the instance ones). The Kali terminal, every user's shell sessions and the tunnel settings need an admin or a legacy grant (see [Shared Tools and Legacy Access](#shared-tools-and-legacy-access)).
- **Use installed plugins** -- run a plugin's actions where it appears (for example the chat's gear menu), follow their own plugin jobs, and approve, reject or reset the skill versions a plugin proposes for their own scope. Installing or removing a plugin is for admins.
- **Cannot switch users** -- the user dropdown shows only their own name and a logout button.
- **Cannot access user management** -- the Users page is not visible or accessible.

### Passwordless Users (Backward Compatibility)

Users that existed before the auth system was added (or users created by an admin without setting a password) cannot log in directly. They are "managed" users that only an admin can switch to via the user dropdown, and their settings stay editable through that switch. This preserves full backward compatibility with existing databases.

---

## Managing Users (Admin)

Admins manage users from the **Users** page, accessible via the "Users" link in the header navigation or at `/settings/users`. The table shows each account's role, its **Status** (*Active*, *Invited*, *Disabled*) and its **Last login** (*Not recorded* when none was recorded since this version).

### Creating a User

1. Click **Create User**
2. Fill in the form:
   - **Name** (required) -- display name
   - **Email** (required) -- must be unique whatever its letter case, used for login
   - **Password** (optional) -- at least 12 characters; if left empty, the user is passwordless (admin-switchable only, cannot log in)
   - **Role** -- `standard` (default) or `admin`
3. Click **Create User**

### Setting or Changing a Password

1. In the user table, click **Set Password** next to any user
2. Enter the new password and confirm it
3. Click **Set Password**

This works for both users who already have a password (replaces it) and passwordless users (enables them to log in). The new password needs at least 12 characters, and setting it revokes that account's MCP Server tokens.

- On **another admin's** row the form also asks for **Your password**.
- On **your own** row it asks for your **Current Password**: this is how an admin changes their own password (the header dropdown offers Change Password to members only).

### Deleting a User

1. Click the **Delete** button next to a user
2. Confirm the deletion (for an admin, with your own password)

> **Warning:** Deleting a user permanently removes all their projects, reconnaissance data, graph nodes, AI agent conversations, settings, and reports. This cannot be undone.

Each of the user's projects goes through the same teardown as a project delete: its running scans, agent chats and triage runs are stopped, its engagement authorization records are archived, and the project with its files, workspace and graph nodes is removed. If an authorization record cannot be archived, the deletion stops there: the account is kept, the projects already deleted stay deleted, and the error names the project. The user's uploaded Nuclei templates pass to you.

You cannot delete your own account, and the last admin with a password cannot be deleted.

**A user who owns shared projects** (with `RBAC_SHARING_WRITE_ENABLED` on). Their projects that someone else can open would be deleted for those people too, so **Delete** opens a wizard instead of the plain confirmation. It lists the account's shared projects, its unshared ones (deleted with it) and the shares it holds on other people's projects (they end). For each shared project choose one:

- **Offer** it to one of its collaborators (your own password). The collaborator accepts the offer with their own password, as an ordinary [transfer](Sharing-Projects#transferring-a-project); until then you can withdraw it. The user being deleted leaves the project.
- **Transfer** it without asking (the confirmed Root only, with Root's password): it moves to the collaborator at once and is recorded as a forced transfer, also in the project's activity. Nothing may be running on the project.
- **Delete anyway**: it is deleted with the account, for everyone.

**Delete** stays disabled until every shared project is transferred or marked *delete anyway* (an open offer must be accepted or withdrawn first). The API refuses the same way: `DELETE /api/users/<id>` answers 409 `deletion_plan_unresolved` naming each project until then. When the account goes, its agent runs and connections on other people's projects end, its queued scans there are cancelled, and its conversations on other people's projects pass to each project's owner, read-only, naming it as a deleted account. With the switch off, deleting a user deletes every project as above.

---

## Changing Your Own Password

All users (admin and standard) can change their own password, giving the current one; the new one needs at least 12 characters.

**Members:**

1. Click your name/avatar in the top-right corner of the header
2. Select **Change Password** from the dropdown
3. Enter your current password, then the new password (twice)
4. Click **Change Password**

**Admins:** open the **Users** page and click **Set Password** on your own row; it asks for your **Current Password** and the new one.

Too many wrong current passwords lock the change for a while, as at sign-in.

---

## Resetting a Forgotten Password

If an admin forgets their password and cannot log in, reset it from the terminal:

```bash
./redamon.sh reset-password
```

You will be prompted for the user's email and a new password (12 characters to 72 bytes). This works for any user, not just admins, never changes the account's role, and revokes the account's MCP Server tokens. The reset is recorded in the audit log.

`./redamon.sh create-admin` creates a new admin. Run with an existing admin's email it resets that admin's password (revoking its MCP Server tokens) and changes nothing when the password is the same. Run with an existing **member's** email it refuses, so a typo cannot promote the wrong account: to promote that member on purpose, run `FORCE_PROMOTE=1 ./redamon.sh create-admin`.

Either reset also signs the account out of every browser, enables it again if it was disabled, and cancels its open invite and reset links. If the account you lost is [Root](#root), `./redamon.sh set-root <email>` moves Root to another admin.

---

## Identity Controls (`RBAC_IDENTITY_ENABLED`)

These controls are **off by default**; with them off, everything above holds as written. To turn them on, set `RBAC_IDENTITY_ENABLED=true` in `.env` (on a [server deploy](Deploying-to-a-Server), the app's `.env` on the server) and run `./redamon.sh up`. Setting it back to `false` returns to the behaviour above; nothing stored is lost, and an account disabled meanwhile stays disabled until an admin enables it.

### Root

One account per instance is **Root**.

- **Who.** On a new install, the first admin you create. On an install that already had admins, the update picks one automatically: the only admin with a password, or the oldest. An automatic choice is *unconfirmed* until the host confirms it; meanwhile every admin sees *"Root is &lt;email&gt;, chosen automatically on &lt;date&gt;. Root can transfer it once the host confirms it"*, or *"This instance has no Root"* when no admin has a password.
- **Confirming it.** `./redamon.sh update` confirms Root after the restart: the only admin at once; with several it lists them and asks (Enter confirms the proposal, a number picks another admin, `n` decides later). An update without a terminal, such as `./deploy.sh update`, confirms the admin that `ADMIN_EMAIL` names and otherwise leaves Root unconfirmed. `./redamon.sh set-root <email>` confirms or changes it at any time.
- **Protected.** No other account can demote, disable, delete, reset, sign out or act as Root, or list, change or delete Root's [MCP Server](MCP-Server) tokens. Each attempt is refused and recorded in the audit log.
- **Root-only.** Once confirmed, only Root creates admins, promotes members, and edits, disables, resets, signs out, acts as or deletes another admin, each with Root's password; other admins manage members. Root also owns the instance security policy (the password minimum, the session and link lifetimes, the public address used in links), changed through `PUT /api/admin/instance-settings` with Root's password; with the [admin console](Admin-Console#instance) on, its **Instance** page is the form (without it there is none).
- **Transferring Root.** On **My account** (or its own row on the Users page) Root clicks **Transfer Root**, picks an admin and confirms with its password. That admin sees *"Root transfer offered to you"* with **Accept Root** (its own password) and **Decline**; Root can cancel the offer, which expires after 24 hours. Accepting signs both accounts out.
- **Lost Root.** Run `./redamon.sh set-root <email>` on the host. It makes that account an admin and the confirmed Root, enables it if it was disabled, signs it and the previous Root out, and revokes the new Root's MCP Server tokens. The account needs a password: set one first with `./redamon.sh reset-password` if needed.

### Account status

Each row of the Users page offers **Disable**, **Enable** and **Sign out everywhere**. Admins use them on members; on another admin only Root does.

- **Disable** keeps the account and its data but blocks it: it is signed out of every browser, its MCP Server tokens are revoked, its running agent chats are stopped and its open agent and terminal connections closed, its scheduled scans are skipped and its queued scans cancelled. Sign-in answers the same generic error as a wrong password. The last admin with a password cannot be disabled.
- **Enable** restores the account and its previous password.
- **Sign out everywhere** ends every session of the account, revokes its MCP Server tokens and closes its open connections. Everyone can do this for their own account on **My account**.

### Inviting people

The Users page offers **Invite user** (the default) and **Create with a temporary password**. With the [admin console](Admin-Console#users) on, the Users page moves there and offers **Invite user** only: to give an account a temporary password, use **Reset credentials** on it.

1. **Invite user**: enter the name and the email. RedAmon creates a member account, *Invited*, and shows the invite link **once**, with **Copy** and its expiry (7 days by default). Send it to the person yourself; Root can make the account an admin later.
2. The person opens the link, sees the password rules, chooses a password and is signed in. The link works once; the token leaves the address bar as soon as it is opened.
3. On an *Invited* row, **Resend** makes a new link (the old one stops working) and **Cancel invite** cancels it.

Links point at the instance's public address: Root's `publicBaseUrl`, else the server deploy's own address, else `http://localhost:3000`. In the last case the dialog warns that nobody else can open the link.

### Resetting credentials

**Reset credentials** on a row ends every session and MCP Server token of the account, cancels its open links and closes its open connections, then either **Sends a reset link** (valid 4 hours by default) or **Sets a temporary password**. The **Reason** is required once the person has signed in before: at their next sign-in they see who reset the credentials, when, and why, and that sign-in is recorded with its address and browser in their **My activity**. Resetting another admin asks for your own password.

### Passwords

Every new password follows the policy shown beside each password field: at least 12 characters (Root can raise the minimum), not a common password, not one character repeated, and not the account's own email. A password an admin sets for someone else (**Set Password**, **Reset credentials**, **Create with a temporary password**) is temporary by default (**Require a change at first sign-in**): after signing in with it, the person can only open **My account** until they choose their own. Root can also ask, at sign-in, for a new password from any account whose password is shorter than the minimum.

### Sessions

A member's sign-in lasts 7 days and an admin's or Root's 12 hours; an admin idle for 60 minutes is signed out. Acting as a user lasts at most 12 hours. Disabling an account, signing it out everywhere, changing its role or resetting its credentials ends its sessions at its next request (within a few seconds when several webapp copies run). With the admin console on, each browser you sign in from is a session of its own that you can sign out alone ([Device sessions](Admin-Console#device-sessions)).

### My account

**My account**, in the user menu, holds your profile (your name, and your sign-in email, which takes your current password; the person is notified of an email change an admin makes), your password, **Sign out everywhere**, **Transfer Root** for Root, and **My activity**: the notices you received, credentials resets and the first sign-in after one, sign-in email changes, Root changes, and the admins who acted as you. With the admin console on it also lists your sessions, one per browser, with **Revoke**, and your **Quota**.

### The Users page with the switch on

A **Type** column shows *Root* (with *unconfirmed* while the host has not confirmed it), *Admin* or *Member*; **Status** adds *Must change password*; the actions offered on each row follow who you are (Root on everyone but itself, admins on members). With the [admin console](Admin-Console) on, the page is **Admin → Users**, with search, filters and a page per account.

---

## Permissions (`RBAC_PERMISSIONS_ENABLED`)

With this switch on, what an account may do is a list of **permissions** rather than its role alone: `recon:scan` starts a scan, `agent:chat` talks to the agent, `platform:plugins` installs plugins, `users:assign_permissions` changes someone's permissions, and so on (98 in all, grouped by area). It is **off by default** and needs the identity switch: set `RBAC_IDENTITY_ENABLED=true` and `RBAC_PERMISSIONS_ENABLED=true` in `.env` and run `./redamon.sh up`. With it off, every member holds *Default member* and every admin *Full admin* plus *Default member*, which is exactly what the sections above describe; the assignments you made stay stored and are ignored until you turn it on again.

After turning the switch on or off, restart the agent (`docker compose restart agent`) or have everyone reload the pages that hold an open agent chat: an open chat keeps the approval rights it connected with until it reconnects.

### Members: permission sets and overrides

A member holds the permissions of their **permission sets**, plus their overrides:

| Built-in set | What it holds |
|---|---|
| **Default member** | Everything a member can do today on their own projects (scans, the agent with its approvals, Kali commands, reports, settings), and nothing that reaches other users |
| **Red-team operator** | The same as Default member |
| **Recon operator** | Default member without the exploitation approvals, dangerous-tool confirmations, live shell sessions, Kali commands and traffic replay |
| **Automation** | What an MCP token or a script needs: projects, scans, reads and writes, Agent in the Loop; no chat, no approvals, no personal settings |
| **Read-only analyst** | Reading only: recon output, the graph and its queries, triage, remediations, reports and traffic, the Cypher assistant; no scan, no chat, no change |
| **No access** | Nothing: the account can sign in and see that it holds nothing |

A member never given a set holds the **instance default set** (*Default member* unless Root chose another); one whose every set was deleted holds *No access*. An **override** grants or denies one permission to one account, optionally until a date and with a reason; a deny always wins. A member can be given one of the shared tools (the Kali terminal, every user's shell sessions, the tunnel, and the other platform tools) only this way.

Built-in sets cannot be edited. An admin holding `roles:manage` creates custom member sets (copies of a built-in, or from scratch) with `POST /api/admin/permission-sets`, and Root picks the instance default set (`PUT /api/admin/permission-sets/<id>` with `"instanceDefault": true` and Root's password). With the [admin console](Admin-Console#permission-sets-and-admin-profiles) on, **Admin → Permission sets** is the form for the sets and **Admin → Instance** for the default; without it there is none.

### Admins: one admin profile

An admin holds one **admin profile** for administration, on top of the member side (their own sets, *Default member* when none):

| Built-in profile | What it holds |
|---|---|
| **Full admin** (an admin without a profile) | Every administration permission except Root's own |
| **User manager** | Reading, creating, editing, disabling and signing out accounts, resetting credentials, assigning member permissions |
| **Platform operator** | The platform tools: plugins, TrafficMind, tunnels, Nuclei templates, the agent's MCP servers, the emergency stop, every user's shell sessions, operations |
| **Security auditor** | Reading accounts, the audit log and every project |

Root holds everything. Only Root creates custom admin profiles (`POST /api/admin/admin-profiles`, or **Admin → Admin profiles** with the console on) and gives `admins:manage`, which lets an admin manage the admins whose profile is strictly inside their own, each time with their own password.

### Giving permissions

On the **Users** page, **Permissions** on a row opens the account's permission sets, its overrides (permission, grant or deny, optional expiry and reason) and, for an admin, its profile, with the **Effective permissions** below: each permission held or not, and why (a set, an override, the default). The button is there for members when you hold `users:assign_permissions`, and for admins when you hold `admins:manage`; never on your own account or on Root. **Invite user** and **Create User** offer the **Permission set** the new member starts with.

The rules, checked by the server whatever the page shows:

- You give only permissions you hold yourself; a set or an override with one you lack is refused, naming it.
- You never change your own permissions.
- Giving an exploitation approval, a dangerous-tool confirmation, live shell sessions, Kali commands or a platform tool asks for your own password.
- Removing a permission from an account signs it out everywhere and closes its open agent and terminal connections; adding one takes effect at its next request.
- Every change is in the audit log (`user.permissions_changed`, `permission_set.*`, `admin_profile.*`, `instance.default_member_set_changed`).

**My account** shows **My permissions** to everyone: your sets, your overrides with their expiry and reason, and every permission you hold with why.

### What a person without a permission sees

The Users link and page, the user switcher, the plugin management buttons, the TrafficMind settings, the Kali terminal tab, the shell sessions panel, the graph page's scan buttons (Start Recon Pipeline and GVM Scan, every start in Other Scans, the recon dialog's Overwrite choice), the Workflow view's partial-recon play and the AI Agent drawer follow your permissions: what you do not hold is hidden, or says *"You do not hold the permission this action needs"* with the permission's name and what it allows (ask an administrator for it). Everywhere else the server decides: a request you may not make is refused with `403` naming the permission, whatever the browser sends, and the error shown names it too. A project you cannot see still answers *not found*.

In the agent chat, an exploitation approval, a dangerous-tool confirmation and a [Fireteam](Fireteam-Parallel-Specialists) member confirmation need `agent:approve_phase`, `agent:approve_dangerous`, and `agent:fireteam` with `agent:approve_dangerous` (see [AI Agent Guide](AI-Agent-Guide#approval-workflows)). [MCP Server](MCP-Server) tokens never do more than their owner may: a scope whose permission the owner lacks cannot be ticked, and an existing token loses it at its next call.

### Acting as a user, with the switch on

Picking a user in the header's user menu opens **Act as another account**: the **Reason** (required when Root says so), **For how long** (60 minutes by default, at most Root's limit, 12 hours at most) and **Your password**, every time. Admins act as members only; only Root acts as another admin, and nobody as Root. Acting as someone needs `users:impersonate`.

- A banner on every page names the account, the reason, the time left and that their API keys are being used, with **Stop**. The choice is no longer remembered in the browser: a new tab or a reload shows the banner of the same session, and nothing restarts it silently.
- While acting, you hold a member permission only when both you and the account do; your administration permissions stay yours.
- Some things stay with the person even while you act as them: their password and credentials, their sign-in email, deleting their account, creating MCP tokens in their name, revealing their secrets, using their GitHub token, writing their agent or chat skills, adding MCP servers, and changing where an MCP server or an LLM provider sends their keys. Each attempt answers *"not available while acting as &lt;name&gt;"* and is recorded (`act_as.refused`).
- It ends when you press Stop, when the time runs out, when you sign out, when the account is disabled, deleted or made an admin, and when you lose `users:impersonate` or your sessions end. Ending it closes the agent chats you opened as them.
- The person is told (unless Root turned that off) and finds each session in **My activity**: who, why, for how long and how it ended.

### Legacy grants with the switch on

The first start with the switch on turns each [legacy grant](#legacy-grants) you **kept** into an override granting the same tool, *kept from 7.7.x*, for 90 days; a grant still undecided lapses then. The legacy access card then keeps or removes these overrides (keeping one asks for your password), and shows *Kept until &lt;date&gt;*. Afterwards, give a shared tool to a member with an override, as above.

---

## Sharing, Oversight and Break-glass (`RBAC_SHARING_ENABLED`)

With `RBAC_SHARING_ENABLED=true` (it needs the identity and permissions switches) and Root's **sharing policy** on (**Admin console**, **Instance**, **Sharing policy**, with Root's password; only a confirmed Root changes it; the console needs `RBAC_GOVERNANCE_ENABLED`, and without it Root sets the policy as [Turning sharing on](Sharing-Projects#turning-sharing-on) shows), owners can share their projects read-only. [Sharing Projects](Sharing-Projects) explains the share window, what a collaborator sees, revoking, leaving and expiry. With the switch or the policy off, every project is private as above.

- **Oversight.** An administrator holding `projects:oversee` reads any project at Read, without raw data and files and without anyone's agent conversations, from **All projects (oversight)** on the Projects page. *Full admin* holds it, and so does every administrator without a profile, which after the update is every existing administrator; *Security auditor* holds it too, *User manager* and *Platform operator* do not. So once sharing is on, every such administrator can open every project read-only. Each administrator's first read of a project each day (UTC) is recorded (`project.oversee`) and shown in the owner's project activity. Oversight never applies while an administrator acts as someone, and never reaches an MCP token. To keep an administrator out, give them a profile without it.
- **Break-glass.** Only the confirmed Root (`projects:administer`) can open a project with Raw data & files too, from its card in **All projects (oversight)**: a reason, at most 240 minutes and Root's password. The owner is told at their next sign-in (in **My activity** too) and the project's activity records it (`project.breakglass`, `project.breakglass.end` when Root closes it early). It ends by itself at the end of the time.
- **Who sees the shares.** The policy's **Administrators see every share** (on by default) lets an administrator with oversight list a project's shares and its sharing activity.
- **Acting as a collaborator.** An administrator acting as someone reaches the projects shared with that person read-only, never more; the owner's project activity shows *Opened the project* for it, once a day, naming both.
- **Read & Write sharing** (`RBAC_SHARING_WRITE_ENABLED`, and Root's **Highest level a share may have** at Read & Write) adds the write presets and toggles, the owner's consent to spend the project's credentials, private and shared agent conversations, ownership transfer and the deletion wizard above; [Sharing Projects](Sharing-Projects) covers them.
- **Accounts that can sign in.** While sharing is on, the Users page's create form needs a password, and the Projects page's quick **New User** form (which makes only passwordless accounts) becomes a link to the Users page: a project can be shared only with someone who signs in.

---

## Admin Console (`RBAC_GOVERNANCE_ENABLED`)

With `RBAC_GOVERNANCE_ENABLED=true` (it needs the identity and permissions switches) administrators get the **[Admin Console](Admin-Console)**: **Admin** in the header replaces **Users**, and each section opens for whoever holds its permission (the users directory and an account's page, the permission sets and admin profiles, every project and share, the operations view, the audit log with its export and Root's retention, the instance settings). The same switch turns on quotas, per-plugin allowlists, per-browser sessions and the LLM providers Root shares with chosen permission sets. With it off, everything on this page holds as written.

---

## Shared Tools and Legacy Access

Five tools act on the whole instance rather than on one project, so they are an admin's:

| Tool | A member without a grant |
|---|---|
| **Kali terminal** ([Red Zone](Red-Zone#redamon-terminal)) | Cannot open it: *"The Kali terminal is open to administrators and to accounts that kept it at the upgrade."* |
| **Every user's shell sessions** ([Reverse Shells](Reverse-Shells)) | Sees and drives only the sessions and listeners of their own projects |
| **Tunnel settings** ([Tunnel Providers](AI-Agent-Guide#tunnel-providers-reverse-shells-over-nat)) | Sees the tunnel's status only |
| **Instance-wide emergency stop** (PAUSE ALL) | Stops only their own agent runs |
| **Every Nuclei template** | Replaces and deletes only their own templates; selects their own and the instance ones |

With the [permissions switch](#permissions-rbac_permissions_enabled) on, each tool is a permission (`platform:kali_terminal`, `platform:shell_sessions`, `platform:tunnels`, `platform:emergency_stop`, `platform:nuclei_templates`): an admin holds it through its profile (*Full admin* holds all five, *Platform operator* all but the terminal, *User manager* none), and a member only through an override.

### Legacy grants

Updating to this version keeps what members already used. A member who existed before the update and has a password keeps the **Kali terminal** and **All shell sessions** as *legacy grants*; one who had configured a tunnel also keeps **Tunnel settings**. Nothing gives a grant later, and no grant opens the instance-wide stop or other members' templates. The Nuclei templates that were in the templates folder at the update became *instance templates*: every member may select them, and only an admin replaces or deletes one, or makes a member's template an instance one (**Make instance**).

Admins review the grants on the **Users** page, in the card *"N people kept access to shared tools from the previous version"*:

- **Keep** or **Remove** each grant of each person; **Keep all**; **Remove all (recommended for shared servers)**, since these tools let a member reach other users' files and shells; or **Decide later**.
- Removing the Kali terminal also closes that person's open terminals. A removed grant cannot be given back in this version.
- Every decision is recorded in the audit log. Until every grant is decided, admins see a banner *"N legacy grants from the previous version wait for your review"* under the header.

A one-time card, **What changed in this update**, lists these changes for admins (and the members whose stdio MCP servers no longer run) until you dismiss it. On a server where the only account that can sign in is one admin, there is nothing to review and neither card shows.

### The escape hatch

If the update took a tool away from people who need it before you can review, set `REDAMON_SHARED_TOOLS_COMPAT=true` in `.env` and run `./redamon.sh up`. Every account created **before** the update then gets all five tools back without a grant; accounts created later never do. While it is on, admins see a red *"Compatibility mode is on"* banner, and every use is logged and audited. Turn it off once nobody needs it.

### Other changes in the same update

- **Passwords** need at least 12 characters, and at most 72 bytes, when they are set or changed (on the Users page, by their owner, by `create-admin` / `reset-password`, or by the server deploy's `ADMIN_PASSWORD`). Existing shorter passwords keep working until they are changed.
- Acting as, resetting, demoting or deleting another admin asks for your own password, and the last admin with a password cannot be demoted or deleted.
- Other accounts' settings, model providers, skills and MCP servers are shown masked and are no longer changed by an admin, except for passwordless managed accounts.
- Changing where a stored secret is sent (an LLM provider's base URL, the GitHub Enterprise host, the chisel server URL, an MCP server's URL) asks you to type that secret again and to confirm with your password.
- Only admins add, test or load **stdio** MCP Tool Plugins; a member's saved stdio servers are kept but not run (see [MCP Tool Plugins](MCP-Tool-Plugins#who-can-run-what)).

`./redamon.sh update --preview` prints what the update would change for your accounts (who keeps which grant, the tunnel rows, members' stdio servers) without applying it; a plain `./redamon.sh update` prints the same report and, when something changes and it runs in a terminal, asks before it restarts anything.

---

## Downgrading

### Turn the switches off first

Turning a switch off is the roll-back of what it turned on, and it deletes nothing. Set the `RBAC_*_ENABLED` lines in `.env` back to `false` (all at once, or one at a time starting with the last one you turned on), run `./redamon.sh up`, and after the permissions switch also `docker compose restart agent`. Shares, consents, permission sets, overrides, admin profiles, Root, invites, device sessions, quotas, plugin allowlists and instance providers stay stored and are ignored, the expiry sweep and audit retention remove nothing of a switch that is off, and turned on again they count again, minus what expired meanwhile. With every switch off the accounts work by their type alone as described at the top of this page, every project is private to its owner again, an account disabled meanwhile stays disabled until an admin enables it, and a project on an instance LLM provider fails its agent runs (`instance_provider_unavailable`) until its owner picks another model.

### When you need 7.7.2 instead

Go back to 7.7.2, the release before Root and permission sets, only for what no switch turns off: the changes this release makes for everyone whatever the switches (the [shared tools](#shared-tools-and-legacy-access) becoming an admin's beyond what [the escape hatch](#the-escape-hatch) gives back, and the [other changes in the same update](#other-changes-in-the-same-update)), or a fault of the release that shows with every switch off. A downgrade is not a switch: it deletes data.

**What it deletes.** 7.7.2's first start runs `prisma db push --accept-data-loss` against its own schema, which drops the 16 tables and 28 columns added since, with their data (the upgrade test suite checks this on every scenario). Accounts, projects, the graph, scans, reports, conversations and the audit rows stay. Without the backup these are gone:

- **Sharing**: every share, the owners' consents, conversation shares and transfer offers. Shared projects and conversations are private again (a completed transfer stays done).
- **Permissions**: permission sets, overrides and admin profiles. Every member gets a member's full rights back and every admin a full admin's, whatever set or profile they had, *No access* included; an MCP token's project allowlist goes too, so the token reaches all its owner's projects again.
- **Shared tools**: the legacy grants and who owns each Nuclei template (the template files stay). Every member uses the five shared tools again.
- **Identity and governance**: Root, the instance settings (security policy, public address, sharing policy, quotas, audit retention), invite and reset links, device sessions, plugin allowlists and the instance LLM providers with their keys. A disabled or invited account still cannot sign in, but the password held for re-enabling it is lost.
- **Audit**: the rows lose the columns this release added: the account an admin acted as, the project, the permission used and the actor's email, and each act-as session's reason, length and how it ended.
- Two project settings from other work: the hostname policy of IP-mode projects and Naabu's run timeout.

7.7.2 also checks no session version or device session, so a session revoked since the upgrade is valid again until `AUTH_SECRET` changes, and it sends a model id it does not know, such as `instance/...`, to OpenAI with the project owner's key.

**The steps.** The commands are on [Deploying to a Server: Going back to 7.7.2 after the RBAC release](Deploying-to-a-Server#going-back-to-772-after-the-rbac-release), with the variant for a single-host deploy (where `./deploy.sh update` cannot downgrade, since it always moves the code forward):

1. Read the downgrade report, which changes nothing: `docker compose exec webapp node scripts/rbac-upgrade-preview.mjs --downgrade` lists every table and column it would drop with their rows, the accounts whose rights change, the accounts that cannot sign in, the revoked sessions and the projects on an instance model.
2. Back up the database (`pg_dump`) and keep a copy of `.env`. The backup is the only way back to the data above.
3. Turn every switch off, as above.
4. Reset the `instance/...` model ids to their defaults (`--downgrade-sql` prints the statements; pipe them into `psql`). Their owners pick a model again on 7.7.2.
5. When the report lists a revoked session or an account signed out everywhere, give `AUTH_SECRET` a new value: everyone signs in again.
6. Run the report again; it is the last point to stop. Then check out the 7.7.2 release commit and run `./redamon.sh install` with the flags you installed with. `./redamon.sh update` cannot do this step, because it pulls the newest release first.
7. On 7.7.2, review the members who now have the shared tools, and delete the disabled and invited accounts you do not want back.

**Every service goes back together.** `./redamon.sh install` on the 7.7.2 checkout rebuilds every image from it. A 7.7.2 webapp beside this release's agent leaves every approval in the agent chat refused (`decision_check_unavailable`: the agent asks the webapp about each answer, through a route 7.7.2 does not have), and this release's recon orchestrator logs `[rbac] sweep failed status=404`. With several webapp copies on one database, stop them all before the install: a copy of this release left running fails on the dropped tables, and one that restarts creates them again.

**Coming back.** Check out the release again and run `./redamon.sh install` (an `update` finds the checkout up to date). The first start creates the tables and columns empty and the boot backfills run again: Root is chosen again among the admins, unconfirmed (`./redamon.sh set-root <email>` confirms it), the instance settings are copied again from the accounts' rows, and the members who existed at the first upgrade get their legacy grants again, minus those an admin removed. Shares, sets, overrides and instance providers start empty, and a disabled or invited account comes back **active, still without a password**: set one with `./redamon.sh reset-password`, or disable it again. Then turn the switches on again in order. To get everything back instead, restore the backup before you upgrade; what changed on 7.7.2 is lost then.

For developers, [README.DEV, Downgrading to 7.7.2](https://github.com/samugit83/redamon/blob/master/docs/readmes/README.DEV.md#downgrading-to-772) names the lists of dropped tables and columns, the test that keeps them complete, and `bash tests/rbac_upgrade_live.sh downgrade`, which runs the whole path against 7.7.2.

---

## How Authentication Works

- **JWT tokens** -- login creates a signed JWT stored in an httpOnly cookie (not accessible to JavaScript). Sessions expire after 7 days (see [Sessions](#sessions) for the identity switch). The token names the account and its session version; its role, existence and session version are read from the database on every request, so a host reset (and, with the identity switch on, a disable, a sign-out everywhere, a role change or a credentials reset) ends every older session.
- **Password hashing** -- passwords are hashed with bcrypt (cost factor 12) before storage. The hash is never exposed through the API.
- **Service-to-service auth** -- the agent calls the webapp API with the shared `INTERNAL_API_KEY` header. Scan containers hold only `SCANNER_API_KEY`, which opens nothing alone: each scan also carries a job credential that reads only its own project and owner. Both keys are auto-generated during install (and by `./redamon.sh update` when missing).
- **Secrets** -- `AUTH_SECRET` (JWT signing key), `INTERNAL_API_KEY` and `SCANNER_API_KEY` are auto-generated into `.env` on first install. Do not share or commit this file.

---

## Next Steps

Once you have an account and are logged in, you are ready to **[create your first project](Creating-a-Project)**.
