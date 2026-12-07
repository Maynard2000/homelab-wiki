# Raphael AST Repo & Web Contract Mapper

## Overview

`raphael-mapper` is a stateless FastAPI microservice that parses source code repositories on the fly into structured Abstract Syntax Tree (AST) summaries, Web Contract Maps, and Config Key Maps. Its purpose is to enable Raphael's **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using roughly 1.5k–3k tokens instead of reading entire files verbatim. It runs as a dedicated systemd service on the `orin-nano` host.

---

## What Is Installed & Configured

| Item | Detail |
|------|--------|
| **Target Host** | `orin-nano` (`192.168.1.116`) |
| **Install Directory** | `/opt/raphael-mapper` |
| **System User** | `raphael` (unprivileged, `/usr/sbin/nologin`, no home) |
| **Python venv** | `/opt/raphael-mapper/venv` |
| **Port** | `8003` |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |

### Python Dependencies

| Package | Role |
|---------|------|
| `fastapi` | Web framework exposing the API |
| `uvicorn[standard]` | ASGI server running the app |
| `python-multipart` | File upload handling |
| `beautifulsoup4` | HTML parsing |
| `tinycss2` | CSS parsing |
| `tree-sitter` + `tree-sitter-javascript` | JavaScript AST parsing |

---

## Component Breakdown

### `main.py` — FastAPI Application Entry Point

The FastAPI app receives a tarball of a repository via file upload, extracts it, and dispatches each file to the appropriate parser. It maintains an LRU cache (`OrderedDict`, max 16 entries) keyed by content hash to avoid re-parsing identical uploads. Directories like `.git`, `__pycache__`, `venv`, `node_modules`, and dot-prefixed paths are skipped.

### `parsers/py_parser.py` — Python AST Parser

Uses Python's stdlib `ast` module to extract:

- **Classes** with inheritance bases, method signatures (sync/async), argument lists, and exact `start_line`–`end_line` spans.
- **Top-level functions** with the same metadata.
- **FastAPI/Flask routes** by detecting decorators whose attribute name matches an HTTP method (`get`, `post`, `put`, `delete`, `patch`, `options`, `head`, `websocket`).
- **Syntax errors** flagged as `PYTHON_SYNTAX_ERROR` if `ast.parse()` fails.

### `parsers/web_parser.py` — HTML, CSS & JavaScript Parser

| Language | Library | Extracts |
|----------|---------|----------|
| HTML | BeautifulSoup | `id` attributes, `class` names, `data-*` attributes, `<script src>`, `<link href>` |
| CSS | tinycss2 | `--custom-properties` (`:root` variables), `.class`, `#id` selectors |
| JavaScript | tree-sitter-javascript | Function declarations/arrow functions, `getElementById`, `querySelector(All)`, `fetch()`, `EventSource` endpoints |

### `parsers/config_parser.py` — Config & Data Indexer

Indexes top-level keys from JSON files (via `json.loads`) and YAML-like config files (by scanning for `key:` patterns at column zero, skipping comments and indented lines). Returns the file path, line count, and up to 40 top-level keys.

### `contract.py` — Contract Report Builder & Markdown Renderer

This module cross-references parsed data to detect mismatches:

- **`MISSING_HTML_ID`**: JavaScript `getElementById` or `#id` selectors that reference IDs not present in any HTML template.
- **`MISSING_API_ROUTE`**: JavaScript `fetch()` or `EventSource` calls whose URL doesn't match any discovered FastAPI route (with support for parameterized route matching like `/items/{item_id}`).
- **`PYTHON_SYNTAX_ERROR`**: Any Python file that failed AST compilation.

The `render_markdown()` function produces a compact Markdown document summarizing all modules, routes, classes, functions, HTML elements, CSS selectors, JS references, and contract warnings—designed to fit within the token budget for Raphael's editing pipeline.

---

## Deployment & Wiring

### Ansible Playbook (`deploy_mapper.yml`)

The playbook targets `orin-nano` with `become: true` and executes these tasks in order:

1. **Create system user** `raphael` (system account, `nologin` shell, no home directory).
2. **Create install directory** `/opt/raphael-mapper` owned by `raphael`.
3. **Create Python venv** at `/opt/raphael-mapper/venv` (idempotent via `creates` guard).
4. **Install pip dependencies** into the venv (all seven packages listed above).
5. **Copy application files** from `files/raphael-mapper/` in the repo to `/opt/raphael-mapper/`.
6. **Install systemd unit** at `/etc/systemd/system/raphael-mapper.service`.
7. **Enable and start** the service with `daemon_reload: true`.

Handlers reload systemd and restart the service when files or the unit change.

### Systemd Unit

```ini
[Unit]
Description=Raphael AST Repo & Web Contract Mapper
After=network.target

[Service]
Type=simple
User=raphael
Group=raphael
WorkingDirectory=/opt/raphael-mapper
ExecStart=/opt/raphael-mapper/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8003
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

Key points: the service binds to all interfaces on port **8003**, runs as the unprivileged `raphael` user, and auto-restarts on failure with a 3-second backoff.

### Data Flow

```
Client (Raphael pipeline)
  │  POST /map  (multipart tarball upload)
  ▼
main.py (FastAPI on :8003)
  │  Extract tarball → skip ignored dirs
  │  For each file: dispatch by extension
  │    .py  → py_parser.parse_python()
  │    .html/.htm → web_parser.parse_html()
  │    .css → web_parser.parse_css()
  │    .js  → web_parser.parse_js()
  │    .json/.yaml/.yml/.toml/.ini/.env/.cfg/.conf → config_parser.parse_config()
  ▼
contract.build_contract_report()
  │  Cross-reference JS DOM queries ↔ HTML IDs
  │  Cross-reference JS fetch/EventSource ↔ Python routes
  │  Collect syntax errors
  ▼
contract.render_markdown()
  │  Produce compact Markdown summary
  ▼
JSON response (parsed AST + contract warnings + rendered Markdown)
```

The LRU cache (16 entries, keyed by SHA-256 of the uploaded tarball) short-circuits repeated requests for the same repository state, returning the cached result without re-parsing.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:43 AM EST.*
