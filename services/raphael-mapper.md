# Raphael AST Repo & Web Contract Mapper

## Overview

`raphael-mapper` is a stateless FastAPI microservice that parses source code repositories on the fly into structured **Abstract Syntax Tree (AST)** summaries, **Web Contract Maps**, and **Config Key Maps**. Its purpose is to enable Raphael's code-editing pipeline to inspect multi-file projects using roughly 1.5k–3k tokens instead of reading entire files verbatim. It runs as a dedicated systemd service on the `orin-nano` host.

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

- **Classes** — name, base classes, line range, and all methods (including `async` flag, argument names, and return annotations)
- **Top-level functions** — name, arguments, return type, line range
- **Route decorators** — detects `@app.get`, `@router.post`, etc. by matching HTTP method names (`get`, `post`, `put`, `delete`, `patch`, `options`, `head`, `websocket`) and extracts the route path, method, router owner, and handler name
- **Syntax errors** — if `ast.parse` fails, the error message and line number are captured rather than crashing

### `contract.py` — Cross-File Contract Verifier

This is the service's differentiating feature. It cross-references parsed artifacts to find broken contracts:

- **HTML ID ↔ JS DOM queries** — checks every `getElementById` / `#id` selector in JavaScript against IDs actually defined in HTML templates. Mismatches produce `MISSING_HTML_ID` warnings.
- **JS fetch/EventSource ↔ FastAPI routes** — normalizes URLs (strips query params, replaces `${id}` templates with `{param}`), then matches against discovered Python route paths using regex. Unmatched calls produce `MISSING_API_ROUTE` warnings.
- **Python syntax errors** — surfaces any files that failed to parse.

The `render_markdown` function then produces a single consolidated Markdown report with all warnings, Python modules (routes, classes, functions), and other parsed artifacts.

### `config_parser.py` — Config Key Map

Handles `.json` and YAML-style config files:

- **JSON** — parses the file and extracts top-level keys
- **YAML/INI-style** — scans for top-level `key:` patterns at column zero, skipping comments and indented lines
- Returns the file path, line count, and up to 40 top-level keys

---

## Deployment & Wiring

### Ansible Playbook (`deploy_mapper.yml`)

The playbook targets `orin-nano` and runs with `become: true` (root). It executes these steps in order:

1. **Create system user** — ensures the `raphael` user exists as a system account with `/usr/sbin/nologin` and no home directory
2. **Create install directory** — `/opt/raphael-mapper` owned by `raphael:raphael`, mode `0755`
3. **Create Python venv** — runs `python3 -m venv` as the `raphael` user (idempotent via `creates` guard)
4. **Install dependencies** — pip-installs all seven packages into the venv
5. **Deploy app files** — copies from `files/raphael-mapper/` to `/opt/raphael-mapper/`, triggers a restart handler on change
6. **Install systemd unit** — writes `/etc/systemd/system/raphael-mapper.service` with the uvicorn command, triggers reload + restart handlers
7. **Enable and start** — activates the service at boot and starts it immediately

### Systemd Unit

```
ExecStart=/opt/raphael-mapper/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8003
```

- **Type:** `simple`
- **User/Group:** `raphael`
- **Restart policy:** `always` with 3-second delay
- **Boot target:** `multi-user.target`

### Data Flow

1. A client (Raphael's editing pipeline) sends a **tarball** of a repository via HTTP POST to `orin-nano:8003`
2. `main.py` extracts the tarball, skips irrelevant directories, and hashes content for cache lookup
3. Each file is dispatched by extension to `py_parser.py`, `contract.py`, or `config_parser.py`
4. The contract verifier cross-references all parsed results
5. A consolidated Markdown report is returned in the HTTP response — compact enough for LLM consumption

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:55 PM EST.*
