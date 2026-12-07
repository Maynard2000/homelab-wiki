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

- **State tracking:** `_refresh_pending_commits()` compares the current `HEAD` SHA of both `homelab-iac` and `lab-runner` against stored SHAs, collecting up to 50 changed files into a `pending_files` queue.
- **User-awareness:** `is_user_busy()` checks whether the web UI has active tasks or the user interacted within the last 20 seconds, pausing background work to avoid contention.
- **Remote page listing:** `_list_remote_pages()` SSHes into the wiki host and runs `find` to enumerate all `.md` files up to 4 levels deep.
- **Home page generation:** `_update_home()` rebuilds the wiki landing page with a timestamped table of all tracked subjects, organized by taxonomy tracks.
- **Actions:** The tool accepts `status`, `step`, `reorganize`, `pause`, `resume`, and `prune` actions, plus an optional `subject` slug for targeted curation.

### Migration Runbook

A documented skill exists for migrating OtterWiki between nodes: stop the container (`docker-compose down`), `rsync -aHAX --numeric-ids` the app-data directory, update the `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verify with `ansible-playbook --check --diff`.

---

## Raphael AST Repo Mapper (`raphael-mapper`)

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

The mapper includes at least a **Python parser** (`parsers/py_parser.py` via stdlib `ast`) that extracts structural information from Python source files. The service also produces a Web Contract Map and Config Key Map for broader project inspection.

---

## How They Wire Together

| Component | Host | Port | Role |
| :--- | :--- | :--- | :--- |
| **OtterWiki** | wiki host (via `WIKI_HOST`) | 80 (HTTP) | Serves Markdown knowledge base |
| **raphael-mapper** | `orin-nano` | `8003` | AST/contract inspection for code edits |
| **raphael-rag** | `orin-nano` | `8002` (API), `6333` (Qdrant) | Semantic search over homelab knowledge |
| **LLM inference** | `orin-nano` | via `ORIN_LLM_URL` | Synthesis for wiki curation |

The data flow connecting them:

1. **Code changes** land in `homelab-iac` or `lab-runner` Git repos.
2. **`_wiki_planner`** detects diffs, queries **raphael-rag** (`RAG_URL/search`) for context, and calls the **LLM** (`ORIN_LLM_URL`) for synthesis.
3. **`wiki_write`** publishes the synthesized Markdown to OtterWiki via SSH + Git commit.
4. **raphael-mapper** operates independently on port `8003`, invoked by Raphael's editing tools when structural code inspection is needed — it does not feed into the wiki pipeline directly but serves the Scout & Surgeon workflow.

Both services are fully managed through Ansible playbooks in `~/homelab-iac`, ensuring reproducible deployments and configuration drift control.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 06:33 AM EST.*
