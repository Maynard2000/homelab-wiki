# Service Deep-Dive: OtterWiki & AST Repo Mapper

## Overview

This page covers two distinct services that run on the homelab: **OtterWiki** (the knowledge-base web application at `http://wiki.home`) and **raphael-mapper** (a stateless AST/Web-Contract microservice on `orin-nano`). Both are deployed via Ansible from `~/homelab-iac` and serve complementary roles — OtterWiki is the human-readable documentation layer, while raphael-mapper is the code-inspection engine powering Raphael's editing pipeline.

---

## OtterWiki (`http://wiki.home`)

### What It Is

OtterWiki is a Dockerized Markdown wiki that serves as the homelab's living knowledge base. It stores all content as `.md` files in a Git-backed repository at `/opt/otterwiki/app-data/repository` on the host, with a SQLite database for metadata. The wiki is accessible at `http://wiki.home`.

### How It Is Deployed

| Aspect | Detail |
| :--- | :--- |
| **Host** | Configured via `~/homelab-iac/playbooks/otterwiki.yml` |
| **Compose file** | `/opt/otterwiki/docker-compose.yml` |
| **Data directory** | `/opt/otterwiki/app-data/` (bind-mounted into the container) |
| **Git repo path** | `/opt/otterwiki/app-data/repository` |
| **Permissions** | Group `2775` (setgid) on app-data |
| **DNS** | Upstream IP referenced in `~/homelab-iac/playbooks/pihole.yml` |

### Data Flow & Integration

Raphael interacts with OtterWiki through two primary tools:

1. **`wiki_write`** — Creates or updates a Markdown page by SSHing into the wiki host, writing the file into the Git repository, and committing it with author `Raphael <raphael@homelab.local>`. The page is immediately live at `http://wiki.home/<slug>`.

2. **`curate_wiki`** — A background daemon that watches Git commits in `homelab-iac` and `lab-runner`, diffs changed files against the last-known SHA, and incrementally regenerates wiki pages. It maintains state in `~/.cache/raphael_wiki_state.json`, tracks pending files (up to 50), and can prune stale pages. It respects a user-busy check (`is_user_busy()`) to avoid competing with active tasks.

The curation pipeline works as follows:

```
Git commits (homelab-iac / lab-runner)
  → _wiki_planner detects changed files
  → RAG query for context (raphael-rag on orin-nano)
  → LLM synthesis via ORIN_LLM_URL
  → wiki_write publishes updated .md pages
  → OtterWiki serves them at wiki.home
```

### Migration Procedure

Per the documented runbook, migrating OtterWiki between nodes requires:

1. Stop the container on the source (`docker-compose -f /opt/otterwiki/docker-compose.yml down`) to prevent SQLite/Git corruption.
2. Sync `/opt/otterwiki/app-data/` with `rsync -aHAX --numeric-ids` preserving container UIDs and group permissions (`2775`).
3. Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `~/homelab-iac/playbooks/pihole.yml`, then verify with `ansible-playbook ... --check --diff` before applying.

---

## Raphael AST Repo & Web Contract Mapper (`raphael-mapper`)

### What It Is

`raphael-mapper` is a stateless FastAPI microservice deployed on `orin-nano` that parses source repositories on the fly into an Abstract Syntax Tree (AST), Web Contract Map, and Config Key Map. It enables Raphael's **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files.

### Deployment & Service Specs

| Aspect | Detail |
| :--- | :--- |
| **Target Host** | `orin-nano` (`ORIN_NANO_HOST="192.168.1.116"`) |
| **Port** | `MAPPER_PORT="8003"` |
| **Install Directory** | `/opt/raphael-mapper` (isolated Python `venv`) |
| **System User** | `raphael` (unprivileged system account, `nologin`) |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |

### Supported Parsers

1. **Python** (`parsers/py_parser.py` via stdlib `ast`): Extracts classes, functions, imports, and decorators from `.py` files.
2. **Web Contract Map**: Parses route definitions and HTTP contracts.
3. **Config Key Map**: Extracts configuration keys and their usage sites.

### How It Fits Into the Editing Pipeline

When Raphael needs to understand or modify code across multiple files, it queries `raphael-mapper` at `http://192.168.1.116:8003` instead of reading raw files. The mapper returns a compact AST summary (~1.5k–3k tokens), allowing the LLM to reason about structure without context-window bloat. This is critical for the **Scout & Surgeon** workflow where Raphael first surveys a codebase, then surgically edits specific functions.

---

## How They Wire Together

```
┌─────────────────────────────────────────────────────────┐
│  orin-nano (192.168.1.116)                              │
│                                                         │
│  ┌──────────────────┐       ┌───────────────────────┐  │
│  │ raphael-mapper   │       │ raphael-rag           │  │
│  │ :8003 (FastAPI)  │       │ :8002 (FastAPI)       │  │
│  │ systemd unit     │       │ + Qdrant :6333        │  │
│  └────────┬─────────┘       └──────────┬────────────┘  │
│           │                            │                │
│           │ AST summaries              │ RAG search     │
│           │                            │ results        │
└───────────┼────────────────────────────┼────────────────┘
            │                            │
            ▼                            ▼
┌───────────────────────────────────────────────────────┐
│  agx-orin (lab-runner)                                │
│                                                       │
│  _wiki_planner.py ──► query_rag() ──► RAG_URL       │
│       │                                               │
│       ▼                                               │
│  curate_wiki.py ──► wiki_write.py ──► SSH ──► wiki   │
│                                                       │
└───────────────────────────┬───────────────────────────┘
                            │ SSH + git commit
                            ▼
┌───────────────────────────────────────────────────────┐
│  Wiki Host                                           │
│  /opt/otterwiki/app-data/repository (Git-backed)     │
│  Docker: OtterWiki serves at http://wiki.home        │
└───────────────────────────────────────────────────────┘
```

### Key Ports & Endpoints

| Service | Host | Port | Protocol |
| :--- | :--- | :--- | :--- |
| OtterWiki | wiki host | 80 (via Caddy) | HTTP |
| raphael-mapper | orin-nano | 8003 | HTTP (FastAPI) |
| raphael-rag | orin-nano | 8002 | HTTP (FastAPI) |
| Qdrant | orin-nano | 6333 | HTTP (internal) |

### State & Persistence

- **OtterWiki**: All content lives in `/opt/otterwiki/app-data/repository` as Markdown files tracked by Git. SQLite handles metadata. The setgid permission (`2775`) ensures the Docker container and host user share write access.
- **raphael-mapper**: Stateless — no persistent data. Parses on demand and returns results.
- **curate_wiki state**: Persisted in `~/.cache/raphael_wiki_state.json` on the lab-runner host, tracking `iac_sha`, `runner_sha`, `pending_files` (capped at 50), and `last_curated` timestamps.

### Deployment via Ansible

Both services are provisioned from `~/homelab-iac`:

| Playbook | Target | Purpose |
| :--- | :--- | :--- |
| `playbooks/otterwiki.yml` | Wiki host | Deploys Docker Compose stack, sets up app-data directory with correct permissions |
| `deploy_mapper.yml` | orin-nano | Installs `/opt/raphael-mapper` venv, configures `raphael-mapper.service` systemd unit |
| `playbooks/pihole.yml` | Pi-hole | References the wiki host IP for DNS resolution of `wiki.home` |

The `_wiki_planner.py` module ties everything together by scanning both `homelab-iac` and `lab-runner` Git repos for changed files, querying RAG for context, synthesizing content via the LLM (`ORIN_LLM_URL`), and publishing through `wiki_write` over SSH.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 16:25 UTC.*
