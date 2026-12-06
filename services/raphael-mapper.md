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
| CSS | tinycss2 | `--custom-properties` (`:root` variables), `.class` selectors, `#id` selectors |
| JavaScript | tree-sitter-javascript | Function declarations/arrow functions, `getElementById`, `querySelector(All)`, `fetch()`, `EventSource` endpoints |

### `parsers/config_parser.py` — Config & Data Indexer

For JSON files, extracts top-level keys. For other config formats (YAML, INI-style), indexes top-level `key:` entries with line numbers, capped at 40 keys per file.

### `contract.py` — Contract Report Builder & Markdown Renderer

Cross-references parsed data to detect broken contracts:

- **`MISSING_HTML_ID`**: JavaScript queries a `#id` that doesn't exist in any HTML template.
- **`MISSING_API_ROUTE`**: JavaScript `fetch()` or `EventSource` calls a URL with no matching FastAPI route (supports parameterized route matching like `/items/{item_id}`).
- **`PYTHON_SYNTAX_ERROR`**: Any Python file fails AST compilation.

The `render_markdown()` function produces a compact Markdown document summarizing all modules, routes, classes, functions, CSS selectors, and warnings — the output consumed by the Scout & Surgeon pipeline.

---

## Deployment & Wiring

### Ansible Playbook Flow (`deploy_mapper.yml`)

1. **Create system user** `raphael` with `nologin` shell.
2. **Create directory** `/opt/raphael-mapper` owned by `raphael`.
3. **Create venv** via `python3 -m venv`.
4. **Install dependencies** into the venv.
5. **Copy application files** from `files/raphael-mapper/` to the install directory (triggers restart handler).
6. **Write systemd unit** to `/etc/systemd/system/raphael-mapper.service`.
7. **Enable & start** the service with `daemon_reload`.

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

### Data Flow

```
Client (Raphael pipeline)
  │  POST tarball upload
  ▼
raphael-mapper :8003 (uvicorn → FastAPI)
  │  extract tar → iterate files
  │  dispatch by extension:
  │    .py  → py_parser
  │    .html → web_parser (HTML)
  │    .css → web_parser (CSS)
  │    .js  → web_parser (JS)
  │    .json/.yaml/.ini → config_parser
  ▼
contract.py: build_contract_report()
  │  cross-reference JS DOM queries ↔ HTML IDs
  │  cross-reference JS fetch URLs ↔ Python routes
  ▼
render_markdown() → compact Markdown response
  │
  ▼
Returned to caller (~1.5k–3k tokens)
```

The service is entirely stateless (aside from the in-memory LRU cache), listens on all interfaces at port 8003, and restarts automatically on failure with a 3-second backoff.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:57 UTC.*
