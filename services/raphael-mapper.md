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

Indexes top-level keys from JSON files (via `json.loads`) and YAML-like config files (by scanning for `key:` patterns at column zero). Returns the file path, line count, and up to 40 top-level keys with line numbers.

### `contract.py` — Contract Report Builder & Markdown Renderer

This module cross-references parsed data to detect mismatches:

- **`MISSING_HTML_ID`**: JavaScript queries a `#id` that doesn't exist in any HTML template.
- **`MISSING_API_ROUTE`**: JavaScript `fetch()` or `EventSource` calls a URL with no matching FastAPI route (with parameterized route matching via regex).
- **`PYTHON_SYNTAX_ERROR`**: Any Python file failed AST compilation.

It also renders the full report as Markdown via `render_markdown()`, producing structured sections for warnings, Python modules (routes, classes, methods), and web assets.

---

## Deployment & Wiring

### Ansible Playbook Flow (`deploy_mapper.yml`)

The playbook targets `orin-nano` with `become: true` and executes these steps in order:

1. **Create system user** `raphael` (system account, `nologin` shell, no home directory).
2. **Create install directory** `/opt/raphael-mapper` owned by `raphael`.
3. **Create Python venv** at `/opt/raphael-mapper/venv` (idempotent via `creates` guard).
4. **Install pip dependencies** into the venv (all seven packages listed above).
5. **Copy application files** from `files/raphael-mapper/` in the repo to the install directory (mode `0644`). Triggers a restart handler.
6. **Install systemd unit** at `/etc/systemd/system/raphael-mapper.service`. Triggers reload + restart handlers.
7. **Enable and start** the service with `daemon_reload: true`.

### Systemd Unit Configuration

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

Key points: the service binds to all interfaces on port `8003`, runs as the unprivileged `raphael` user, and auto-restarts on failure with a 3-second backoff.

### Data Flow

```
Client (Raphael pipeline)
  │  POST tarball upload
  ▼
FastAPI (main.py) :8003
  │  Extract tar → skip ignored dirs
  │  Dispatch each file by extension
  ├─ .py  → py_parser.parse_python()
  ├─ .html/.htm → web_parser.parse_html()
  ├─ .css → web_parser.parse_css()
  ├─ .js  → web_parser.parse_js()
  └─ .json/.yaml/.yml/.toml/.ini/.cfg/.env → config_parser.parse_config()
  │
  ▼
contract.build_contract_report()  ← cross-reference JS↔HTML↔Python
  │
  ▼
contract.render_markdown()  → structured Markdown response
```

The service is entirely stateless per-request (aside from the in-memory LRU cache). No database, no persistent storage—just parse, cross-reference, and return.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 14:59 UTC.*
