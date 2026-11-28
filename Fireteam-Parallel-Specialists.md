<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/fireteam-parallel-specialists](https://www.redamon.org/docs/fireteam-parallel-specialists)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Fireteam — Parallel Specialist Sub-Agents

<a href="https://www.redamon.org/how-the-agent-works"><img height="30" src="https://img.shields.io/badge/%E2%96%B6_Interactive_Walkthrough-Inside_RedAmon_Agent-A01025?style=for-the-badge&labelColor=000000" alt="Interactive walkthrough: Inside RedAmon Agent"/></a>

The **Fireteam** is RedAmon's mechanism for fanning out the AI Agent into N specialist sub-agents that investigate independent angles of the same target in parallel, then merge their findings back into a single consolidated chat surface. It turns what would normally be a sequential investigation ("first map the auth surface, then the route map, then the security headers") into a concurrent one — three specialists working at the same time on the same target, each with its own focused mission, each pausing for your approval on its own dangerous tools, all visible in one unified card on your screen.

This page explains how to enable Fireteam, what every project setting controls, and what you actually see in the chat when a fan-out is in flight.

> **Architecture deep dive.** This page is the **operator-facing guide** — what the buttons do, what the settings control, what the cards mean. For the architectural deep dive — the Scatter-Gather ReAct (SG-ReAct) pattern, the 5-node member subgraph, the per-member `asyncio.Event` confirmation registry, the wave-completion merge logic, and the impartial benchmark against other ai pentesting repos — read the **[RedAmon Agentic System — Technical Whitepaper](https://github.com/samugit83/redamon/blob/master/docs/readmes/README.AGENTIC_SYSTEM.md#fireteam---parallel-specialist-sub-agents)**.

---

## Table of Contents

1. [What Fireteam Is (and What It Is Not)](#what-fireteam-is-and-what-it-is-not)
2. [Project Settings — Every Parameter Explained](#project-settings--every-parameter-explained)
3. [Enabling and Configuring Fireteam](#enabling-and-configuring-fireteam)
4. [What You See in the Chat](#what-you-see-in-the-chat)
   - [The Fireteam Card](#the-fireteam-card)
   - [Per-Member Specialist Panels](#per-member-specialist-panels)
   - [Per-Member Tool Approvals](#per-member-tool-approvals)
   - [Live Status Badges](#live-status-badges)
5. [How a Fireteam Wave Actually Runs](#how-a-fireteam-wave-actually-runs)
6. [When the Agent Chooses to Deploy a Fireteam](#when-the-agent-chooses-to-deploy-a-fireteam)
7. [Fireteam vs. Wave Execution vs. Sequential](#fireteam-vs-wave-execution-vs-sequential)
8. [Safety Guarantees](#safety-guarantees)
9. [Stopping and Recovering a Wave](#stopping-and-recovering-a-wave)
10. [Troubleshooting](#troubleshooting)

---

## What Fireteam Is (and What It Is Not)

A **Fireteam** is a bounded, parallel deployment of N **specialist sub-agents** that all run inside the same backend process, in the same `asyncio` event loop, against the same target. Each specialist gets its own focused mission ("Investigate the authentication surface", "Map the application routes", "Audit the security headers") and runs its own miniature ReAct loop — think, choose a tool, observe, repeat — independently of the others. When all specialists finish, their findings are merged back into the parent agent's worldview and the parent decides what to do next.

What Fireteam is **not**:

- **Not a separate process or container.** All members live inside the same agent backend. There is no inter-process coordination cost.
- **Not unbounded.** Every wave has a hard cap on member count, an iteration budget per member, and a wall-clock timeout — a fireteam cannot run forever.
- **Not recursive.** A fireteam member cannot itself deploy another fireteam. The fan-out is exactly one level deep.
- **Not a way to bypass safety.** Every guardrail that applies to the root agent also applies to every member — same scope rails, same Rules of Engagement, same dangerous-tool confirmations (handled per-member, in parallel).
- **Not the same as Wave Runner.** Wave Runner is **one agent running multiple tools in parallel**. Fireteam is **multiple agents each running their own multi-step reasoning loops in parallel**. See [Fireteam vs. Wave Execution vs. Sequential](#fireteam-vs-wave-execution-vs-sequential) for the comparison.

---

## Project Settings — Every Parameter Explained

Fireteam is configured per-project in the **Project Settings → AI Agent Behaviour → Fireteam** section. Every parameter is documented below with its default value, the file it maps to in the agent code, and what the operator should expect when they change it.

<!-- Screenshot: fireteam-project-settings.png — The Project Settings page with the Fireteam section expanded, showing all 7 parameters: Enabled toggle, Max Concurrent slider, Max Members slider, Member Max Iterations input, Wave Timeout input (seconds), Confirmation Timeout input (seconds), Allowed Phases multi-select with checkboxes for Informational / Exploitation / Post-Exploitation -->
![Project Settings — Fireteam parameters](images/fireteam-project-settings.png)

| Parameter | Default | What it does | Operational consequence |
|---|---|---|---|
| **Fireteam Enabled** | `true` | Master on/off switch. When OFF, the `deploy_fireteam` action is stripped from the agent's vocabulary entirely — the agent literally never sees it as an option in the prompt. | Switch off when you want to force the agent to stay sequential (cost-sensitive engagements, debugging, or when you specifically want every step visible without parallel branches). |
| **Max Concurrent** | `5` | Maximum number of specialist members that can be **actively running at the same time** inside a wave. Implemented as an `asyncio.Semaphore` — if you deploy 8 members and Max Concurrent is 5, three will queue until a slot opens. | Lower this when your LLM provider has tight rate limits or when you want to keep the visual surface manageable. Higher values shorten wall-clock time on large waves. |
| **Max Members** | `5` | Hard cap on the number of members per wave. Even if the agent's plan emits more, the deploy node truncates to this number. | This is your safety ceiling. Raising it increases cost potential per wave linearly. Lower it to keep waves predictable. |
| **Member Max Iterations** | `20` | Per-member ReAct iteration budget. Each member can think → act up to this many times before being forced to complete with status `partial`. | Lower this for cheap/fast members; raise it when each specialist needs to do more reasoning before reporting back. The root agent's `Max Iterations` is independent. |
| **Wave Timeout (seconds)** | `1800` (30 min) | Wall-clock ceiling on the entire wave — applied to the `asyncio.gather` over all members. When it fires, every still-running member is cancelled with reject signals propagated to any pending confirmation, and the wave is marked `timeout`. | Tune to your engagement profile. A recon-only wave can be 600s; a wave that includes long Metasploit exploits may need 3600s or more. |
| **Confirmation Timeout (seconds)** | `600` (10 min) | How long a member waits for **your** approval on its dangerous-tool request before auto-rejecting. The member then either picks a different tool or completes with a rejection note. | Raise this when you may step away for long stretches; lower it when you want unattended waves to fail-fast rather than hold member slots open. |
| **Allowed Phases** | `[informational, exploitation, post_exploitation]` | The engagement phases in which the agent is allowed to deploy a fireteam at all. If the current phase is not in this list, the `deploy_fireteam` action is stripped from the prompt regardless of the Enabled toggle. | Restrict to `informational` only when you want parallelism for fast recon but strictly sequential operation during active exploitation. |

> **Where this maps in the code.** Every setting above corresponds to a `FIRETEAM_*` key in [`agentic/project_settings.py`](https://github.com/samugit83/redamon/blob/master/agentic/project_settings.py) and is consumed inside [`agentic/orchestrator_helpers/nodes/fireteam_deploy_node.py`](https://github.com/samugit83/redamon/blob/master/agentic/orchestrator_helpers/nodes/fireteam_deploy_node.py). See the whitepaper for the full mechanism.

---

## Enabling and Configuring Fireteam

1. Open your project in the **Red Zone**.
2. Click **Ops Config** in the top bar (or the gear icon beside the project selector).
3. Open the **AI Agent Behaviour** tab.
4. Scroll to the **Fireteam** section.
5. Toggle **Fireteam Enabled** ON.
6. Adjust the seven parameters to match your engagement profile (see the table above).
7. Save. The settings take effect on the **next agent message** — any in-flight session continues with its previous configuration.

> **Recommended starting point** for a typical web-app engagement: Enabled ON, Max Concurrent 3, Max Members 3, Member Iterations 15, Wave Timeout 900s, Confirmation Timeout 600s, Allowed Phases all three. This gives you 3-way parallelism on independent angles without overwhelming the chat surface.

---

## What You See in the Chat

When the agent decides that the current objective decomposes into independent investigation angles, it emits a `deploy_fireteam` decision and the chat surface shows a **Fireteam Card**. This is the primary visual element you will interact with during a wave.

<!-- Screenshot: fireteam-chat-card.png — The AI Agent chat showing an active Fireteam Card with the wave header "Fireteam — 3 specialists" and three side-by-side specialist panels: "Auth Hunter" (status: running, iteration 2/20, currently waiting on operator approval for execute_curl), "Surface Mapper" (status: running, iteration 3/20, tool execute_playwright complete), "Header & Policy Analyst" (status: completed, 4 findings reported). Each panel shows a specialist name, role description, current iteration, latest thought, list of tools executed (with their output cards nested), and an inline pending-approval card on Auth Hunter with Allow / Deny buttons. -->
![Fireteam card in chat — three specialist panels in flight](images/fireteam-chat-card.png)

### The Fireteam Card

The outer wrapper of the wave. Every member panel is nested inside it. The card shows:

- **Wave header** — "Fireteam — N specialists" with a status badge (Running, Success, Partial, Cancelled, Timeout).
- **Wave timeline** — a single horizontal bar showing how many members have completed vs. are still running.
- **Wave-level events** — the deploy event at the top, the merge / completion event at the bottom.

### Per-Member Specialist Panels

Each member is rendered as a **specialist panel** inside the wave card. All panels are visible simultaneously — they are not modals, not collapsed accordions, not tabs. You see all members' work in parallel because that is exactly how the work is happening.

A panel shows:

- **Specialist name and mission** — e.g. *"Auth Hunter — investigate authentication surfaces"*.
- **Status badge** — Running (blue), Success (green), Partial (yellow), Cancelled (grey), Timeout (red), Error (red).
- **Iteration counter** — e.g. *"sub-step 3/20"* showing how many ReAct iterations this member has used.
- **Latest thought** — the most recent reasoning text the member emitted.
- **Tool execution cards** — one per tool the member has run, with their outputs rendered inline (the same `ToolExecutionCard` style as outside a fireteam, just nested inside the panel).
- **Plan-wave subcards** — if a member emitted a `plan_tools` decision, the parallel tools inside that nested wave appear here.

### Per-Member Tool Approvals

This is the most distinctive part of the Fireteam UX. When a member wants to run a **dangerous tool** (anything in the dangerous-tools list — nmap, nuclei, metasploit, hydra, kali_shell, code execution, browser automation, etc.), the member **does not exit and surface a global modal**. Instead, the member parks inside its own panel on its own approval card, and you decide on each panel independently.

This means **N members can be awaiting approvals simultaneously**, and you can resolve them in any order. While Member A is paused waiting for your decision, Member B is still actively running its tools and Member C is already analysing its outputs. There is no global queue, no serialised approval dialog stack.

Each pending approval card shows:

- The tool name and its full arguments.
- The member's reasoning for why this tool is needed now.
- **Allow** and **Deny** buttons inline on the card.
- A countdown to the **Confirmation Timeout** — when it expires, the request auto-rejects.

When you click **Allow**, the member resumes inside the same panel, runs the tool, streams the output into a card on that same panel, and continues its loop. When you click **Deny**, the member receives a rejection message in its context, the agent reasons about it, and the member typically picks a different tool or completes.

### Live Status Badges

Each badge has a specific meaning:

| Badge | Meaning |
|---|---|
| **Running** | Actively reasoning or executing a tool |
| **Awaiting** | Paused on a dangerous-tool approval |
| **Success** | Completed normally with `action=complete` |
| **Partial** | Hit the iteration budget — findings preserved but task not fully done |
| **Cancelled** | You stopped the wave or the parent session |
| **Timeout** | The wave-level wall-clock timeout fired |
| **Error** | The member crashed (LLM error, tool executor crash) — other members continue |

---

## How a Fireteam Wave Actually Runs

Behind the scenes, every wave follows this lifecycle:

1. **The root agent decides to deploy.** During its normal ReAct loop, the root's think node sees an objective that decomposes into independent angles (auth surface, route map, header policy) and emits an `LLMDecision` with `action=deploy_fireteam` and a `fireteam_plan` listing N members with their individual missions.
2. **The deploy node fans out.** A dedicated `fireteam_deploy_node` builds one isolated state object per member (snapshotting the parent's target info, current phase, tenant ids, and the per-member skills + task) and creates one `asyncio.Task` per member running a stripped-down 5-node ReAct subgraph. Tasks are started under an `asyncio.Semaphore` capped at **Max Concurrent**.
3. **Members run in parallel.** Each member thinks, picks a tool, runs it, observes, thinks again — all interleaving naturally on the single event loop. There is no inter-member communication; members are independent by design.
4. **Dangerous tools park members.** When a member's think emits a dangerous tool, instead of exiting the member parks on its own `asyncio.Event` inside an in-process registry. The pending-approval card appears on its panel. The other members keep running.
5. **You resolve approvals in any order.** Each Allow / Deny click wakes only the targeted member's Event. The member resumes in-place — no new card spawns, no panel is recreated.
6. **Members complete.** Each member exits with a status (`success`, `partial`, `timeout`, `cancelled`, `error`) and reports back its accumulated findings, target-info delta, and final iteration count.
7. **The collect node merges.** Once all members have exited (or the wave timeout fires), the `fireteam_collect_node` merges every member's `target_info` delta into the parent's `target_info`, appends every member's findings to the parent's `chain_findings_memory` (each tagged with `source_agent` so the root knows which specialist produced what), and auto-completes any TODO items whose description matches a successful member's name.
8. **The root resumes.** Control returns to the root agent's think node, which sees an updated worldview and decides what to do next — typically writing a consolidated report or planning a follow-up step that builds on the merged findings.

### Which tools a member gets

Each member spec names its `tools`, by their exact names (`execute_ffuf`, `kali_shell`,
`execute_hydra`...). Those are the member's **primary** tools, shown with their full
descriptions; every other tool the phase allows is a **fallback** the member must justify before
calling. `query_graph` is always primary. A member whose tools include one that reads wordlists
(ffuf, hydra, arjun, nmap, nuclei, `kali_shell`, Metasploit...) also gets the read-only
`wordlists` tool among its primary tools, so a web-discovery or brute-force member picks its
lists from the [wordlist catalog](Wordlist-Catalog) instead of guessing a path.

---

## When the Agent Chooses to Deploy a Fireteam

The agent is trained (via prompt) to deploy a fireteam when **all of the following** hold:

- The current objective genuinely decomposes into **two or more independent investigation angles** (the angles do not depend on each other's outputs).
- Each angle requires **its own multi-step reasoning** rather than just a single tool call. (If the angles were just N parallel tool calls with shared analysis, the agent would emit `plan_tools` instead — see the comparison below.)
- Fireteam is **enabled** for the current project and the **current phase is allowed**.
- Deploying a fireteam would actually **save wall-clock time** vs. doing the angles sequentially.

Examples of objectives that typically trigger a fireteam:

- *"Parallelize deep recon across auth surface, route map, and security headers on www.example.com"* — three independent angles, each multi-step.
- *"Triage these 5 candidate CVEs in parallel"* — five independent angles, each requiring its own search → use → info → exploit reasoning.
- *"Investigate the API endpoints while also analysing the JS bundle"* — two independent angles, each needing iterative exploration.

Examples that do **not** trigger a fireteam:

- *"Scan ports on 10.0.0.5"* — one angle, single tool call (sequential `use_tool`).
- *"Run nmap and httpx and naabu against the same target"* — three parallel tool calls but they share an analysis (Wave Runner / `plan_tools`, not fireteam).

---

## Fireteam vs. Wave Execution vs. Sequential

The agent has **three execution modes** and chooses the right one based on the work shape:

| Mode | Action | Concurrency | Reasoning shape | When the agent uses it |
|---|---|---|---|---|
| **Sequential** | `use_tool` | None | One agent, one tool at a time | Single-step actions, dependent chains where each step's output feeds the next |
| **Wave Execution** | `plan_tools` | N tools in parallel | One agent, multiple tools, single combined analysis | Several independent tool calls that share an analysis (port scan + CVE lookup + service detection on the same target) |
| **Fireteam** | `deploy_fireteam` | N agents × M tools each | N agents, each with their own ReAct loop | Several independent investigation angles where each needs its own multi-step reasoning |

> Wave Execution is also documented in the whitepaper's [Wave Execution chapter](https://github.com/samugit83/redamon/blob/master/docs/readmes/README.AGENTIC_SYSTEM.md#wave-execution-parallel-tool-plans).

---

## Safety Guarantees

Every safety mechanism that applies to the root agent **also applies to every fireteam member**. Specifically:

- **Hard guardrail.** The deterministic domain blocklist (`.gov`, `.mil`, `.edu`, `.int`, intergovernmental orgs) runs once at session start on the parent and is inherited by every member — no member can scan a non-authorised target even if its prompt was somehow corrupted.
- **Soft guardrail.** The LLM-based scope check runs on the parent and propagates.
- **Phase gating.** Each member's phase is **snapshotted at deploy time** and is **immutable for that member's lifetime**. A member cannot escalate phases, period. If a member's reasoning concludes a phase change is needed, that decision is stripped to `complete` with a reason logged.
- **Rules of Engagement.** Enforced at the tool-executor level, which is shared. Members get RoE for free.
- **Tool confirmation.** Every dangerous tool from any member still requires your approval — the mechanism is the per-member panel-inline channel described above, but the safety contract is byte-identical to the single-agent path.
- **Agent in the Loop.** When the chat's model is [Agent in the Loop](Agent-in-the-Loop), each member's turn is a `fireteam_member` step your own Claude Code or Codex answers, and members still ask you for every dangerous tool, whatever the project's confirmation setting says. Members run in parallel, so several steps can be open at once; members wait at human speed, so keep the team small.
- **No recursive deployment.** A member cannot itself emit `deploy_fireteam` — that decision is stripped to `complete` and logged as a warning.

---

## Stopping and Recovering a Wave

- **Stop button (red square)** — cancels the parent agent's task. The deploy node catches the cancellation, wakes every pending approval Event with a reject signal so no member orphans on `event.wait()`, calls `task.cancel()` on every member, drains the gather, and the wave is marked `cancelled`. You see all member badges flip to Cancelled within a second.
- **Wave timeout** — if the wall-clock timeout fires before all members complete, the same cleanup path runs and the wave is marked `timeout`. Members that completed successfully before the timeout retain their findings.
- **Backend restart** — fireteam waves are not durable across backend crashes. The persistent checkpointer at the parent level resumes the parent agent, but any in-flight members are marked `cancelled` with reason `backend_restart`. The root agent then sees the wave as completed-with-cancelled-members and decides what to do next (typically asks you whether to retry or move on).

---

## Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| Agent never deploys a fireteam | Fireteam not enabled, or current phase not in Allowed Phases | Project Settings → AI Agent Behaviour → Fireteam → verify Enabled is ON and the current phase is checked |
| Wave hangs with members showing "Awaiting" forever | You walked away and missed approval prompts; the timeout has not yet fired | Click Allow/Deny on each pending member panel — or wait for Confirmation Timeout to auto-reject |
| Fewer members run than the agent's plan asked for | Plan exceeded Max Members and was truncated | Raise Max Members or accept that the agent will plan smaller waves |
| Member status `partial` on every wave | Member Max Iterations is too low for the work | Raise Member Iterations to give each specialist more reasoning budget |
| Wave status `timeout` consistently | Wave Timeout is too short for the engagement profile | Raise Wave Timeout, or raise Max Concurrent so more members run in parallel |
| Dangerous-tool approval prompts queue up sequentially | This is **not** how it works — every member parks independently and you can resolve in any order | Verify you are looking at the correct member panel; multiple Allow/Deny buttons can be active simultaneously |
| Member `error` status with no clear reason | LLM rate limit, transient tool crash, or Neo4j timeout | Check the agent backend logs (`docker compose logs agent`) for the error_message; other members continue regardless |

---

## Next Steps

- **[AI Agent Guide](AI-Agent-Guide)** — full operator guide for the agent, including the chat interface, phases, and approval workflows.
- **[Agent Workspace](Agent-Workspace)** — the per-project filesystem every fireteam member shares with the parent agent; `fs_diff vs_last_read` is how members detect each other's concurrent writes, and `job_spawn` lets each member detach long-running scans without blocking the wave.
- **[Rules of Engagement (RoE)](Rules-of-Engagement)** — the contract framework that every fireteam member inherits from the parent.
- **[Agent Skills](Agent-Skills)** — built-in and user attack skills that drive the per-member missions when a wave is deployed.
- **[Project Settings Reference](Project-Settings-Reference)** — full reference for every project parameter, including the `FIRETEAM_*` group.
- **[Anatomy of a Think Step](Anatomy-of-a-Think-Step)** — the prompt and decision JSON for a single think step; every fireteam member runs this same step, with a `deploy_fireteam` action and a `tools`-scoped toolbox.
- **[RedAmon Agentic System — Technical Whitepaper](https://github.com/samugit83/redamon/blob/master/docs/readmes/README.AGENTIC_SYSTEM.md#fireteam---parallel-specialist-sub-agents)** — the architectural deep dive: SG-ReAct pattern, 5-node member subgraph, per-member confirmation registry, wave-completion merge logic, comparison against other ai pentesting repos.
