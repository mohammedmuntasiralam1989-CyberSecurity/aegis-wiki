<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/pinned-versions](https://www.redamon.org/docs/pinned-versions)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Pinned Versions

Every piece of software RedAmon builds or downloads is pinned to an exact version in the repository: the Docker images (by digest), the scanning tools, the Debian packages (through a dated snapshot of the Debian archive) and every Python and npm dependency (through hashed lock files).

What that means for you:

- **`./redamon.sh install` and `./redamon.sh update` build exactly the versions that release was tested with.** Two servers on the same release run the same software.
- **A rebuild never picks up a newer upstream release on its own.** A tool image published upstream yesterday does not reach your instance until a RedAmon release moves its pin, after that release's tests.
- **`update` still follows `master`.** Each release carries its own pins, so updating moves you to the versions the new release was tested with, and nothing else.

## See what is pinned

```bash
./redamon.sh versions                # every pin, grouped (images, gvm, recon-tools, agent, recon, scanners, kali)
./redamon.sh versions --group kali   # one group
./redamon.sh versions --json         # for a script
```

## Check your instance

```bash
./redamon.sh verify            # code, built images and running containers against the pins
./redamon.sh verify --static   # only the checks that need no Docker
```

`verify` exits with status 1 when something does not match, and names it:

| Check | Fails when |
|---|---|
| pins | a file carries a version other than the pinned one |
| floating | the code would resolve a version at build or run time (`:latest`, an unpinned download) |
| locks | a lock file is missing, unhashed, or behind its requirements |
| images | a built image's Python packages differ from its lock |
| kali | never fails: it notes the Kali packages that differ from the tested set (see below) |
| pulled | a running RedAmon service runs another image than its pinned digest |

An image that is not built yet, or not pulled yet, is listed but does not fail the check: `install` and `update` build and pull it. If a running service is reported on another digest, `./redamon.sh update` (or `./redamon.sh up`) recreates it from the pinned image.

## What cannot be pinned

- **Kali packages.** The Kali sandbox is built on Kali Rolling, whose package archive keeps no old versions, so its `apt` packages (Metasploit among them) are whatever Kali serves on the day the image is built. RedAmon records the tested set, and every Kali build writes the packages that differ from it to `/etc/redamon/kali-apt-drift.txt`; `./redamon.sh verify` and `./redamon.sh versions --kali-drift` show them. The Kali image is rebuilt only when a release changes its files, never on a schedule, so its Metasploit modules are those of its last build.
- **Data feeds.** Nuclei templates (refreshed daily for the Kali sandboxes, and before a recon scan when the project's *auto-update templates* setting is on, the default), the offline OSV database and the supply-chain incident intel (refreshed every 24 hours) and the optional knowledge-base refresh are data meant to stay current, not software.
- **GVM feeds** ship inside the Greenbone feed images, which are pinned by digest: the vulnerability feed is frozen at those images until a release moves them.

## For developers

How the pins are stored (`versions/pins.json`), the tools that write and check them, and the step-by-step procedure to move a version are in [README.VERSIONS.md](https://github.com/samugit83/redamon/blob/master/docs/readmes/README.VERSIONS.md).
