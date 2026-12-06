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

### Supported Parsers & Contract Checks

The mapper includes at least a **Python parser** (`parsers/py_parser.py` via stdlib `ast`) that extracts structural information from Python source files. It produces compact representations of classes, functions, imports, and decorators — the kind of information Raphael needs to plan surgical edits without ingesting full file contents.

---

## How They Wire Together

Both services coexist on `orin-nano` and are orchestrated through the same Ansible IaC repository:

| Component | Port | Role |
| :--- | :--- | :--- |
| **OtterWiki** | 80 (via Caddy reverse proxy) | Human-readable wiki at `wiki.home` |
| **raphael-mapper** | `8003` | AST/code-inspection API for Raphael's editing pipeline |
| **raphael-rag** | `8002` (FastAPI) + Qdrant on `6333` | Vector search sidecar feeding context to both wiki curation and code inspection |

The `_wiki_planner` module ties them together during curation: it queries `RAG_URL` (raphael-rag) for relevant context, synthesizes content via `ORIN_LLM_URL`, and publishes results through `wiki_write` to OtterWiki. Meanwhile, raphael-mapper operates independently as a low-latency code-structure API consumed by Raphael's tool-calling layer during active editing sessions.

### State & Persistence

| Service | State Location | Type |
| :--- | :--- | :--- |
| OtterWiki | `/opt/otterwiki/app-data/repository` (Git) + SQLite | Persistent, bind-mounted |
| curate_wiki | `~/.cache/raphael_wiki_state.json` | JSON state file (SHAs, pending queue, tracks) |
| raphael-mapper | None (stateless) | Parses on-the-fly, no persistence |

### Key Configuration References

- `config.py` in `lab-runner` exports `SSH_KEY_PATH`, `SSH_USER`, `WIKI_HOST`, `ORIN_LLM_URL`, and `RAG_URL` — the connection strings that bind the curation pipeline together.
- `inventory.json` at `~/lab-runner/inventory.json` maps node hostnames (e.g., `"sandbox"`) to IPs for dynamic SSH targeting.
- The `_wiki_planner` watches `IAC_DIR` (`~/homelab-iac`) and `RUNNER_DIR` (`~/lab-runner`) for changed files, using `git log --name-only` between stored SHAs and HEAD to build its pending queue.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 12:39 UTC.*
