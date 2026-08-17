# TruffleHog Secret Scanning

RedAmon includes a **TruffleHog** secret scanner that searches **14 different kinds of target** for exposed secrets, API keys and credentials using **700+ secret detectors**, with optional verification against live APIs. It runs independently of the recon pipeline, and is started per source from the **Other Scans** modal in the Red Zone toolbar.

Each configured source is its own scan. Several run **at the same time**: a Docker Hub scan and a Hugging Face scan can be in flight together, while a second run of the *same* source is refused. Admission is the same memory governor every other scan goes through — there is no TruffleHog-specific limit.

---

## The 14 sources

| Source | Scans | Credential |
|--------|-------|------------|
| **Git repository** | Any Git host over `https://`, `ssh://` or `file://` | Optional (public URLs clone anonymously) |
| **GitHub** | Repositories, organizations, wikis, gists, issue/PR comments | **Required** |
| **GitHub deleted commits** | Force-pushed and deleted commits | **Required** |
| **GitLab** | GitLab.com or a self-hosted instance | **Required** |
| **Docker registry** | Image layers **and the build history** baked into `RUN`/`ENV` directives | Required for a namespace scan |
| **Hugging Face** | Models, spaces and datasets, or a whole org/user sweep | Optional |
| **AWS S3** | Buckets, optionally across assumed roles | Required unless using instance IAM |
| **Google Cloud Storage** | Buckets, authenticated or public-only | Required unless "Without auth" |
| **Filesystem** | A RedAmon-owned artifact directory | None |
| **Jenkins** | A Jenkins instance | Optional |
| **Elasticsearch** | A cluster's indices | Optional |
| **Postman** | Workspaces, collections, environments | **Required** |
| **CircleCI** | Whatever the token can reach | **Required** |
| **Travis CI** | Whatever the token can reach | **Required** |

> An exposed, unauthenticated Jenkins or Elasticsearch scans without a credential — and is itself a finding worth reporting.

---

## Verification: the switch that matters

Unlike regex-only scanners, TruffleHog can **verify** a finding by calling the owning service's API with the credential it found (AWS STS `GetCallerIdentity`, GitHub `GET /user`, and so on). A verified finding is a **confirmed live credential** — the highest-value result in an authorised engagement.

**This is an ACTIVE behaviour.** RedAmon sends found credentials to third-party services to test them. The scanner card's badge reflects that: **Active** when verification is on, **Passive** when off. Use the **Exclude detectors** list as the blast-radius control — an excluded detector is never contacted.

Every finding carries a `validation_status`, and the four values mean genuinely different things:

| Status | Shown as | Meaning |
|--------|----------|---------|
| `validated` | **LIVE** (critical) | The owning API confirmed the credential works. Act on this. |
| `unvalidated` | not live | Verification ran and the API rejected it. |
| `verify_error` | verify error | The verify call itself failed — **not** proof the credential is dead. |
| `unverified` | not checked | Verification was switched off. Nobody looked; this is **not** the same as safe. |

> The old UI had two independent toggles, "Only Verified" and "Skip Verification". Enabling both asked TruffleHog to report only verified results while forbidding it to verify anything — **zero findings, no error**. They are now one always-visible switch plus a separate result-type filter that greys out when verification is off.

---

## Step 1: Set the keys

TruffleHog has **its own keys**, grouped under **Global Settings > API Keys > TruffleHog Secret Scanner**. They are deliberately separate from the shared *GitHub Access Token*, which stays owned by GitHub Secret Hunt and Supply Chain.

There is one key per source. Each field says whether it is mandatory or optional and under what conditions. The ones worth knowing:

- **TruffleHog GitHub Token** — mandatory for the GitHub sources even for public repos: unauthenticated GitHub allows only 60 requests/hour, which this scan exhausts immediately. Use `repo` scope for private repositories, or a fine-grained token scoped to individual repos.
- **TruffleHog Docker Token** — optional for a single public image, **mandatory for a namespace scan**: Docker Hub allows only 10 anonymous pulls/hour per IP.
- **TruffleHog Elasticsearch** — provide exactly ONE of username+password, API key, or service token.

If a source's key is mandatory and empty, its **Start button is disabled** and the card names the missing key with a link straight to the field. The server re-checks at start, so a queued scan whose key was cleared in the meantime also fails closed.

---

## Step 2: Add the sources to scan

1. Open **project settings** > **TruffleHog Secret Scanner**
2. Set the **shared options** — they apply to every source:

| Field | Default | Description |
|-------|---------|-------------|
| **Verify secrets against live APIs** | on | The switch described above |
| **Result types** | verified, unverified, unknown | Which statuses to report (greyed out when verification is off) |
| **Concurrency** | 8 | Concurrent scanning workers (1-32) |
| **Include detectors** | (all) | Comma-separated; empty means all 700+ |
| **Exclude detectors** | (none) | Takes precedence over the include list |

3. Under **Sources**, pick a source from the dropdown and click **Add**
4. Expand the new card and fill in its target fields — these differ per source (images and namespace for Docker, orgs and repos for GitHub, buckets for S3, a URL for Jenkins, and so on)

Repeat for every source you want to scan. One profile per source per project.

---

## Step 3: Run the scans

1. On the **Red Zone**, click **Other Scans** in the toolbar
2. The **TruffleHog Scanner** card lists one row per configured source
3. Click **Start** on a source — then start another; they run in parallel
4. **Logs** streams that source's container output (credentials are redacted before the logs leave the orchestrator)
5. **Stop** stops that source only; the others keep going
6. **Download** saves every source's findings as one JSON file

---

## Understanding results

Findings land in the Neo4j graph as one scan node per **project + source**:

```
Domain ──HAS_TRUFFLEHOG_SCAN──> TrufflehogScan        (one per source)
TrufflehogScan ──HAS_ASSET──> <asset node>
<asset node> ──HAS_FINDING──> TrufflehogFinding
```

Asset nodes are grouped by **shape**, not one label per source, so the graph stays readable:

| Label | Sources | Holds |
|-------|---------|-------|
| `TrufflehogRepository` | git, github, github-experimental, gitlab | `org/repo` or a clone URL |
| `TrufflehogImage` | docker | `namespace/image:tag` |
| `TrufflehogModel` | huggingface | `user/model` |
| `TrufflehogBucket` | s3, gcs | bucket name |
| `TrufflehogEndpoint` | jenkins, elasticsearch, postman, circleci, travisci, filesystem | URL, node, workspace or scan root |

Each **TrufflehogFinding** carries:

| Property | Description |
|----------|-------------|
| **detector_name** | The detector that matched (`AWS`, `GitHub`, `Slack`, ...) |
| **validation_status** | `validated` / `unvalidated` / `verify_error` / `unverified` (see above) |
| **source** | Which of the 14 sources found it |
| **asset** | The repository, image, bucket, model or endpoint it was found in |
| **location** | File path, layer path, object key or service reference |
| **finding_kind** | `image_history` for a secret baked into a Dockerfile's `RUN`/`ENV` (its path is synthetic and exists in no filesystem) |
| **redacted** | The redacted secret |
| **commit**, **line**, **link** | Git context where applicable; `commit` is empty for non-git sources |

A **live** credential renders in the danger rose and larger than its siblings on `/graph`, so it is unmistakable. Findings also appear in the **Red Zone secrets table** with a Source column and a per-source filter, ranked live-first.

Findings are deduplicated per source: the same secret found by two sources stays two findings, because the second source's context is a separate fact.

---

## Security notes

- The scan container is **isolated**: no host networking, all capabilities dropped, a read-only root filesystem, and **no Neo4j credentials** — it receives only the one source credential it needs. The graph write happens afterwards, in the orchestrator.
- Every operator-supplied host is resolved and checked before the scan starts. A target that resolves to a private, loopback or cloud-metadata address is refused.
- The **Filesystem** source scans a dropdown of RedAmon-owned artifact directories, never a typed path.
- Credentials live on your user settings and are **never** included in a project export.

---

## Next Steps

- **[GitHub Secret Hunting](GitHub-Secret-Hunting)** — the complementary regex-based scanner. It does **pattern matching only**; for live-credential verification use the TruffleHog GitHub source.
- **[AI Agent Guide](AI-Agent-Guide)** — the agent queries these findings and can filter on `validation_status` to focus on live credentials
