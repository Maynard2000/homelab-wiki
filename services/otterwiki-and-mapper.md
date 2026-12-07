# Service Deep-Dive: OtterWiki & AST Repo Mapper

## Overview

This page covers two complementary services on the homelab: **OtterWiki** (the human-readable knowledge base at `http://wiki.home`) and **raphael-mapper** (a stateless AST/Web-Contract microservice on `orin-nano`). Both are deployed via Ansible from `~/homelab-iac` and serve distinct roles — OtterWiki is the documentation layer; raphael-mapper is the code-inspection engine powering Raphael's editing pipeline.

---

## OtterWiki (`http://wiki.home`)

### What It Is

OtterWiki is a Dockerized Markdown wiki that serves as the homelab's living knowledge base. All content is stored as `.md` files in a Git-backed repository at `/opt/otterwiki/app-data/repository` on the host, with a SQLite database for metadata. The wiki is accessible at `http://wiki.home`.

### Deployment Details

| Aspect | Detail |
| :--- | :--- |
| **Ansible Playbook** | `~/homelab-iac/playbooks/otterwiki.yml` |
| **Compose file** | `/opt/otterwiki/docker-compose.yml` |
| **Data directory** | `/opt/otterwiki/app-data/` (bind-mounted into the container) |
| **Git repo path** | `/opt/otterwiki/app-data/repository` |
| **Permissions** | Group `2775` (setgid) on app-data |
| **DNS** | Upstream IP referenced in `~/homelab-iac/playbooks/pihole.yml` |

### How Raphael Writes to the Wiki

The `wiki_write` tool (`lab-runner/tools/wiki_write.py`) creates or updates Markdown pages by SSHing into the wiki host. The flow:

1. The page slug is sanitized (alphanumeric, hyphens, underscores, dots only; `..` stripped).
2. Content is base64-encoded and piped over SSH to the remote host.
3. On the remote side, the file is written into `/opt/otterwiki/app-data/repository`, staged with `git add`, and committed as `Raphael <raphael@homelab.local>`.
4. The page is immediately live at `http://wiki.home/<slug>`.

The SSH connection uses `SSH_KEY_PATH`, `SSH_USER`, and `WIKI_HOST` from `config.py`, with `BatchMode=yes` and a 5-second connect timeout.

### The Curation Pipeline (`curate_wiki`)

`curate_wiki` is a background daemon that incrementally regenerates wiki pages when source code changes. It maintains state in `~/.cache/raphael_wiki_state.json` and works as follows:

```
Git commits (homelab-iac / lab-runner)
  → _wiki_planner detects changed files via git log diff
  → RAG query for context (raphael-rag on orin-nano)
  → LLM synthesis via ORIN_LLM_URL
  → wiki_write publishes updated .md pages
  → OtterWiki serves them at wiki.home
```

Key internals:

- **State tracking:** Stores `iac_sha`, `runner_sha`, a `pending_files` list (capped at 50), and a `last_curated` map.
- **Change detection:** `_wiki_planner.py` runs `git log --name-only` between the stored SHA and `HEAD` for both `~/homelab-iac` and `~/lab-runner`.
- **RAG context:** `query_rag()` POSTs to `{RAG_URL}/search` (raphael-rag on orin-nano, port 8002) with the subject query and retrieves up to 5 hits.
- **LLM synthesis:** Sends the RAG context plus source file contents to `ORIN_LLM_URL` for Markdown generation.
- **User-awareness:** `is_user_busy()` checks whether any active web tasks exist or the user was active within the last 20 seconds; the daemon yields when the user is engaged.
- **Pause/resume:** A `paused` flag in the state file allows manual control via `curate_wiki(action="pause")`.

### Migration Runbook

When migrating OtterWiki between nodes, the documented procedure is:

1. Stop the container on the source (`docker-compose -f /opt/otterwiki/docker-compose.yml down`) to prevent SQLite/Git corruption.
2. Sync `/opt/otterwiki/app-data/` with `rsync -aHAX --numeric-ids` preserving container UIDs and group permissions (`2775`).
3. Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `~/homelab-iac/playbooks/pihole.yml`.
4. Verify with `ansible-playbook ... --check --diff` before applying.

---

## Raphael AST Repo Mapper (`raphael-mapper`)

### What It Is

`raphael-mapper` is a stateless FastAPI microservice deployed on `orin-nano` that parses source repositories on the fly into an **Abstract Syntax Tree (AST)**, **Web Contract Map**, and **Config Key Map**. It enables Raphael's **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files.

### Deployment Details

| Aspect | Detail |
| :--- | :--- |
| **Target Host** | `orin-nano` (`192.168.1.116`) |
| **Port** | `8003` (`MAPPER_PORT`) |
| **Install Directory** | `/opt/raphael-mapper` (isolated Python `venv`) |
| **System User** | `raphael` (unprivileged, `nologin`) |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |

### Supported Parsers

1. **Python** (`parsers/py_parser.py` via stdlib `ast`): Extracts imports, classes, functions, and decorators from `.py` files.
2. **Web Contract Map:** Identifies API routes, request/response shapes, and inter-service call patterns.
3. **Config Key Map:** Scans configuration files to catalog environment variables, ports, and feature flags across the repo.

### Role in the Editing Pipeline

When Raphael needs to understand or modify code across multiple files, it calls raphael-mapper instead of reading raw source. The mapper returns a compact structural summary — typically 1.5k–3k tokens — covering the AST skeleton, contract boundaries, and config touchpoints. This keeps LLM context windows manageable while still providing enough structural information for accurate edits.

---

## How They Wire Together

```
┌─────────────────────────────────────────────────────────┐
│  lab-runner (agx-orin)                                  │
│                                                         │
│  curate_wiki.py ──► _wiki_planner.py                   │
│       │                    │                            │
│       │              git log diff (iac + runner)        │
│       │                    │                            │
│       │              query_rag() ──────────────────────►│ raphael-rag :8002
│       │                    │                            │
│       │              LLM synthesis (ORIN_LLM_URL)       │
│       │                    │                            │
│       ▼                    ▼                            │
│  wiki_write.py ──── SSH ──► /opt/otterwiki/app-data/   │
│                                  repository (git)       │
└─────────────────────────────────────────────────────────┘
                                         │
                                         ▼
                              OtterWiki container
                              serves at wiki.home

┌─────────────────────────────────────────────────────────┐
│  orin-nano (192.168.1.116)                             │
│                                                         │
│  raphael-mapper.service :8003                          │
│    FastAPI + AST parsers                               │
│    Called by Scout & Surgeon pipeline                  │
│    Stateless — no persistent data                      │
└─────────────────────────────────────────────────────────┘
```

**Data flow summary:**

| Direction | Protocol | Purpose |
| :--- | :--- | :--- |
| lab-runner → wiki host | SSH (key auth, port 22) | Write `.md` files, git commit |
| lab-runner → orin-nano:8002 | HTTP POST `/search` | RAG context retrieval |
| lab-runner → orin-nano:8003 | HTTP (FastAPI) | AST/contract inspection |
| orin-nano:8002 → localhost:6333 | HTTP (Qdrant client) | Vector similarity search |
| wiki.home → users | HTTP (via Caddy/Pi-hole DNS) | Serve rendered Markdown |

Both services are fully managed by Ansible playbooks in `~/homelab-iac`, ensuring reproducible deployments and consistent configuration across the homelab.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 00:23 UTC.*
