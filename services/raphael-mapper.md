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
| **Ansible Playbook** | `deploy_mapper.yml` |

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

### `py_parser.py` — Python AST Parser

Uses Python's stdlib `ast` module to extract:

- **Classes** — name, base classes, line range, and all methods (including `async` flag, argument names, return annotations, and line spans)
- **Top-level functions** — name, arguments, return type, async flag, line range
- **HTTP routes** — detected by inspecting decorators for calls like `@app.get(...)`, `@router.post(...)`, etc. Extracts method, path, router owner, handler name, and line number
- **Syntax errors** — captured gracefully with line number and message instead of crashing

### `contract.py` — Web Contract Mapper

Cross-references parsed artifacts to detect broken front-end ↔ back-end contracts:

- **HTML ID checks** — collects all `id` attributes from parsed HTML templates, then flags any JavaScript `getElementById` or `#id` selector that references a missing ID (`MISSING_HTML_ID` warning)
- **API route checks** — collects all FastAPI route paths from Python parsers, then flags any JavaScript `fetch()` or `EventSource` call whose URL doesn't match a known route (`MISSING_API_ROUTE` warning). URL normalization strips query params and converts template expressions like `${id}` to `{param}` for matching against parameterized FastAPI routes
- **Python syntax error propagation** — surfaces any syntax errors found during parsing

Outputs a structured report with `defined_html_ids`, `defined_api_routes`, and a `warnings` list. A `render_markdown()` function produces a human-readable Markdown summary of the entire repo map.

### `config_parser.py` — Config Key Map Extractor

Handles `.json` and YAML-style config files:

- **JSON files** — parses with `json.loads`, extracts top-level keys
- **YAML/INI-style files** — line-scans for top-level `key:` patterns (non-indented, non-comment lines containing a colon), recording key name and line number
- Returns file path, line count, and up to 40 top-level keys

---

## Deployment & Wiring

### Ansible Playbook (`deploy_mapper.yml`)

The playbook targets `orin-nano` with `become: true` and executes these steps in order:

1. **Create system user** `raphael` — system account, no shell, no home directory
2. **Create install directory** `/opt/raphael-mapper` owned by `raphael`
3. **Create Python venv** at `/opt/raphael-mapper/venv` (idempotent via `creates` check)
4. **Install pip dependencies** into the venv (all seven packages listed above)
5. **Copy application files** from `files/raphael-mapper/` into the install directory — triggers restart handler on change
6. **Install systemd unit** at `/etc/systemd/system/raphael-mapper.service` — triggers reload + restart handlers
7. **Enable and start** the service with `daemon_reload: true`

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

Key behaviors:
- **`Restart=always`** with a 3-second delay ensures the service self-heals on crashes
- **Binds `0.0.0.0:8003`** — accessible from the local network, not just localhost
- Runs as the unprivileged `raphael` user for security isolation

### Data Flow

1. A client (typically Raphael's orchestrator) sends a **POST** request with a repository tarball to `http://orin-nano:8003`
2. `main.py` extracts the tarball, filters out noise directories, and routes each file by extension to `py_parser.py`, the JS tree-sitter parser, the HTML/CSS parsers, or `config_parser.py`
3. Parsed results are fed into `contract.py` to produce cross-reference warnings
4. The full structured map (or rendered Markdown) is returned in the response — typically 1.5k–3k tokens for an entire project

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:38 PM EST.*
