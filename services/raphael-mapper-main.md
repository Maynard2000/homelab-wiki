# Raphael Mapper — AST Repo & Web Contract Mapper

## Overview

`raphael-mapper` is a **stateless FastAPI microservice** that acts as the mapping layer in Raphael's code-editing pipeline. It accepts a tarball of a source repository, parses all relevant files into an Abstract Syntax Tree (AST) map, Web Contract Map, and Config Key Map, then returns structured JSON plus LLM-ready Markdown. This lets Raphael's AI pipeline inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files.

---

## What Is Installed & Where

| Attribute | Value |
|---|---|
| **Target Host** | `orin-nano` (`192.168.1.116`) |
| **Port** | `8003` |
| **Install Directory** | `/opt/raphael-mapper` (isolated Python `venv`) |
| **System User** | `raphael` (unprivileged, `nologin`) |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |
| **Framework** | FastAPI v1.0.0 |

---

## Service Components & Their Roles

### 1. FastAPI Application (`main.py`)

The entrypoint. Exposes two endpoints:

- **`GET /health`** — Returns service status and current cache size. Quick liveness check:
  ```bash
  curl -s "http://192.168.1.116:8003/health"
  ```
- **`POST /map`** — Accepts a tarball upload of a repository, parses all relevant files, and returns a structured response containing the AST map, contract report, and LLM-ready Markdown.

### 2. Python Parser (`parsers/py_parser.py`)

Uses Python's stdlib `ast` module to extract:

- Classes and inheritance bases
- Sync/async function signatures with exact `start_line`–`end_line` spans
- FastAPI `@app`/`@router` HTTP route decorators
- Flags `PYTHON_SYNTAX_ERROR` if any file fails AST compilation

### 3. Web Parser (`parsers/web_parser.py`)

Handles three web technologies:

| Language | What It Extracts |
|---|---|
| **HTML** | Element IDs, classes, form actions, link targets |
| **CSS** | Selector names, media queries, custom properties |
| **JS** | Function declarations, `fetch`/`axios` calls, event listeners |

### 4. Config Parser (`parsers/config_parser.py`)

Parses `.json`, `.yml`, and `.yaml` files to extract key-value configuration pairs, enabling the contract report to surface environment-specific settings.

### 5. Contract Builder (`contract.py`)

Aggregates all parsed data into a **contract report** — a structured summary of routes, dependencies, and cross-file references. Also renders:

- `render_markdown()` — LLM-ready Markdown of the full AST map
- `render_config_section()` — Appended config key summary

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) provisions the service on `orin-nano`:
   - Creates `/opt/raphael-mapper` with an isolated Python `venv`
   - Copies source files (`main.py`, `parsers/`, `contract.py`)
   - Installs dependencies (FastAPI, uvicorn)
   - Writes and enables `raphael-mapper.service`

2. **Systemd unit** (`raphael-mapper.service`) runs uvicorn bound to port `8003`, restarting on failure.

### Data Flow (Request Lifecycle)

1. Client sends `POST /map` with a `.tar.gz` archive of a repository.
2. `main.py` computes a **SHA-256 digest** of the raw bytes for cache lookup.
3. **Cache hit** → returns the stored response immediately (with `cache_hit: true`).
4. **Cache miss** → iterates tarball members, skipping `.git`, `__pycache__`, `venv`, `node_modules`, dotfiles, and non-code extensions.
5. Each file is dispatched to the appropriate parser (`.py` → `py_parser`, `.html` → `web_parser`, etc.).
6. `build_contract_report()` aggregates results; `render_markdown()` produces LLM-ready output.
7. Response is stored in an **LRU cache** (max 16 entries, `OrderedDict`-based eviction).

### Key Design Decisions

- **Stateless & cache-only**: No database. The in-memory LRU cache (16 entries) avoids re-parsing identical repos but is lost on restart.
- **Extension whitelist**: Only `.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml` are processed — all other files are ignored.
- **Error-tolerant decoding**: Files are decoded with `errors="replace"` to prevent a single bad encoding from crashing the entire parse.
- **Tar safety**: Uses `tarfile.open(mode="r:*")` for auto-detection of compression; raises HTTP 400 on malformed archives.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:17 PM EST.*
