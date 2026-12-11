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

### How Content Gets Written

Raphael writes wiki pages via the **`wiki_write`** tool. The flow:

1. **Input validation** — `lint_wiki_path()` sanitizes the page slug; `lint_markdown()` enforces a minimum of 10 characters.
2. **Base64 encoding** — The Markdown body is base64-encoded to survive SSH transport safely.
3. **Remote SSH execution** — A single shell command is sent over SSH to the wiki host:
   - `mkdir -p` creates any subdirectories.
   - `base64 -d` decodes and writes the `.md` file.
   - `git add` + `git commit` (author: `Raphael <raphael@homelab.local>`) commits the change.
4. **Result** — The page is live at `http://wiki.home/<path>` immediately.

### Automated Curation (`curate_wiki`)

The **`curate_wiki`** tool runs a continuous low-priority loop that:

- **Discovers new subjects** by diffing Git HEADs in `homelab-iac` and `lab-runner` repos (`git_changed_files`).
- **Queries RAG** (`raphael-rag` on port `8002`) for relevant context snippets.
- **Synthesizes pages** using the LLM (preferring `agx-orin`, falling back to `z170n` via health-check).
- **Tracks state** in `~/.cache/raphael_wiki_state.json` — storing pending files, last-curated slugs, and a cursor for incremental processing.
- **Respects user activity** — pauses curation when the user has active tasks (`is_user_busy()` checks `web.TASKS` and a 20-second idle window).
- **Updates the home page** with a timestamped index of all curated subjects.

---

## `raphael-mapper` (Port `8003`)

### What It Is

A stateless FastAPI microservice that parses source code repositories on the fly. Instead of reading entire files (which can cost 10k+ tokens), the mapper produces compact structural summaries:

- **AST (Abstract Syntax Tree)** — Python source parsed via the stdlib `ast` module (`parsers/py_parser.py`), extracting classes, functions, imports, and signatures.
- **Web Contract Map** — Extracts API endpoint definitions and their expected request/response shapes.
- **Config Key Map** — Surfaces configuration keys and their locations across files.

This enables Raphael's **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using ~1.5k–3k tokens.

### Deployment Details

| Aspect | Detail |
| :--- | :--- |
| **Target Host** | `agx-orin` (`192.168.1.116`) |
| **Port** | `8003` |
| **Install Directory** | `/opt/raphael-mapper` (isolated Python `venv`) |
| **System User** | `raphael` (unprivileged, `nologin`) |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |

### How It Fits Into the Data Flow

1. **Raphael's tool layer** calls `raphael-mapper` via HTTP on `192.168.1.116:8003`.
2. The mapper parses the requested repo/file and returns a structured summary.
3. The summary is injected into the LLM prompt, replacing full file contents — dramatically reducing token usage.
4. The mapper is **stateless**: no database, no cache. Each request is independent.

---

## Co-Located Service Map (Wiki Host)

All services below are detected as `running` on the same host:

| Service | Port | State |
| :--- | :--- | :--- |
| `otterwiki` | `8080` | running |
| `raphael-mapper` | `8003` | running |
| `raphael-router` | `8085` | running |
| `raphael-tts` | `8880` | running |
| `raphael-stt` | `8001` | running |
| `raphael-rag` | `8002` | running |
| `qdrant` | `6333` | running |
| `nfs-server` | `2049` | running |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
| :--- | :--- | :--- |
| **AST** | Abstract Syntax Tree | The core output of `raphael-mapper`. A tree representation of source code structure — lets Raphael understand code without reading every line. |
| **API** | Application Programming Interface | The HTTP interface `raphael-mapper` exposes; also the "Web Contract Map" it extracts from repos. |
| **CLI** | Command-Line Interface | The `git` commands executed remotely via SSH during wiki writes. |
| **Docker** | — | Container runtime hosting OtterWiki; provides isolation from the host OS. |
| **FastAPI** | — | The Python web framework powering `raphael-mapper`; chosen for async support and auto-generated docs. |
| **Git** | — | Version control for both the wiki content and the IaC/runner repos; every wiki write produces a commit

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:55 AM EST.*
