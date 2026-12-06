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

Indexes top-level keys from JSON files (via `json.loads`) and YAML-like config files (line-by-line scan for `key: value` patterns at zero indentation). Returns the file path, line count, and up to 40 top-level keys with line numbers.

### `contract.py` — Cross-File Contract Checker & Markdown Renderer

This is the glue that turns raw parse results into actionable intelligence:

1. **`build_contract_report()`** cross-references parsed data to detect mismatches:
   - **`MISSING_HTML_ID`**: JavaScript queries a `#id` that doesn't exist in any HTML template.
   - **`MISSING_API_ROUTE`**: JavaScript `fetch()` or `EventSource` calls an endpoint with no matching FastAPI route (handles parameterized routes like `/items/{item_id}`).
   - **`PYTHON_SYNTAX_ERROR`**: Any Python file failed AST compilation.
2. **`render_markdown()`** produces a compact Markdown document summarizing all modules, routes, classes, functions, HTML/CSS/JS maps, config keys, and contract warnings — the output consumed by Raphael's editing pipeline.

---

## Deployment & Wiring

### Ansible Playbook (`deploy_mapper.yml`)

The playbook targets `orin-nano` with `become: true` and executes these tasks in order:

| Step | Action |
|------|--------|
| 1 | Create system user `raphael` (nologin, no home) |
| 2 | Create `/opt/raphael-mapper` directory owned by `raphael` |
| 3 | Create Python venv at `/opt/raphael-mapper/venv` |
| 4 | Install all pip dependencies into the venv |
| 5 | Copy application files from `files/raphael-mapper/` to the install dir |
| 6 | Write the systemd unit to `/etc/systemd/system/raphael-mapper.service` |
| 7 | Enable and start the service |

Handlers reload systemd and restart the service on file changes.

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
  │  Dispatch each file by extension:
  │    .py  → py_parser.parse_python()
  │    .html/.htm → web_parser.parse_html()
  │    .css → web_parser.parse_css()
  │    .js  → web_parser.parse_js()
  │    .json/.yaml/.yml/.toml/.ini/.env/.cfg → config_parser.parse_config()
  ▼
contract.build_contract_report()
  │  Cross-reference JS DOM queries ↔ HTML IDs
  │  Cross-reference JS fetch/EventSource ↔ Python routes
  │  Collect syntax errors
  ▼
contract.render_markdown()
  │  Produce compact Markdown summary
  ▼
JSON response to client (~1.5k–3k tokens)
```

The service is entirely stateless — no database, no persistent storage. The in-memory LRU cache (16 entries) is the only retained state, providing fast responses for repeated analyses of the same repository without any durability requirement.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:10 UTC.*
