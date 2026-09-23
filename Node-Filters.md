<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/node-filters](https://www.redamon.org/docs/node-filters)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Node Filters

A scan on a real estate produces a lot of findings nobody will act on: informational nuclei templates, missing `Cross-Origin-*` headers, ungraded OSV advisories. Muting them one at a time on the [Priority Board](Priority-Board) does not scale. **Node Filters** let you write rules, per kind of finding, that mute whole classes of noise at once: on the current graph now, on every new scan, or both.

A filtered finding is **muted**, exactly as if you had pressed Mute on it: it disappears from the graph, the AI agent, analytics and reports, and it shows up in [Muted Nodes](Muted-Nodes) with the rule that muted it. Nothing is deleted. Disable the rule and apply again, and the findings come back.

---

## Table of Contents

- [The mental model](#the-mental-model)
- [Where to find it](#where-to-find-it)
- [Denylist and allowlist](#denylist-and-allowlist)
- [Writing a rule](#writing-a-rule)
- [The live preview](#the-live-preview)
- [Save and Apply](#save-and-apply)
- [What a rule never mutes](#what-a-rule-never-mutes)
- [Kinds you can filter](#kinds-you-can-filter)
- [Operators](#operators)
- [Safety properties](#safety-properties)
- [FAQ](#faq)

---

## The mental model

1. **A rule is a set of conditions joined by AND.** "severity is one of info" is a rule with one condition; "tags contain ssl AND severity is at most low" has two.
2. **Rules live per kind.** A kind is a family of findings with the same fields: Nuclei, Security checks, WAF bypass, Nmap NSE, Subdomain takeover, VHost and SNI, Web cache poisoning, GraphQL, AI surface, Passive CVEs, Vulnerable packages (OSV), JS Recon findings, Secrets, Malicious packages. Each kind has an on/off switch.
3. **Filtering is muting.** The rule adds the same marker a manual mute adds, stamped with the rule that applied it. Only findings can be muted: hosts, ports and endpoints cannot, because muting them would orphan the findings attached to them.
4. **Rules are project settings, and they are only applied when you say so.** Saving a rule changes nothing in the graph. **Apply** does.

---

## Where to find it

On the **[Red Zone](Red-Zone)**, the **Node Filters** tab sits next to **Priority Board**. While the rules are active on new scans, the tab carries a small blue badge with the number of rules that will run.

The page has two columns: the kinds on the left, grouped, with a dot on each kind that is switched on and has at least one valid rule; and the selected kind's rules on the right. On a narrow screen the kinds become a drop-down.

---

## Denylist and allowlist

The mode at the top decides what the rules mean, for every kind:

| Mode | A finding of a switched-on kind is muted when… |
| --- | --- |
| **Denylist: mute what matches** (default) | it matches **any** enabled rule |
| **Allowlist: keep only what matches** | it matches **no** enabled rule |

Allowlist is powerful: a kind with one keep rule "severity is at least high" mutes every finding of that kind below high. Two safeguards make it predictable:

- A finding that lacks the field a keep rule tests is **not** kept. The kind panel says how many findings that affects.
- If any enabled rule of a kind is invalid, the **whole kind** stops filtering in allowlist mode, because dropping a broken keep rule would mute exactly what it was written to keep. In denylist mode only the invalid rule is skipped.

A kind whose switch is off, or which has no valid enabled rule, is never filtered in either mode.

---

## Writing a rule

**+ Rule** adds a rule with one condition. Each condition is **field**, **operator**, **value**. The fields are the kind's own (a nuclei template id, a takeover verdict, a secret's validation status) plus, for every Vulnerability kind, a shared set: severity, CVSS score, CVE ids, "has a CVE", newest CVE year, name and last reported.

**Suggested ▾** offers ready-made rules for the kind, such as "Informational templates" for Nuclei or "Keys that failed validation" for Secrets.

Rule names are limited to letters, digits, spaces and `.,:()_/+-`, because they appear in Muted Nodes, in reports and to MCP clients.

**Cheaper at scan time.** Some noise is better not produced at all. Each kind lists the scan settings that skip the same findings before they are written (for Nuclei: severity, excluded tags, excluded templates), with a link to the project settings tab that holds them.

---

## The live preview

Every change is previewed against the **active version's** live graph, about half a second after you stop typing:

- per kind: "412 of 1,930 would be muted", how many are kept by guards, and how many are exempt;
- per rule: how many findings it would mute (denylist) or keeps (allowlist), and up to five examples.

On a very large graph the preview stops after 20 seconds and shows its counts as "≥". If the agent cannot be reached the preview says so; you can still save.

---

## Save and Apply

**Save** stores the mode and the rules. If someone else saved in between, you are asked whether to overwrite their version or keep editing. Keeping editing (or closing the question) never loses your changes; **Discard** replaces them with the version they saved.

**Apply…** saves any unsaved changes and then offers three choices:

| Choice | What happens |
| --- | --- |
| **Current graph** | The rules are applied now to the active version: findings they match are muted, and findings a rule muted earlier that no rule matches any more are unmuted. New scans are not affected. |
| **New scans only** | The rules are **armed**: every new full recon and partial recon applies them to the findings it writes, at the end of the scan. Nothing changes now. |
| **Both** | Both of the above. |

While the rules are armed the page shows **Active on new scans**, with a **Turn off** button. Turning it off changes nothing already muted.

**Current graph** is not offered, and the modal says why, when:

- you are viewing a past version (it is a saved snapshot, and only the live graph changes);
- anything else is writing the graph: a scan, a partial recon, an agent session, a triage run, or a version activation;
- the agent cannot be reached.

The modal also warns when a kind would lose more than half its findings, and counts open CypherFix remediations that share a host or a CVE with what would be hidden ("may relate": remediations are not linked to individual findings).

While an apply runs the page shows how many findings it has checked, and version activation, Recon Delta, scan start, Save Version and partial recon start all wait for it. When it ends you get a notification with the counts, and the last apply is shown at the top of the page.

---

## What a rule never mutes

A rule never mutes a finding that:

- **a person muted**: it stays theirs, and a rule does not touch it in either direction;
- **a person judged** Real or False positive on the Priority Board;
- **was confirmed**, by a triage run's proof or by the agent in an attack chain;
- **an operator unmuted** in [Muted Nodes](Muted-Nodes). That unmute is recorded as an **exemption**, so no rule mutes the finding again. The kind panel counts the exemptions and can clear them.

And if a finding becomes one of these while a rule has it muted (you record a verdict on it, for example), the next apply or scan unmutes it.

---

## Kinds you can filter

| Group | Kinds |
| --- | --- |
| Vulnerability | Nuclei, Security checks, WAF bypass (origin exposed), Nmap NSE, Subdomain takeover, VHost and SNI, Web cache poisoning, GraphQL, AI surface (MCP), Passive CVEs (Shodan, Netlas, CriminalIP), Vulnerable packages (OSV) |
| Other findings | JS Recon findings, Secrets, Malicious packages |

Two notes that change how a rule behaves:

- **Passive CVEs, OSV advisories and malicious packages** are written by scanners other than recon, so for now only **Current graph** reaches them; armed rules run at the end of recon scans.
- **Shodan and CriminalIP** write their CVE findings once and never refresh them, so a scan only sees their new ones. Apply to the current graph to reach the rest.

The **Locked** entry lists what cannot be filtered and why (the domain itself, shared CVE and MITRE reference data, what an operator typed in, the agent's own attack chains, and confirmed exploitations), and the kinds planned for later.

---

## Operators

| Field type | Operators |
| --- | --- |
| Number | is below, is at most, is above, is at least, equals, is between (inclusive), is missing |
| Ordered (severity, confidence) | is one of, is not one of, is below, is at most, is above, is at least, is missing |
| Choice | is one of, is not one of, is missing |
| Text | is, is not, contains, does not contain, starts with, ends with, matches, does not match, is missing |
| Host, URL | matches, does not match, is missing |
| IP | is in, is not in (addresses or CIDRs, IPv4 or IPv6), is missing |
| Yes/no | is true, is false, is missing |
| List | contains any of, contains all of, contains none of, is empty, is missing |
| Date | is before, is after, is older than (days), is newer than (days), is missing |

- Text and pattern matching ignore case. **matches** takes a wildcard pattern (`*.example.com`) that must match the whole value.
- **is missing** matches an absent or empty value. Every other operator is false on a missing value, including the negative ones: "is not one of info" does not match a finding with no severity.
- Limits: 40 rules per kind, 8 conditions per rule, 200 values per list, 16 wildcards per pattern.

---

## Safety properties

- **Reversible.** A rule mute is the same marker a manual mute uses, plus the rule's name. Disable the rule and apply to the current graph, and exactly those findings come back.
- **Only the project owner** can see, edit or apply the rules. Every save, apply, arm, turn-off and exemption clear is audited with the person who did it, including an admin acting as another user.
- **Apply uses the saved rules.** What runs is a snapshot of the rules as they were saved when you pressed Apply; nothing in the request can change it.
- **A scan applies the rules as they are when it ends,** not as they were when it started, so an armed scan never undoes a later save. It only reconciles the findings it wrote itself, never ones another scanner wrote at the same time, and a failure there never fails the scan.
- **Fails closed.** A rule document that cannot be read, or a catalog problem, means nothing is filtered.
- **A stale finding a rule muted is removed.** When a scanner stops reporting a finding, a finding a person muted or judged is kept and marked resolved; one a rule muted is not a person's decision, so it is removed like any other stale finding.

---

## FAQ

**Does a rule delete findings?**
No. It mutes them. Deleting ("Drop") is planned for a later release, per kind, once the mute has been in use.

**I disabled a rule, but the findings are still muted.**
Saving does not change the graph. Apply to the current graph.

**Why does Muted Nodes say "Rule (deleted)"?**
The rule that muted those findings has since been deleted. Apply to the current graph to unmute them, or unmute them there by hand.

**A scan found new noise and it is visible until the scan ends.**
Armed rules run once, when the scan finishes. Findings are visible while the scan is still running.

**Can the AI agent change the rules?**
No. The agent cannot see muted findings or the rules, and nothing on the MCP surface can write them.

---

## See also

- [Muted Nodes](Muted-Nodes): every muted finding, by a person or a rule
- [Priority Board](Priority-Board): per-finding mute and verdicts
- [Scan Timeline](Scan-Timeline): versions, and why only the active one changes
