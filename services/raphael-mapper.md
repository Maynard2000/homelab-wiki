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
- **Syntax errors** — reports the first `SyntaxError` with line number instead of crashing.

### `web_parser.py` — HTML, CSS & JavaScript Parser

Handles three file types:

- **HTML** — extracts all `id` attributes via BeautifulSoup.
- **CSS** — parses stylesheets with `tinycss2`.
- **JavaScript** — uses `tree-sitter` with the JavaScript grammar to find:
  - `document.getElementById("...")` and `#id` selector references (`dom_ids`).
  - `fetch()` and `EventSource()` call URLs (`fetches`).

### `config_parser.py` — Config Key Map

For `.json` files, it parses the top-level keys. For YAML/INI-style files, it scans for `key:` patterns at the top level (no indentation, not comments). Returns up to 40 top-level keys with line numbers.

### `contract.py` — Web Contract Report Builder

This is the cross-file validation engine. It takes all parsed output and checks for **broken contracts**:

- **`MISSING_HTML_ID`** — JavaScript queries a `#id` that doesn't exist in any HTML template.
- **`MISSING_API_ROUTE`** — JavaScript calls `fetch()` or `EventSource()` against a URL that has no matching FastAPI route (with support for parameterized routes like `/items/{item_id}`).
- **`PYTHON_SYNTAX_ERROR`** — any Python file that fails to parse.

It then renders a full Markdown report with all parsed modules, routes, classes, functions, and warnings.

---

## How It Is Deployed & Wired Together

### Deployment Flow (Ansible)

The `deploy_mapper.yml` playbook automates the full lifecycle:

1. **Create system user** `raphael` with `nologin` shell.
2. **Create install directory** `/opt/raphael-mapper` owned by `raphael`.
3. **Create Python venv** and install all dependencies via `pip`.
4. **Copy application files** from `files/raphael-mapper/` into the install directory.
5. **Install systemd unit** at `/etc/systemd/system/raphael-mapper.service`.
6. **Enable and start** the service.

Handlers reload systemd and restart the service on file changes.

### Systemd Unit

```ini
ExecStart=/opt/raphael-mapper/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8003
Restart=always
RestartSec=3
```

The service runs as the unprivileged `raphael` user, binds to all interfaces on port `8003`, and auto-restarts on failure with a 3-second backoff.

### Data Flow

1. **Raphael (Scout pipeline)** packages a target repo as a `.tar.gz` and POSTs it to `http://192.168.1.116:8003/parse`.
2. `main.py` extracts the tarball, hashes each file's content, and checks the LRU cache.
3. Uncached files are dispatched to the correct parser based on extension (`.py`, `.html`, `.css`, `.js`, `.json`, `.yml`/`.yaml`).
4. All parsed results are fed into `contract.py` to build the cross-file contract report.
5. A Markdown summary is returned to the caller — compact enough to fit in an LLM context window.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Full Name | Why It Matters Here |
|------|-----------|---------------------|
| **AST** | Abstract Syntax Tree | The core data structure — a tree representation of source code that lets Raphael understand code structure without reading raw text. |
| **API** | Application Programming Interface | The HTTP interface (`/parse`, `/health`) that other services call to use the mapper. |
| **LRU** | Least Recently Used | The cache eviction strategy — oldest unused entries are dropped when the 16-entry cache is full. |
| **ASGI** | Asynchronous Server Gateway Interface | The Python web server spec that `uvicorn` implements, enabling async request handling. |
| **YAML** | YAML Ain't Markup Language | Config file format parsed by `config_parser.py` for top-level key extraction. |
| **DOM** | Document Object Model | The browser's tree of HTML elements — the mapper checks JS `getElementById` calls against actual DOM IDs. |
| **IaC** | Infrastructure as Code | The Ansible playbook approach — the entire service is defined declaratively and reproducible. |
| **venv** | Virtual Environment | An isolated Python environment preventing dependency conflicts with other services on the host. |
| **tar.gz** | Tape Archive (gzip-compressed) | The upload format — repos are bundled into a single compressed archive for transport. |
| **HTTP** | HyperText Transfer Protocol | The protocol used for all mapper communication. |
| **JSON** | JavaScript Object Notation | One of the config formats parsed by `config_parser.py`. |
| **CSS** | Cascading Style Sheets | Parsed by `tinycss2` to understand frontend styling structure. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:23 AM EST.*
