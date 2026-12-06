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

### `parsers/web_parser.py` — HTML, CSS & JavaScript Parser

Three functions handle the web stack:

- **`parse_html`** — Maps element `id="..."`, `class="..."`, `data-*` attributes, `<script src>`, and `<link href>` references via BeautifulSoup.
- **`parse_css`** — Maps `--custom-properties` (`:root` variables), `.class`, and `#id` selectors via `tinycss2`.
- **`parse_js`** — Maps function declarations/arrow functions, `getElementById`, `querySelector(All)`, `fetch()`, and `EventSource` endpoints via `tree-sitter-javascript`.

### `parsers/config_parser.py` — Config & Data Indexer

Indexes top-level keys from `.json`, `.yml`, and `.yaml` files, producing a structured config key map.

### `contract.py` — Cross-File Contract Verification & Markdown Renderer

This is the glue that makes the mapper more than a simple parser. It performs three contract checks:

1. **JS DOM references vs. HTML IDs** — If JavaScript calls `getElementById("foo")` but no HTML template defines `id="foo"`, a `MISSING_HTML_ID` warning is emitted.
2. **JS fetch/EventSource endpoints vs. FastAPI routes** — If JavaScript calls `fetch("/api/items")` but no Python route defines that path, a `MISSING_API_ROUTE` warning is emitted. URL normalization strips query params and replaces template expressions (`${id}` → `{param}`) before matching against parameterized FastAPI routes like `/items/{item_id}`.
3. **Python syntax errors** — Any file that failed AST compilation produces a `PYTHON_SYNTAX_ERROR` warning.

The `render_markdown()` function then produces a compact Markdown document with sections for Contract Warnings, Python Modules (routes, classes, methods with line spans), and other parsed artifacts. `render_config_section()` appends the config key map.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
Ansible (deploy_mapper.yml)
  └─► Creates /opt/raphael-mapper + venv
  └─► Copies source tree (main.py, contract.py, parsers/)
  └─► Installs dependencies (fastapi, beautifulsoup4, tinycss2, tree-sitter-javascript)
  └─► Enables raphael-mapper.service (runs as user: raphael, port: 8003)
```

### 3-Tier Pipeline Data Flow

The mapper is **Stage 1** of the Scout & Surgeon workflow:

| Stage | Host | Role |
|---|---|---|
| **1 — Map** | `orin-nano` (`192.168.1.116:8003`) | Packages repo into tarball, POSTs to `/map`, receives compact Markdown + structured AST |
| **2 — Scout** | `z170n` (`192.168.1.103:8080`) | `Qwen2.5-Coder-14B` receives the map + user task, identifies which files need edits |
| **3 — Surgeon** | (downstream) | Applies surgical edits with deterministic syntax and cross-file contract verification |

The client-side helper `mapper_client.build_repo_tarball()` packages the live working directory in memory (excluding `.git`, `venv`, `__pycache__`, and `*.log`) and streams it to `POST /map`. The response includes both structured JSON (`parsed`, `contract`) and a ready-to-consume `markdown` field.

### Request Lifecycle (POST /map)

1. Tarball bytes arrive → SHA-256 digest computed.
2. Cache lookup: if digest exists in the 16-entry LRU, return immediately with `cache_hit: true`.
3. On miss: open tarball in memory, iterate members, skip ignored paths, dispatch by extension to the correct parser.
4. `build_contract_report()` cross-references all parsed data and emits warnings.
5. `render_markdown()` + `render_config_section()` produce the final Markdown.
6. Full response (digest, parsed data, contract, markdown) is cached and returned.

### Response Shape

```json
{
  "sha256": "abc123...",
  "cache_hit": false,
  "files_parsed": 42,
  "contract": {
    "defined_html_ids": [...],
    "defined_api_routes": [...],
    "warnings": ["MISSING_HTML_ID: ..."]
  },
  "parsed": { "python": [...], "html": [...], "css": [...], "js": [...], "config": [...] },
  "markdown": "# Repo AST & Web Contract Map\n..."
}
```

This compact representation — typically 1,500–3,000 tokens — replaces reading entire source files, enabling the LLM stages to operate efficiently on multi-file projects.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 20:02 UTC.*
