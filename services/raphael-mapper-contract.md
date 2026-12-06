# Raphael Mapper Contract & Orchestration

## Overview

`raphael-mapper` is a stateless FastAPI microservice that acts as the **eyes** of Raphael's Scout & Surgeon code-editing pipeline. It ingests a tarball of a live source repository, parses every relevant file into structured AST data, cross-references frontend and backend contracts, and returns a compact Markdown map — all in a single HTTP round-trip. This allows the downstream LLM stages (Scout and Surgeon) to reason about multi-file projects using ~1,500–3,000 tokens instead of reading entire files.

---

## 1. What Is Installed & Configured

| Item | Detail |
|---|---|
| **Target Host** | `orin-nano` (`192.168.1.116`) |
| **Port** | `8003` |
| **Install Directory** | `/opt/raphael-mapper` (isolated Python `venv`) |
| **System User** | `raphael` — unprivileged, `nologin` shell |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |
| **Framework** | FastAPI (`v1.0.0`) |
| **Python Parsers** | stdlib `ast`, BeautifulSoup, `tinycss2`, `tree-sitter-javascript` |

The service is deployed via Ansible, which provisions the venv, copies the source tree, and enables the systemd unit. The `raphael` system user ensures the process runs without root privileges.

---

## 2. What Each Component Does

### `main.py` — FastAPI Application & Cache Layer

The entry point. Exposes two endpoints:

- **`GET /health`** — Returns service status and current cache size. Used for liveness checks.
- **`POST /map`** — The core endpoint. Accepts a tarball upload, computes a SHA-256 digest, and checks an in-memory LRU cache (`OrderedDict`, max 16 entries). On cache hit, it returns the stored result immediately. On miss, it iterates every file in the tarball, dispatches to the appropriate parser by extension (`.py`, `.html`, `.css`, `.js`, `.json`, `.yml`, `.yaml`), builds a contract report, renders Markdown, and stores the full response in the cache.

Directories like `.git`, `__pycache__`, `venv`, `node_modules`, and dotfiles are skipped via `_should_skip()`.

### `parsers/py_parser.py` — Python AST Extractor

Uses Python's built-in `ast` module to extract:

- **Classes** with inheritance bases and exact `start_line`–`end_line` spans.
- **Functions/methods** (sync and async) with full argument signatures and line ranges.
- **FastAPI routes** (`@app`/`@router` decorators) with HTTP method, path, and handler name.
- **Syntax errors** — flags `PYTHON_SYNTAX_ERROR` if a file fails AST compilation.

### `parsers/web_parser.py` — HTML, CSS & JavaScript Extractor

Three sub-parsers, each targeting a different language:

| Language | Library | What It Extracts |
|---|---|---|
| **HTML** | BeautifulSoup | Element `id`, `class`, `data-*` attributes, `<script src>`, `<link href>` references |
| **CSS** | `tinycss2` | `--custom-properties` (`:root` variables), `.class`, `#id` selectors |
| **JavaScript** | `tree-sitter-javascript` | Function declarations/arrow functions, `getElementById`, `querySelector(All)`, `fetch()`, `EventSource` endpoints |

### `parsers/config_parser.py` — Config & Data Indexer

Indexes top-level keys from `.json`, `.yml`, and `.yaml` files, producing a **Config Key Map** so the LLM can understand project configuration without reading full config files.

### `contract.py` — Cross-File Contract Checker & Markdown Renderer

This is the glue that turns raw parse results into actionable intelligence. It performs three contract checks:

1. **`MISSING_HTML_ID`** — Every JS `getElementById` / `#id` selector is verified against the set of HTML-defined IDs. If a JS file queries `#foo` but no HTML template defines `id="foo"`, a warning is emitted.
2. **`MISSING_API_ROUTE`** — Every JS `fetch()` or `EventSource` URL is matched against the set of FastAPI route paths. The matcher normalizes template expressions (`${id}` → `{param}`) and handles parameterized routes like `/items/{item_id}` via regex. Unmatched calls produce a warning.
3. **`PYTHON_SYNTAX_ERROR`** — Any Python file that failed AST compilation is flagged.

The `render_markdown()` function then produces a structured Markdown document with sections for Contract Warnings, Python Modules (routes, classes, methods, functions with line spans), and other parsed artifacts. `render_config_section()` appends the config key map.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
Ansible (deploy_mapper.yml)
  └─► Creates system user "raphael" (nologin)
  └─► Provisions /opt/raphael-mapper with isolated venv
  └─► Copies source tree (main.py, contract.py, parsers/)
  └─► Installs pip dependencies (fastapi, beautifulsoup4, tinycss2, tree-sitter-javascript)
  └─► Enables raphael-mapper.service (systemd)
        └─► Runs uvicorn on 0.0.0.0:8003
```

### End-to-End Data Flow (Scout & Surgeon Pipeline)

The mapper is **Stage 1** of a 3-tier pipeline:

| Stage | Host | Role |
|---|---|---|
| **1 — Map** | `orin-nano` (`192.168.1.116:8003`) | `mapper_client.build_repo_tarball()` packages the live working directory (excluding `.git`, `venv`, `__pycache__`, `*.log`) in memory and streams it to `POST /map`. Returns compact Markdown + structured line spans. |
| **2 — Scout** | `z170n` (`192.168.1.103:8080`, `Qwen2.5-Coder-14B`) | Receives the compact map and user task. Identifies which files need editing. |
| **3 — Surgeon** | (downstream) | Applies targeted edits using the line spans from the map. |

### Request Lifecycle in Detail

```
Client POST /map (tarball bytes)
  │
  ├─ SHA-256 digest computed
  ├─ Cache hit? ──► Return cached response (cache_hit: true)
  │
  └─ Cache miss:
       ├─ Open tarball in memory (io.BytesIO)
       ├─ Iterate members, skip ignored dirs/dotfiles
       ├─ Dispatch by extension:
       │    .py          → parse_python()
       │    .html/.htm   → parse_html()
       │    .css         → parse_css()
       │    .js          → parse_js()
       │    .json/.yml/.yaml → parse_config()
       ├─ build_contract_report() → cross-file warnings
       ├─ render_markdown() + render_config_section()
       ├─ Store in LRU cache (evict oldest if > 16)
       └─ Return {sha256, files_parsed, contract, parsed, markdown}
```

### Port & Network Summary

| Service | Port | Protocol |
|---|---|---|
| `raphael-mapper` | `8003` | HTTP (FastAPI/uvicorn) |
| Scout LLM (Qwen2.5-Coder-14B) | `8080` | HTTP |

The mapper listens on port `8003` on `orin-nano`. The Scout stage on `z170n` consumes its output. No database or persistent storage is used — the service is entirely stateless (the LRU cache is in-memory and ephemeral).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 22:00 UTC.*
