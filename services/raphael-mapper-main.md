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

Parses `.json`, `.yml`, and `.yaml` files to build a **Config Key Map** — a flat inventory of all configuration keys and their values across the repository.

### 5. Contract Builder (`contract.py`)

Three key functions:

- **`build_contract_report(parsed)`** — Cross-references all parsed data to produce a structured contract: which routes exist, which templates they reference, which CSS classes are used, and any mismatches (e.g., a route references a template that doesn't exist).
- **`render_markdown(parsed, contract)`** — Converts the full parse output into compact, LLM-ready Markdown.
- **`render_config_section(parsed)`** — Appends a config key summary section to the Markdown.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) creates `/opt/raphael-mapper`, sets up an isolated Python `venv`, installs FastAPI + uvicorn, and copies the application code.
2. A **systemd unit** (`raphael-mapper.service`) runs uvicorn bound to `0.0.0.0:8003` under the `raphael` user.
3. The service is enabled at boot and auto-restarts on failure.

### Request Data Flow

```
Tarball Upload → POST /map
  → SHA-256 digest computed
  → Cache check (LRD eviction, max 16 entries)
  → Tar extracted in-memory (BytesIO)
  → Files filtered by extension (.py, .html, .css, .js, .json, .yml, .yaml)
  → Ignored dirs: .git, __pycache__, venv, node_modules, .pytest_cache, .mypy_cache
  → Each file dispatched to its parser
  → Contract report built from all parsed results
  → Markdown rendered for LLM consumption
  → JSON response returned + cached
```

### Caching Strategy

The service uses an `OrderedDict`-based LRU cache keyed on the SHA-256 hash of the uploaded tarball. Maximum 16 entries; oldest evicted on overflow. Cache hits return instantly with `"cache_hit": true` appended to the response.

### Key Design Decisions

- **Stateless by design** — no database, no persistent storage. All state lives in the in-memory cache.
- **In-memory tar extraction** — archives are read into `BytesIO`, never written to disk.
- **Extension whitelist** — only recognized file types are parsed; everything else is silently skipped.
- **Dotfile exclusion** — any path component starting with `.` is skipped via `_should_skip()`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:08 PM EST.*
