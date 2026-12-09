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

- **Classes** — name, base classes, line span, and all methods (with argument lists, return annotations, and async flags).
- **Top-level functions** — name, arguments, return type, async flag, and line span.
- **HTTP routes** — detects decorators matching `@app.get`, `@router.post`, etc. (case-insensitive match against `get`, `post`, `put`, `delete`, `patch`, `options`, `head`, `websocket`). Records method, path, router owner, handler name, and line number.
- **Syntax errors** — if `ast.parse` fails, the error message and line number are captured rather than crashing.

### `contract.py` — Web Contract Validator

Cross-references parsed artifacts to detect broken front-end/back-end contracts:

- **HTML ID checks** — collects all `id` attributes from parsed HTML templates, then flags any JavaScript `getElementById` or `#id` selector that references a missing ID (`MISSING_HTML_ID` warning).
- **API route checks** — collects all FastAPI route paths from Python parsers, then flags any JavaScript `fetch()` or `EventSource` call whose URL doesn't match a known route (`MISSING_API_ROUTE` warning). URL normalization strips query strings and replaces template expressions like `${id}` with `{param}` for matching.
- **Python syntax error propagation** — any file with a syntax error is surfaced as a `PYTHON_SYNTAX_ERROR` warning.

The `render_markdown` function produces a human-readable Markdown report listing all warnings, Python modules (routes, classes, methods, functions), and other parsed artifacts.

### `config_parser.py` — Config Key Map Extractor

Handles JSON and YAML-style config files:

- **JSON files** — parses with `json.loads` and extracts top-level keys.
- **YAML/flat files** — scans for non-indented `key:` lines, recording the key name and line number.
- Output is capped at 40 top-level keys per file to keep token counts low.

---

## Deployment & Wiring

### Ansible Playbook Flow (`deploy_mapper.yml`)

The playbook targets `orin-nano` with `become: true` and executes these steps in order:

1. **Create system user** — ensures the `raphael` user exists as a system account with no shell and no home directory.
2. **Create install directory** — `/opt/raphael-mapper` owned by `raphael:raphael`, mode `0755`.
3. **Create Python venv** — runs `python3 -m venv` as the `raphael` user (idempotent via `creates` guard).
4. **Install dependencies** — pip-installs all seven packages into the venv.
5. **Deploy application files** — copies from `files/raphael-mapper/` in the repo to `/opt/raphael-mapper/`, mode `0644`. Triggers a restart handler on change.
6. **Install systemd unit** — writes `/etc/systemd/system/raphael-mapper.service` with the unit definition below. Triggers both `Reload systemd` and `Restart raphael-mapper` handlers.
7. **Enable & start** — activates the service at boot and ensures it's running.

### Systemd Unit (`raphael-mapper.service`)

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
- **Binds to `0.0.0.0:8003`** — accessible from the LAN, not just localhost.
- **`Restart=always`** with a 3-second delay — the service self-heals on crashes.
- **Runs as `raphael`** — unprivileged user, no shell access, no home directory, minimizing attack surface.

### Data Flow

1. A client (typically Raphael's orchestrator) sends a **tarball upload** to the FastAPI endpoint on port `8003`.
2. `main.py` extracts the tarball, filters out noise directories, and hashes content for cache lookup.
3. Each source file is dispatched to the correct parser based on extension (`.py` → `py_parser`, `.js` → tree-sitter, `.html` → BeautifulSoup, `.json`/`.yaml` → `config_parser`).
4. `contract.py` cross-references all parsed results and generates warnings for broken contracts.
5. The final structured summary (AST + contract map + config keys) is returned as a compact JSON or Markdown response — typically 1.5k–3k tokens for an entire repo.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:18 AM EST.*
