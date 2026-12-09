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

### `py_parser.py` — Python AST Parser

Uses Python's stdlib `ast` module to extract:

- **Classes** — name, base classes, line range, and all methods (including async detection, argument lists, and return annotations)
- **Top-level functions** — name, async flag, args, return type, line range
- **HTTP routes** — detected by inspecting decorators for calls like `@app.get(...)`, `@router.post(...)`, etc. Each route captures the HTTP method, path string, router owner, handler name, and line number
- **Syntax errors** — if `ast.parse()` fails, the error message and line number are captured rather than crashing

### `contract.py` — Web Contract Validator

Cross-references parsed artifacts to find broken front-end ↔ back-end contracts:

- **HTML ID matching** — collects all `id` attributes from parsed HTML templates, then checks every `getElementById` / `#id` selector in JavaScript against that set. Missing IDs produce `MISSING_HTML_ID` warnings.
- **API route matching** — collects all FastAPI route paths from Python parsers, then checks every `fetch()` or `EventSource` URL in JavaScript against those routes. Unmatched calls produce `MISSING_API_ROUTE` warnings. URL normalization strips query params and replaces template expressions (`${id}`) with `{param}` before comparison.
- **Python syntax errors** — any file that failed to parse is surfaced as a `PYTHON_SYNTAX_ERROR` warning.

The module also provides `render_markdown()` which produces a human-readable Markdown report of the full AST map and contract warnings.

### `config_parser.py` — Config Key Map

A lightweight parser for configuration files:

- **JSON files** — loads the file and extracts top-level keys
- **YAML/INI-style files** — scans for top-level `key:` lines (no leading whitespace, not comments) and records the key name and line number
- Returns the file path, total line count, and up to 40 top-level keys

---

## Deployment & Wiring

### Ansible Playbook (`deploy_mapper.yml`)

The playbook targets `orin-nano` and executes these steps in order:

1. **Create system user** — ensures the `raphael` user exists as a system account with no shell and no home directory
2. **Create install directory** — `/opt/raphael-mapper` owned by `raphael`
3. **Create Python venv** — runs `python3 -m venv` as the `raphael` user
4. **Install dependencies** — pip-installs all packages into the venv
5. **Deploy application files** — copies from `files/raphael-mapper/` into the install directory
6. **Install systemd unit** — writes `raphael-mapper.service` to `/etc/systemd/system/`
7. **Enable & start** — activates the service with `daemon_reload`

Handlers reload systemd and restart the service on file changes.

### Systemd Unit

```ini
ExecStart=/opt/raphael-mapper/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8003
Restart=always
RestartSec=3
```

The service runs as the unprivileged `raphael` user, starts after `network.target`, and auto-restarts on failure with a 3-second backoff.

### Data Flow

1. Client uploads a repo tarball to `http://orin-nano:8003`
2. `main.py` extracts and dispatches files by extension
3. `.py` files → `py_parser.py` (stdlib AST)
4. `.js` files → `tree-sitter-javascript` parser
5. `.html` files → `beautifulsoup4`
6. `.css` files → `tinycss2`
7. Config files (`.json`, `.yml`, `.yaml`, `.ini`, `.toml`) → `config_parser.py`
8. `contract.py` cross-references all parsed results and emits warnings
9. Final structured JSON (or Markdown) response is returned to the caller

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:11 AM EST.*
