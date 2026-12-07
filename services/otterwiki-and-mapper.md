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

- **State tracking:** The daemon records `iac_sha` and `runner_sha` (HEAD commits of both repos). On each cycle it calls `git_changed_files()` to diff from the last-known SHA to HEAD, collecting up to 50 pending files.
- **User-awareness:** `is_user_busy()` checks whether any active web tasks exist or whether the user has interacted within the last 20 seconds. If busy, the daemon yields.
- **Remote page listing:** `_list_remote_pages()` SSHes into the wiki host and runs `find . -maxdepth 4 -name '*.md'` to enumerate all existing pages.
- **Home page generation:** `_update_home()` rebuilds the wiki homepage with a timestamped table of all tracked subjects, organized by taxonomy tracks.
- **Actions:** The tool accepts `status`, `step`, `reorganize`, `pause`, `resume`, and `prune` actions. A `step` processes one subject at a time; `reorganize` triggers `_wiki_architect.optimize_taxonomy()` to restructure the wiki topology.

### Migration Runbook

Per `SKILLS.md`, migrating OtterWiki between nodes follows a four-step procedure:

1. Stop the container on the source (`docker-compose down`) to prevent SQLite/Git corruption.
2. Sync `/opt/otterwiki/app-data/` with `rsync -aHAX --numeric-ids` preserving container UIDs and group permissions (`2775`).
3. Update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verify with `ansible-playbook --check --diff`.
4. Apply the playbook on the target node.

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

The mapper includes at least a **Python parser** (`parsers/py_parser.py`) that uses the stdlib `ast` module to extract structure from Python source files. The service also produces a Web Contract Map and Config Key Map for broader project inspection.

### Role in the Editing Pipeline

When Raphael needs to understand a codebase before making changes, it calls raphael-mapper on port `8003` to get a compact structural summary. This avoids the token-expensive approach of reading entire files — the mapper distills a multi-file project into a few thousand tokens of AST and contract data that the LLM can reason over efficiently.

---

## How They Wire Together

| Component | Host | Port | Protocol | Role |
| :--- | :--- | :--- | :--- | :--- |
| OtterWiki | wiki host (via `WIKI_HOST`) | 80 (HTTP) | HTTP | Serves Markdown knowledge base |
| raphael-mapper | `orin-nano` (192.168.1.116) | 8003 | HTTP/REST | AST & contract inspection |
| raphael-rag | `orin-nano` | 8002 (API), 6333 (Qdrant) | HTTP/REST | Semantic search over homelab knowledge |
| LLM inference | `orin-nano` | via `ORIN_LLM_URL` | HTTP | Text synthesis for curation |

The data flow connecting them:

1. **Code changes** land in `homelab-iac` or `lab-runner` Git repos.
2. **`_wiki_planner`** detects changed files via `git log` diffing.
3. **`query_rag()`** sends a semantic query to `raphael-rag` (port 8002 on orin-nano) to retrieve relevant context chunks from Qdrant.
4. **`synthesize_subject()`** sends the gathered context to the LLM via `ORIN_LLM_URL` to generate updated Markdown.
5. **`wiki_write`** SSHes into the wiki host, writes the `.md` file into the Git-backed repo, and commits it.
6. **OtterWiki** serves the updated page at `http://wiki.home/<slug>`.

Meanwhile, **raphael-mapper** operates independently on port 8003, invoked on-demand when Raphael's editing pipeline needs structural code intelligence before making changes to any repository.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 08:51 AM EST.*
