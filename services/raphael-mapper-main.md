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
| **HTML** | Element tags, IDs, classes, `src`/`href` attributes |
| **CSS** | Selectors, property declarations, media queries |
| **JavaScript** | Function declarations, `fetch`/`axios` calls, DOM queries |

### 4. Config Parser (`parsers/config_parser.py`)

Parses `.json`, `.yml`, and `.yaml` files into a flat key-value map. This produces the **Config Key Map** — a compact inventory of every configuration knob in the repo.

### 5. Contract Builder (`contract.py`)

Merges all parsed output into a unified **Contract Report**:

- `build_contract_report(parsed)` — Cross-references Python routes, HTML forms, JS fetch calls, and config keys to produce a dependency graph of the codebase.
- `render_markdown(parsed, contract)` — Generates LLM-ready Markdown summarizing the entire repo structure.
- `render_config_section(parsed)` — Appends a dedicated config-key section to the Markdown output.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) copies the source tree to `/opt/raphael-mapper` on `orin-nano`.
2. A Python `venv` is created and FastAPI + Uvicorn are installed.
3. The systemd unit `raphael-mapper.service` is registered and started, binding to port **8003**.

### Request Data Flow

```
Client (tarball) ──► POST /map
                        │
                        ▼
                  SHA-256 hash check
                  ┌─ Cache hit? ──► Return cached JSON
                  └─ Miss ──► Extract tar members
                                │
                                ▼
                        File-type dispatch
                        ┌───────────────────────┐
                        │ .py   → py_parser     │
                        │ .html → web_parser    │
                        │ .css  → web_parser    │
                        │ .js   → web_parser    │
                        │ .yml/.json → config   │
                        └───────────────────────┘
                                │
                                ▼
                        build_contract_report()
                        render_markdown()
                                │
                                ▼
                        JSON response + cache store
```

### In-Memory Cache

The service maintains an `OrderedDict`-based LRU cache (max **16 entries**) keyed by the SHA-256 hash of the uploaded tarball. Repeated submissions of the same archive return instantly with `"cache_hit": true`.

### Ignored Directories

The mapper skips `.git`, `__pycache__`, `venv`, `.venv`, `node_modules`, `.pytest_cache`, `.mypy_cache`, and any dot-prefixed directories during tarball traversal.

### Accepted File Extensions

Only `.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, and `.yaml` files are parsed. All other files in the tarball are silently skipped.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:49 AM EST.*
