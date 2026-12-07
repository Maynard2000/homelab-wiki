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

- **State tracking:** The daemon stores the last-seen SHA for both `homelab-iac` and `lab-runner` repos. On each cycle it calls `git_changed_files()` to diff from the stored SHA to `HEAD`, collecting up to 50 pending files.
- **User-awareness:** `is_user_busy()` checks whether the web UI has active tasks or the user was active within the last 20 seconds, pausing background work to avoid contention.
- **Remote page listing:** `_list_remote_pages()` SSHes into the wiki host and runs `find` to enumerate all `.md` files up to 4 levels deep.
- **Home page generation:** `_update_home()` rebuilds the wiki landing page with a timestamped table organized by "tracks" (logical groupings of related slugs).
- **Actions:** The tool supports `status`, `step`, `reorganize`, `pause`, `resume`, and `prune` via its `action` argument.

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

1. **Python** (`parsers/py_parser.py` via stdlib `ast`): Extracts functions, classes, imports, and decorators from `.py` files.
2. **Web Contract Map:** Identifies API endpoints, routes, and HTTP contracts across the codebase.
3. **Config Key Map:** Extracts configuration variable names and their locations.

The service is stateless — it receives a repo path or file content, parses it, and returns structured JSON. No database or persistent storage is involved.

---

## How They Wire Together

```
┌─────────────────────────────────────────────────────────┐
│  orin-nano (192.168.1.116)                              │
│                                                         │
│  ┌──────────────────┐       ┌────────────────────────┐  │
│  │ raphael-rag      │       │ raphael-mapper         │  │
│  │ FastAPI :8002    │       │ FastAPI :8003          │  │
│  │ Qdrant :6333     │       │ systemd unit           │  │
│  └────────┬─────────┘       └───────────┬────────────┘  │
│           │                             │                │
└───────────┼─────────────────────────────┼────────────────┘
            │                             │
            ▼                             ▼
┌───────────────────────────────────────────────────────────┐
│  agx-orin (lab-runner host)                               │
│                                                           │
│  curate_wiki.py ──► _wiki_planner.py                     │
│       │                    │                              │
│       │   query_rag()      │  git_changed_files()        │
│       │   POST :8002/search│  git log diff               │
│       │                    │                              │
│       ▼                    ▼                              │
│  wiki_write.py ──► SSH ──► /opt/otterwiki/app-data/      │
│                                   repository              │
└───────────────────────────────────────────────────────────┘
            │
            ▼
┌────────────────────┐
│  wiki host         │
│  OtterWiki Docker  │
│  http://wiki.home  │
└────────────────────┘
```

**Data flow summary:**

1. **raphael-rag** (port `8002`, Qdrant on `6333`) provides semantic search over indexed homelab knowledge. The `_wiki_planner` queries it via `POST {RAG_URL}/search` to gather context for wiki page synthesis.
2. **raphael-mapper** (port `8003`) provides AST-level code inspection. When Raphael needs to understand a file's structure before editing, it calls the mapper instead of reading the full file — saving tokens.
3. **wiki_write** publishes synthesized content to OtterWiki via SSH + Git commit.
4. **curate_wiki** orchestrates the full loop: detect changes → gather context (RAG + mapper) → synthesize with LLM → publish.

---

## Migration Runbook (OtterWiki)

When migrating OtterWiki between nodes, the documented procedure is:

1. Stop the container on the source (`docker-compose -f /opt/otterwiki/docker-compose.yml down`) to prevent SQLite/Git corruption.
2. Sync `/opt/otterwiki/app-data/` with `rsync -aHAX --numeric-ids` preserving container UIDs and group permissions (`2775`).
3. Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `~/homelab-iac/playbooks/pihole.yml`, then verify with `ansible-playbook ... --check --diff` before applying.
4. Start the container on the target and confirm `http://wiki.home` resolves and serves content.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:38 PM EST.*
