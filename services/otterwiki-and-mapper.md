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

- **Change detection:** `_wiki_planner.py` calls `git_changed_files()` which runs `git log --name-only` between the last-known SHA and HEAD for both `homelab-iac` and `lab-runner` repos.
- **Pending queue:** Changed files are merged into a `pending_files` list capped at 50 entries.
- **User-busy check:** `is_user_busy()` inspects `web.TASKS` for any incomplete tasks and respects a 20-second cooldown after last user activity, preventing the daemon from competing with active work.
- **Remote page listing:** `_list_remote_pages()` SSHes into the wiki host and runs `find` to enumerate all `.md` files, enabling stale-page pruning.
- **Home page generation:** `_update_home()` builds a structured index page with tracks, slugs, and timestamps.

### Migration Procedure

Per the documented runbook (`Runbooks/migrate-otterwiki.md`), migrating OtterWiki between nodes requires four steps:

1. **Stop the container** on the source node (`docker-compose -f /opt/otterwiki/docker-compose.yml down`) to prevent SQLite/Git corruption.
2. **Sync data** with `rsync -aHAX --numeric-ids` preserving container UIDs and group permissions (`2775`).
3. **Update IaC** — change `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `~/homelab-iac/playbooks/pihole.yml`, then verify with `ansible-playbook ... --check --diff`.
4. **Apply and verify** the playbook on the target node.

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

The service includes at least a Python parser (`parsers/py_parser.py` via stdlib `ast`) that extracts structural information from source files. The output — AST summaries, web contract maps, and config key maps — is consumed by Raphael's editing tools to understand codebases without loading full file contents into context.

---

## How They Wire Together

| Component | Host | Port | Role |
| :--- | :--- | :--- | :--- |
| **OtterWiki** | Wiki host (via DNS `wiki.home`) | 80 (via Caddy reverse proxy) | Human-readable documentation |
| **raphael-mapper** | `orin-nano` | `8003` | AST/code inspection for editing pipeline |
| **raphael-rag** | `orin-nano` | `8002` (FastAPI), Qdrant on `6333` | Semantic search providing context to curation |
| **LLM (ORIN_LLM_URL)** | `orin-nano` | Varies | Synthesis engine for wiki page generation |

The curation daemon (`curate_wiki`) orchestrates the full loop: it detects code changes in Git, queries `raphael-rag` for relevant context, synthesizes documentation via the LLM, and publishes results to OtterWiki through `wiki_write`. Meanwhile, `raphael-mapper` operates independently as a code-inspection service, providing Raphael with compact structural understanding of any repository during active editing sessions.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 20:28 UTC.*
