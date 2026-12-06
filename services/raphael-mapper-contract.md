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

Three sub-parsers using specialized libraries:

| Language | Library | Extracts |
|---|---|---|
| **HTML** | BeautifulSoup | Element `id`, `class`, `data-*` attributes, `<script src>`, `<link href>` references |
| **CSS** | `tinycss2` | `--custom-properties` (`:root` variables), `.class`, `#id` selectors |
| **JavaScript** | `tree-sitter-javascript` | Function declarations/arrow functions, `getElementById`, `querySelector(All)`, `fetch()`, `EventSource` endpoints |

### `parsers/config_parser.py` — Config & Data Indexer

Indexes top-level keys from `.json`, `.yml`, and `.yaml` files, producing a config key map for the contract report.

### `contract.py` — Cross-Reference Engine & Markdown Renderer

The contract module performs two critical jobs:

**Contract checking (`build_contract_report`):**

1. **JS → HTML ID check:** Every `getElementById` / `#id` reference in JavaScript is validated against HTML-defined IDs. Missing targets produce `MISSING_HTML_ID` warnings.
2. **JS → Python route check:** Every `fetch()` / `EventSource` URL in JavaScript is matched against discovered FastAPI route paths using `_route_matches()`, which normalizes template expressions (`${id}` → `{param}`) and handles parameterized routes like `/items/{item_id}`. Unmatched calls produce `MISSING_API_ROUTE` warnings.
3. **Python syntax errors:** Any file that failed AST compilation surfaces as `PYTHON_SYNTAX_ERROR`.

**Markdown rendering (`render_markdown` + `render_config_section`):**

Produces a structured Markdown document with sections for Contract Warnings, Python Modules (routes, classes, methods, functions with line spans), HTML/CSS/JS summaries, and config keys — all formatted for LLM consumption.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
~/homelab-iac/deploy_mapper.yml (Ansible)
  └─► Provisions /opt/raphael-mapper on orin-nano
       ├─ Creates Python venv
       ├─ Copies source tree (main.py, contract.py, parsers/)
       ├─ Installs dependencies (FastAPI, BeautifulSoup, tinycss2, tree-sitter-javascript)
       └─ Enables raphael-mapper.service (systemd, user=raphael, port=8003)
```

### Data Flow in the Scout & Surgeon Pipeline

The mapper is **Stage 1** of a 3-tier execution pipeline:

| Stage | Host | Role |
|---|---|---|
| **1 — Map** | `orin-nano` (`192.168.1.116:8003`) | `mapper_client.build_repo_tarball()` packages the live working directory (excluding `.git`, `venv`, `__pycache__`, `*.log`) and streams it to `POST /map`. Returns compact Markdown + structured line spans. |
| **2 — Scout** | `z170n` (`192.168.1.103:8080`, `Qwen2.5-Coder-14B`) | Receives the compact map and user task. Identifies which files need editing. |
| **3 — Surgeon** | (downstream) | Applies edits with deterministic syntax and cross-file contract verification before any file is modified on disk. |

### Request Lifecycle (`POST /map`)

1. Client uploads tarball → `raw_bytes` read into memory.
2. SHA-256 digest computed → LRU cache lookup.
3. **Cache hit:** Return stored response with `cache_hit: true`.
4. **Cache miss:** Open tarball in-memory (`tarfile` + `io.BytesIO`), iterate members, skip ignored paths, dispatch each file to its parser by extension.
5. `build_contract_report()` cross-references all parsed data.
6. `render_markdown()` + `render_config_section()` produce the final Markdown.
7. Response dict (`sha256`, `files_parsed`, `contract`, `parsed`, `markdown`) is cached and returned.

### Key Ports & Network

| Service | Address | Protocol |
|---|---|---|
| `raphael-mapper` | `192.168.1.116:8003` | HTTP (FastAPI/uvicorn) |
| Scout LLM | `192.168.1.103:8080` | HTTP (Qwen2.5-Coder-14B) |

The mapper is purely internal — no external exposure. It communicates only with the lab-runner pipeline on the local network.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 23:57 UTC.*
