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

Three parser functions, each targeting a different web technology:

| Parser | Library | Extracts |
|---|---|---|
| `parse_html` | BeautifulSoup | Element `id`, `class`, `data-*` attributes, `<script src>`, `<link href>` references |
| `parse_css` | `tinycss2` | `--custom-properties` (`:root` variables), `.class`, `#id` selectors |
| `parse_js` | `tree-sitter-javascript` | Function declarations/arrow functions, `getElementById`, `querySelector(All)`, `fetch()`, `EventSource` endpoints |

### `parsers/config_parser.py` — Config & Data Indexer

Indexes top-level keys from `.json`, `.yml`, and `.yaml` files, producing a structured config key map.

### `contract.py` — Cross-File Contract Verification & Markdown Renderer

This is the intelligence layer. It performs three contract checks:

1. **JS DOM references vs. HTML IDs** — If JavaScript calls `getElementById("foo")` but no HTML element has `id="foo"`, it emits a `MISSING_HTML_ID` warning.
2. **JS fetch/EventSource endpoints vs. FastAPI routes** — If JavaScript calls `fetch("/api/items")` but no Python route defines that path, it emits a `MISSING_API_ROUTE` warning. URL normalization strips query params and replaces template expressions (`${id}` → `{param}`) before matching against parameterized FastAPI routes like `/items/{item_id}`.
3. **Python syntax errors** — Surfaces any `PYTHON_SYNTAX_ERROR` from the Python parser.

The `render_markdown()` function then produces a compact Markdown document with sections for Contract Warnings, Python Modules (routes, classes, methods with line spans), and other parsed artifacts. `render_config_section()` appends the config key map.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
Ansible (deploy_mapper.yml)
  └─► Creates /opt/raphael-mapper + venv
  └─► Copies source tree (main.py, contract.py, parsers/)
  └─► Installs dependencies (FastAPI, BeautifulSoup, tinycss2, tree-sitter-javascript)
  └─► Enables raphael-mapper.service (systemd, user=raphael, port 8003)
```

### Data Flow in the Scout & Surgeon Pipeline

The mapper is **Stage 1** of a 3-tier execution pipeline:

| Stage | Host | Role |
|---|---|---|
| **1 — Map** | `orin-nano` (`192.168.1.116:8003`) | `mapper_client.build_repo_tarball()` packages the live working directory (excluding `.git`, `venv`, `__pycache__`, `*.log`) and streams it to `POST /map`. Returns the compact Markdown AST/Contract map plus structured line spans. |
| **2 — Scout** | `z170n` (`192.168.1.103:8080`, `Qwen2.5-Coder-14B`) | Receives the compact map and user task. Identifies which files and line ranges need editing. |
| **3 — Surgeon** | (downstream) | Applies the surgical edits to disk. |

### Request Lifecycle (`POST /map`)

1. Client uploads a tarball via `UploadFile`.
2. SHA-256 digest computed → LRU cache lookup.
3. On miss: tarball opened in-memory (`io.BytesIO`), each file filtered by extension and skip rules, dispatched to the correct parser.
4. All parsed results fed into `build_contract_report()` for cross-file verification.
5. `render_markdown()` + `render_config_section()` produce the final Markdown.
6. Full response (digest, parsed data, contract warnings, Markdown) cached and returned.

### Response Structure

```json
{
  "sha256": "<digest>",
  "cache_hit": false,
  "files_parsed": 42,
  "contract": {
    "defined_html_ids": ["app", "sidebar"],
    "defined_api_routes": ["/health", "/map"],
    "warnings": ["MISSING_HTML_ID: ..."]
  },
  "parsed": { "python": [...], "html": [...], "css": [...], "js": [...], "config": [...] },
  "markdown": "# Repo AST & Web Contract Map\n..."
}
```

The LRU cache (max 16 entries, `OrderedDict` with `move_to_end` on hit) ensures repeated mappings of unchanged repos return instantly without re-parsing.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:50 AM EST.*
