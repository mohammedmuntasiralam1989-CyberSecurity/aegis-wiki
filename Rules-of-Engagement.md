<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/rules-of-engagement](https://www.redamon.org/docs/rules-of-engagement)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Rules of Engagement

A Rules of Engagement document is two unrelated things wearing one name, and RedAmon keeps them apart because conflating them is how a checkbox that disabled a project's rate ceiling ended up sitting next to the client's phone number, looking like the same kind of setting.

| | **Engagement limits** | **Engagement record** |
|---|---|---|
| What it is | A rate ceiling, hosts that must never be touched, a scanning window, the techniques the agent may not use | Who the client is, who to call, what the dates are, what the document said |
| Who enforces it | Code, at scan start, whatever any tool's own setting says | Nobody. A person writes it, a model reads it |
| Where it lives | **Target & Modules** and **Agent Behaviour** — ordinary settings, editable at any time | The **Engagement Record** tab, written when the project is created |
| Reachable over the API | Yes, through `update_recon_settings`, like every other setting | No, and deliberately — it carries a third party's personal data |

Upload a document (PDF, TXT, MD, or DOCX) when creating a project and an LLM turns what it SAYS into CONFIGURATION across both halves — and across the whole pipeline, not just a rate limit or two.

<!-- Screenshot: roe-settings-tab.png — The RoE tab in the project settings form showing document upload and parsed fields -->
![The Engagement Record tab: document upload, the engagement kind, the identity header and the client record](images/roe-settings-tab.png)

---

## Table of Contents

- [Engagement limits](#engagement-limits)
  - [Rate ceiling](#rate-ceiling)
  - [Never-touch hosts](#never-touch-hosts)
  - [Scanning time window](#scanning-time-window)
  - [What the agent may not do](#what-the-agent-may-not-do)
  - [When limits are active](#when-limits-are-active)
- [Engagement record](#engagement-record)
- [Document upload and parsing](#document-upload-and-parsing)
- [Enforcement layers](#enforcement-layers)
- [The engagement panel](#the-engagement-panel)
- [Field source standards](#field-source-standards)

---

## Engagement limits

Every limit below is an ordinary project setting: it has an input in the project form, it is writable through `update_recon_settings`, and it can be changed at any time in either direction.

That is a deliberate change from how this used to work, and the safety it replaces is not the one it appears to remove. There used to be a write-time rule that a ceiling could only fall and an exclusion list could only grow. It bought the *appearance* of a guarantee rather than the guarantee: five of the fields it covered — the entire time window — accepted a widening while reporting that they had been tightened, because there is no machine-checkable direction for "09:00–17:00 on weekdays".

**What actually holds is that every limit is enforced at scan start, whatever the setting says.** A ceiling of 3 still rewrites all 17 rate fields; an excluded host is still dropped in three separate places in the pipeline. Lowering a ceiling and raising one are now equally permitted and equally auditable, which is how every other setting on this surface already works. `preflight_scope_check` reports the **resolved** configuration, which is the check worth reading.

### Rate ceiling

| Parameter | Default | Description |
|---|---|---|
| `roeGlobalMaxRps` | 0 | Requests per second across every tool. **0 means NO ceiling**, not a slow one. |

Applied as `min(tool_rate, roeGlobalMaxRps)` to every rate field at scan start, including the ones whose own value means "unlimited" — those come *down* to the ceiling rather than being left alone.

### Never-touch hosts

| Parameter | Default | Description |
|---|---|---|
| `roeExcludedHosts` | [] | IPs or domains that must never be touched, even inside the target scope |
| `roeExcludedHostReasons` | [] | Why each one is excluded, parallel to the list above. Read by the report; it excludes nothing itself |

Filtered in three places: expanded IPs, discovered subdomains, and the target domain itself, which is refused outright if it appears here.

### Scanning time window

| Parameter | Default | Description |
|---|---|---|
| `roeTimeWindowEnabled` | false | Restrict scanning to agreed days and hours |
| `roeTimeWindowTimezone` | UTC | The IANA timezone the times are read in |
| `roeTimeWindowDays` | Mon–Fri | Days of the week, lower-case English names |
| `roeTimeWindowStartTime` | 09:00 | HH:MM |
| `roeTimeWindowEndTime` | 18:00 | HH:MM. An end before the start reads as a window crossing midnight |

The one limit that **refuses** a scan rather than slowing it: outside the window the orchestrator returns HTTP 403 and the scan does not start. A nightly job scheduled outside the window will not run.

### What the agent may not do

Six columns the agent checks in code before a tool executes, not merely describes to the model. They live in **Agent Behaviour**, beside the rest of the agent's configuration, because a field belongs next to the thing that enforces it.

![Engagement limits in the Agent Behaviour tab: forbidden tools as a closed list of the agent's real tool names, and the five technique categories](images/engagement-limits-agent-behaviour.png)

| Parameter | Default | Description |
|---|---|---|
| `roeForbiddenTools` | [] | Tool names the agent may not run, whatever their own enable flag says. A **closed list of the agent's 28 real tool names**, ticked rather than typed |
| `roeForbiddenCategories` | [] | Technique classes: `brute_force`, `dos`, `social_engineering`, `physical`, `exploitation` |
| `roeAllowDos` | false | Off refuses the DoS path and withholds the DoS skill from the agent's options |
| `roeAllowAccountLockout` | false | Off keeps credential attacks to one attempt per account |
| `roeAllowSocialEngineering` | false | Off withholds the social-engineering skills |
| `roeMaxSeverityPhase` | post_exploitation | How far a chain may be taken: `informational`, `exploitation`, `post_exploitation` |

> **Both lists are closed vocabularies, and that is a safety property rather than tidiness.** The gate matches these strings EXACTLY: a forbidden tool is compared against the name the agent dispatches, a forbidden category against the four keys the tool map expands. A value that is merely close is not partially enforced, it is not enforced at all - and it still renders as a rule in the form and still reaches the agent's prompt as advice, so the engagement looks constrained while the tool runs.
>
> This was live. A real project held `execute_sqlmap` as a forbidden tool, which is not a tool, next to categories reading "Denial of Service", "Brute Forcing" and "Password Spraying", none of which the gate knows. Somebody had forbidden denial-of-service and the agent was never blocked from anything. The tools field was a comma-separated text box whose own placeholder suggested `execute_sqlmap`.
>
> Both are now ticked from the registry's own list, the API refuses anything outside it, and the RoE parse prompt is generated from the same list so a document saying "do not use Hydra" produces `execute_hydra` rather than `hydra`. What each category token covers:
>
> | Token | Covers |
> |---|---|
> | `brute_force` | any credential guessing: brute forcing, password spraying, credential stuffing |
> | `dos` | availability: denial of service, resource exhaustion, volumetric or high-volume testing |
> | `social_engineering` | anything aimed at a person: phishing, vishing, smishing, pretexting |
> | `physical` | premises, hardware, tailgating |
> | `exploitation` | taking a confirmed finding further than proving it |

### When limits are active

There is no master switch, and that is the point. There used to be one — `roeEnabled` — and it was a bypass shipped as a checkbox: one write of `false` and the ceiling, the exclusions and the window all stopped applying at once, while every other field still displayed its configured value. Nothing about the project looked different.

**Limits apply when there is a limit to apply:**

> a non-zero rate ceiling, **or** a non-empty exclusion list, **or** a scanning window.

That is derived, in one place, and every service reads it from there. The project form and the engagement panel both say which of the three is making them live ("Limits are ACTIVE because a rate ceiling is set"). The column still exists in the database so older rows and older export bundles load, and nothing writes it; exports leave it out and imports ignore it.

If your project predates this change, `preflight_scope_check` reports `engagementLimits.limitsNewlyDerived: true` when the derived answer differs from what was stored. Every such flip is toward *more* restrictive, so no scan becomes more aggressive — but a flip caused by a time window **stops** a scheduled scan rather than slowing it, and `tooling/scripts/engagement_derivation_migrate.py` lists those separately.

---

## Engagement record

The contract. A person writes it, a model reads it as prompt context, and nothing in the pipeline enforces it — which is exactly why the API surface never touches it and why it is fixed when the project is created.

| Group | Fields |
|---|---|
| Client & engagement | Client name, contact name, email, phone, emergency contact, start and end dates, engagement type |
| Recorded permissions | Allow physical access, allow data exfiltration, allow production testing — recorded and injected into the agent's prompt; no code refuses anything on them |
| Data handling | Sensitive data policy (`no_access`, `prove_access_only`, `limited_collection`, `full_access`), retention days, encryption requirement |
| Communication | Status update frequency, critical-finding notification, incident procedure |
| Compliance | Frameworks (PCI-DSS, HIPAA, SOC2, GDPR, ISO27001), third-party providers |
| Document | The uploaded file, its name and type, and the extracted text |
| Notes | Anything the structured fields do not capture |

None of these is writable through `update_recon_settings`, `create_project` or any other tool. The refusal names the field and says why.

---

## Document upload and parsing

In the **Engagement Record** tab of the project creation form, upload a `.pdf`, `.txt`, `.md` or `.docx`. What comes back is a **proposal**, not a write.

The parse runs on your **RoE parsing** model, chosen once for your account in [Global Settings → LLM Providers → Models by feature](Global-Settings#models-by-feature) and run on your own keys. The first upload asks you to choose one; **Model: X · Change** next to **Upload & Parse Document** shows it. Pick a strong model with a long context: the parse reads up to the first 50,000 characters of the document.

1. The text is extracted and sent to the agent, which parses it against a catalogue of every setting a policy could plausibly decide — generated from the settings registry, so it is never out of date with what the platform actually accepts.
2. Every returned value is re-validated against the **same bounds and validators an API write goes through**. A document is a third party's text and an LLM reading it is not a sanitiser.
3. You see a **diff**: what each setting is now, what the document would make it, and which section it lands in. Values the validators refused are shown rather than dropped — silently discarding one is how somebody believes a document applied when part of it did not.
4. Nothing changes until you apply the diff, and nothing is saved until you save the project.

**A parse that proposes too much is refused outright.** A Rules of Engagement document constrains an engagement; it does not reconfigure a pipeline. Across sixty real disclosure policies every legitimate proposal was between 2 and 28 settings — and then one came back with 631 of the 658 fields the prompt names, almost all of them zeroes and falses, every value individually legal so nothing rejected any of it. Per-field validation cannot see that, because the failure is the SHAPE of the answer rather than anything in it. Over 60 proposed changes the upload returns **HTTP 422**, names the count, and writes nothing. It is a failed parse rather than a demanding policy, and it is intermittent: over five runs it struck four different documents, sometimes as an oversized proposal and sometimes as output so large the JSON was truncated.

### What a document can and cannot do

**It can configure the whole pipeline.** "No directory brute forcing" turns ffuf off. "3 requests per second" sets the ceiling. "Weekdays only, 09:00 to 17:00 Europe/Rome" configures the window. "Set a custom header on all testing traffic" fills `engagementIdentityHeader`. A document that constrains a tool reaches that tool's own settings, not just a rate limit.

> Identification headers are worth calling out because of how common they are. Measured over sixty live bug-bounty and disclosure policies, **28 require a custom header on every request — more than state a rate limit at all.** It is usually the single most concrete instruction such a document contains.

**It can never re-point the platform.** `targetDomain`, `targetIps`, `domainBatchHosts` and `subdomainList` are refused, and they are refused by classification rather than by name, so a new targeting column is refused the day it is added. A "scope document" a target hands you configures this project; it does not decide what the project points at.

> **What counts as a prohibition.** "Discouraged", "use with caution" and "avoid unattended use" do not turn a tool off. Only a plain prohibition — "do not use X", "X is forbidden", "X is not permitted" — does. Phase restrictions such as "reconnaissance only" set `roeMaxSeverityPhase`; they do not strip phases from individual tools.

---

## Enforcement layers

Three independent layers, and the split matters: two of them enforce, one of them informs.

### Recon pipeline

- **Excluded hosts** are filtered from expanded IPs, from discovered subdomains, and from the target domain itself
- **Rate ceiling** rewrites every tool's rate at settings load, with a `[guardrail]` log line for each
- **Time window** blocks a scan start outside the window (HTTP 403)
- **Scope check on named targets** applies to the [Secret Multiscanner](Secret-Multiscanner): every source's target is checked against the project's declared scope before the container is spawned. For a name-only target this is the only applicable check, so it composes with rather than replaces the internal-address egress guard

### Agent hard gate

A deterministic code gate refuses a tool call regardless of what the model decides: a tool named in `roeForbiddenTools`, a tool whose category is in `roeForbiddenCategories`, a lockout-capable tool with `roeAllowAccountLockout` off, a DoS tool with `roeAllowDos` off, or any call past `roeMaxSeverityPhase`. The agent is told which rule refused it.

### Agent prompt

When the limits are live, a `## RULES OF ENGAGEMENT (MANDATORY)` block is injected at the reasoning step before every action. It carries the record *and* the limits, so the agent plans around restrictions rather than discovering them at the gate. This layer informs; it does not enforce. A field that appears only here — the physical-access flag, the production-testing flag, the compliance frameworks — is recorded, not checked.

---

## The engagement panel

The graph dashboard has an **Engagement** tab that shows the whole picture read-only, split along the same line as this page: cards for the limits that are live and enforced, and cards for the record.

<!-- Screenshot: roe-viewer-page.png — The RoE viewer tab on the graph dashboard showing engagement details, scope, exclusions, permissions, and constraints -->
![RoE Viewer](images/roe-viewer-page.png)

| Card | Contents |
|---|---|
| **Engagement record** | Kind, rate ceiling, identity header, client, type, dates, contacts |
| **Authorization** | The append-only history of what permitted this engagement |
| **Scope** | Target domain, IP ranges, exclusion count |
| **Engagement limit: excluded hosts** | Each host with its reason |
| **Engagement limit: time window** | Days, hours, timezone, live ACTIVE / OUTSIDE WINDOW status |
| **Engagement limits: agent** | Max phase, rate limit, forbidden categories |
| **Recorded permissions** | Physical, exfiltration, production — recorded, not enforced |
| **Record: data handling / communication / compliance** | The contract's remaining terms |
| **Additional notes** | Free text |

A **Limits** badge appears in the graph toolbar whenever the engagement's limits are live, and a **Download** button retrieves the original uploaded document.

A project with no limits and no record shows an empty state that says the thing worth saying: it has **no request-rate ceiling**, so every tool runs at whatever rate its own setting says.

---

### Authorization history

The engagement panel lists **what authorized this engagement, and when**.

The list is **append-only**. A later record does not replace an earlier one; it
says the engagement continued under a new authority from that moment, so the list
is the history and the newest entry is the authority a run today is covered by.
Nothing in the UI or on the MCP surface can edit or delete one — a record that
can be rewritten is not evidence.

Only the **SHA-256 digest** of the scope document is stored, never the document
itself, along with its kind, where it came from, when it was issued and which MCP
token wrote it. That last one matters after the fact: a revoked credential is
still attributable.

The panel distinguishes four states, and the difference between two of them is
the point: **a failed fetch is not the same as "no record"**. An internal
engagement legitimately has none. A third-party engagement with none **cannot
start**, and the panel says so rather than leaving a blank.

When a project is deleted, its authorization records are copied to a retention
table first. The relation is `Restrict` rather than `Cascade` precisely so that
deleting a project cannot destroy the record of what permitted it — the thing an
incident review needs most.

---

## Field source standards

The fields are based on industry-standard penetration testing frameworks.

| Category | Source standards |
|---|---|
| Scope exclusions | PTES, SANS, all major templates |
| Time windows | PTES ("Time of Day to Test"), SANS worksheet |
| Forbidden tools/techniques | PTES, Microsoft RoE, HackerOne |
| Severity/phase cap | NIST SP 800-115, PTES phases |
| Rate limits | Common in all web/API pentests |
| Client & contacts | SANS worksheet, PTES, Red Team Guide |
| Engagement dates | PTES ("Timeline"), all templates |
| DoS/social engineering permissions | Microsoft RoE, PTES, HackerOne |
| Data handling | PTES ("Disclosure of Sensitive Information"), HackerOne |
| Incident procedure | PTES, SANS, NIST SP 800-115 |
| Compliance frameworks | PCI-DSS, HIPAA, SOC2, GDPR scope |
