# Raphael AST Repo & Web Contract Mapper

## Overview

`raphael-mapper` is a **stateless FastAPI microservice** that parses source code repositories on the fly into structured **Abstract Syntax Tree (AST)** summaries, **Web Contract Maps**, and **Config Key Maps**. Its purpose is to enable Raphael's **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using roughly 1.5k–3k tokens instead of reading entire files verbatim. It runs as a dedicated systemd service on the `orin-nano` host.

---

## What Is Installed & Configured

| Item | Detail |
|------|--------|
| **Target Host** | `orin-nano` (`192.168.1.116`) |
| **Install Directory** | `/opt/raphael-mapper` |
| **System User** | `raphael` (unprivileged, `/usr/sbin/nologin`) |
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

**Endpoints:**

- `GET /health` — returns `{"status": "ok"}` for liveness checks.
- `POST /parse` — accepts a `.tar.gz` upload, extracts it, routes each file to the correct parser, runs the contract checker, and returns a Markdown summary.

### `py_parser.py` — Python Source Parser

Uses Python's stdlib `ast` module to walk each `.py` file and extract:

- **Classes** — name, base classes, line range, and all methods (with argument lists, return annotations, and async flags).
- **Top-level functions** — name, arguments, return type, async flag, line range.
- **HTTP routes** — detects decorators like `@app.get("/path")` by inspecting `ast.Call` nodes whose attribute name matches an HTTP method (`get`, `post`, `put`, `delete`, `patch`, `options`, `head`, `websocket`). Records method, path, router owner, handler name, and line number.
- **Syntax errors** — if `ast.parse()` raises a `SyntaxError`, the file is flagged with the error message and line number rather than crashing the entire parse.

### `web_parser.py` — HTML, CSS & JavaScript Parser

Handles front-end files:

- **HTML** — extracts element IDs via `beautifulsoup4`.
- **CSS** — parses stylesheets with `tinycss2`.
- **JavaScript** — uses `tree-sitter-javascript` to find `document.getElementById()` / `#id` selector references and `fetch()` / `EventSource` endpoint URLs.

### `config_parser.py` — Config Key Extractor

For `.json` and YAML-like config files, extracts top-level keys (capped at 40) and line counts. JSON files are parsed with `json.loads`; other files use a simple line-by-line heuristic looking for `key:` patterns at the start of lines.

### `contract.py` — Web Contract Checker & Markdown Renderer

This is the glue that cross-references parsed data and produces actionable warnings:

- **MISSING_HTML_ID** — flags any JS `getElementById` or `#id` selector that references an ID not found in any HTML template.
- **MISSING_API_ROUTE** — flags any JS `fetch()` or `EventSource` URL that has no matching FastAPI route (with support for parameterized routes like `/items/{item_id}`).
- **PYTHON_SYNTAX_ERROR** — surfaces any file that failed to parse.

It also renders the full output as a Markdown document with sections for contract warnings, Python modules (routes, classes, functions), web assets, and config keys.

---

## How It Is Deployed & Wired Together

### Ansible Playbook (`deploy_mapper.yml`)

The playbook targets `orin-nano` and runs with `become: true` (root privileges):

1. **Creates the `raphael` system user** — unprivileged, no login shell, no home directory.
2. **Creates `/opt/raphael-mapper`** — owned by `raphael`.
3. **Creates a Python venv** inside the install directory.
4. **Installs pip dependencies** into the venv.
5. **Copies application files** from `files/raphael-mapper/` into the install directory.
6. **Writes the systemd unit** to `/etc/systemd/system/raphael-mapper.service`.
7. **Enables and starts** the service.

Handlers reload systemd and restart the service when files change.

### Systemd Unit

```ini
[Service]
Type=simple
User=raphael
ExecStart=/opt/raphael-mapper/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8003
Restart=always
RestartSec=3
```

The service binds to all interfaces on port `8003`, runs as the unprivileged `raphael` user, and auto-restarts on failure with a 3-second backoff.

### Data Flow

1. **Raphael (Scout pipeline)** packages a target repository as a `.tar.gz` and POSTs it to `http://orin-nano:8003/parse`.
2. `main.py` extracts the tarball, hashes each file's content, and checks the LRU cache.
3. Uncached files are dispatched to `py_parser`, `web_parser`, or `config_parser` based on extension.
4. `contract.py` cross-references the parsed results and generates warnings.
5. The final Markdown summary (~1.5k–3k tokens) is returned to Raphael for consumption.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **AST** | Abstract Syntax Tree | The core data structure — a tree representation of source code that lets Raphael understand code structure without reading raw text. |
| **API** | Application Programming Interface | The HTTP interface (`/parse`, `/health`) that other services call to use the mapper. |
| **LRU** | Least Recently Used | The cache eviction policy — oldest unused entries are dropped when the 16-entry limit is reached, keeping memory bounded. |
| **ASGI** | Asynchronous Server Gateway Interface | The Python spec for async web servers; `uvicorn` implements it, allowing FastAPI to handle concurrent requests efficiently. |
| **YAML** | YAML Ain't Markup Language | The format used for Ansible playbooks and systemd unit files — human-readable config that drives automated deployment. |
| **venv** | Virtual Environment | An isolated Python environment so `raphael-mapper`'s dependencies don't conflict with other services on `orin-nano`. |
| **IaC** | Infrastructure as Code | The entire deployment is defined in `deploy_mapper.yml` — no manual SSH setup needed; the homelab is reproducible from Git. |
| **DOM** | Document Object Model | The tree structure browsers build from HTML; the JS parser looks for DOM queries (`getElementById

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:54 PM EST.*
