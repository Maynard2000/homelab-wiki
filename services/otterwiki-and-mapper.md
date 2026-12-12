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

Raphael writes wiki pages via the **`wiki_write`** tool, which:

1. Validates the page path and Markdown content (minimum 10 chars).
2. Base64-encodes the body and SSHes into the wiki host.
3. Creates the directory, writes the file, then runs `git add` + `git commit` as user `Raphael <raphael@homelab.local>`.
4. Returns the published URL (e.g., `http://wiki.home/services/otterwiki`).

### Automated Curation (`curate_wiki`)

The **`curate_wiki`** tool runs a continuous low-priority learner loop:

- **Discovery:** Tracks `git_changed_files` across `homelab-iac` and `lab-runner` repos, building a pending-files queue (max 50).
- **RAG enrichment:** Queries the RAG service (`raphael-rag`, port `8002`) for context on each subject.
- **LLM synthesis:** Picks a healthy LLM endpoint — tries `agx-orin` first, falls back to `z170n` — to generate page content.
- **State tracking:** Persists progress to `~/.cache/raphael_wiki_state.json` (paused flag, last curated SHA, cursor position, tracks).
- **User-awareness:** Pauses curation when the user is actively running tasks (checks `web.TASKS` and a 20-second idle window).
- **Home page:** Auto-generates `index.md` with a timestamped header and organized subject tracks.

---

## `raphael-mapper` (AST Repo Mapper)

### What It Is

A stateless FastAPI microservice that parses source code on the fly. Instead of reading entire files (which burns tokens), Raphael's **Scout & Surgeon** pipeline calls the mapper to get a compact structural summary: ~1.5k–3k tokens per file.

### Supported Parsers

1. **Python** (`parsers/py_parser.py` via stdlib `ast`): Extracts classes, functions, imports, decorators, and docstrings from the AST.
2. **Web Contract Map:** Identifies API endpoints, routes, and HTTP method bindings.
3. **Config Key Map:** Extracts configuration keys and their default values from YAML/INI files.

### Deployment Details

| Aspect | Detail |
| :--- | :--- |
| **Target Host** | `agx-orin` (`192.168.1.116`) |
| **Port** | `8003` |
| **Install Directory** | `/opt/raphael-mapper` (isolated Python `venv`) |
| **System User** | `raphael` (unprivileged, `nologin`) |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |

### Data Flow

```
Raphael (lab-runner)
  → POST http://192.168.1.116:8003/parse
    → raphael-mapper (FastAPI)
      → AST / Contract / Config extraction
  ← JSON structural summary (~1.5k–3k tokens)
```

The mapper is **stateless** — no database, no caching. Each request parses the requested file or repo path and returns immediately.

---

## How They Wire Together

| Component | Port | Protocol |
| :--- | :--- | :--- |
| OtterWiki | `8080` | HTTP (web UI + Git-backed) |
| raphael-mapper | `8003` | HTTP (FastAPI JSON) |
| raphael-rag | `8002` | HTTP (vector search) |
| raphael-router | `8085` | HTTP (LLM routing) |
| raphael-tts | `8880` | HTTP (text-to-speech) |

**OtterWiki ↔ RAG sync:** Recent commits (`aafa184`, `dfe0085`) added OtterWiki pages to `sync_rag` and `sync Qdrant` on every commit. Deleted document paths are sent during incremental sync, keeping the vector store in sync with the wiki.

**Mapper ↔ Wiki curation:** The `_wiki_planner.py` module uses Python's `ast` module internally to scan tool files in `lab-runner/tools/`, extracting `TOOL_NAME`, `TOOL_DESC`, and function signatures — the same AST technique the mapper service uses, but applied locally for wiki subject discovery.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
| :--- | :--- | :--- |
| **AST** | Abstract Syntax Tree | Core data structure the mapper parses; also used locally by `_wiki_planner.py` to introspect tool signatures without executing code. |
| **RAG** | Retrieval-Augmented Generation | The `curate_wiki` tool queries the RAG service to enrich wiki pages with relevant context before LLM synthesis. |
| **TTS** | Text-to-Speech | `raphael-tts` (port `8880`) is co-located on the same host; enables voice output of wiki content or responses. |
| **STT** | Speech-to-Text | `raphael-stt` (port `8001`) runs on the same host, completing the voice I/O pair. |
| **KV-cache** | Key-Value Cache | In

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:26 AM EST.*
