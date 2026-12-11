# Service Deep-Dive: OtterWiki & AST Repo Mapper

## Overview

Two services power the homelab's knowledge and code-intelligence layers. **OtterWiki** is the living documentation hub at `http://wiki.home` — a Dockerized Markdown wiki backed by Git. **`raphael-mapper`** is a stateless FastAPI microservice that parses source repositories into an Abstract Syntax Tree (AST), Web Contract Map, and Config Key Map, enabling token-efficient code inspection (~1.5k–3k tokens instead of full-file reads).

---

## Node Inventory

| Node (`IP`) | Role |
| :--- | :--- |
| `wiki host` (`WIKI_HOST`) | OtterWiki container |
| `agx-orin` (`192.168.1.116`) | LLM inference, mapper host |
| `z170n` (`192.168.1.103`) | Embedding model serving |
| `sandbox` (`192.168.1.99`) | Vector store & indexer |

---

## OtterWiki (`http://wiki.home`)

### What It Is

A Dockerized Markdown wiki serving as the homelab's documentation layer. Content lives as `.md` files in a Git-backed repository at `/opt/otterwiki/app-data/repository` on the host, with a SQLite database for metadata.

### Deployment Details

| Aspect | Detail |
| :--- | :--- |
| **Ansible Playbook** | `~/homelab-iac/playbooks/otterwiki.yml` |
| **Compose file** | `/opt/otterwiki/docker-compose.yml` |
| **Data directory** | `/opt/otterwiki/app-data/` (bind-mounted) |
| **Git repo path** | `/opt/otterwiki/app-data/repository` |
| **Permissions** | Group `2775` (setgid) on app-data |

### Service Registration

OtterWiki runs as a systemd-managed service on port **8080**:

- **Unit:** `otterwiki.service`
- **Port:** `8080`
- **State:** `enabled`

Other co-located services on the same host:

- **`raphael-mapper.service`** — port `8003`, enabled
- **`raphael-router.service`** — port `8085`, enabled
- **`raphael-tts.service`** — port `8880`, enabled

### Wiki Toolchain (`lab-runner/tools/`)

Raphael interacts with OtterWiki through a suite of Python tools that communicate over SSH:

- **`wiki_write.py`** — Creates or updates Markdown pages. Lints the path and content, base64-encodes the body, SSHes into the wiki host, writes the file into the Git repo, and commits with author `Raphael <raphael@homelab.local>`.
- **`wiki_read.py`** — Reads page content from the remote repository.
- **`wiki_manage.py`** — Manages wiki structure and operations.
- **`curate_wiki.py`** — The orchestration layer. Discovers new subjects from Git diffs and RAG hits, curates pages with TLA/concept learning sections, and can reorganize wiki topology. It tracks state in `~/.cache/raphael_wiki_state.json`, monitors `homelab-iac` and `lab-runner` for new commits via `git_changed_files()`, and queries the RAG service (`raphael-rag` on port `8002`) for context. It respects a user-busy check to avoid competing with active tasks.
- **`_wiki_planner.py`** — The planning engine. Picks a healthy LLM endpoint (tries `agx-orin` first, falls back to `z170n`), reads source files safely with secret redaction, builds tool tables by AST-parsing `lab-runner/tools/*.py`, and synthesizes wiki subjects from Ansible playbooks and service manifests.

### Data Flow: How It All Connects

1. **Git change detected** → `curate_wiki` calls `_refresh_pending_commits()` which diffs `homelab-iac` and `lab-runner` HEADs against stored SHAs.
2. **Subject synthesis** → `_wiki_planner` reads changed files, queries `raphael-rag` (`POST /search`) for relevant context, and picks an LLM to draft content.
3. **Page publication** → `wiki_write` lints, base64-encodes, SSHes to the wiki host, writes the `.md` file, and runs `git add` + `git commit`.
4. **RAG sync** → Recent commits (`aafa184`, `dfe0085`) added OtterWiki to `sync_rag` and `sync Qdrant` on every commit, including deleted document paths during incremental sync. This keeps the vector store at `sandbox` (`192.168.1.99`, port `6333`) current.

---

## Raphael AST Repo Mapper (`raphael-mapper`)

### What It Is

A stateless FastAPI microservice that parses source repositories on the fly into structured maps. It enables Raphael's **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files.

### Deployment Details

| Aspect | Detail |
| :--- | :--- |
| **Target Host** | `agx-orin` (`192.168.1.116`) |
| **Port** | `8003` |
| **Install Directory** | `/opt/raphael-mapper` (isolated `venv`) |
| **System User** | `raphael` (unprivileged, `nologin`) |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |

### Supported Parsers

- **Python** (`parsers/py_parser.py` via stdlib `ast`) — Extracts imports, classes, functions, and call graphs.
- **Web Contract Map** — Parses route definitions and API contracts.
- **Config Key Map** — Extracts configuration keys and their usage sites.

### How the Mapper Fits In

When Raphael needs to understand a codebase before editing, it calls `raphael-mapper` instead of reading raw files. The mapper returns a compact AST summary, drastically reducing token consumption. This is critical for the **4-phase state machine** (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) that governs all mutating operations, as described in recent commit `3b90bcc`.

---

## Co-Located Service Summary

All services registered in `profile_infra.yaml` on the wiki host:

| Service | Port | Unit |
| :--- | :--- | :--- |
| `otterwiki` | `8080` | `otterwiki.service` |
| `raphael-mapper` | `8003` | `raphael-mapper.service` |
| `raphael-router` | `8085` | `raphael-router.service` |
| `raphael-tts` | `8880` | `raphael-tts.service` |

Detected running services (same host):

| Service | Port |
| :--- | :--- |
| `nfs-server` | `2049` |
| `qdrant` | `6333` |
| `raphael-stt` | `8001` |
| `raphael-rag` | `8002` |
| `raphael-mapper` | `8003` |
| `otterwiki` | `8080` |
| `raphael-router` | `8085` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
| :--- | :--- | :--- |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:10 AM EST.*
