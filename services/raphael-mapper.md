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

- **Classes** — name, base classes, line range, and all methods (including async detection, argument lists, and return annotations).
- **Top-level functions** — name, async flag, arguments, return type, and line range.
- **Routes** — detects FastAPI/Flask-style decorators (`@app.get`, `@router.post`, etc.) by inspecting `ast.Call` nodes whose attribute name matches an HTTP method. Extracts method, path, router owner, handler name, and line number.
- **Syntax errors** — if `ast.parse` fails, the error message and line number are captured rather than crashing.

### `contract.py` — Cross-File Contract Verifier

This is the "surgeon" layer that catches broken references across files:

- **HTML ID ↔ JS DOM queries** — collects all `id` attributes from parsed HTML templates, then checks every `getElementById` / `#id` selector in JavaScript files. Missing IDs produce `MISSING_HTML_ID` warnings.
- **JS fetch/EventSource ↔ Python routes** — normalizes URLs (strips query params, replaces `${...}` template expressions with `{param}`), then matches against discovered FastAPI route paths using parameterized regex. Unmatched calls produce `MISSING_API_ROUTE` warnings.
- **Python syntax errors** — surfaces any `PYTHON_SYNTAX_ERROR` from the parser.

The `render_markdown` function formats the full parsed result plus contract report into a single Markdown document suitable for LLM consumption.

### `config_parser.py` — Config Key Map

Handles `.json` and YAML-like config files:

- **JSON** — parses the file and extracts top-level keys.
- **YAML/INI-style** — scans for top-level `key:` lines (no leading whitespace, not comments), recording the key name and line number.
- Caps output at 40 keys per file to keep token counts bounded.

---

## Deployment & Wiring

### Ansible Playbook Flow (`deploy_mapper.yml`)

1. **User creation** — ensures the `raphael` system user exists with `nologin` shell and no home directory.
2. **Directory setup** — creates `/opt/raphael-mapper` owned by `raphael`.
3. **Virtual environment** — runs `python3 -m venv` as the `raphael` user (idempotent via `creates` guard).
4. **Dependency install** — pip-installs all packages into the venv.
5. **App file copy** — syncs `files/raphael-mapper/` to the install directory; triggers a restart handler on change.
6. **Systemd unit** — writes `/etc/systemd/system/raphael-mapper.service` with:
   - `Type=simple`, runs as `raphael:raphael`
   - `ExecStart=.../venv/bin/uvicorn main:app --host 0.0.0.0 --port 8003`
   - `Restart=always`, `RestartSec=3`
7. **Enable & start** — activates the service at boot.

### Data Flow

```
Client (Raphael pipeline)
  │  POST tarball
  ▼
orin-nano:8003 (uvicorn → FastAPI)
  │  extract & dispatch
  ├── py_parser.py    → AST (classes, functions, routes)
  ├── contract.py     → cross-file warnings + Markdown render
  └── config_parser.py → top-level config keys
  │
  ▼
JSON response (structured map)
```

The service is entirely stateless—each request is self-contained. The LRU cache provides a minor optimization for repeated uploads of identical content, but no persistent storage is used.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:42 AM EST.*
