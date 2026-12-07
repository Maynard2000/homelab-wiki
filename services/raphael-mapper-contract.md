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

### `parsers/web_parser.py` — HTML, CSS & JavaScript Parser

Three functions, each targeting a specific language:

- **`parse_html`** — Maps element `id="..."`, `class="..."`, `data-*` attributes, `<script src>`, and `<link href>` references using BeautifulSoup.
- **`parse_css`** — Maps `--custom-properties` (`:root` variables), `.class`, and `#id` selectors using `tinycss2`.
- **`parse_js`** — Maps function declarations/arrow functions, `getElementById`, `querySelector(All)`, `fetch()`, and `EventSource` endpoints using `tree-sitter-javascript`.

### `parsers/config_parser.py` — Config & Data Indexer

Indexes top-level keys from `.json`, `.yml`, and `.yaml` files, producing a flat config key map for the LLM to reference.

### `contract.py` — Cross-File Contract Checker & Markdown Renderer

This is the glue that makes the map actionable. It performs three contract checks:

1. **JS → HTML ID check:** Every `getElementById` / `querySelector` reference in JavaScript is validated against the set of `id` attributes found in HTML templates. Missing IDs produce `MISSING_HTML_ID` warnings.
2. **JS → FastAPI route check:** Every `fetch()` or `EventSource` URL in JavaScript is matched against the set of FastAPI route paths extracted from Python. The `_route_matches()` function normalizes template expressions (e.g., `${id}` → `{param}`) and handles parameterized routes like `/items/{item_id}`. Unmatched calls produce `MISSING_API_ROUTE` warnings.
3. **Python syntax errors:** Any file that failed AST compilation surfaces as `PYTHON_SYNTAX_ERROR`.

`render_markdown()` then produces the final compact Markdown document with sections for Contract Warnings, Python Modules (routes, classes, methods, functions with line spans), and config keys via `render_config_section()`.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
Ansible (deploy_mapper.yml)
  └─► Creates /opt/raphael-mapper + venv
  └─► Copies source tree (main.py, contract.py, parsers/)
  └─► Installs pip dependencies
  └─► Enables raphael-mapper.service (systemd, user=raphael, port 8003)
```

### Data Flow in the Scout & Surgeon Pipeline

The mapper is **Stage 1** of a 3-tier execution pipeline:

| Stage | Host | Role |
|---|---|---|
| **1 — Map** | `orin-nano` (`192.168.1.116:8003`) | `mapper_client.build_repo_tarball()` packages the live working directory (excluding `.git`, `venv`, `__pycache__`, `*.log`) and streams it to `POST /map`. Returns compact Markdown + structured line spans. |
| **2 — Scout** | `z170n` (`192.168.1.103:8080`, `Qwen2.5-Coder-14B`) | Receives the map and user task. Identifies which files need edits. |
| **3 — Surgeon** | (downstream) | Applies edits with deterministic syntax and cross-file contract verification before any file is modified on disk. |

### Request Lifecycle (`POST /map`)

1. Client uploads a tarball via `UploadFile`.
2. Raw bytes are read; SHA-256 digest computed.
3. **Cache check:** If digest exists in `_CACHE` (LRU, max 16), return immediately with `cache_hit: true`.
4. **Parse loop:** Open tarball in memory (`io.BytesIO`), iterate members, skip ignored paths, dispatch by extension to the correct parser.
5. **Contract check:** `build_contract_report()` cross-references parsed data.
6. **Render:** `render_markdown()` + `render_config_section()` produce the final Markdown.
7. **Response:** Returns JSON with `sha256`, `files_parsed`, `contract` (warnings + defined IDs/routes), `parsed` (full structured data), and `markdown`.
8. **Cache store:** Response is inserted into `_CACHE`; oldest entry evicted if over 16.

### Port & Network Summary

| Service | Port | Protocol |
|---|---|---|
| `raphael-mapper` | `8003` | HTTP (FastAPI/uvicorn) |
| Scout LLM (`z170n`) | `8080` | HTTP |

The mapper is purely internal — no reverse proxy or external exposure is configured. It communicates only within the homelab cluster on `192.168.1.0/24`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:21 PM EST.*
