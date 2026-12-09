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

- **Classes** — name, base classes, line range, and all methods (including `async` flag, argument names, and return annotations).
- **Top-level functions** — name, `async` flag, arguments, return type, and line range.
- **HTTP routes** — detects decorators like `@app.get("/path")`, `@router.post(...)`, etc., extracting the HTTP method, path, router owner, handler name, and line number.
- **Syntax errors** — if `ast.parse()` fails, the error message and line number are captured rather than crashing.

### `parsers/contract.py` — Web Contract Mapper

Cross-references parsed artifacts to find broken front-end ↔ back-end contracts:

- **HTML ID checks** — collects all `id` attributes from parsed HTML templates, then flags any JavaScript `getElementById` or `#id` selector that references a missing ID.
- **API route checks** — collects all FastAPI route paths from Python parsers, then flags any JavaScript `fetch()` or `EventSource` call whose URL doesn't match a known route (with support for parameterized routes like `/items/{item_id}`).
- **Python syntax error propagation** — surfaces any syntax errors detected during parsing.

The `render_markdown()` function produces a human-readable Markdown report summarizing all modules, routes, classes, functions, and contract warnings.

### `parsers/config_parser.py` — Config Key Map

Handles `.json` and YAML-like config files by extracting top-level keys (capped at 40) with line numbers, giving Raphael a quick inventory of configuration surface area without reading full file contents.

---

## Deployment & Wiring

### Ansible Playbook Flow (`deploy_mapper.yml`)

1. **Create system user** — `raphael` with `/usr/sbin/nologin`, no home directory.
2. **Create install directory** — `/opt/raphael-mapper` owned by `raphael`.
3. **Create Python venv** — `python3 -m venv` inside the install dir.
4. **Install dependencies** — pip-installs all packages into the venv.
5. **Copy application files** — from `files/raphael-mapper/` in the repo to the install dir.
6. **Install systemd unit** — writes `/etc/systemd/system/raphael-mapper.service`.
7. **Enable & start** — activates the service with `daemon_reload`.

### Systemd Unit Details

```ini
ExecStart=/opt/raphael-mapper/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8003
Restart=always
RestartSec=3
```

The service runs as the unprivileged `raphael` user, binds to all interfaces on port **8003**, and auto-restarts on failure with a 3-second backoff.

### Data Flow

1. Client (Raphael orchestrator) sends a repo tarball via `POST` to port `8003`.
2. `main.py` extracts the tarball, skips noise directories, and routes each file to the correct parser based on extension.
3. Parsed results are cached by content hash (LRU, 16 entries max).
4. `contract.py` cross-references HTML IDs, JS fetch calls, and Python routes to produce warnings.
5. A Markdown summary is returned to the caller — compact enough to fit in a single LLM prompt context.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:06 AM EST.*
