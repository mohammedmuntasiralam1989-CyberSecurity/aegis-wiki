# Global Settings (User-Scoped)

Global Settings is the personal configuration page for the current user. Settings configured here apply **across all projects**. It is accessible from the **gear icon** in the top navigation bar (far right).

<!-- Screenshot: global-settings-topbar.png — The top navigation bar with the gear icon highlighted on the far right -->
![Top bar — Global Settings icon](images/global-settings-topbar.png)

The page is divided into five sections: **LLM Providers**, **Agent Skills**, **Chat Skills**, **API Keys**, and **Tunneling**.

<!-- Screenshot: global-settings-overview.png — The full Global Settings page showing all sections -->
![Global Settings page overview](images/global-settings-overview.png)

---

## LLM Providers

Configure the AI model providers that power the agent. All providers added here become available in the model selector of every project's settings.

Each provider card shows its icon, name, type, and — for OpenAI-Compatible entries — the model identifier. You can **edit**, **delete**, or **test** each provider from its card.

Click **Add Provider** to register a new provider. Choose the type (OpenAI, Anthropic, OpenRouter, AWS Bedrock, or OpenAI-Compatible), enter your credentials, and test the connection before saving.

> For full details on supported providers, model discovery, and setup guides, see [AI Model Providers](AI-Model-Providers).

---

## API Keys

Store API keys for external OSINT and reconnaissance services. These keys are saved per-user in the database and are used by both the AI agent's tools and the recon pipeline at runtime.

| Field | Used by | What it enables |
|-------|---------|-----------------|
| **Tavily API Key** | AI Agent | `web_search` tool — CVE research, exploit lookups, and general web queries |
| **Shodan API Key** | AI Agent, Recon Pipeline, Uncover | `shodan` tool -- internet-wide OSINT (host info, reverse DNS, domain DNS, passive CVEs) |
| **SerpAPI Key** | AI Agent | `google_dork` tool — Google dorking OSINT (`site:`, `inurl:`, `filetype:`). Free tier: 250 searches/month |
| **NVD API Key** | Recon Pipeline | NIST NVD API key — increases CVE lookup rate limit from 5 to 120 requests/30s |
| **Vulners API Key** | Recon Pipeline | Vulners CVE database — alternative to NVD for vulnerability lookups with richer exploit data |
| **URLScan API Key** | Recon Pipeline | URLScan.io OSINT enrichment — higher rate limits and access to private scans |
| **GitHub Access Token** | GitHub Secret Hunt, TruffleHog | Personal Access Token (`ghp_...`) for GitHub API access — used by both the GitHub Secret Hunt and TruffleHog secret scanning modules. Requires `repo` scope for **private repo** access (public repos work without it) and `read:org` for organization scanning. For maximum security, use a **fine-grained token** scoped to specific repositories. |
| **Censys API Token** | Recon Pipeline, Uncover | Censys Platform personal access token -- IP host data, open ports, TLS certs, ASN via Platform API v3. Free tier available at search.censys.io |
| **Censys Organization ID** | Recon Pipeline, Uncover | Paired with Censys API Token. Found on your Censys account page |
| **FOFA API Key** | Recon Pipeline, Uncover | FOFA internet asset search enrichment -- IP:port pairs, HTTP titles, server headers, geolocation. Supports legacy (`email:key`) and modern (`key`-only) auth formats. Supports key rotation |
| **OTX API Key** | Recon Pipeline | AlienVault Open Threat Exchange — threat reputation, malware families, passive DNS, MITRE ATT&CK. **Optional**: OTX enrichment is enabled by default and works anonymously (1,000 req/hr). Adding a key raises the limit to 10,000 req/hr. Supports key rotation |
| **Netlas API Key** | Recon Pipeline, Uncover | Netlas internet intelligence -- ports, HTTP response data, geolocation, TLS certs, DNS records, WHOIS. Supports key rotation |
| **VirusTotal API Key** | Recon Pipeline | VirusTotal reputation for domains and IPs — AV verdicts, reputation score, categories, JARM fingerprint. Free tier: 4 requests/minute (configurable). Supports key rotation |
| **ZoomEye API Key** | Recon Pipeline, Uncover | ZoomEye host search -- ports, service banners, device/OS fingerprints, geolocation, ASN, SSL info. Supports key rotation |
| **CriminalIP API Key** | Recon Pipeline, Uncover | Criminal IP threat intelligence -- risk score, threat tags (VPN/Tor/proxy/C2/scanner), geolocation, abuse history. Supports key rotation |

#### Uncover (Multi-Engine Search)

These keys are used exclusively by the [Uncover target expansion module](Running-Reconnaissance#group-2b-uncover-target-expansion-before-port-scan) (GROUP 2b). They are optional -- uncover also reuses any Shodan, Censys, FOFA, ZoomEye, Netlas, or CriminalIP key configured above.

| Field | Used by | What it enables |
|-------|---------|-----------------|
| **Quake API Key** | Uncover | 360 Quake cyberspace search -- asset discovery by service, certificate, and banner. Supports key rotation |
| **Hunter API Key** | Uncover | Qianxin Hunter cyberspace search -- Chinese threat intelligence platform. Supports key rotation |
| **PublicWWW API Key** | Uncover | Source code search engine -- find websites using specific technologies, scripts, or snippets. Supports key rotation |
| **HunterHow API Key** | Uncover | hunter.how internet search -- asset discovery and reconnaissance. Supports key rotation |
| **Google Custom Search API Key** | Uncover | Google Custom Search JSON API (different from SerpAPI) |
| **Google Custom Search CX** | Uncover | Programmable Search Engine ID -- paired with Google API Key above |
| **Onyphe API Key** | Uncover | Cyber defense search engine for exposed assets, threat detection, and attack surface management. Supports key rotation |
| **Driftnet API Key** | Uncover | Fast internet-wide port and service discovery. Supports key rotation |

Each field is a **secret input** with an eye icon to toggle visibility. Signup links are provided next to each field to help you obtain a key. After entering or updating a key, click **Save Settings** to persist the change.

> **Note:** All API keys are stored exclusively in the database via this page (user-scoped). They are **not** read from environment variables or project settings.

### Key Rotation

Each API key field has a **Key Rotation** button on the right side. This lets you configure multiple keys per tool for automatic round-robin rotation to avoid rate limits.

Click the button to open the rotation modal:

1. **Extra API Keys** — paste additional keys, one per line. These keys plus the main key form the rotation pool. All keys are treated equally.
2. **Rotate Every N Calls** — after this many API calls, the system switches to the next key in the pool (default: 10).

Once configured, a badge below the field shows the total key count and rotation interval (e.g., "3 keys total, rotate every 10 calls").

> **Tip:** Key rotation is especially useful for NVD (rate-limited to 5 requests/30s without a key), Shodan (paid plans have per-key quotas), the 7 OSINT threat intelligence tools (Censys, FOFA, OTX, Netlas, VirusTotal, ZoomEye, CriminalIP), and the Uncover-specific engines (Quake, Hunter, PublicWWW, HunterHow, Onyphe, Driftnet). With multiple keys, you can multiply your effective rate limit and avoid scan interruptions from per-key quotas.

---

## Agent Skills

Upload and manage custom attack workflow skills (`.md` files) that teach the agent exploitation techniques beyond the built-in CVE, brute-force, and phishing workflows.

Each skill card shows the skill **name**, **description**, and **upload date**, with actions to **edit description**, **download**, or **delete**.

- **Upload Skill (.md)** — select a Markdown file, enter a descriptive name and an optional short description (1-2 sentences used by the Intent Router for classification), then click Upload.
- **Edit description** — click the pencil icon on any skill to update its description without re-uploading the file.
- **Delete** — removes the skill and automatically disables it in all project configurations.

Uploaded skills appear as toggles in every project's settings, so each project can independently choose which skills to enable.

> For details on writing skill files, classification, and built-in skills, see [Agent Skills](Agent-Skills).

---

## Chat Skills

Upload and manage on-demand reference skills for the AI agent chat. Unlike Agent Skills above (which drive attack classification and phase-aware workflows), Chat Skills are tactical reference docs -- tool playbooks, vulnerability guides, framework notes -- that you inject into the agent's context on the fly using `/skill <name>` in the chat.

Each skill card shows the skill **name**, **description**, **category** badge, and **upload date**, with actions to **edit description**, **download**, or **delete**.

- **Import from Community** -- bulk-imports all reference skills from the community folder (`agentic/skills/`) into your library. The folder starts empty; click this to populate it with the 36 shipped skills (vulnerability guides, tool playbooks, scan modes, framework notes). Skills with the same name are skipped.
- **Upload Skill (.md)** -- upload a custom reference document with name, description, and category.
- **Delete** -- removes the skill from your library.

Skills uploaded here become available via `/skill <name>` in all your chat sessions.

> For full details on the /skill command, writing Chat Skill files, and the complete comparison with Agent Skills, see [Chat Skills](Chat-Skills).
