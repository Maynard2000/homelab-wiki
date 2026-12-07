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

- **State tracking:** The daemon stores the last-seen HEAD SHA for both `homelab-iac` and `lab-runner`. On each cycle it calls `git_changed_files()` to diff new commits against the stored SHA, accumulating up to 50 pending files.
- **User-awareness:** `is_user_busy()` checks whether any active web tasks are running or the user has been active within the last 20 seconds. If so, the daemon yields — it's a low-priority background learner.
- **Remote page listing:** `_list_remote_pages()` SSHes into the wiki host and runs `find` to enumerate all `.md` files, giving the planner a full inventory of existing pages.
- **Home page regeneration:** `_update_home()` rebuilds the wiki's landing page with a timestamped table of all tracked subjects, organized by taxonomy tracks.
- **Actions:** The tool supports `status`, `step` (curate one subject), `reorganize` (restructure taxonomy), `pause`, `resume`, and `prune`.

### Migration Runbook

Per `SKILLS.md`, migrating OtterWiki between nodes follows a four-step procedure:

1. Stop the container on the source (`docker-compose down`) to prevent SQLite/Git corruption.
2. Sync `/opt/otterwiki/app-data/` with `rsync -aHAX --numeric-ids`, preserving container UIDs and group permissions (`2775`).
3. Update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verify with `ansible-playbook --check --diff`.
4. Apply the playbook on the target node.

---

## Raphael AST Repo Mapper (`raphael-mapper`)

### What It Is

`raphael-mapper` is a stateless FastAPI microservice deployed on `orin-nano` that parses source repositories on the fly into an Abstract Syntax Tree (AST), Web Contract Map, and Config Key Map. It enables Raphael's **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files.

### Deployment Details

| Aspect | Detail |
| :--- | :--- |
| **Target Host** | `orin-nano` (`192.168.1.116`) |
| **Port** | `8003` (configured via `MAPPER_PORT`) |
| **Install Directory** | `/opt/raphael-mapper` (isolated Python `venv`) |
| **System User** | `raphael` (unprivileged, `nologin`) |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |

### Supported Parsers

The mapper includes a Python parser (`parsers/py_parser.py`) that uses the stdlib `ast` module to extract structure from Python source files. The service produces three output types:

1. **AST Map** — function/class signatures, imports, and call graphs.
2. **Web Contract Map** — HTTP route definitions and their parameters.
3. **Config Key Map** — configuration variable references across files.

---

## How They Wire Together

| Component | Host | Port | Role |
| :--- | :--- | :--- | :--- |
| OtterWiki | wiki host | 80 (Docker) | Serves Markdown knowledge base |
| raphael-mapper | `orin-nano` | `8003` | AST/contract inspection for code edits |
| raphael-rag | `orin-nano` | `8002` (FastAPI) + `6333` (Qdrant) | Semantic search over indexed code/docs |
| LLM inference | `orin-nano` | via `ORIN_LLM_URL` | Synthesis for wiki curation |

The curation pipeline ties them together: `_wiki_planner` queries `raphael-rag` (via `RAG_URL`) for contextual hits, synthesizes content using the LLM (`ORIN_LLM_URL`), and publishes results through `wiki_write` to OtterWiki. The mapper serves a separate role — when Raphael needs to understand or edit code, it calls `raphael-mapper` on port `8003` to get compact structural representations rather than raw file contents.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 10:58 AM EST.*
