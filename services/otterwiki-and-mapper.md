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

- **State tracking:** `_load_state()` / `_save_state()` persist the last-known HEAD SHA for both `homelab-iac` and `lab-runner`, a list of pending changed files (capped at 50), and a cursor for sequential curation.
- **Change detection:** `_refresh_pending_commits()` calls `git_changed_files()` which runs `git log --name-only` from the stored SHA to HEAD, collecting newly touched files.
- **RAG context:** `_wiki_planner.py`'s `query_rag()` POSTs to `RAG_URL/search` (the raphael-rag service on `orin-nano`) with a query string and `top_k`, returning up to 5 relevant snippets.
- **LLM synthesis:** `synthesize_subject()` in `_wiki_planner.py` uses `ORIN_LLM_URL` to generate Markdown content from the RAG hits and source file excerpts.
- **User-awareness:** `is_user_busy()` checks whether the web UI has active tasks or the user was active within the last 20 seconds, pausing background curation to avoid contention.
- **Home page regeneration:** `_update_home()` rebuilds the wiki index page with a timestamped table of all tracked subjects, organized by taxonomy tracks.

### Migration Runbook

A documented skill exists for migrating OtterWiki between nodes: stop the container (`docker-compose down`), `rsync -aHAX --numeric-ids` the `app-data/` directory, update the `hosts:` field in `otterwiki.yml` and the upstream IP in `pihole.yml`, then re-deploy.

---

## raphael-mapper (AST Repo & Web Contract Mapper)

### What It Is

`raphael-mapper` is a stateless FastAPI microservice deployed on `orin-nano` that parses source repositories on the fly into an **Abstract Syntax Tree (AST)**, **Web Contract Map**, and **Config Key Map**. It enables Raphael's **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files.

### Deployment Details

| Aspect | Detail |
| :--- | :--- |
| **Target Host** | `orin-nano` (`192.168.1.116`) |
| **Port** | `8003` |
| **Install Directory** | `/opt/raphael-mapper` (isolated Python `venv`) |
| **System User** | `raphael` (unprivileged, `nologin`) |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |

### Supported Parsers

1. **Python** (`parsers/py_parser.py` via stdlib `ast`): Extracts function/class definitions, imports, and decorators from `.py` files.
2. **Web Contract checks:** Maps HTTP routes, middleware, and inter-service API calls across the codebase.
3. **Config Key Map:** Scans for configuration variable references to trace how settings flow between services.

### Role in the Editing Pipeline

When Raphael needs to understand or modify code across multiple files, it queries `raphael-mapper` at `http://192.168.1.116:8003` instead of reading raw files. The mapper returns a compact structural summary (AST nodes, contract edges, config references) that fits within a small token budget, allowing the LLM to reason about code architecture without context overflow.

---

## How They Wire Together

| Component | Host | Port | Protocol | Role |
| :--- | :--- | :--- | :--- | :--- |
| OtterWiki | wiki host | 80 (via Caddy reverse proxy) | HTTP | Human-readable docs |
| raphael-mapper | orin-nano | 8003 | HTTP/REST | Code structure inspection |
| raphael-rag | orin-nano | 8002 | HTTP/REST | Semantic search (Qdrant + FastEmbed) |
| LLM inference | orin-nano | varies | HTTP/REST | Content synthesis |

The data flow connecting them:

1. **Code changes** land in `homelab-iac` or `lab-runner` Git repos.
2. **`curate_wiki`** detects changes, queries **raphael-rag** (port 8002) for context, and calls the **LLM** for synthesis.
3. **`wiki_write`** SSHes into the wiki host and commits Markdown into OtterWiki's Git repo.
4. **OtterWiki** serves the updated pages at `http://wiki.home`.
5. When Raphael needs to inspect code structure during editing, it queries **raphael-mapper** (port 8003) for AST/contract summaries.

Both services are fully Ansible-managed, stateless at the service layer (state lives in Git and SQLite), and designed to be independently redeployable without data loss.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:11 AM EST.*
