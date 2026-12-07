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

- **State tracking:** The daemon records the last-processed SHA for both `homelab-iac` and `lab-runner` repos. On each cycle it calls `git_changed_files()` to diff new commits against the stored SHA, building a `pending_files` list (capped at 50 entries).
- **User-awareness:** `is_user_busy()` checks whether any active web tasks are running or whether the user has been active within the last 20 seconds, pausing curation to avoid contention.
- **Remote page listing:** `_list_remote_pages()` SSHes into the wiki host and runs `find` to enumerate all `.md` files up to 4 levels deep, giving the planner a full inventory of existing pages.
- **Home page regeneration:** `_update_home()` rebuilds the wiki's `home.md` index page with a timestamped header, organized into tracks (sections) with tables linking each topic slug to its page.

The planner (`_wiki_planner.py`) also provides a `_service_subjects()` function that maps known service slugs to their relevant source files and RAG queries, ensuring the curation daemon knows which pages to regenerate when specific files change.

---

## Raphael AST Repo Mapper (`raphael-mapper`)

### What It Is

`raphael-mapper` is a stateless FastAPI microservice deployed on `orin-nano` that parses source repositories on the fly into an **Abstract Syntax Tree (AST)**, **Web Contract Map**, and **Config Key Map**. It enables Raphael's **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files.

### Deployment Details

| Aspect | Detail |
| :--- | :--- |
| **Target Host** | `orin-nano` (`ORIN_NANO_HOST="192.168.1.116"`) |
| **Port** | `MAPPER_PORT="8003"` |
| **Install Directory** | `/opt/raphael-mapper` (isolated Python `venv`) |
| **System User** | `raphael` (unprivileged system account, `nologin`) |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |

### Supported Parsers

The mapper includes at least a **Python parser** (`parsers/py_parser.py`) that leverages the stdlib `ast` module to extract structure from Python source files. The service also produces a Web Contract Map and Config Key Map, though full parser details beyond the Python module are not enumerated in the available documentation.

---

## How They Wire Together

| Component | Host | Port | Role |
| :--- | :--- | :--- | :--- |
| **OtterWiki** | Wiki host (via `WIKI_HOST`) | 80 (Docker) | Serves Markdown knowledge base at `http://wiki.home` |
| **raphael-mapper** | `orin-nano` (`192.168.1.116`) | `8003` | AST/contract inspection for code-editing pipeline |
| **raphael-rag** | `orin-nano` | `8002` (FastAPI), Qdrant on `6333` | Vector search providing context to the curation pipeline |
| **LLM (inference)** | `orin-nano` | `ORIN_LLM_URL` | Synthesizes wiki content from RAG hits + source diffs |

The data flow connecting these services:

1. **Code changes** land in `homelab-iac` or `lab-runner` Git repos.
2. **`curate_wiki`** detects changes via `git log` diffing.
3. **`_wiki_planner`** queries **raphael-rag** (`RAG_URL` → `orin-nano:8002/search`) for relevant context from the knowledge base.
4. The planner synthesizes content using the LLM at `ORIN_LLM_URL`.
5. **`wiki_write`** SSHes into the wiki host, writes the `.md` file into the Git-backed repository, and commits it.
6. **OtterWiki** serves the updated page at `http://wiki.home`.

Meanwhile, **raphael-mapper** operates independently on port `8003`, providing on-demand AST analysis when Raphael's editing tools need to inspect code structure without loading full files into context.

---

## Migration Runbook (OtterWiki)

When migrating OtterWiki between nodes, the documented procedure is:

1. **Stop the container** on the source (`docker-compose -f /opt/otterwiki/docker-compose.yml down`) to prevent SQLite/Git corruption.
2. **Sync data** with `rsync -aHAX --numeric-ids` preserving container UIDs and group permissions (`2775`).
3. **Update IaC** — change `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `~/homelab-iac/playbooks/pihole.yml`, then verify with `ansible-playbook ... --check --diff`.
4. **Apply and verify** the playbook on the new node.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:26 AM EST.*
