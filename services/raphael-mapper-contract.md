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

Three sub-parsers:

- **HTML** (via BeautifulSoup): Maps element `id`, `class`, `data-*` attributes, `<script src>`, and `<link href>` references.
- **CSS** (via `tinycss2`): Maps `--custom-properties` (`:root` variables), `.class`, and `#id` selectors.
- **JavaScript** (via `tree-sitter-javascript`): Maps function declarations/arrow functions, `getElementById`, `querySelector(All)`, `fetch()`, and `EventSource` endpoints.

### `parsers/config_parser.py` — Config & Data Indexer

Indexes top-level keys from `.json`, `.yml`, and `.yaml` files, producing a config key map for the pipeline.

### `contract.py` — Cross-Reference Engine & Markdown Renderer

The contract module performs two critical jobs:

1. **`build_contract_report(parsed)`** — Cross-references all parsed data to detect broken contracts:
   - **`MISSING_HTML_ID`**: JS `getElementById` / `#id` selectors that don't match any HTML `id` attribute.
   - **`MISSING_API_ROUTE`**: JS `fetch()` / `EventSource` URLs that don't match any FastAPI route path (with parameterized route matching via regex, e.g., `/items/{item_id}`).
   - **`PYTHON_SYNTAX_ERROR`**: Any Python file that failed AST compilation.

2. **`render_markdown(parsed, contract)`** — Renders the full structured map as Markdown, including contract warnings, Python modules (routes, classes, methods, functions), and config sections.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
Ansible (deploy_mapper.yml)
  └─► Provisions /opt/raphael-mapper venv
  └─► Copies source tree (main.py, contract.py, parsers/)
  └─► Enables raphael-mapper.service (systemd)
        └─► Runs as user `raphael` on port 8003
```

### Data Flow in the Scout & Surgeon Pipeline

The mapper is **Stage 1** of a 3-tier execution pipeline:

| Stage | Host | Role |
|---|---|---|
| **1 — Map** | `orin-nano` (`192.168.1.116:8003`) | `mapper_client.build_repo_tarball()` packages the live working directory (excluding `.git`, `venv`, `__pycache__`, `*.log`) and streams it to `POST /map`. Returns compact Markdown + structured line spans. |
| **2 — Scout** | `z170n` (`192.168.1.103:8080`, `Qwen2.5-Coder-14B`) | Receives the compact map and user task. Identifies which files need editing. |
| **3 — Surgeon** | (downstream) | Applies edits with deterministic syntax and cross-file contract verification before any file is modified on disk. |

### Request Lifecycle (`POST /map`)

1. Client uploads a tarball of the repo.
2. Server computes SHA-256 digest → checks LRU cache (max 16 entries).
3. **Cache hit**: returns stored response with `cache_hit: true`.
4. **Cache miss**: opens tarball in memory, iterates members, skips ignored dirs/dotfiles, dispatches each file to the correct parser by extension, accumulates results into `parsed` dict.
5. Calls `build_contract_report(parsed)` to cross-reference HTML IDs, API routes, and syntax errors.
6. Calls `render_markdown()` + `render_config_section()` to produce the final Markdown output.
7. Returns JSON response containing `sha256`, `files_parsed`, `contract` (warnings + defined IDs/routes), `parsed` (raw AST data), and `markdown`.
8. Stores response in cache, evicts oldest entry if over capacity.

### Key Ports & Network

| Service | Address | Purpose |
|---|---|---|
| `raphael-mapper` | `192.168.1.116:8003` | AST parsing & contract mapping |
| Scout LLM | `192.168.1.103:8080` | Code-editing intelligence |

The mapper is purely internal — no external exposure. It communicates only within the homelab cluster.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:44 AM EST.*
