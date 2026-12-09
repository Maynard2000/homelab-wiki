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

- **Classes** — name, bases, methods (with async flag, args, return type, line ranges)
- **Functions** — name, args, return type, async flag, line ranges
- **Routes** — detects FastAPI/Flask-style decorators (`@app.get`, `@router.post`, etc.) and records HTTP method, path, router owner, handler name, and line number
- **Syntax errors** — captures `SyntaxError` with line number and message

### `contract.py` — Web Contract Mapper

Cross-references parsed artifacts to detect broken front-end ↔ back-end contracts:

- **HTML ID checks** — verifies that every `getElementById` / `#id` selector in JavaScript resolves to an ID actually defined in HTML templates
- **API route checks** — validates that every `fetch()` or `EventSource` URL in JavaScript matches a registered FastAPI route (including parameterized routes like `/items/{item_id}`)
- **Python syntax error surfacing** — propagates parse failures into the contract report

Outputs a structured report with `defined_html_ids`, `defined_api_routes`, and a `warnings` list. A `render_markdown()` function produces a human-readable Markdown summary of the entire repo map.

### `config_parser.py` — Config Key Map

Handles `.json` and YAML-style config files:

- **JSON** — parses and extracts top-level keys
- **YAML/INI-style** — scans for top-level `key:` lines (non-indented, non-comment), recording key name and line number
- Returns file path, line count, and up to 40 top-level keys

---

## How It Is Deployed & Wired Together

### Deployment Flow (`deploy_mapper.yml`)

1. **User creation** — Ansible ensures the `raphael` system user exists (nologin, no home)
2. **Directory setup** — Creates `/opt/raphael-mapper` owned by `raphael`
3. **Virtual environment** — Runs `python3 -m venv` as the `raphael` user
4. **Dependency install** — Pip-installs all packages into the venv
5. **App files** — Copies source from `files/raphael-mapper/` to the install directory
6. **Systemd unit** — Writes `/etc/systemd/system/raphael-mapper.service`
7. **Enable & start** — Activates the service with `daemon_reload`

### Systemd Unit Details

- **Type**: `simple`
- **ExecStart**: `/opt/raphael-mapper/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8003`
- **Restart policy**: `always` with 3-second delay
- **Runs as**: `raphael:raphael`
- **Wanted by**: `multi-user.target`

### Data Flow

```
Client (Raphael orchestrator)
  │  POST tarball upload
  ▼
FastAPI (port 8003)
  │  Extract tarball, skip noise dirs
  │  Dispatch each file by extension:
  │    .py  → py_parser.py
  │    .js  → tree-sitter parser
  │    .html → BeautifulSoup
  │    .css → tinycss2
  │    .json/.yml → config_parser.py
  ▼
contract.py (cross-reference JS↔HTML↔Python routes)
  ▼
JSON response + optional Markdown render
```

The service is entirely stateless per-request (aside from the in-process LRU cache). No database, no persistent storage—just parse, map, and return.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:30 PM EST.*
