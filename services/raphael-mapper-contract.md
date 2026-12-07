# Raphael Mapper Contract & Orchestration

## Overview

`raphael-mapper` is a stateless FastAPI microservice that serves as the **eyes** of Raphael's Scout & Surgeon code-editing pipeline. It ingests a tarball of a live source repository, parses every relevant file into structured AST data, cross-references frontend and backend contracts, and returns a compact Markdown map — all in a single HTTP round-trip. This allows the downstream LLM stages (Scout and Surgeon) to reason about multi-file projects using ~1,500–3,000 tokens instead of reading entire files.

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

Three functions, each targeting a different language:

- **`parse_html`** — Maps element `id`, `class`, `data-*` attributes, `<script src>`, and `<link href>` references using BeautifulSoup.
- **`parse_css`** — Maps `--custom-properties` (`:root` variables), `.class`, and `#id` selectors using `tinycss2`.
- **`parse_js`** — Maps function declarations/arrow functions, `getElementById`, `querySelector(All)`, `fetch()`, and `EventSource` endpoints using `tree-sitter-javascript`.

### `parsers/config_parser.py` — Config & Data Indexer

Indexes top-level keys from `.json`, `.yml`, and `.yaml` files, producing a structured config key map.

### `contract.py` — Cross-Reference Engine & Markdown Renderer

The contract module performs two critical jobs:

1. **`build_contract_report(parsed)`** — Cross-references all parsed data to detect broken contracts:
   - **`MISSING_HTML_ID`**: JS `getElementById` / `#id` selectors that don't match any HTML `id` attribute.
   - **`MISSING_API_ROUTE`**: JS `fetch()` / `EventSource` URLs that don't match any FastAPI route. Uses `_route_matches()` which normalizes template expressions (`${id}` → `{param}`) and handles parameterized FastAPI routes like `/items/{item_id}`.
   - **`PYTHON_SYNTAX_ERROR`**: Any Python file that failed AST compilation.

2. **`render_markdown(parsed, contract)`** — Renders the full structured map as Markdown, including contract warnings, Python modules (routes, classes, methods, functions), and config sections via `render_config_section()`.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
Ansible (deploy_mapper.yml)
  └─► Creates system user "raphael" (nologin)
  └─► Provisions /opt/raphael-mapper with isolated venv
  └─► Copies source tree (main.py, contract.py, parsers/)
  └─► Installs dependencies (fastapi, beautifulsoup4, tinycss2, tree-sitter-javascript)
  └─► Enables raphael-mapper.service (systemd)
        └─► Runs uvicorn on 192.168.1.116:8003
```

### Data Flow in the Scout & Surgeon Pipeline

The mapper is **Stage 1** of a 3-tier execution pipeline:

| Stage | Host | Role |
|---|---|---|
| **1 — Map** | `orin-nano` (`192.168.1.116:8003`) | `mapper_client.build_repo_tarball()` packages the live working directory (excluding `.git`, `venv`, `__pycache__`, `*.log`) and streams it to `POST /map`. Returns compact Markdown AST/Contract map plus structured line spans. |
| **2 — Scout** | `z170n` (`192.168.1.103:8080`, `Qwen2.5-Coder-14B`) | Receives the compact map and user task. Identifies which files need editing. |
| **3 — Surgeon** | (downstream) | Applies targeted edits using the line spans and contract data from Stage 1. |

### Request Lifecycle (`POST /map`)

1. Client uploads a tarball via `UploadFile`.
2. SHA-256 digest computed → LRU cache lookup (max 16 entries, `OrderedDict`).
3. **Cache hit**: return stored response with `cache_hit: true`.
4. **Cache miss**: iterate tarball members, skip ignored dirs/dotfiles, dispatch by extension to the correct parser.
5. `build_contract_report()` cross-references all parsed data.
6. `render_markdown()` + `render_config_section()` produce the final Markdown.
7. Response stored in cache (oldest entry evicted if over 16).
8. JSON response returned with `sha256`, `files_parsed`, `contract`, `parsed`, and `markdown` fields.

### Port & Network Summary

| Service | Host | Port | Protocol |
|---|---|---|---|
| `raphael-mapper` | `orin-nano` (192.168.1.116) | `8003` | HTTP (FastAPI/uvicorn) |
| Scout LLM | `z170n` (192.168.1.103) | `8080` | HTTP (Qwen2.5-Coder-14B) |

The mapper is purely stateless and in-memory — no database, no persistent storage. Restarting the service clears the cache, which is acceptable since the cache is a performance optimization, not a source of truth.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:23 PM EST.*
