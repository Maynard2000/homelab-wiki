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

### `parsers/py_parser.py` — Python AST Parser

Uses Python's stdlib `ast` module to walk each `.py` file and extract:

- **Classes** with base classes, method signatures (including `async`), and line ranges.
- **Top-level functions** with arguments, return types, and decorators.
- **HTTP routes** by detecting decorators like `@app.get(...)`, `@router.post(...)`, etc.
- **Syntax errors** — if a file fails to parse, the error is captured and reported rather than crashing the service.

### `parsers/web_parser.py` — HTML, CSS, and JS Parser

Handles three web asset types:

- **HTML** — extracts element IDs via `beautifulsoup4`, useful for cross-referencing DOM queries in JavaScript.
- **CSS** — parsed with `tinycss2` for selector extraction.
- **JavaScript** — parsed with `tree-sitter` to find `getElementById` / `#id` selectors and `fetch` / `EventSource` endpoint calls.

### `parsers/config_parser.py` — Config Key Map

Extracts top-level keys from `.json` and YAML-like config files (line-based `key: value` detection). Caps output at 40 keys per file to keep token counts low.

### `contract.py` — Web Contract Report Builder

This is the **cross-reference engine**. It takes the parsed output from all parsers and checks for broken contracts:

- **`MISSING_HTML_ID`** — JavaScript references a DOM element ID that doesn't exist in any HTML template.
- **`MISSING_API_ROUTE`** — JavaScript calls a `fetch` or `EventSource` URL that has no matching FastAPI route.
- **`PYTHON_SYNTAX_ERROR`** — a Python file failed to parse.

It also renders a full **Markdown report** with all routes, classes, functions, and warnings — this is the compact output consumed by the Scout & Surgeon pipeline.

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

The service runs as:

```
ExecStart=/opt/raphael-mapper/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8003
```

- **Type:** `simple` (foreground process)
- **Restart:** `always` with 3-second delay
- **User/Group:** `raphael` (unprivileged)
- **Binds:** `0.0.0.0:8003` — accessible on the local network

### Data Flow

1. **Raphael's Scout pipeline** packages a repo as a `.tar.gz` and POSTs it to `http://192.168.1.116:8003/parse`.
2. `main.py` extracts the tarball, hashes each file, checks the LRU cache, and dispatches to the correct parser based on file extension.
3. All parser results are fed into `contract.py` which builds the cross-reference report.
4. A Markdown summary is returned — typically 1.5k–3k tokens — giving Raphael a compact, structured view of the entire codebase without reading raw files.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **AST** | Abstract Syntax Tree | The core data structure — a tree representation of source code that lets Raphael understand code structure without reading raw text. |
| **API** | Application Programming Interface | The HTTP interface (`/parse`, `/health`) that other services call to use the mapper. |
| **LRU** | Least Recently Used | The cache eviction strategy — oldest unused entries are dropped when the 16-entry cache is full, keeping memory bounded. |
| **ASGI** | Asynchronous Server Gateway Interface | The Python web server spec that `uvicorn` implements, enabling async request handling. |
| **DOM** | Document Object Model | The browser's tree of HTML elements — the contract checker verifies JS DOM queries match actual HTML IDs. |
| **YAML** | YAML Ain't Markup Language | The config format for Ansible playbooks and many config files parsed by `config_parser.py`. |
| **venv** | Virtual Environment | An isolated Python environment so `raphael-mapper`'s dependencies don't conflict with system packages. |
| **Tarball** | Tape Archive (`.tar.gz`) | The compressed upload format — repos are bundled into a single file for transport to the mapper. |
| **IaC** | Infrastructure as Code | The Ansible playbook approach — the entire service deployment is defined in version-controlled YAML, not manual setup. |
| **Systemd** | System Daemon | The init system managing the service lifecycle (start, restart, enable on boot). |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:09 PM EST.*
