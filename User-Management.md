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

RedAmon has two user roles:

### Admin

Admins have full control over the platform:

- **Switch users (impersonation)** -- use the user dropdown in the header to act as any user, including users without a password. Switching to another **admin** asks for your own password. While you are simulating a user, RedAmon scopes you to **exactly that user's data**: their projects, graph, conversations, scans, reports and settings, and nothing else. Opening a URL for a project that belongs to a *different* user returns "not found" while you are simulating someone. Impersonation is enforced server-side (a short-lived signed cookie set when you switch), not just a client-side view, and it is cleared when you log out. Switch back to yourself (or pick your own name) to return to your own data. Each switch and its end is recorded in the audit log, naming the account you acted as.
- **Read, not change, another account's settings** -- while you act as a user who can sign in, their Global Settings, model providers, agent skills, MCP Tool Plugins and tradecraft are shown with every secret masked, and a save is refused (*"Only the account itself can change this"*). A passwordless managed account stays editable through act-as, since nobody else can configure it. You can still delete or narrow another account's MCP Server token.
- **Create users** -- from the **Users** page (`/settings/users`), create new accounts with a name, email, optional password, and role.
- **Set or change passwords** -- set or reset a member's password without knowing their current one. Resetting another **admin's** password asks for your own password. Any password change also revokes that account's [MCP Server](MCP-Server) tokens.
- **Delete users** -- remove any user except themselves; deleting another **admin** asks for your own password. Deleting a user deletes each of their projects exactly as a project delete does (see [Deleting a User](#deleting-a-user)).
- **Change roles** -- there is no role control on the Users page. An admin changes a role through the API: `PUT /api/users/<id>` with `{"role": "admin"}` or `{"role": "standard"}` (demoting another admin also needs `"stepUpPassword": "<your password>"`), or makes an admin from the host with `FORCE_PROMOTE=1 ./redamon.sh create-admin`. The last admin with a password cannot be demoted or deleted: promote another account first. With the identity switch on, [Root](#root) changes roles from the Users page instead (**Make admin** / **Make member** on the account's row, with Root's password).
- **Review legacy access** -- decide whether members keep the shared tools they had before the update (see [Shared Tools and Legacy Access](#shared-tools-and-legacy-access)).
- **Access the Users page** -- the "Users" link in the header navigation is visible only to admins.
- **Install and manage plugins** -- on the **[Plugins](Plugins)** page, install, update, enable, disable, roll back and uninstall plugins, read their logs and export their data. These actions are instance-wide (they affect every user), and RedAmon re-reads your role from the database on each one, so an admin who is demoted loses them immediately even though their login lasts up to seven days.
- **Use the shared tools** -- the Kali terminal, every user's shell sessions, the tunnel settings, the instance-wide emergency stop and every Nuclei template (see [Shared Tools and Legacy Access](#shared-tools-and-legacy-access)).

Everything an admin does to accounts is recorded in the audit log with the admin as the actor: creating, editing, promoting or demoting, deleting, and setting passwords (your own change and another account's reset are told apart).

### Standard

Standard users have limited permissions:

- **Log in** -- only if the admin has set a password for them.
- **Use the app** -- create projects, run scans, interact with the AI agent, and view reports within their own scope.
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

You will be prompted for the user's email and a new password (at least 12 characters). This works for any user, not just admins, never changes the account's role, and revokes the account's MCP Server tokens. The reset is recorded in the audit log.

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
- **Root-only.** Once confirmed, only Root creates admins, promotes members, and edits, disables, resets, signs out, acts as or deletes another admin, each with Root's password; other admins manage members. Root also owns the instance security policy (the password minimum, the session and link lifetimes, the public address used in links), changed through `PUT /api/admin/instance-settings` with Root's password; there is no form for it yet.
- **Transferring Root.** On **My account** (or its own row on the Users page) Root clicks **Transfer Root**, picks an admin and confirms with its password. That admin sees *"Root transfer offered to you"* with **Accept Root** (its own password) and **Decline**; Root can cancel the offer, which expires after 24 hours. Accepting signs both accounts out.
- **Lost Root.** Run `./redamon.sh set-root <email>` on the host. It makes that account an admin and the confirmed Root, enables it if it was disabled, signs it and the previous Root out, and revokes the new Root's MCP Server tokens. The account needs a password: set one first with `./redamon.sh reset-password` if needed.

### Account status

Each row of the Users page offers **Disable**, **Enable** and **Sign out everywhere**. Admins use them on members; on another admin only Root does.

- **Disable** keeps the account and its data but blocks it: it is signed out of every browser, its MCP Server tokens are revoked, its running agent chats are stopped and its open agent and terminal connections closed, its scheduled scans are skipped and its queued scans cancelled. Sign-in answers the same generic error as a wrong password. The last admin with a password cannot be disabled.
- **Enable** restores the account and its previous password.
- **Sign out everywhere** ends every session of the account, revokes its MCP Server tokens and closes its open connections. Everyone can do this for their own account on **My account**.

### Inviting people

The Users page offers **Invite user** (the default) and **Create with a temporary password**.

1. **Invite user**: enter the name and the email. RedAmon creates a member account, *Invited*, and shows the invite link **once**, with **Copy** and its expiry (7 days by default). Send it to the person yourself; Root can make the account an admin later.
2. The person opens the link, sees the password rules, chooses a password and is signed in. The link works once; the token leaves the address bar as soon as it is opened.
3. On an *Invited* row, **Resend** makes a new link (the old one stops working) and **Cancel invite** cancels it.

Links point at the instance's public address: Root's `publicBaseUrl`, else the server deploy's own address, else `http://localhost:3000`. In the last case the dialog warns that nobody else can open the link.

### Resetting credentials

**Reset credentials** on a row ends every session and MCP Server token of the account, cancels its open links and closes its open connections, then either **Sends a reset link** (valid 4 hours by default) or **Sets a temporary password**. The **Reason** is required once the person has signed in before: at their next sign-in they see who reset the credentials, when, and why, and that sign-in is recorded with its address and browser in their **My activity**. Resetting another admin asks for your own password.

### Passwords

Every new password follows the policy shown beside each password field: at least 12 characters (Root can raise the minimum), not a common password, not one character repeated, and not the account's own email. A password an admin sets for someone else (**Set Password**, **Reset credentials**, **Create with a temporary password**) is temporary by default (**Require a change at first sign-in**): after signing in with it, the person can only open **My account** until they choose their own. Root can also ask, at sign-in, for a new password from any account whose password is shorter than the minimum.

### Sessions

A member's sign-in lasts 7 days and an admin's or Root's 12 hours; an admin idle for 60 minutes is signed out. Acting as a user lasts at most 12 hours. Disabling an account, signing it out everywhere, changing its role or resetting its credentials ends its sessions at its next request (within a few seconds when several webapp copies run).

### My account

**My account**, in the user menu, holds your profile (your name, and your sign-in email, which takes your current password; the person is notified of an email change an admin makes), your password, **Sign out everywhere**, **Transfer Root** for Root, and **My activity**: the notices you received, credentials resets and the first sign-in after one, sign-in email changes, Root changes, and the admins who acted as you.

### The Users page with the switch on

A **Type** column shows *Root* (with *unconfirmed* while the host has not confirmed it), *Admin* or *Member*; **Status** adds *Must change password*; the actions offered on each row follow who you are (Root on everyone but itself, admins on members).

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

- **Passwords** need at least 12 characters when they are set or changed (on the Users page, by their owner, by `create-admin` / `reset-password`, or by the server deploy's `ADMIN_PASSWORD`). Existing shorter passwords keep working until they are changed.
- Acting as, resetting, demoting or deleting another admin asks for your own password, and the last admin with a password cannot be demoted or deleted.
- Other accounts' settings, model providers, skills and MCP servers are shown masked and are no longer changed by an admin, except for passwordless managed accounts.
- Changing where a stored secret is sent (an LLM provider's base URL, the GitHub Enterprise host, the chisel server URL, an MCP server's URL) asks you to type that secret again and to confirm with your password.
- Only admins add, test or load **stdio** MCP Tool Plugins; a member's saved stdio servers are kept but not run (see [MCP Tool Plugins](MCP-Tool-Plugins#who-can-run-what)).

`./redamon.sh update --preview` prints what the update would change for your accounts (who keeps which grant, the tunnel rows, members' stdio servers) without applying it; a plain `./redamon.sh update` prints the same report and, when something changes and it runs in a terminal, asks before it restarts anything.

---

## How Authentication Works

- **JWT tokens** -- login creates a signed JWT stored in an httpOnly cookie (not accessible to JavaScript). Sessions expire after 7 days (see [Sessions](#sessions) for the identity switch). The token names the account and its session version; its role, existence and session version are read from the database on every request, so a host reset (and, with the identity switch on, a disable, a sign-out everywhere, a role change or a credentials reset) ends every older session.
- **Password hashing** -- passwords are hashed with bcrypt (cost factor 12) before storage. The hash is never exposed through the API.
- **Service-to-service auth** -- the agent calls the webapp API with the shared `INTERNAL_API_KEY` header. Scan containers hold only `SCANNER_API_KEY`, which opens nothing alone: each scan also carries a job credential that reads only its own project and owner. Both keys are auto-generated during install (and by `./redamon.sh update` when missing).
- **Secrets** -- `AUTH_SECRET` (JWT signing key), `INTERNAL_API_KEY` and `SCANNER_API_KEY` are auto-generated into `.env` on first install. Do not share or commit this file.

---

## Next Steps

Once you have an account and are logged in, you are ready to **[create your first project](Creating-a-Project)**.
