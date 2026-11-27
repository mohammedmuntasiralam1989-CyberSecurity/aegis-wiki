# Wordlist Catalog

Directory brute force, default-login checks, subdomain brute force, parameter mining and hash
cracking all need a wordlist, and the right one: a Tomcat list against Tomcat, the SSH default
logins against SSH, a short password list against a live login, a large one offline. Your
[Kali sandbox](AI-Agent-Guide#your-kali-sandbox) carries a **catalog** of about a thousand
described lists, and the agent has a read-only tool, `wordlists`, to find the right one instead of
guessing a path.

## Table of Contents

1. [What Is in the Catalog](#what-is-in-the-catalog)
2. [How the Agent Uses It](#how-the-agent-uses-it)
3. [Your Project's Own Lists](#your-projects-own-lists)
4. [Using It from the Terminal](#using-it-from-the-terminal)
5. [Which Phases Offer It](#which-phases-offer-it)
6. [What Is Never in the Catalog](#what-is-never-in-the-catalog)

---

## What Is in the Catalog

Nine categories, each with a list to start with:

| Category | Holds | Start |
|---|---|---|
| `web/dirs` | directory and path names, generic or per technology | `sl-common` |
| `web/files` | file names by extension (backups, configs...), extension lists | `sl-raft-small-files` |
| `web/params` | HTTP parameter, header and GraphQL names | `sl-burp-parameter-names` |
| `web/vhosts` | virtual host names | `vhs-virtual-host-scanning` |
| `dns/subdomains` | subdomain labels | `sl-subdomains-top1million-5000` |
| `creds/users` | usernames, first and last names | `sl-top-usernames-shortlist` |
| `creds/passwords` | passwords, default passwords, JWT secrets, SNMP communities | online: `sl-top-passwords-shortlist`; offline (cracking): `rockyou.txt` |
| `creds/combos` | `user:pass` default logins by product | search by technology (ssh, tomcat, postgres...) |
| `cracking/rules` | hashcat and john rules, hashcat masks | `best66.rule` |

- **About 770 committed lists** from 31 open-source projects (SecLists, trickest, Assetnote,
  fuzzdb, Probable-Wordlists, DefaultCreds, changeme, RouterSploit and more), each cleaned,
  described and tagged with the technologies it fits. Their licences are listed in
  `THIRD-PARTY-LICENSES.md` and `mcp/kali-sandbox/wordlists/NOTICE.md`.
- **About 220 lists the Kali image already has**, from Metasploit, nmap, dnsrecon, sqlmap, john,
  hashcat and others, catalogued where their packages put them.
- **`user:pass` copies of Metasploit's default-login files.** Metasploit's own files are
  space-separated (`root toor`), which `hydra -C` cannot read; the image derives a colon copy of
  each, and the agent uses the copy for hydra and the original for Metasploit.
- Every path the agent's prompts named before the catalog still works, and so do the SecLists
  paths a model remembers (`/usr/share/seclists/Discovery/Web-Content/raft-large-directories.txt`,
  the DirBuster lists' names before SecLists renamed them) and hashcat's `best64.rule`: they lead
  to the copies the image ships.
- **Default logins split per product.** DefaultCreds, many-passwords and changeme are also offered
  as one list per product with at least three default logins (GitLab, Ubiquiti, Axis cameras...),
  so a search for that product returns its pairs, not the whole database.

## How the Agent Uses It

The `wordlists` tool reads only local files and sends nothing to the target, so it **never asks
for approval**, in any phase and in stealth mode. It has three actions:

- **search**: the lists of a category, best first (start and recommended lists, then general lists
  before product-specific ones, the smallest first), filtered by technology (`tech="tomcat"`),
  words, a size cap (`max_lines`) or a format (`combos` before `hydra -C`). When no list fits a
  technology, it says so and offers general lists only, never another product's. In [stealth mode](Project-Settings-Reference) a search keeps to lists of at most 5,000
  lines unless the agent asks for more.
- **info**: one list's size, format, warnings and first lines, so the agent checks a list before a
  long run.
- **tree**: every category with its count and start.

The agent's prompt carries a short map of the categories and their starts while the tool is
offered. You will see `wordlists` calls in the timeline like any other tool, and the paths it
returns in the commands that follow (for example `ffuf -w /opt/wordlists/web/dirs/sl-tomcat.txt`).

You can name a list in chat ("run ffuf with `sl-raft-small-directories`") or describe what you
need ("look for Tomcat paths") and let the agent search.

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
- **Only lists you may use.** RedAmon ships only lists with a licence that allows it; add lists you
  have the right to use.

## Using It from the Terminal

In the [RedAmon Terminal](Red-Zone#redamon-terminal) the same catalog answers to `wl`:

```bash
wl tree                                    # categories, counts and starts
wl search web/dirs --tech tomcat           # ranked lists
wl search creds/combos --tech ssh --format combos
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
only when every one of those tools is forbidden. A [fireteam](Fireteam-Parallel-Specialists) member
whose tools include one of them gets it among its primary tools.

## What Is Never in the Catalog

- **Attack payloads** (traversal, injection, XSS strings), in any encoding: those live in the
  agent's skills and in the scanners.
- **Passwords from the breach of one named service**; frequency-ranked lists already hold every
  common password.
- **Real-world data** such as people's e-mail addresses or real hosts.
- **Lists whose author gave no licence.**
