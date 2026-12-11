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

- **Classes** — name, base classes, methods (with async flag, args, return type, line ranges)
- **Top-level functions** — name, args, return type, async flag, line ranges
- **Routes** — detects FastAPI-style decorators (`@app.get`, `@router.post`, etc.) and records HTTP method, path, router owner, handler name, and line number
- **Syntax errors** — captures `SyntaxError` with line number and message instead of crashing

### `contract.py` — Cross-File Contract Verifier

Builds a consistency report across the parsed repo:

- **HTML ID ↔ JS DOM queries** — flags any `getElementById` / `#id` selector in JavaScript that has no matching `id` in HTML templates (`MISSING_HTML_ID`)
- **JS fetch/EventSource ↔ FastAPI routes** — normalizes URLs (strips query params, replaces `${...}` with `{param}`) and checks against defined Python routes, including parameterized route matching (`MISSING_API_ROUTE`)
- **Python syntax errors** — surfaces any file that failed to parse (`PYTHON_SYNTAX_ERROR`)

Also provides `render_markdown()` to produce a human-readable Markdown summary of the full AST + contract report.

### `config_parser.py` — Config Key Map

Handles `.json` and YAML-style config files:

- **JSON** — parses and lists top-level keys
- **YAML/INI-like** — scans for top-level `key:` lines (non-indented, non-comment), recording key name and line number
- Returns file path, line count, and up to 40 top-level keys

---

## Deployment & Wiring

### Ansible Playbook (`deploy_mapper.yml`)

The playbook runs against `orin-nano` with `become: true` and executes these steps in order:

1. **Create system user** — ensures `raphael` exists as a system account with `/usr/sbin/nologin` and no home directory
2. **Create install directory** — `/opt/raphael-mapper` owned by `raphael:raphael`, mode `0755`
3. **Create Python venv** — `python3 -m venv` inside the install dir, run as the `raphael` user
4. **Install dependencies** — pip-installs all packages into the venv
5. **Deploy app files** — copies from `files/raphael-mapper/` to `/opt/raphael-mapper/`, triggers restart handler on change
6. **Install systemd unit** — writes `/etc/systemd/system/raphael-mapper.service`
7. **Enable & start** — activates the service with `daemon_reload: true`

### Systemd Unit

```ini
[Service]
Type=simple
User=raphael
WorkingDirectory=/opt/raphael-mapper
ExecStart=/opt/raphael-mapper/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8003
Restart=always
RestartSec=3
```

The service binds to all interfaces on port **8003**, restarts automatically on failure with a 3-second backoff, and starts after `network.target`.

### Data Flow

1. Client POSTs a `.tar.gz` repo archive to the FastAPI endpoint
2. `main.py` extracts the archive, hashes content, checks LRU cache
3. Files are dispatched by extension: `.py` → `py_parser`, `.html` → BeautifulSoup, `.js` → tree-sitter, `.css` → tinycss2, `.json`/YAML → `config_parser`
4. `contract.py` cross-references parsed results to detect broken contracts
5. Structured JSON (or rendered Markdown) is returned to the caller

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 08:03 PM EST.*
