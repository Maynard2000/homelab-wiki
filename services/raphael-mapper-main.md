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
| **HTML** | Structural elements, IDs, classes, links |
| **CSS** | Selectors, properties, media queries |
| **JS** | Functions, exports, DOM references |

### 4. Config Parser (`parsers/config_parser.py`)

Parses `.json`, `.yml`, and `.yaml` files to build a **Config Key Map** — a flat inventory of all configuration keys and their values across the repository.

### 5. Contract Builder (`contract.py`)

Assembles the final outputs:

- **`build_contract_report()`** — Merges all parsed data into a unified contract report (routes, classes, config keys, web elements).
- **`render_markdown()`** — Produces LLM-ready Markdown from the parsed data and contract.
- **`render_config_section()`** — Appends a dedicated config summary section.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) provisions the service on `orin-nano`:
   - Creates `/opt/raphael-mapper` with an isolated Python `venv`
   - Copies application source files (`main.py`, `contract.py`, `parsers/`)
   - Installs dependencies (FastAPI, uvicorn, BeautifulSoup, etc.)
   - Sets ownership to the `raphael` system user
   - Writes and enables `raphael-mapper.service` via systemd

2. **Systemd unit** (`raphael-mapper.service`) manages the process lifecycle — starts uvicorn serving the FastAPI app on port `8003`, restarts on failure.

### Data Flow

```
Client (Raphael AI)
  │
  │  POST /map  (tarball of repo)
  ▼
FastAPI (port 8003)
  │
  ├── SHA-256 hash of tarball → cache lookup
  │     └── HIT → return cached response instantly
  │     └── MISS → parse ↓
  │
  ├── Extract tar → iterate files
  │     ├── .py  → py_parser   → AST map
  │     ├── .html/.htm → web_parser → HTML map
  │     ├── .css → web_parser  → CSS map
  │     ├── .js  → web_parser  → JS map
  │     └── .json/.yml/.yaml → config_parser → Config map
  │
  ├── build_contract_report() → unified contract
  ├── render_markdown() + render_config_section() → LLM text
  │
  └── Return JSON response (contract + parsed + markdown)
```

### Caching

- An `OrderedDict`-based LRU cache holds up to **16 entries** keyed by SHA-256 of the uploaded tarball.
- Cache hits return instantly with `"cache_hit": true`.
- Eviction is FIFO (oldest entry dropped when capacity exceeded).

### Ignored Paths

The mapper skips files inside `.git`, `__pycache__`, `venv`, `.venv`, `node_modules`, `.pytest_cache`, `.mypy_cache`, and any dot-prefixed directories — keeping the map focused on source code.

### Supported File Extensions

- `.py` — Python AST parsing
- `.html`, `.htm` — HTML structure extraction
- `.css` — CSS selector/property mapping
- `.js` — JavaScript function/export analysis
- `.json`, `.yml`, `.yaml` — Config key inventory

---

## Quick Verification

```bash
# Health check
curl -s http://192.168.1.116:8003/health

# Map a repo (example)
tar czf /tmp/repo.tar.gz -C /path/to/project .
curl -s -X POST http://192.168.1.116:8003/map \
  -F "archive=@/tmp/repo.tar.gz" | jq '.contract'

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:38 AM EST.*
