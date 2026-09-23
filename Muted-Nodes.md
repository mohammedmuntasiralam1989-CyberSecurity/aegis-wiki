<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/muted-nodes](https://www.redamon.org/docs/muted-nodes)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Muted Nodes

A muted finding is hidden from the graph, the AI agent, analytics and reports. **Muted Nodes** is the one place it is still visible, and the place you unmute it. It lists every muted finding in the project, whoever muted it: a person with the **Mute** button on the [Priority Board](Priority-Board), or a [Node Filters](Node-Filters) rule.

---

## Where to find it

On the **[Red Zone](Red-Zone)**, open the **All Nodes** menu and choose **Muted Nodes**. After you mute a finding on the Priority Board, the confirmation offers **View muted**, which opens it directly.

Mute state belongs to the live graph, so while you are viewing a past version the table shows a notice instead: switch back to the active version to see it.

---

## The table

| Column | What it holds |
| --- | --- |
| **Kind** | The finding's type and, for a vulnerability, its scanner (`Vuln · nuclei`) |
| **Name** | The finding, with its host underneath |
| **Sev** | The severity the scanner reported |
| **Muted by** | `you`, another person, **Rule: `<name>`** (a link to that rule in Node Filters), or **Rule (deleted): `<reason>`** when the rule no longer exists |
| **When** | When it was muted |
| **State** | **resolved: no longer reported** when the scanner has stopped reporting it |

The table shows 50 rows per page.

**Filters:** by kind, by who muted (people, rules, or deleted rules), by one rule, and a search over name, host, id and reason. The rule menu shows how many findings each rule has muted, which is the quickest way to spot a rule that hides far more, or less, than you meant.

---

## Unmuting

**Unmute** on a row, or select rows and **Unmute selected**. The finding comes back everywhere with every relationship, property and verdict it had.

An unmute always sticks: it records an **exemption**, so no filter rule mutes that finding again, even if it was a rule that muted it. The exemptions are counted on each kind in [Node Filters](Node-Filters), where they can be cleared.

While node filters are being applied to the current graph, unmuting is refused until the apply ends: the running apply read the exemptions when it started, and would mute the finding again.

To undo a whole rule rather than a few of its findings, disable the rule in Node Filters and apply to the current graph.

---

## Export

**Export ▾** downloads the current filtered view as CSV or JSON (up to 5,000 rows). Every CSV cell that starts with `=`, `+`, `-`, `@`, a tab or a carriage return is prefixed with `'`, because finding names and hosts come from the target and a spreadsheet would otherwise run them as formulas.

---

## States

- **Nothing is muted in this project.** No finding is muted, by anyone.
- **No muted nodes match these filters**, with **Clear filters**.
- If the list cannot be loaded, the table says why and offers **Retry**.

---

## See also

- [Node Filters](Node-Filters): mute whole classes of findings by rule
- [Priority Board](Priority-Board): what "muted" actually means, and per-finding mute
