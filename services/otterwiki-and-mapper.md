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

- **State tracking:** The daemon records `iac_sha` and `runner_sha` (HEAD commits of both repos). On each cycle it calls `git_changed_files()` to diff from the last known SHA to HEAD, collecting up to 50 pending files.
- **User-awareness:** `is_user_busy()` checks whether the web UI has active tasks or the user interacted within the last 20 seconds. If busy, the daemon yields.
- **Remote page listing:** `_list_remote_pages()` SSHes into the wiki host and runs `find` to enumerate all `.md` files up to 4 levels deep, giving the planner a full inventory of existing pages.
- **Home page generation:** `_update_home()` rebuilds the wiki's landing page with a timestamped table organized by "tracks" (logical groupings of related slugs), so the index stays current as pages are added or pruned.
- **Actions:** The tool accepts `status`, `step`, `reorganize`, `pause`, `resume`, and `prune` — giving the operator fine-grained control over the background learner.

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

1. **Python** (`parsers/py_parser.py` via stdlib `ast`): Extracts imports, class/function signatures, decorators, and module-level assignments.
2. **Web Contract checks:** Maps HTTP routes, middleware, and inter-service call patterns.
3. **Config Key Map:** Surfaces environment variables and configuration keys across files so Raphael can trace data flow without reading full source.

---

## How They Wire Together

```
┌─────────────────────────────────────────────────────────────┐
│  agx-orin (lab-runner host)                                 │
│                                                             │
│  curate_wiki.py ──SSH──▶ wiki_write.py ──SSH──▶ wiki host  │
│       │                                           │          │
│       │  git_changed_files()                     │          │
│       │  query_rag() ──HTTP──▶ raphael-rag:8002 │          │
│       │  LLM synth ──HTTP──▶ ORIN_LLM_URL       │          │
│       ▼                                           ▼          │
│  _wiki_planner.py                     OtterWiki (Docker)    │
│                                       /opt/otterwiki/        │
│                                       app-data/repository    │
└─────────────────────────────────────────────────────────────┘
                          │
                          │ HTTP :8003
                          ▼
┌──────────────────────────────────────────┐
│  orin-nano (192.168.1.116)              │
│                                          │
│  raphael-mapper.service (FastAPI/venv)  │
│  /opt/raphael-mapper                    │
│  AST · Web Contract · Config Key Map    │
└──────────────────────────────────────────┘
```

**Data flow summary:**

1. **Code inspection:** When Raphael needs to understand a codebase, it calls `raphael-mapper` on port `8003`. The mapper returns a compact AST/contract summary (~1.5k–3k tokens) instead of raw file contents.
2. **Wiki curation:** `curate_wiki` detects Git changes, queries `raphael-rag` (port `8002`) for semantic context, synthesizes prose via the LLM, then publishes via `wiki_write` over SSH.
3. **Wiki serving:** OtterWiki's Docker container bind-mounts `/opt/otterwiki/app-data/`, reads the Git-backed Markdown repo, and serves pages at `http://wiki.home`. DNS is managed via Pi-hole with the upstream IP configured in `pihole.yml`.

Both services are fully Ansible-managed — no manual setup. Changes to either service's configuration are themselves tracked in `homelab-iac`, which means the curation pipeline can detect and document its own infrastructure changes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:18 AM EST.*
