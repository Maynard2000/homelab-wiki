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

The mapper supports multiple language parsers:

1. **Python** (`parsers/py_parser.py` via stdlib `ast`) — extracts function signatures, class definitions, imports, and module-level assignments.
2. **Web Contract checks** — maps HTTP routes, middleware, and API surface area.
3. **Config Key Map** — extracts configuration variable names and their default values across files.

### How It Fits the Pipeline

When Raphael needs to understand a codebase before making edits, it calls raphael-mapper at `http://192.168.1.116:8003` with a target repository path. The mapper returns a compact AST summary — typically 1.5k–3k tokens — that gives Raphael enough structural context to plan surgical edits without loading entire source files into the LLM context window. This keeps token costs low and edit precision high.

---

## How They Wire Together

| Component | Host | Port | Role |
| :--- | :--- | :--- | :--- |
| OtterWiki | wiki host (via `WIKI_HOST`) | 80 (HTTP) | Human-readable knowledge base |
| raphael-mapper | `orin-nano` (192.168.1.116) | 8003 | AST/code inspection for editing pipeline |
| raphael-rag | `orin-nano` | 8002 (API) / 6333 (Qdrant) | Semantic search over homelab knowledge |
| LLM inference | `orin-nano` | `ORIN_LLM_URL` | Text synthesis for wiki curation |

The `curate_wiki` daemon orchestrates the full loop: it detects Git changes via `_wiki_planner.py`, queries `raphael-rag` for contextual hits, synthesizes updated Markdown via the LLM, and publishes through `wiki_write` over SSH. Meanwhile, `raphael-mapper` sits alongside as a stateless query service — it does not persist data but is called on-demand whenever Raphael's editing pipeline needs structural code intelligence.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 14:28 UTC.*
