<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/wordlist-catalog](https://www.redamon.org/docs/wordlist-catalog)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Wordlist Catalog

Directory brute force, default-login checks, subdomain brute force, parameter mining and hash
cracking all need a wordlist, and the right one: a Tomcat list against Tomcat, the SSH default
logins against SSH, a short password list against a live login, a large one offline. Your
[Kali sandbox](AI-Agent-Guide#your-kali-sandbox) carries a **catalog** of about a thousand
described lists, and the agent has a read-only tool, `wordlists`, to find the right one instead of
guessing a path.

## Table of Contents

1. [Turning It On](#turning-it-on)
2. [What Is in the Catalog](#what-is-in-the-catalog)
3. [How the Agent Uses It](#how-the-agent-uses-it)
4. [Default Logins, Passwords and Cracking](#default-logins-passwords-and-cracking)
5. [Asking for a List in the Chat](#asking-for-a-list-in-the-chat)
6. [Your Project's Own Lists](#your-projects-own-lists)
7. [Using It from the Terminal](#using-it-from-the-terminal)
8. [Which Phases Offer It](#which-phases-offer-it)
9. [What Is Never in the Catalog](#what-is-never-in-the-catalog)
10. [When Something Is Missing](#when-something-is-missing)

---

## Turning It On

There is nothing to turn on: no `.env` variable, no project setting and no Tool Matrix row. The
catalog works as soon as two things hold:

- **Your stack runs RedAmon 8.0.0 or later.** The lists live in the Kali image and the tool in the
  agent image; `./redamon.sh update` rebuilds both. A sandbox that was already running keeps its
  old image until its work ends, and the next one starts on the new image.
- **A tool that reads wordlists is on in the current phase** (see
  [Which Phases Offer It](#which-phases-offer-it)). With `kali_shell` on, which is the default,
  that is every phase.

To check, open the [RedAmon Terminal](Red-Zone#redamon-terminal) and run `wl tree`: it prints the
nine categories with their counts and starts. A sandbox on an image older than the catalog answers
that it has no index.

Two settings change how the catalog is used, never whether it is there:

- **Stealth mode** ([Project Settings](Project-Settings-Reference)): a search returns only lists
  of at most 5,000 lines, unless the agent asks for bigger ones.
- **Maximum wordlist attempts** (Hydra, default 3): how many different list strategies the agent
  tries against one login before it reports that none worked.

## What Is in the Catalog

Nine categories, each with a list to start with:

| Category | Holds | Used with | Start |
|---|---|---|---|
| `web/dirs` | directory and path names, generic or per technology (329 lists) | `ffuf -w`, `httpx -path` | `sl-common` |
| `web/files` | file names by extension (backups, configs, dumps), extension lists (157) | `ffuf -w`, `ffuf -e` | `sl-raft-small-files` |
| `web/params` | HTTP parameter, header and GraphQL names (33) | `arjun -w`, `ffuf`, `clairvoyance -w` | `sl-burp-parameter-names` |
| `web/vhosts` | virtual host names (28) | `ffuf -H "Host: FUZZ.domain"` | `vhs-virtual-host-scanning` |
| `dns/subdomains` | subdomain labels; permutation words only on request (30) | `dnsx`, `dnsrecon -D`, `amass -w` | `sl-subdomains-top1million-5000` |
| `creds/users` | usernames, first and last names (43) | `hydra -L`, `kerbrute`, `nxc -u` | `sl-top-usernames-shortlist` |
| `creds/passwords` | passwords, default passwords, JWT secrets, SNMP communities (161) | `hydra -P`, `hashcat`, `john`, `jwt_tool -C -d` | online: `sl-top-passwords-shortlist`; offline (cracking): `rockyou.txt` |
| `creds/combos` | `user:pass` default logins by product (110) | `hydra -C` | search by technology (ssh, tomcat, postgres...); generic: `dc-defaultcreds-combos` |
| `cracking/rules` | hashcat and john rules, hashcat masks (129) | `hashcat -r`, `john --rules`, `hashcat -a 3` | `best66.rule` |

A technology (Tomcat, WordPress, SSH, PostgreSQL, JWT...) is a **tag**, not a category: Tomcat has
both paths (`web/dirs`) and default logins (`creds/combos`), and the agent uses them in different
ways. Names and spellings map onto one tag, so "Apache Tomcat" finds the Tomcat lists.

- **About 780 committed lists** from 31 open-source projects (SecLists, trickest, Assetnote,
  fuzzdb, Probable-Wordlists, DefaultCreds, changeme, RouterSploit and more), each cleaned,
  described and tagged with the technologies it fits. Their licences are listed in
  `THIRD-PARTY-LICENSES.md` and `mcp/kali-sandbox/wordlists/NOTICE.md`.
- **About 220 lists the Kali image already has**, from Metasploit, nmap, dnsrecon, sqlmap, john,
  hashcat and others, catalogued where their packages put them.
- **`user:pass` copies of Metasploit's default-login files.** Metasploit's own files are
  space-separated (`root toor`), which `hydra -C` cannot read; the image derives a colon copy of
  each (18 files, under `/opt/wordlists/derived/`), and the agent uses the copy for hydra and the
  original for Metasploit.
- **Default logins split per product.** DefaultCreds, many-passwords and changeme are also offered
  as one list per product with at least three default logins (GitLab, Ubiquiti, Axis cameras...),
  so a search for that product returns its pairs, not the whole database.
- **Paths a model remembers still work.** Models type wordlist paths from memory, so each shipped
  SecLists list also answers at its usual SecLists path
  (`/usr/share/seclists/Discovery/Web-Content/raft-large-directories.txt`), the DirBuster lists
  also at their names from before SecLists renamed them (`directory-list-2.3-medium.txt`), and
  hashcat's rules folder gets the rule files only john's package ships (`best64.rule`). Every path
  the agent's prompts named before the catalog leads to the same list as before.
- **Big lists ship only when they earn it.** A list over 1 MiB ships when it is a category's start,
  a recommended list, or one models reach for by name; the medium DirBuster list (about 220,000
  lines) ships for that last reason, but never comes first in a search. The other large lists stay
  listed in the catalog and are not in the image.

## How the Agent Uses It

The `wordlists` tool reads only local files and sends nothing to the target, so it **never asks
for approval**, in any phase and in stealth mode. It has three actions:

- **search**: the lists of a category, best first (start and recommended lists, then general lists
  before product-specific ones, the smallest first), filtered by technology (`tech="tomcat"`),
  words, a size cap (`max_lines`) or a format (`combos` before `hydra -C`). When no list fits a
  technology, it says so and offers general lists only, never another product's.
- **info**: one list's size, format, warnings and first ten lines, so the agent checks a list
  before a long run.
- **tree**: every category with its count and start.

The agent's prompt carries a short map of the categories and their starts while the tool is
offered, and the prompts and skills point at the tool instead of naming paths. An answer stays
short (under 4,000 characters), with your project's own lists listed first. You will see
`wordlists` calls in the timeline like any other tool, and the paths they return in the commands
that follow, for example:

```bash
ffuf -w /opt/wordlists/web/dirs/sl-apache-tomcat.txt -u http://target:8080/FUZZ -ac
hydra -C /opt/wordlists/derived/img-metasploit-piata-ssh-userpass-colon.txt ssh://target
```

## Default Logins, Passwords and Cracking

- **Default logins** come from `creds/combos`, one search per product and format `combos`, so
  hydra gets a `user:pass` file it can read with `-C`. Metasploit's `USERPASS_FILE` takes the
  space-separated original instead.
- **Live logins get short lists.** Against SSH, FTP, a web form or a database the agent keeps
  password lists to about 2,000 lines: at four tries a second a long list takes hours and locks
  accounts.
- **rockyou is for offline cracking only**, with hashcat or john, never against a live service.
  The rules start is `best66.rule`; OneRuleToRuleThemAll and the other rule sets are a search
  away.
- **Cracking stays in your sandbox.** The agent is told never to submit a target's hashes or
  credentials to an online lookup or cracking site: on an engagement they are the client's
  secrets.
- **JWT secrets** have their own list, `sl-scraped-jwt-secrets`, for `jwt_tool -C -d` or hashcat.

## Asking for a List in the Chat

You can name a list, or describe what you need and let the agent search:

- "Run ffuf on http://target with `sl-raft-small-directories`."
- "This server runs Tomcat: look for its hidden paths."
- "Check the SSH server for default credentials."
- "Crack these NTLM hashes from uploads/ with a short list and the best66 rule."
- "Use the list I uploaded in wordlists/web/dirs for the staging server."

A question about lists ("which list would you use for WordPress?") needs no target traffic: the
agent answers it with the `wordlists` tool alone, which reads local files and sends nothing.

## Your Project's Own Lists

Every project's [workspace](Agent-Workspace) has a `wordlists/` folder. Put each list in the
subfolder of its category (create it in the File System drawer the first time), for example
`/workspace/<projectId>/wordlists/web/dirs/staging-paths.txt`, and the agent's next search shows it, with an id starting
with `project:`. A file right in `wordlists/`, and text files in `uploads/`, show up too, as
unsorted lists with a suggested category. A file in a folder that is not a category (for example a
`passwords` folder right inside `wordlists`) is not listed: the search says how many files it skipped and why. No
rebuild is needed. The agent saves a list there only when it harvested the words from your target
(cewl output, names from OSINT); its copies and merges of catalog lists, and payload files, go in
`notes/`, so later runs do not take them for your lists.

An optional `wordlists.yaml` in the `wordlists` folder describes your lists:

```yaml
web/dirs/staging-paths.txt:
  description: Paths from the client's staging inventory
  tech: [tomcat]
```

- **Only this project's lists.** The tool shows the lists of the project the chat runs on, never
  another project's, even one you own: one client's lists are never offered on another client's
  engagement. (Your sandbox mounts every project you can run the agent on, so a shell command can
  still read them.)
- **Treated as data.** File names, descriptions and the first lines of any list are shown to the
  agent as untrusted data, so a list that holds instructions cannot steer it.
- **What a file must look like.** One word per line. File names use letters, digits, `.`, `_` and
  `-` only; others are skipped and counted. Windows line endings are read without the CR, with a
  warning, because tools would send the CR with every word. In an unsorted file, lines that look
  like URLs or `host:port` are flagged as targets, never taken as `user:pass` pairs.
- **Only lists you may use.** RedAmon ships only lists with a licence that allows it; add lists you
  have the right to use.

## Using It from the Terminal

In the [RedAmon Terminal](Red-Zone#redamon-terminal) the same catalog answers to `wl`:

```bash
wl tree                                    # categories, counts and starts
wl tree creds/combos                       # one category's lists
wl search web/dirs --tech tomcat           # ranked lists
wl search creds/combos --tech ssh --format combos
wl search creds/passwords --max-lines 2000
wl info img-metasploit-piata-ssh-userpass-colon
ffuf -w $(wl path sl-common) -u http://target/FUZZ
wl --project <projectId> search web/dirs   # include a project's own lists
```

`wl` is not Kali's own `wordlists` command, which only lists `/usr/share/wordlists`.

## Which Phases Offer It

`wordlists` has no row in the [Tool Matrix](Project-Settings-Reference): it is offered in a phase
whenever any tool that reads wordlists is on there (`kali_shell`, `execute_ffuf`, `execute_hydra`,
`execute_arjun`, `execute_wpscan`, `execute_amass`, `execute_nmap`, `execute_nuclei`,
`metasploit_console`, `execute_httpx`, `execute_code`, `execute_playwright`, `proxy_brain`). The
`kali_shell` row carries a note saying so. The [Rules of Engagement](Rules-of-Engagement) refuse it
only when every one of those tools is forbidden; it is not on the forbidden-tools list itself,
since it sends nothing. A [fireteam](Fireteam-Parallel-Specialists) member whose tools include one
of them gets it among its primary tools.

## What Is Never in the Catalog

- **Attack payloads** (traversal, injection, XSS strings), in any encoding: those live in the
  agent's skills and in the scanners. The path-traversal skill, for example, builds its payloads
  from its own steps and uses the catalog only for file names.
- **Passwords from the breach of one named service**; frequency-ranked lists already hold every
  common password.
- **Real-world data** such as people's e-mail addresses or real hosts.
- **Lists whose author gave no licence.**

A check that shares no code with the cleaning scans every committed list for encoded payloads and
real-world data, so a cleaning rule that misses something fails RedAmon's tests instead of
shipping.

## When Something Is Missing

- **`wl` says there is no index, or the agent says the catalog is missing:** the sandbox runs an
  image from before the catalog. Run `./redamon.sh update`; a running sandbox moves to the new
  image once its work ends.
- **The agent typed a path that does not exist:** it guessed a list the image does not ship (a large
  list outside the core pack). Ask it to search the category instead, or run
  `wl search <category>` yourself.
- **Your own list does not show up:** it must sit in a category folder of the project's
  `wordlists` folder (for example `/workspace/<projectId>/wordlists/web/dirs/`), with a plain
  file name. The search says how many files it skipped
  and why.
- **A search returns only small lists:** stealth mode is on. Ask for a bigger list by name or
  size.

More in [Troubleshooting](Troubleshooting#a-wordlist-is-missing-or-the-agent-cannot-find-one).
