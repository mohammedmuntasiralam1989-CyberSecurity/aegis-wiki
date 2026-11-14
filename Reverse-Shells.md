<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/reverse-shells](https://www.redamon.org/docs/reverse-shells)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Reverse Shells — Live Session Interaction

The **Reverse Shell** tab (formerly "Remote Shells") provides a unified view of every active session established by the AI agent — meterpreter shells, raw reverse/bind shells, background handlers, and netcat listeners. Sessions appear automatically within seconds of being opened, and each one can be interacted with directly from the browser.

> **Note:** This tab manages **remote sessions opened by the AI agent**. For direct interactive shell access to the Kali sandbox, use the **[RedAmon Terminal](Red-Zone#redamon-terminal)** tab instead.

---

## Overview

When the AI agent exploits a target and establishes a session (e.g., a meterpreter reverse shell), it automatically appears in the Reverse Shell tab. You can select any session to open an interactive terminal, send commands, and see the output in real time — without switching to a separate tool or terminal window.

<!-- Screenshot: remote-shells-overview.png — The full Reverse Shell tab showing the session list on the left and the interactive terminal on the right with command output -->
![Remote Shells Overview](images/remote-shells-overview.png)

---

## Session List

The left panel displays all active sessions grouped by type:

- **Metasploit sessions** — Meterpreter and raw shell sessions managed by the Metasploit Framework
- **Other sessions** — Non-Metasploit listeners (netcat, socat) registered by the agent
- **Background jobs** — Active Metasploit handlers waiting for incoming connections

Each session card shows the session ID, type (meterpreter/shell), connection details, and the chat session that created it. Action buttons allow you to **kill** a session or **upgrade** a raw shell to meterpreter.

### Who sees which session

The Kali sandbox runs one Metasploit console for every user, so the list is filtered per person:

- **Members** see the sessions and listeners opened by agent runs of **their own projects**, each naming its project. Nothing about anyone else's appears, not even a count.
- **Admins**, and members who kept **All shell sessions** at the update (see [Shared Tools and Legacy Access](Identity-and-Access-Management#shared-tools-and-legacy-access)), see every session, every background job and the sessions no chat opened (for example one opened by hand in the Kali terminal).
- Typing into or killing a session, or killing a job, outside your view answers *not found* before anything reaches the console. Each interaction and kill is recorded in the audit log with the session and project, never the command.

With the [permissions switch](Identity-and-Access-Management#permissions-rbac_permissions_enabled) on, the tab needs `agent:sessions` (in *Default member*, not in *Recon operator* or *Read-only analyst*): without it the panel, and the shells card on Insights, show *"You do not hold the permission this action needs"* instead of the list, and every session, job and listener beyond your own projects needs `platform:shell_sessions` (an admin profile that holds it, or an override). An admin acting as a member keeps the admin's view. When a session closes or Metasploit restarts, its link to the chat is dropped, so a reused session number never shows under the previous session's project.

---

## Interactive Terminal

Clicking a session opens an interactive terminal on the right panel. You can type commands directly and see the output — just like a local terminal, but running inside the Kali sandbox against the remote target.

The terminal supports:
- **Command history** — use arrow keys to navigate previous commands
- **Session-aware prompts** — shows `meterpreter >` for meterpreter sessions and `$` for raw shells
- **Agent busy detection** — if the AI agent is mid-exploit, the terminal shows a warning banner and queues your interaction

---

## Command Whisperer

Above the terminal command input sits the **Command Whisperer** — an AI-powered input where you describe what you want in plain English, and your **Command whisperer** model translates it into the correct command for the current shell type.

The model is yours, not the project's: it is chosen once for your account, runs on your own provider keys, and a small model is enough. The first time you send a request, you are asked to choose one. Under the input, **Model: X · Change** shows it and lets you switch; it is also in [Global Settings → LLM Providers → Models by feature](Global-Settings#models-by-feature).

For example:
- *"list all files containing passwords"* → `search -f *password*` (meterpreter) or `find / -name "*password*" 2>/dev/null` (shell)
- *"dump password hashes"* → `hashdump` (meterpreter) or `cat /etc/shadow` (shell)
- *"check network interfaces"* → `ifconfig` (meterpreter) or `ip addr` (shell)

The generated command auto-fills the terminal input for review — it does **not** auto-execute. You always have the chance to edit or discard the suggestion before pressing Enter.

---

## Concurrency with the AI Agent

The Reverse Shell tab and the AI agent share the same Metasploit console. When the agent is actively running a command (e.g., a long exploit or brute force attack), session interaction may be briefly delayed. The terminal will display an "Agent is executing" banner during these moments. Session listing always works regardless of agent activity, as it reads from a background cache.
