<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/pinned-versions](https://www.redamon.org/docs/pinned-versions)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Pinned Versions

RedAmon is built from dozens of third-party pieces: Docker images (Neo4j, Postgres, nuclei,
httpx, Kali Linux...), Debian packages, hundreds of Python and npm libraries, Go tools and
downloaded binaries. Since **8.0.5**, every one of them is **pinned**: the RedAmon repository
names the exact version of each, and `./redamon.sh install` and `./redamon.sh update` build and
pull exactly those versions, never "whatever is newest today".

This page explains what that means for you, what still updates on its own, how to check your
instance, and how newer versions reach you.

## Table of Contents

1. [Why Pin Versions](#why-pin-versions)
2. [What Changes for You](#what-changes-for-you)
3. [Updating from an Earlier Version](#updating-from-an-earlier-version)
4. [What Is Pinned, and How](#what-is-pinned-and-how)
5. [What Still Updates on Its Own](#what-still-updates-on-its-own)
6. [What Waits for a RedAmon Release](#what-waits-for-a-redamon-release)
7. [Kali: the One Part That Cannot Be Fully Pinned](#kali-the-one-part-that-cannot-be-fully-pinned)
8. [See What Is Pinned: `./redamon.sh versions`](#see-what-is-pinned-redamonsh-versions)
9. [Check Your Instance: `./redamon.sh verify`](#check-your-instance-redamonsh-verify)
10. [How Newer Versions Reach You](#how-newer-versions-reach-you)
11. [Questions](#questions)
12. [For Developers](#for-developers)

---

## Why Pin Versions

Before 8.0.5, many pieces were fetched by a moving name: `projectdiscovery/nuclei:latest`, a Go
tool `@latest`, a Python library "2.0 or newer", today's Debian archive. Every build asked the
internet for the newest one, so:

- **Two servers on the same RedAmon release could run different software**, depending on the day
  each was installed.
- **A rebuild could pull an upstream release nobody had tested with RedAmon.** A tool that renamed
  a flag or changed its output format would break a scan with no change in RedAmon at all, and
  `update` could not tell you why.

Pinning replaces every moving name with an exact one. For a Docker image that is its **digest**
(`sha256:...`), a fingerprint of the image's content: an image pulled by digest is byte for byte
the one that was tested, whatever the publisher pushes later. For a library or a tool it is an
exact version, checked against its published checksum.

## What Changes for You

- **The commands are the same.** `./redamon.sh install`, `update` and `up` work as before; there is
  nothing to configure.
- **The same release is the same software everywhere.** An install on Monday and one on Friday,
  on your laptop and on your server, build identical images.
- **An update moves you to the versions the new release was tested with, and nothing else.**
  `update` still follows the `master` branch; each release carries its own pins.
- **A rebuild never picks up a newer upstream release by itself.** If an image is rebuilt (after a
  `clean`, on a new server), it comes out the same.
- **Two new commands** show and check the pins: [`versions`](#see-what-is-pinned-redamonsh-versions)
  and [`verify`](#check-your-instance-redamonsh-verify). Both only read; they use `python3`, which
  `redamon.sh` already relies on.

## Updating from an Earlier Version

From 8.0.4 or older, run the usual command:

```bash
./redamon.sh update
```

What to expect from this one update:

- **It rebuilds nearly every image**, since almost every Dockerfile changed to read its versions
  from the pins. Plan for about as long as your first install took. Later updates go back to
  rebuilding only what a release changed.
- **Your data is untouched**: the databases, scan results, reports, logs and `.env` stay as they
  are, like any other update.
- **Running containers move onto the pinned images.** `update` recreates the services it rebuilt.
  A container still running from an image pulled before 8.0.5 under its old name shows as a
  `NOTE` in `./redamon.sh verify` until the next `./redamon.sh up` recreates it; the image itself
  is already the pinned one.
- **The daily Metasploit refresh is gone** (see
  [What Waits for a RedAmon Release](#what-waits-for-a-redamon-release)).
- **Development mode only:** the first `./redamon.sh up dev` after the update reinstalls the
  webapp's `node_modules` once, now with `npm ci` from the lock file.

When it finishes, check the result:

```bash
./redamon.sh verify
```

## What Is Pinned, and How

| What | Pinned as | Example |
|---|---|---|
| Docker images: base images, Neo4j, Postgres, the GVM images, the Ollama judge | name, tag and digest | `neo4j:5.26-community@sha256:0b5d3a...` |
| Scan tool images recon runs (nuclei, httpx, naabu, katana, subfinder, amass, ZAP...) | digest | `projectdiscovery/nuclei@sha256:582d55...` |
| Debian packages inside RedAmon's own images | one dated snapshot of the Debian archive (`snapshot.debian.org`) | every `apt-get install` reads the archive as it was on `20261210` |
| Python libraries | lock files with the exact version **and the hash** of every package, dependencies included | `pip install --require-hashes` refuses anything else |
| Python libraries installed from git | an exact commit | ParamSpider at `c44bdaa...` |
| npm tools (promptfoo, retire.js) and the webapp | `npm ci` from a committed `package-lock.json` | |
| Go tools (nuclei, ffuf, httpx, dalfox... inside Kali) | an exact module version | `ffuf/v2@v2.3.0` |
| Downloaded binaries and scripts (Trivy, Go, Node, .NET, TruffleHog, LinEnum...) | an exact release URL plus its checksum | the build stops if a single byte differs |
| Tools cloned from git (WCVS, SSTImap...) | an exact commit | |

Every pin is written once, in the repository's `versions/pins.json`, and RedAmon's test suite
fails any change that edits one copy of a version and not the others, or that adds a moving
reference back.

The scan tool images are also locked down at run time: the Docker broker that lets recon start
its tool containers accepts only the pinned digests, and refuses a pull of the same image by tag.
A project setting cannot change a tool image either: that has always been a security control, and
now it also means every scan runs the tested tool.

## What Still Updates on Its Own

Pinning freezes **software**. The **data** RedAmon looks things up in is meant to stay current,
and still does:

| Data | How it stays current |
|---|---|
| **CVE details** | Recon looks each technology up live in NVD and Vulners during a scan; the Priority Board's triage reads known-exploited (KEV) and EPSS data live too. |
| **Nuclei templates** | Refreshed before a recon scan when the project's *Auto Update Templates* setting is on (the default), and refreshed daily for the Kali sandboxes. |
| **Supply-chain data** | The offline OSV vulnerability database and the incident intel refresh every 24 hours; `./redamon.sh supply-chain-sync` refreshes on demand. |
| **Knowledge base** (optional `kb-refresh` profile) | NVD daily, ExploitDB and Nuclei weekly, GTFOBins and LOLBAS monthly. See [Knowledge Base & Web Search](Knowledge-Base-Web-Search). |
| **Web search, AI models** | Live calls to the providers you configured. |

One detail for nuclei: the **templates** update, but the nuclei **engine** is pinned. A brand-new
template that needs a newer engine than the pinned one is skipped until a release moves the
engine.

## What Waits for a RedAmon Release

These change only when a RedAmon release moves their pin:

- **The tools and libraries themselves**: nuclei, httpx, naabu, katana and the other scanners, the
  agent's libraries, the webapp's dependencies. This is the point of pinning: a new version arrives
  after it was tested with RedAmon.
- **GVM / OpenVAS vulnerability feeds.** Greenbone ships its feed data inside its feed images, and
  those are pinned like the GVM programs. Greenbone publishes one feed, built for its current
  software, with no version tags, so a feed that moved on its own would drift away from the pinned
  GVM programs and eventually stop loading. The feed therefore moves together with the programs,
  in a release that was tested with both.
- **Metasploit modules.** Before 8.0.5, `update` rebuilt the Kali image once a day to upgrade
  Metasploit, so its modules changed with no release behind them. Now the modules are those of the
  Kali image's last build, which happens when a release changes the Kali image.

## Kali: the One Part That Cannot Be Fully Pinned

Your [Kali sandbox](AI-Agent-Guide#your-kali-sandbox) is built on **Kali Rolling**, whose package
archive keeps no old versions: a package version that was current last month can no longer be
installed. So the Kali image's `apt` packages (Metasploit, nmap, sqlmap, hydra...) are whatever Kali
serves on the day the image is built. Everything else in the Kali image (its Python environment,
its Go tools, its downloads) is pinned like the rest.

What RedAmon does about it:

- **It records the tested set.** The repository keeps the list of every Kali package and version
  the tested image had (`mcp/kali-sandbox/kali-packages.lock`).
- **Every Kali build compares itself with that list** and writes the differences into the image,
  in `/etc/redamon/kali-apt-drift.txt`: a `-` line for a version the tested image had, a `+` line
  for what this build installed instead.
- **It rebuilds Kali only when it has to**: when a release changes the Kali image's files, never on
  a schedule.

See the differences of your image:

```bash
./redamon.sh versions --kali-drift
```

A few differences are normal (Kali moves every day) and are not an error: `verify` reports them as
a `NOTE`. Anyone building the image by hand who wants the build to refuse any difference can add
`--build-arg STRICT_PINS=true`.

## See What Is Pinned: `./redamon.sh versions`

```bash
./redamon.sh versions                  # everything, grouped
./redamon.sh versions --group kali     # one group: images, gvm, recon-tools, agent, recon, scanners, kali
./redamon.sh versions --json           # for a script
./redamon.sh versions --kali-drift     # the Kali packages that differ from the tested set
```

```
RedAmon 8.0.5: 114 pins, 17 Python locks, Debian snapshot 20261210T000000Z
Source of truth: versions/pins.json. Check: ./redamon.sh verify. How to move a pin: docs/readmes/README.VERSIONS.md

Recon tool images (run docker-in-docker)
  image:dolevf/graphql-cop               graphql-cop:1.14 @fc0a02cd6107           recon tool image run docker-in-docker ...
  image:projectdiscovery/httpx           httpx:latest @f8275a7c6aae               recon tool image run docker-in-docker ...
  image:projectdiscovery/katana          katana:latest @5ef26e3fe506              recon tool image run docker-in-docker ...
```

How to read an image line: the part before `@` is the tag the digest was **taken from**, for
people; the short code after `@` is the start of the digest, which is **what Docker pulls**. A tag
of `latest` here does not float: it records that this digest was `latest` on the day it was pinned.

## Check Your Instance: `./redamon.sh verify`

```bash
./redamon.sh verify            # the code, the built images and the running containers
./redamon.sh verify --static   # only the checks that need no Docker
```

Each line starts with `OK`, `NOTE` or `FAIL`:

```
Static checks
  OK    pins      all sites of 114 pins match
  OK    floating  no floating version reference
  OK    locks     17 Python locks and 2 npm locks are complete and hashed
Built images
  OK    images    redamon-recon-orchestrator:latest python matches recon-orchestrator
  OK    images    redamon-capture-proxy:latest python matches capture-proxy
  NOTE  images    redamon-vuln-scanner:latest is not built
Pulled images and running containers
  OK    pulled    28/29 pinned service and tool images are present
  NOTE  pulled    not pulled yet (pulled on first use or by install/update): ollama
  OK    pulled    6 running containers of pinned services checked (compose project redamon)

All version checks passed.
```

| Check | What it compares | Fails when |
|---|---|---|
| `pins` | every file that carries a version, against `versions/pins.json` | a file was edited by hand to another version |
| `floating` | the code, for a version picked at build or run time | something would fetch "the newest" again |
| `locks` | the Python and npm lock files | a lock is missing, has no hashes, or lags behind its requirements |
| `images` | the Python packages inside each built image, against its lock | an image was built from an older checkout |
| `kali` | the Kali image's drift file | never: differences are a `NOTE` ([see above](#kali-the-one-part-that-cannot-be-fully-pinned)) |
| `pulled` | the service and tool images on this host, and the image of every running RedAmon container | a running service is on another image than its pinned digest |

`verify` exits with status 1 when a check fails, so a script or a deploy can use it. A `NOTE` never
fails it: an image that is not built yet, a tool image that is pulled the first time a scan uses
it, and a container that will be recreated at the next `up` are normal states. What to do about a
`FAIL` is in [Troubleshooting](Troubleshooting#redamonsh-verify-reports-a-mismatch).

## How Newer Versions Reach You

New versions arrive with RedAmon releases, through a fixed procedure on the maintainers' side:

1. **Find what is newer.** Every pin records where its newer versions are announced (a registry, a
   GitHub release, PyPI). The maintainers list what moved, with each upstream changelog read against
   the RedAmon code that depends on it: a renamed flag, a changed output field, a new base system.
2. **Decide.** Each candidate is taken, deferred (a release only days old, a breaking change) or
   skipped, one group at a time.
3. **Build and test aside.** The new versions are built into separate images, never over the
   running ones, then checked with `verify` and RedAmon's full test suite, and exercised for real:
   scans against test targets, agent sessions, sandbox starts.
4. **Release.** Only what passed lands on `master`, and the [Changelog](https://github.com/samugit83/redamon/blob/master/CHANGELOG.md)
   says what moved.

You receive it with your next `./redamon.sh update`. Nothing else about your instance changes on
its own.

## Questions

**Can I use a newer version of a tool before a release?**
Not from the UI or a project setting: tool images are fixed to the pinned digests on purpose. The
developer route (edit the pin, rebuild, test) is described in
[README.VERSIONS.md](https://github.com/samugit83/redamon/blob/master/docs/readmes/README.VERSIONS.md);
an instance changed that way is no longer the tested combination, and `verify` will say so.

**Does pinning delay security fixes?**
A fix in a tool or library arrives with the release that moves its pin, which can happen at any
time for an urgent one. The data that matters most for finding vulnerabilities (CVE details,
nuclei templates, OSV) is not delayed: it [still updates on its own](#what-still-updates-on-its-own).

**Does it make updates slower?**
Only the first update to 8.0.5, which rebuilds nearly everything. After that an update rebuilds
only what the release changed, as before.

**I see `NOTE` lines in `verify`. Is something wrong?**
No. A `NOTE` is information: an image not built or pulled yet, Kali packages that moved, a
container that the next `up` recreates. Only `FAIL` means something does not match.

**Does any of this need a new setting in `.env`?**
No. There is no new variable; pinning works the same on a laptop, a server and the single-host
[deploy](Deploying-to-a-Server).

## For Developers

How the pins are stored and written (`versions/pins.json`, `versions/sync.py`), how the Python locks
are regenerated (`versions/lock.py`), the checks in the test gate, and the step-by-step procedure to
move a version are in
[README.VERSIONS.md](https://github.com/samugit83/redamon/blob/master/docs/readmes/README.VERSIONS.md).
