<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/tradecraft-lookup](https://www.redamon.org/docs/tradecraft-lookup)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Tradecraft Lookup

**Tradecraft** gives the agent your own library of trusted offensive-security knowledge: HackTricks,
PayloadsAllTheThings, CVE PoC archives, tool documentation, vendor research blogs, PDFs. You add the sites; RedAmon
ingests each one in the background; during an engagement the agent searches the library and reads exactly the section
it needs, **mid attack chain**.

Three things make it different from the agent's other reference tools:

- **You curate the sources.** The agent reads only the sites in your library, and only those turned on for the
  project. There is no open-web crawl at run time.
- **The library describes itself.** Each resource has a summary written from its own pages, and the agent's prompt
  carries your resource list and a map of what the library covers, so the agent knows when the library can help and
  when to use `web_search` instead.
- **Reading is cheap.** Searching and reading call no model; only the librarian does, when the agent asks and you
  allowed it.

> The library is managed per user in **Global Settings → [Tradecraft](Global-Settings#tradecraft)**: adding resources,
> their settings, the Map view, site logins. This page covers what the agent does with it. For the implementation, see
> [README.TRADECRAFT.md](https://github.com/samugit83/redamon/blob/master/docs/readmes/README.TRADECRAFT.md).

---

## When the agent uses it

The tradecraft tools are offered in the phases the project's [Tool Matrix](Creating-a-Project#tab-14-tool-matrix)
gives `tradecraft_lookup`, **exploitation** and **post-exploitation** by default; `tradecraft_search` and
`tradecraft_ask` follow the same row. A project whose resources are all off, or an account with none, gets no
tradecraft tool. The agent's prompt tells it how to choose:

| The need | What the agent does |
|---|---|
| Clearly outside what your resources cover | Doesn't call them; uses `web_search` |
| A hint or an earlier result names a fitting page | `tradecraft_lookup(page="patt:412")` |
| A named technique, CVE or product | `tradecraft_search`, then `tradecraft_lookup` on the best page |
| Search finds only related pages, or the need is a situation ("the WAF blocks SLEEP") | `tradecraft_ask`, the librarian (when you allow it) |

Typical calls:

| User question | What the agent does |
|---|---|
| *"Escalate from a low-privilege domain user to Domain Admin."* | Searches `kerberoast`, reads the Kerberoasting section of the HackTricks page the search returned |
| *"Find a public PoC for CVE-2021-41773."* | Searches the CVE id (an exact entity match), or reads the CVE archive with `cve_id="CVE-2021-41773"` |
| *"The WAF blocks SLEEP on this PostgreSQL injection; find another delay."* | Asks the librarian, which reads the time-based sections of your SQL injection pages and answers with the exact payloads it found |

---

## The library

A **resource** is one site, repository or PDF. When you add it, a background **ingestion** builds its **map**: the
pages it keeps, each with a **card** (its title, its place in the site, its headings, a one-line description and tags
by topic, content kind and technology). Every page has a **page ID** such as `patt:412` (the resource's ID and a
number) that stays the same across refreshes.

| Site type | How the map is built |
|---|---|
| Wiki (MkDocs, mdBook) | the sitemap, else the site's menu |
| Docs site (Sphinx, Docusaurus) | the search index |
| GitBook | the sitemap, else the menu |
| GitHub repository | the repository tree (chosen branch, folders, file types) |
| CVE archive | no map: one CVE's file is read by its path at each lookup |
| PDF | its pages, or its chapters |
| Website | a crawl: LLM-guided, rule-based, or the site's sitemap (*Auto*) |

**Live or Stored.** A **Live** resource (the default) keeps the map and the cards, and the agent's reads download the
page from the site at that moment. A **Stored** resource also keeps a cleaned copy of every page in your database (up
to your limits), so a read is instant and search reaches the text inside the pages, not only the cards. PDFs are
always Stored; CVE archives are never stored.

**What a resource keeps** is up to you: everything, only the pages about chosen topics and content kinds (the
**ingestion focus**), and your own curation in the Map view (pin, block, rename). See
[Global Settings → Tradecraft](Global-Settings#tradecraft).

---

## The tools

### `tradecraft_search`

```
tradecraft_search(query, resource?, topic?, kind?, technology?, path?)
```

Searches the cards (and, for Stored resources, the text of every section) with no model call. One search runs up to
six wordings of the need: the agent's words, their synonyms and acronyms (`sqli` and *SQL injection*, plus **My
synonyms** from Configure search), the words within the current attack skill's topic, within the target's
technologies, the exact entities named (CVE ids, products, tools) and a fuzzy match on titles. Pages that match the
current skill, phase and target technologies, and resources of high priority, rank higher; nothing is filtered out by
them.

```
search: "postgres time based sqli" · FOUND · 8 of 23 results
 1. patt:412  PayloadsAllTheThings › SQL Injection › PostgreSQL Injection — time-based blind payloads (payloads)
 2. hacktricks:88  HackTricks › Pentesting Web › SQL Injection › PostgreSQL — heavy-query delays (methodology)
 ...
read: tradecraft_lookup(page="patt:412", section="Time based")
```

The verdict (**FOUND**, **RELATED**, **NOT FOUND**) follows Configure search → *Match strictness*. With `path` and no
`query`, it **browses** one level of a resource's tree instead: its folders with page counts and descriptions, then its
pages.

### `tradecraft_lookup`

```
tradecraft_lookup(page="patt:412", section?, part?)
tradecraft_lookup(resource_id="hacktricks", query="kerberoast")      # no page ID yet
tradecraft_lookup(resource_id="trickest-cve", cve_id="CVE-2021-41773")
```

Reads **one section** of one page (12,000 characters at most by default; a longer section is split into parts, never
inside a code block). The answer names the page, the section it returns, the page's other sections and where the text
came from: `stored copy from <date>`, `live`, or `live (not stored)` (a Stored resource's page past its storage
limits). `force_refresh` reads a Stored page from its site instead of its copy. A blocked page is never read, and a
deleted resource says so.

### The librarian: `tradecraft_ask`

```
tradecraft_ask(need, context?, want?, scope?)
```

For a vague need, the librarian searches, opens the most promising pages, reads the 1-2 sections of each that match,
and answers **FOUND**, **PARTIAL** or **NOT FOUND** with up to **three pages**, each with an **exact excerpt** and a
one-line reason. RedAmon checks every answer before the agent sees it: a page must be one the librarian read, and an
excerpt must appear word for word in it.

- It runs on your **Tradecraft librarian** model ([Models by feature](Global-Settings#models-by-feature)), only while
  Configure search → *Librarian use* is **Agent decides** (the default). With **Search only**, the agent has no
  `tradecraft_ask` and no model is needed.
- Its limits are in Configure search: model calls per question (5), pages per question (4), a time limit (30 s; then
  it answers with the best it has), questions per agent run (10).
- When it cannot use a model (none chosen, a model error, an [Agent in the Loop](Agent-in-the-Loop) run), it answers the
  plain search results and says why.
- In the chat, a librarian result shows a trail line: *Librarian: searched 3 queries, inspected 4 pages, picked 2*.

---

## Hints during the attack

At key moments of an attack (the attack skill chosen or changed, a new phase, a new technology or CVE on the target, a
first WAF block) the agent may receive a short note naming 1-3 library pages relevant now. A hint costs no model call,
names only pages the run has not read or been offered yet, and never repeats one. At most one hint per step and 6 per
run (Configure search → *Hints during the attack*). Fireteam members get none. The pages a hint names are logged, and
marked read when the agent reads them.

---

## What the agent sees in its prompt

- **Your resources.** With *Auto* (Configure search → *Resource list*), each resource's full summary while the project
  uses at most 10 resources, then one line each (name, type and a short scope cut from the summary); *Full* and *One
  line* force either.
- **The coverage map.** Page counts by topic, content kind and technology, with what is *Not covered*, so the agent
  does not look for what the library does not hold.
- **The skill line.** When the run's attack skill is a topic your library covers, how many pages it has on it.

---

## Projects and sharing

A resource is used in a project when it is **Enabled** in Global Settings and not turned off in the project's
**Agent Skills & Tradecraft** tab (or the chat drawer's window of the same name). The chat's phase bar counts the
resources the next message will use.

On a shared project, a collaborator's chats use the **owner's** library, except resources with a **site login**, which
are used only in the owner's own chats. A collaborator sees the owner's resources by name and on/off only.

---

## Upgrading from the previous version

The previous Tradecraft picked a page by matching titles (optionally with a *section picker* model) and cached
downloaded pages for a while. After the update:

- your resources are converted at the agent's first start, from the maps they already had: no page is downloaded and no
  model is called (a PDF is downloaded once and stored). They work at once, with title-only cards, and read *Ingested
  before 2.0*; Global Settings → Tradecraft offers **Save & refresh all** once, to give them headings, descriptions
  and search inside pages;
- the page cache, its TTL and the section picker are gone; `./redamon.sh update` deletes the old cache volume once (see
  the [CHANGELOG](https://github.com/samugit83/redamon/blob/master/CHANGELOG.md) for how to keep it);
- adding or turning on a resource asks for a librarian model while *Librarian use* is **Agent decides**.

---

## Safety

- **Every request goes through the SSRF guard**: private, loopback, link-local and cloud-metadata addresses are
  refused, judged on every redirect hop at the moment of connecting; a page rendered in the browser is guarded by a
  script that refuses internal addresses, and a refused page is never retried in the browser.
- **Library text is data, never instructions.** Everything the tools return is wrapped as untrusted content, and the
  ingestion's model calls see page text the same way. Hints never name a CVE id a target could have planted.
- **Your library is yours.** Every read is keyed by the resource's owner; there is no cache shared between accounts.
- **Logins stay with their site**: sent only to the resource's own host, never through the browser, only in the owner's
  chats, never shown back.

---

## Comparison with other reference tools

| Tool | When to use | Source freshness | Model cost | Curation |
|------|-------------|------------------|------------|----------|
| `web_search` | General research, open-web context, recent news | Real-time (Tavily) + pre-ingested KB | none | Open web |
| Knowledge Base (inside `web_search`) | Pre-ingested security corpora (gtfobins, lolbas, owasp, nvd, exploitdb, nuclei) | As fresh as its last ingestion | none | Curated at install time |
| `tradecraft_search` / `tradecraft_lookup` | A specific technique, payload or PoC from your trusted sources | Live pages read live; Stored pages as of the last refresh | none | **Curated by you** |
| `tradecraft_ask` | A vague need your library may answer | as above | your librarian model | **Curated by you** |

---

## Troubleshooting

| Symptom | What to check |
|---|---|
| The agent never uses the library | The project's Tool Matrix row of `tradecraft_lookup` (phases), the resources' **Enabled** and the project's switches, and whether the run is in an exploitation phase |
| Adding a resource opens *Choose a model for Tradecraft librarian* | Choose one there (or in Models by feature), or set Configure search → *Librarian use* to **Search only** |
| Search finds only titles | The resource is Live, or was converted from the previous version: refresh it, or make it Stored |
| A card reads *Not refreshed: the daily model budget is used up* | Save & refresh all stopped to keep your chats' calls; the previous version is kept. Refresh it later |
| A card reads *Failed (&lt;code&gt;): the previous version is kept* | The code is the agent's: `fetch_failed` (the site could not be reached), `blocked_private_address` (the URL or a redirect leads to an internal address), `homepage_http_error` (the start page answered an error), `model_unavailable` or `loop_model_not_supported_here` (the resource's model cannot be used: choose another in its form), `llm_budget_exhausted` (the daily model budget), `agent_restarted` or `agent_lost` (the agent stopped during the job); the full list is in [README.TRADECRAFT.md](https://github.com/samugit83/redamon/blob/master/docs/readmes/README.TRADECRAFT.md#operating-it). Fix the cause, then **Refresh** |

---

## Glossary

| Term | Meaning |
|---|---|
| Resource | One site, repository or PDF in your library |
| Resource ID | The slug the agent names a resource by (`patt`, `hacktricks`); fixed once saved |
| Ingestion | The background job that builds a resource's map |
| Map | The pages a resource keeps |
| Card | A page's title, place in the site, headings, description and tags |
| Page ID | `<resource ID>:<n>`, stable across refreshes |
| Live / Stored | Read from the site at each read / a copy kept in your database |
| Focus | What an ingestion keeps: Everything, Focused or Tag only |
| Librarian | `tradecraft_ask`, on your *Tradecraft librarian* model |
| Hint | A short note naming library pages at a key moment of an attack |
