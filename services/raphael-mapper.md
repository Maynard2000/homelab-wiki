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

For `.json` files, it parses the document and lists top-level keys. For other config formats (YAML, `.env`, etc.), it scans line-by-line for `key: value` patterns, recording the key name and line number. Output is capped at 40 top-level keys per file.

### `contract.py` — Cross-File Contract Validator & Markdown Renderer

This module ties all parsers together:

1. **`build_contract_report()`** cross-references parsed data to detect mismatches:
   - **`MISSING_HTML_ID`**: JavaScript queries a `#id` that doesn't exist in any HTML template.
   - **`MISSING_API_ROUTE`**: JavaScript `fetch()` or `EventSource` calls a URL with no matching FastAPI route (handles parameterized routes like `/items/{item_id}`).
   - **`PYTHON_SYNTAX_ERROR`**: A Python file failed AST compilation.
2. **`render_markdown()`** produces a compact Markdown document summarizing all modules, routes, classes, functions, HTML elements, CSS selectors, JS references, and contract warnings — this is the token-efficient output consumed by the Scout & Surgeon pipeline.

---

## Deployment & Wiring

### Ansible Playbook (`deploy_mapper.yml`)

The playbook targets `orin-nano` with `become: true` and executes these steps in order:

1. **Create system user** `raphael` (system account, `nologin` shell, no home directory).
2. **Create install directory** `/opt/raphael-mapper` owned by `raphael`.
3. **Create Python venv** at `/opt/raphael-mapper/venv` (idempotent via `creates` guard).
4. **Install pip dependencies** into the venv (all seven packages listed above).
5. **Copy application files** from `files/raphael-mapper/` in the repo to the install directory.
6. **Write systemd unit** to `/etc/systemd/system/raphael-mapper.service`.
7. **Enable and start** the service with `daemon_reload: true`.

Handlers restart the service on file changes and reload systemd when the unit file changes.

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

The service binds to all interfaces on port **8003**, runs as the unprivileged `raphael` user, and auto-restarts on failure with a 3-second backoff.

### Data Flow

```
Client (Raphael pipeline)
  │  POST tarball upload
  ▼
main.py (FastAPI on :8003)
  │  Extract tarball → skip ignored dirs
  │  Dispatch each file by extension
  ├─ .py        → py_parser.parse_python()
  ├─ .html      → web_parser.parse_html()
  ├─ .css       → web_parser.parse_css()
  ├─ .js        → web_parser.parse_js()
  └─ .json/.yaml/.env → config_parser.parse_config()
  │
  ▼
contract.build_contract_report()   ← cross-file validation
  │
  ▼
contract.render_markdown()         ← compact Markdown output
  │
  ▼
JSON response to client (~1.5k–3k tokens)
```

The service is entirely stateless (aside from the in-memory LRU cache), making it safe to restart at any time without data loss.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:00 UTC.*
