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

- **State tracking:** The daemon stores the last-seen SHA for both `homelab-iac` and `lab-runner` repos. On each cycle it calls `git_changed_files()` to diff new commits, merging fresh file paths into a `pending_files` list (capped at 50).
- **User-awareness:** `is_user_busy()` checks whether any active web tasks are running or the user has interacted within the last 20 seconds. The daemon yields when the user is active.
- **Remote page listing:** `_list_remote_pages()` SSHes into the wiki host and runs `find` to enumerate all `.md` files up to 4 levels deep, giving the planner a full inventory of existing pages.
- **Home page regeneration:** `_update_home()` rebuilds the wiki's `home.md` with a timestamped table of contents, organized by "tracks" stored in state.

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
| **Install Directory** | `/opt/raphael-mapper` (isolated Python `venv`) |
| **System User** | `raphael` (unprivileged, `nologin`) |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |

### Supported Parsers

The mapper includes a Python parser (`parsers/py_parser.py`) that uses the stdlib `ast` module to extract structure. It produces AST summaries, web contract maps, and config key maps — all returned as compact JSON that Raphael can reason over without loading full source files.

---

## How They Wire Together

| Component | Host | Port | Role |
| :--- | :--- | :--- | :--- |
| OtterWiki | wiki host | 80 (Docker) | Serves Markdown knowledge base |
| raphael-mapper | `orin-nano` | `8003` | AST/code inspection for editing pipeline |
| raphael-rag | `orin-nano` | `8002` / `6333` (Qdrant) | Semantic search over homelab knowledge |
| LLM inference | `orin-nano` | via `ORIN_LLM_URL` | Synthesis for wiki curation |

The curation loop ties them together: `_wiki_planner` queries `raphael-rag` (port 8002) for context, synthesizes content via the LLM, and publishes results through `wiki_write` to OtterWiki. Meanwhile, `raphael-mapper` (port 8003) serves the code-inspection role during interactive editing sessions — a separate but complementary data flow that keeps Raphael's token usage lean.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:49 PM EST.*
