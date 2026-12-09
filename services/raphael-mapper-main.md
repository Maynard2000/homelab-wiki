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

Parses `.json`, `.yml`, and `.yaml` files to extract key-value configuration pairs, enabling the pipeline to understand project settings without reading full config files.

### 5. Contract Builder (`contract.py`)

Three key functions:

- **`build_contract_report(parsed)`** — Cross-references all parsed data to produce a structured contract: which routes exist, which templates they reference, which CSS classes are used, and any mismatches (e.g., a route references a template that doesn't exist).
- **`render_markdown(parsed, contract)`** — Converts the full parsed output into compact, LLM-ready Markdown for token-efficient prompting.
- **`render_config_section(parsed)`** — Appends a config summary section to the Markdown output.

---

## How It Is Deployed & Wired Together

### Deployment Flow

The Ansible playbook `deploy_mapper.yml` handles provisioning:

1. Creates `/opt/raphael-mapper` with the `raphael` user as owner
2. Sets up an isolated Python `venv` and installs FastAPI + uvicorn
3. Copies application source files (`main.py`, `parsers/`, `contract.py`)
4. Writes the `raphael-mapper.service` systemd unit
5. Enables and starts the service

### Systemd Unit

The `raphael-mapper.service` runs uvicorn bound to `0.0.0.0:8003`, restarts on failure, and runs as the unprivileged `raphael` user.

### Request Data Flow

```
Tarball Upload → POST /map
  → SHA-256 digest computed
  → Cache check (OrderedDict, max 16 entries)
  → If miss: iterate tar members
    → Skip .git, __pycache__, venv, node_modules, dotfiles
    → Filter by extension: .py, .html, .htm, .css, .js, .json, .yml, .yaml
    → Dispatch to appropriate parser
  → build_contract_report() cross-references all parsed data
  → render_markdown() + render_config_section() produce LLM text
  → Return JSON: {sha256, cache_hit, files_parsed, contract, parsed, markdown}
```

### Caching Strategy

An `OrderedDict`-based LRU cache (max 16 entries) keyed by SHA-256 of the raw tarball bytes. On cache hit, the response is returned immediately with `cache_hit: true`, avoiding re-parsing. Eviction uses `popitem(last=False)` to drop the oldest entry.

### Ignored Paths

The mapper skips these directories during tarball traversal:

- `.git`, `__pycache__`, `venv`, `.venv`, `node_modules`, `.pytest_cache`, `.mypy_cache`
- Any path component starting with `.` (dotfiles/dot-directories)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:43 AM EST.*
