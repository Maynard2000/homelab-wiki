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

1. Stop the container on the source node (`docker-compose -f /opt/otterwiki/docker-compose.yml down`) to prevent SQLite/Git corruption.
2. Sync `/opt/otterwiki/app-data/` with `rsync -aHAX --numeric-ids` preserving container UIDs and group permissions (`2775`).
3. Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `~/homelab-iac/playbooks/pihole.yml`, then verify with `ansible-playbook ... --check --diff` before applying.
4. Start the container on the target node.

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

The mapper includes at least a Python parser (`parsers/py_parser.py` via stdlib `ast`) that extracts structural information from source files. The service produces three output maps:

| Output Map | Purpose |
| :--- | :--- |
| **AST Map** | Structural code graph — functions, classes, imports, call relationships |
| **Web Contract Map** | HTTP route definitions, middleware chains, and API surface |
| **Config Key Map** | Environment variables, config file keys, and their usage sites |

### How It Fits the Pipeline

When Raphael needs to understand or edit code, the Scout & Surgeon pipeline calls `raphael-mapper` at `http://192.168.1.116:8003` to get a compressed structural view of the target repository. This replaces the need to read entire files into context, reducing token consumption from tens of thousands down to ~1.5k–3k tokens per inspection.

---

## How They Wire Together

```
┌─────────────────────────────────────────────────────────┐
│  orin-nano (192.168.1.116)                              │
│                                                         │
│  ┌──────────────────┐     ┌──────────────────────────┐  │
│  │ raphael-mapper   │     │ raphael-rag              │  │
│  │ :8003 (FastAPI)  │     │ :8002 (FastAPI)          │  │
│  │ systemd unit     │     │ + Qdrant :6333           │  │
│  └────────┬─────────┘     └────────────┬─────────────┘  │
│           │                            │                 │
└───────────┼────────────────────────────┼─────────────────┘
            │                            │
            │  AST/Contract maps        │  RAG search results
            ▼                            ▼
┌───────────────────────────────────────────────────────────┐
│  lab-runner (Raphael agent)                               │
│                                                           │
│  Scout & Surgeon pipeline ◄── _wiki_planner.py            │
│         │                              │                   │
│         │ code edits                  │ wiki curation     │
│         ▼                              ▼                   │
│  wiki_write.py ──── SSH ────► OtterWiki host              │
│                               /opt/otterwiki/app-data/    │
│                               repository/*.md             │
│                                    │                       │
│                                    ▼                       │
│                          http://wiki.home                 │
└───────────────────────────────────────────────────────────┘
```

**Key integration points:**

- **`_wiki_planner.py`** queries `RAG_URL` (raphael-rag on orin-nano) for context when deciding what wiki pages need updating. It uses `git_changed_files()` to diff the last 15 commits since the stored SHA in both `homelab-iac` and `lab-runner`.
- **`wiki_write.py`** SSHes into the wiki host using `SSH_KEY_PATH` and `SSH_USER` from config, base64-encodes the Markdown content, writes it into the Git repo, and commits with author metadata.
- **`curate_wiki.py`** orchestrates the full loop: it loads state, refreshes pending commits, queries RAG for context, synthesizes via `ORIN_LLM_URL`, and publishes through `wiki_write`. It uses a threading lock (`_WORK_LOCK`) and a user-busy gate to avoid interfering with active tasks.
- **`raphael-mapper`** at port `8003` is called independently by the Scout & Surgeon pipeline for code inspection — it does not directly interact with OtterWiki but complements it by providing the structural code understanding that informs what gets documented.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:13 UTC.*
