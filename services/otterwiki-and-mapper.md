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

- **State tracking:** The daemon records `iac_sha` and `runner_sha` (HEAD commits of both repos). On each cycle it calls `git_changed_files()` to diff from the last known SHA, building a `pending_files` list (capped at 50).
- **User-awareness:** `is_user_busy()` checks whether any active web tasks exist or the user has interacted within the last 20 seconds. If busy, the daemon yields.
- **Pause/resume:** A `paused` flag in the state file allows manual suspension.
- **Home page generation:** `_update_home()` rebuilds the wiki landing page with a timestamped table of all tracked subjects, organized by taxonomy tracks.

### Migration Runbook

A documented skill exists for migrating OtterWiki between nodes: stop the container (`docker-compose down`), `rsync -aHAX --numeric-ids` the `app-data/` directory, update the `hosts:` target in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verify with `ansible-playbook --check --diff`.

---

## Raphael AST Repo Mapper (`raphael-mapper`)

### What It Is

`raphael-mapper` is a stateless FastAPI microservice deployed on `orin-nano` that parses source repositories on the fly into an Abstract Syntax Tree (AST), Web Contract Map, and Config Key Map. It enables Raphael's **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files.

### Deployment Details

| Aspect | Detail |
| :--- | :--- |
| **Target Host** | `orin-nano` (`192.168.1.116`) |
| **Port** | `8003` |
| **Install Directory** | `/opt/raphael-mapper` (isolated Python venv) |
| **System User** | `raphael` (unprivileged, `nologin`) |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |

### Supported Parsers

1. **Python** (`parsers/py_parser.py` via stdlib `ast`): Extracts classes, functions, imports, and decorators from `.py` files.
2. **Web Contract Map:** Identifies API endpoints, routes, and HTTP contracts across the codebase.
3. **Config Key Map:** Extracts configuration variable references and their usage sites.

### Role in the Editing Pipeline

When Raphael needs to understand a codebase before making changes, it queries `raphael-mapper` at `http://192.168.1.116:8003` instead of reading raw files. The mapper returns a compact structural summary — function signatures, class hierarchies, import graphs — that fits within a few thousand tokens. This is the "Scout" phase; the "Surgeon" phase then applies targeted edits based on that structural understanding.

---

## How They Wire Together

| Component | Host | Port | Protocol | Role |
| :--- | :--- | :--- | :--- | :--- |
| OtterWiki | wiki host | 80 (via Caddy) | HTTP | Serves Markdown knowledge base |
| raphael-mapper | orin-nano | 8003 | HTTP/REST | AST & contract inspection |
| raphael-rag | orin-nano | 8002 | HTTP/REST | Vector search (Qdrant + FastEmbed) |
| LLM inference | orin-nano | (ORIN_LLM_URL) | HTTP | Text synthesis for curation |

The data flow connecting them:

1. **Code changes** land in `homelab-iac` or `lab-runner` Git repos.
2. **`_wiki_planner`** detects diffs, queries **raphael-rag** (`RAG_URL/search`) for relevant context, and calls the **LLM** for synthesis.
3. **`wiki_write`** SSHes into the wiki host and commits updated `.md` files to the OtterWiki Git repo.
4. **OtterWiki** serves the updated pages at `http://wiki.home`.
5. When Raphael needs to inspect code structure before editing, it calls **raphael-mapper** on port 8003 for a token-efficient AST summary.

Both services are fully managed by Ansible playbooks in `~/homelab-iac`, ensuring reproducible deployments and configuration drift detection.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 22:26 UTC.*
