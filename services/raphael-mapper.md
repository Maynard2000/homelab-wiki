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
- `POST /parse` — accepts a `.tar.gz` upload, extracts it, routes each file to the correct parser, runs contract checks, and returns a structured Markdown report.

### `py_parser.py` — Python Source Parser

Uses Python's stdlib `ast` module to walk each `.py` file and extract:

- **Classes** — name, base classes, methods (with argument lists, async flag, line ranges).
- **Functions** — name, arguments, return type, async flag, line range.
- **Routes** — detects FastAPI/Flask-style decorators (`@app.get`, `@router.post`, etc.) and records HTTP method, path, router owner, handler name, and line number.
- **Syntax errors** — catches `SyntaxError` and reports the line and message instead of crashing.

### `web_parser.py` — HTML, CSS, and JavaScript Parser

Handles three file types:

- **HTML** — extracts element IDs via `beautifulsoup4`.
- **CSS** — parses selectors using `tinycss2`.
- **JavaScript** — uses `tree-sitter-javascript` to find `document.getElementById` / `#id` selector references and `fetch` / `EventSource` endpoint URLs.

### `config_parser.py` — Config Key Map

For `.json` and YAML-style config files, extracts top-level keys with line numbers (capped at 40 keys) and the total line count. This gives Raphael a quick inventory of configuration surface area without reading the full file.

### `contract.py` — Web Contract Checker & Report Renderer

This is the cross-file validation layer. It compares parsed data across languages and emits warnings:

- **`MISSING_HTML_ID`** — JavaScript queries a `#id` that doesn't exist in any HTML template.
- **`MISSING_API_ROUTE`** — JavaScript `fetch` or `EventSource` calls a URL with no matching FastAPI route (supports parameterized route matching like `/items/{item_id}`).
- **`PYTHON_SYNTAX_ERROR`** — a Python file failed to parse.

It also renders the final **Markdown report** with sections for contract warnings, Python modules (routes, classes, functions), and config key maps.

---

## How It Is Deployed & Wired Together

### Ansible Playbook (`deploy_mapper.yml`)

The playbook targets `orin-nano` with `become: true` (root) and performs these steps in order:

1. **Create system user** `raphael` with `/usr/sbin/nologin` shell and no home directory.
2. **Create install directory** `/opt/raphael-mapper` owned by `raphael`.
3. **Create Python venv** at `/opt/raphael-mapper/venv` (idempotent — skips if `pip` already exists).
4. **Install dependencies** via `ansible.builtin.pip` into the venv.
5. **Copy application files** from `files/raphael-mapper/` into the install directory.
6. **Write systemd unit** to `/etc/systemd/system/raphael-mapper.service`.
7. **Enable and start** the service with `daemon_reload`.

Handlers reload systemd and restart the service on file changes.

### Systemd Unit

```ini
ExecStart=/opt/raphael-mapper/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8003
Restart=always
RestartSec=3
```

The service runs as the unprivileged `raphael` user, binds to all interfaces on port `8003`, and auto-restarts on failure with a 3-second backoff.

### Data Flow

1. **Raphael (Scout pipeline)** packages a target repository as a `.tar.gz` and POSTs it to `http://192.168.1.116:8003/parse`.
2. **`main.py`** extracts the tarball, hashes content for cache lookup, and dispatches each file to `py_parser`, `web_parser`, or `config_parser` based on extension.
3. **`contract.py`** cross-references the parsed results and generates warnings.
4. The final Markdown report (~1.5k–3k tokens) is returned to Raphael, which uses it to plan surgical code edits without loading full file contents into the LLM context.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **AST** | Abstract Syntax Tree | A tree representation of source code structure. `raphael-mapper` parses repos into ASTs so Raphael can understand code layout without reading every line. |
| **API** | Application Programming Interface | The HTTP interface (`/parse`, `/health`) that other services call to use the mapper. |
| **LRU** | Least Recently Used | Cache eviction policy — the mapper keeps only 16 most-recent parse results, discarding older ones to bound memory. |
| **ASGI** | Asynchronous Server Gateway Interface | The Python spec for async web servers. `uvicorn` implements it, allowing FastAPI to handle concurrent requests efficiently. |
| **YAML** | YAML Ain't Markup Language | Config file format parsed by `config_parser.py` for top-level key extraction. |
| **JSON** | JavaScript Object Notation | Another config format the parser handles, extracting top-level keys from structured data. |
| **CSS** | Cascading Style Sheets | Web styling language parsed by `tinycss2` to map selectors in web projects. |
| **HTML** | HyperText Markup Language | Web page structure parsed by `beautifulsoup4` to extract element IDs for contract checking. |
| **DOM** | Document Object Model | The browser's in-memory tree of HTML elements. The contract checker validates that JS DOM queries reference IDs that actually exist. |
| **venv** |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:48 PM EST.*
