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

Indexes top-level keys in JSON files (via `json.loads`) and YAML-like config files (by scanning for `key:` patterns at column zero, skipping comments and indented lines). Returns the file path, line count, and up to 40 top-level keys with line numbers.

### `contract.py` — Cross-File Contract Validator & Markdown Renderer

This is the glue that turns raw parse results into actionable intelligence:

1. **`build_contract_report(parsed)`** performs three cross-reference checks:
   - **MISSING_HTML_ID**: Every `getElementById` / `querySelector` call in JavaScript is checked against the set of `id` attributes found in HTML templates.
   - **MISSING_API_ROUTE**: Every `fetch()` or `EventSource` URL in JavaScript is matched against the set of FastAPI route paths extracted from Python. Parameterized routes (e.g., `/items/{item_id}`) are handled via regex matching.
   - **PYTHON_SYNTAX_ERROR**: Any Python file that failed AST compilation is surfaced.

2. **`render_markdown(parsed, contract)`** produces a compact Markdown document with sections for Contract Warnings, Python Modules (routes, classes, methods, functions), HTML elements, CSS selectors, JavaScript references, and Config keys — all with line numbers.

---

## Deployment & Wiring

### Ansible Playbook (`deploy_mapper.yml`)

The playbook targets `orin-nano` with `become: true` and executes these tasks in order:

| Step | Task | Detail |
|------|------|--------|
| 1 | Create system user | `raphael` user, system account, `nologin` shell, no home directory |
| 2 | Create install directory | `/opt/raphael-mapper` owned by `raphael`, mode `0755` |
| 3 | Create Python venv | `python3 -m venv /opt/raphael-mapper/venv` (idempotent via `creates` guard) |
| 4 | Install dependencies | All seven packages installed into the venv via `ansible.builtin.pip` |
| 5 | Deploy app files | Copies `files/raphael-mapper/` to `/opt/raphael-mapper/`, mode `0644` |
| 6 | Install systemd unit | Writes `/etc/systemd/system/raphael-mapper.service` |
| 7 | Enable & start | `systemctl enable --now raphael-mapper` with `daemon_reload` |

Handlers: file changes trigger a service restart; unit file changes trigger a systemd daemon reload followed by a restart.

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

Key points: runs as the unprivileged `raphael` user, binds to all interfaces on port `8003`, and auto-restarts on failure with a 3-second backoff.

### Data Flow

```
Client (Raphael Scout)
  │  POST /map  (multipart tarball upload)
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
  │  Surface Python syntax errors
  ▼
contract.render_markdown()
  │  Produce compact Markdown summary
  ▼
JSON response (parsed AST + contract warnings + rendered Markdown)
```

The service is entirely stateless — each request is self-contained. The LRU cache (16 entries, keyed by SHA-256 of the uploaded tarball) is the only in-memory state, providing a fast path for repeated scans of the same repository without re-parsing.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 09:23 AM EST.*
