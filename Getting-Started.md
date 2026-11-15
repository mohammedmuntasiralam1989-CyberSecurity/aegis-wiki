<!-- canonical-banner -->
> 📖 **Canonical version:** read this page on the official docs site — **[https://www.redamon.org/docs/getting-started](https://www.redamon.org/docs/getting-started)**. The GitHub wiki is a mirror.
<!-- canonical-banner -->

# Getting Started

For installation instructions, environment setup, build commands, and first launch, see the **[README.md](https://github.com/samugit83/redamon#quick-start)** in the main repository.

> **Deploying to a server instead of your laptop?** This page covers running RedAmon locally on `localhost`. To put a shared, internet-reachable instance on a Linux server (EC2, DigitalOcean, Hetzner) over HTTPS, follow **[Deploying to a Server](Deploying-to-a-Server)**: one command from your laptop, no manual server setup.

---

## Platform Notes

RedAmon is fully Dockerized and runs on Linux, macOS, and Windows. A few platform-specific notes before you install:

**Every platform needs Docker Engine 28.0.0 or newer and Docker Compose v2.** Check with `docker version --format '{{.Server.Version}}'` and `docker compose version`. On an older engine, `./redamon.sh install`, `update` and `up` stop before building anything, with `RedAmon needs Docker Engine 28.0.0 or newer; this host runs <version>.`: the networks of RedAmon's [plugin platform](Plugins#requirements-and-first-start) use a Docker feature that older engines do not have. On macOS and Windows the engine comes with Docker Desktop: if the check shows an older one, update Docker Desktop.

### Linux

The reference platform. Native Docker Engine is supported and recommended. Make sure your user is in the `docker` group (`sudo usermod -aG docker $USER`, then log out and back in).

### macOS (Intel and Apple Silicon)

1. Install Docker Desktop:
   ```bash
   brew install --cask docker
   ```
   Or download it from [docker.com](https://www.docker.com/products/docker-desktop/).
2. Open Docker Desktop from Applications and wait for the whale icon in the menu bar to stop animating before running any `redamon.sh` command.
3. Raise the Memory allocation: **Docker Desktop → Settings → Resources → Memory**. Set it to at least **4 GB** (or **8 GB** if you plan to install with `--gvm`). The Docker Desktop default has historically been 2 GB, which is below RedAmon's minimum.
4. Clone the repo under your home directory (`~/redamon`). Docker Desktop's File Sharing allowlist covers `/Users`, `/Volumes`, `/private`, and `/tmp` by default. Custom paths must be added under **Settings → Resources → File Sharing**.
5. Apple Silicon is supported. All in-tree images publish `linux/arm64` manifests, and the recon entrypoint automatically falls back to `linux/amd64` emulation for the few third-party images that don't.

**Known limitation:** SYN-based scanners (naabu, masscan) used in spawned recon containers run inside Docker Desktop's LinuxKit VM, not on the Mac's host network. This is fine for internet targets but means the Mac's local LAN is invisible to those scans. If you need LAN scanning, run RedAmon on a Linux host.

If you hit something not listed here, see the [Troubleshooting](Troubleshooting) page.

### Windows

Use Docker Desktop with the **WSL2** backend enabled, and run `./redamon.sh` from inside a WSL2 distro (Ubuntu is the most-tested). Clone the repo into the WSL2 filesystem (`~/redamon`), **not** under `/mnt/c/`, or you will see severely degraded bind-mount performance.

---

### The documentation inside RedAmon

[AI Navigator](AI-Navigator) answers questions about RedAmon from this documentation, which ships as the `redamon.wiki` git submodule. Clone with `git clone --recurse-submodules https://github.com/samugit83/redamon.git`; in an existing checkout, `./redamon.sh install` and `./redamon.sh update` fetch it for you, or run `git submodule update --init redamon.wiki`.

## What's Next?

Once RedAmon is running at **http://localhost:3000**:

1. **[Create a user](Identity-and-Access-Management)** — set up your identity. The admin the installer creates is the instance's [Root](Identity-and-Access-Management#root), the account no other admin can take over
2. **[Create a project](Creating-a-Project)** — configure your target and scan parameters
3. **[Explore the Red Zone](Red-Zone)** — understand the main interface
4. **[Run your first reconnaissance](Running-Reconnaissance)** — scan a target
