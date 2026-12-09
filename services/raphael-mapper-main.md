# Raphael Mapper — AST Repo & Web Contract Mapper

## Overview

`raphael-mapper` is a stateless FastAPI microservice that serves as the **mapping layer** in Raphael's code-editing pipeline. It accepts a tarball of a source repository, parses all relevant files into an Abstract Syntax Tree (AST) map, Web Contract Map, and Config Key Map, then returns a structured JSON response plus LLM-ready Markdown. This lets Raphael's AI pipeline inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files.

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
| **HTML** | Element tags, IDs, classes, `src`/`href` references |
| **CSS** | Selectors, property declarations, media queries |
| **JavaScript** | Function declarations, `fetch`/`axios` calls, DOM queries |

### 4. Config Parser (`parsers/config_parser.py`)

Parses `.json`, `.yml`, and `.yaml` files to build a **Config Key Map** — a flat dictionary of all configuration keys and their values across the repo.

### 5. Contract Builder (`contract.py`)

Assembles the final outputs:

- **`build_contract_report()`** — Merges all parsed data into a unified contract report (routes, classes, endpoints, config keys).
- **`render_markdown()`** — Produces LLM-ready Markdown summarizing the repo structure.
- **`render_config_section()`** — Appends a dedicated config key/value section to the Markdown.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) pushes the source to `/opt/raphael-mapper`, creates an isolated Python `venv`, installs FastAPI + uvicorn, and writes the systemd unit file.
2. **Systemd** (`raphael-mapper.service`) runs uvicorn bound to `0.0.0.0:8003` under the `raphael` user.
3. The service is enabled at boot and auto-restarts on failure.

### Request Data Flow

1. Client sends `POST /map` with a `.tar.gz` archive of a repo.
2. `main.py` computes a **SHA-256 digest** of the raw bytes.
3. **Cache check** — if the digest exists in the in-memory LRU cache (max 16 entries), the cached response is returned immediately with `cache_hit: true`.
4. On cache miss, the tarball is extracted in-memory. Files are filtered by extension (`.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml`) and directory (`.git`, `node_modules`, `venv`, etc. are skipped).
5. Each file is dispatched to the appropriate parser.
6. Results are merged into a contract report and rendered as Markdown.
7. The full response (parsed data + contract + Markdown) is cached and returned as JSON.

### Key Design Decisions

- **Stateless & ephemeral** — no database; the LRU cache is in-process memory only, capped at 16 entries.
- **In-memory tarball extraction** — archives are never written to disk, reducing I/O and cleanup concerns.
- **Extension-based routing** — only recognized file types are parsed; everything else is silently skipped.
- **Dotfile exclusion** — any path component starting with `.` is skipped, keeping hidden config and VCS metadata out of the map.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:56 AM EST.*
