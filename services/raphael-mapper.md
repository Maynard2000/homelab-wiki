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

Uses Python's stdlib `ast` module to walk each `.py` file and extract:

- **Classes** — name, base classes, methods (with argument lists, async flag, line ranges).
- **Functions** — name, arguments, return type, async flag, line range.
- **Routes** — detects FastAPI/Flask-style decorators (`@app.get`, `@router.post`, etc.) and records HTTP method, path, router owner, handler name, and line number.
- **Syntax errors** — captures `SyntaxError` with line number instead of crashing.

### `web_parser.py` — HTML, CSS & JavaScript Parser

Handles three file types:

- **HTML** — extracts element IDs via `beautifulsoup4`.
- **CSS** — parses selectors using `tinycss2`.
- **JavaScript** — uses `tree-sitter` with the JavaScript grammar to find `getElementById` / `#id` DOM references and `fetch` / `EventSource` API call URLs.

### `config_parser.py` — Config Key Extractor

For `.json` and YAML-like config files, extracts top-level keys and line counts (capped at 40 keys) to give a quick structural overview without dumping full contents.

### `contract.py` — Web Contract Report Builder

This is the **cross-reference engine**. It takes all parsed data and checks for mismatches:

- **`MISSING_HTML_ID`** — JS code queries a `#id` that doesn't exist in any HTML template.
- **`MISSING_API_ROUTE`** — JS `fetch()` or `EventSource` calls a URL that has no matching FastAPI route (with support for parameterized routes like `/items/{item_id}`).
- **`PYTHON_SYNTAX_ERROR`** — flags any `.py` file that failed to parse.

It also renders a full **Markdown report** with all modules, classes, functions, routes, HTML IDs, CSS selectors, JS references, and warnings — the compact output that feeds into Raphael's code-editing pipeline.

---

## How It Is Deployed & Wired Together

### Deployment Flow (Ansible)

The `deploy_mapper.yml` playbook handles everything:

1. **Creates** the `raphael` system user (nologin, no home).
2. **Creates** `/opt/raphael-mapper` with `0755` permissions.
3. **Builds** a Python venv inside the install directory.
4. **Installs** all pip dependencies into the venv.
5. **Copies** application files from `files/raphael-mapper/` in the repo.
6. **Writes** the systemd unit file to `/etc/systemd/system/raphael-mapper.service`.
7. **Enables and starts** the service.

Handlers reload systemd and restart the service on any file change.

### Systemd Unit

```ini
[Service]
Type=simple
User=raphael
ExecStart=/opt/raphael-mapper/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8003
Restart=always
RestartSec=3
```

The service binds to **port 8003** on all interfaces, runs as the unprivileged `raphael` user, and auto-restarts on failure with a 3-second backoff.

### Data Flow

1. **Raphael's Scout & Surgeon pipeline** packages a target repo as a `.tar.gz`.
2. It `POST`s the tarball to `http://orin-nano:8003/parse`.
3. `main.py` extracts the archive, skips ignored directories, and hashes each file's content.
4. Files are dispatched to the correct parser based on extension (`.py` → `py_parser`, `.html` → `web_parser`, `.js` → `web_parser`, `.css` → `web_parser`, `.json`/YAML → `config_parser`).
5. `contract.py` cross-references all parsed data and generates warnings.
6. A Markdown report (~1.5k–3k tokens) is returned to the caller — compact enough to fit in an LLM context window for targeted code edits.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **AST** | Abstract Syntax Tree | A tree representation of source code structure. `raphael-mapper` builds ASTs to extract classes, functions, and routes without reading full files — saving tokens. |
| **API** | Application Programming Interface | The HTTP interface (`/health`, `/parse`) that other services call to use the mapper. |
| **ASGI** | Asynchronous Server Gateway Interface | The Python web server spec that `uvicorn` implements, enabling async request handling. |
| **CSS** | Cascading Style Sheets | Stylesheet files parsed by `tinycss2` to map selectors in web contract checks. |
| **DOM** | Document Object Model | The tree of HTML elements. JS `getElementById` calls are checked against actual DOM IDs in HTML templates. |
| **HTML** | HyperText Markup Language | Template files parsed to extract element IDs for contract validation. |
| **HTTP** | HyperText Transfer Protocol | The protocol used by the mapper's endpoints and by the routes it discovers in Python code. |
| **JSON** | JavaScript Object Notation | Config file format parsed by `config_parser.py` for key extraction. |
| **LRU** | Least Recently Used | The cache eviction strategy in `main.py` — oldest entries are dropped when the cache exceeds 16 entries. |
| **SDK** | Software Development Kit | Not directly used, but the mapper acts as

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:51 AM EST.*
