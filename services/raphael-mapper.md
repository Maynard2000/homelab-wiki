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
- `POST /parse` — accepts a `.tar.gz` upload, extracts it, runs all parsers, builds a contract report, and returns a Markdown summary.

### `py_parser.py` — Python AST Parser

Uses Python's stdlib `ast` module to walk each `.py` file. It extracts:

- **Classes** with base classes, methods (including `async` detection), and line ranges.
- **Top-level functions** with arguments, return types, and decorators.
- **HTTP routes** by detecting decorators like `@app.get("/path")` or `@router.post(...)`.
- **Syntax errors** — if a file fails to parse, the error is captured rather than crashing the service.

### `web_parser.py` — HTML, CSS, and JavaScript Parser

Handles front-end assets:

- **HTML** — extracts element IDs via BeautifulSoup.
- **CSS** — parses selectors using `tinycss2`.
- **JavaScript** — uses `tree-sitter-javascript` to find `document.getElementById()` calls, `fetch()` / `EventSource` endpoint URLs, and DOM ID references.

### `config_parser.py` — Config Key Map

For `.json` and YAML-like config files, it extracts top-level keys and line numbers (capped at 40 keys) to give Raphael a quick inventory of configuration surface area without loading the full file.

### `contract.py` — Web Contract Report Builder

This is the **cross-reference engine**. It takes the parsed output from all parsers and checks for consistency:

- **MISSING_HTML_ID** — JS queries a `#id` that doesn't exist in any HTML template.
- **MISSING_API_ROUTE** — JS calls a `fetch()` or `EventSource` URL with no matching FastAPI route defined in Python.
- **PYTHON_SYNTAX_ERROR** — a `.py` file failed to parse.

It also renders a full Markdown report (`render_markdown`) with all routes, classes, functions, and warnings — this is the compact output consumed by Raphael's Scout & Surgeon pipeline.

---

## How It Is Deployed & Wired Together

### Deployment Flow (Ansible)

The `deploy_mapper.yml` playbook handles everything:

1. **Creates** the `raphael` system user (nologin, no home).
2. **Creates** `/opt/raphael-mapper` with `0755` permissions.
3. **Builds** a Python venv inside the install directory.
4. **Installs** all pip dependencies into the venv.
5. **Copies** application files from `files/raphael-mapper/` into `/opt/raphael-mapper/`.
6. **Writes** the systemd unit file to `/etc/systemd/system/raphael-mapper.service`.
7. **Enables and starts** the service.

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

The service binds to all interfaces on port `8003`, restarts automatically on failure with a 3-second backoff, and runs under the unprivileged `raphael` user.

### Data Flow

1. **Raphael (Scout pipeline)** packages a target repo as a `.tar.gz` and POSTs it to `http://orin-nano:8003/parse`.
2. `main.py` extracts the tarball, hashes each file, checks the LRU cache, and dispatches to the correct parser based on file extension.
3. All parsed results are fed into `contract.py` which cross-references front-end calls against back-end routes.
4. The final Markdown report (~1.5k–3k tokens) is returned to Raphael, which uses it to plan surgical code edits without ever reading full source files.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **AST** | Abstract Syntax Tree | The core data structure — a tree representation of source code that lets Raphael understand code structure without reading raw text. |
| **API** | Application Programming Interface | The HTTP interface (`/parse`, `/health`) that other services call to use the mapper. |
| **LRU** | Least Recently Used | The cache eviction strategy — oldest unused entries are dropped when the 16-entry cache is full. |
| **ASGI** | Asynchronous Server Gateway Interface | The Python web server spec that `uvicorn` implements, enabling async request handling. |
| **DOM** | Document Object Model | The browser's tree of HTML elements; the JS parser checks DOM queries against actual HTML IDs. |
| **IaC** | Infrastructure as Code | The Ansible playbook approach — the entire service is defined declaratively in YAML, not configured by hand. |
| **venv** | Virtual Environment | An isolated Python environment so mapper dependencies don't conflict with system packages. |
| **Tarball** | Tape Archive (`.tar.gz`) | The compressed file format used to ship entire repos to the mapper in a single upload. |
| **CSS** | Cascading Style Sheets | Parsed by `tinycss2` to map style selectors in front-end files. |
| **YAML** | YAML Ain't Markup Language | The config format for Ansible playbooks and many config files the parser inspects. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:35 AM EST.*
