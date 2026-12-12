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

- **Classes** — name, base classes, line range, and all methods (with argument lists, async flag, return type).
- **Functions** — name, arguments, async flag, return type, line range.
- **Routes** — detects FastAPI/Flask-style decorators (`@app.get`, `@router.post`, etc.) and records HTTP method, path, router owner, handler name, and line number.
- **Syntax errors** — catches `SyntaxError` and reports line/message instead of crashing.

### `web_parser.py` — HTML, CSS, and JavaScript Parser

Handles front-end files:

- **HTML** — extracts element IDs via BeautifulSoup.
- **CSS** — parses stylesheets with `tinycss2`.
- **JavaScript** — uses `tree-sitter-javascript` to find `document.getElementById` calls, `fetch()` / `EventSource` endpoint URLs, and DOM ID references.

### `config_parser.py` — Config Key Map

For `.json` and YAML-like config files, extracts top-level keys and line numbers (capped at 40 keys) to give a quick structural overview without dumping the full file.

### `contract.py` — Web Contract Report Builder

This is the **cross-reference engine**. It takes the parsed output from all parsers and checks for broken contracts:

- **MISSING_HTML_ID** — JS queries `#someId` that doesn't exist in any HTML template.
- **MISSING_API_ROUTE** — JS calls `fetch('/api/thing')` but no matching FastAPI route is defined.
- **PYTHON_SYNTAX_ERROR** — any `.py` file that failed to parse.

It also renders a full Markdown report (`render_markdown`) with all routes, classes, functions, and warnings — this is the compact output fed back to Raphael's LLM context.

---

## How It Is Deployed & Wired Together

### Deployment Flow (Ansible)

The `deploy_mapper.yml` playbook automates the full lifecycle:

1. **Creates** the `raphael` system user (nologin, no home).
2. **Creates** `/opt/raphael-mapper` with `0755` permissions.
3. **Builds** a Python venv and installs all dependencies via `pip`.
4. **Copies** application files from `files/raphael-mapper/` into the install directory.
5. **Writes** the systemd unit file to `/etc/systemd/system/raphael-mapper.service`.
6. **Enables and starts** the service.

Handlers reload systemd and restart the service on any file change.

### Systemd Unit

The service runs as:

```
ExecStart=/opt/raphael-mapper/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8003
```

- **Type:** `simple`
- **Restart policy:** `always` with 3-second delay
- **User/Group:** `raphael` (unprivileged)
- **Wanted by:** `multi-user.target` (starts on boot)

### Data Flow

1. Raphael's Scout pipeline packages a target repo as a `.tar.gz`.
2. It `POST`s the tarball to `http://192.168.1.116:8003/parse`.
3. `main.py` extracts, hashes, checks cache, and dispatches files to parsers.
4. `contract.py` cross-references JS fetches against Python routes and JS DOM IDs against HTML IDs.
5. The Markdown report (~1.5k–3k tokens) is returned to Raphael for code-editing decisions.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **AST** | Abstract Syntax Tree | The core data structure — a tree representation of source code that lets Raphael understand code structure without reading every line. |
| **API** | Application Programming Interface | The HTTP interface (`/parse`, `/health`) that other services call to use the mapper. |
| **LRU** | Least Recently Used | The cache eviction policy — oldest unused repo parse results are dropped first when the 16-entry cache fills. |
| **ASGI** | Asynchronous Server Gateway Interface | The Python web server spec that `uvicorn` implements, enabling async request handling. |
| **YAML** | YAML Ain't Markup Language | The format used for Ansible playbooks and config files that the mapper parses. |
| **DOM** | Document Object Model | The browser's tree of HTML elements — the mapper checks JS DOM queries against actual HTML IDs. |
| **IaC** | Infrastructure as Code | The Ansible playbook approach — the entire service deployment is declarative and version-controlled. |
| **venv** | Virtual Environment | An isolated Python environment so the mapper's dependencies don't conflict with system packages. |
| **tarball** | Tape Archive (`.tar.gz`) | The compressed file format used to ship entire repos to the mapper in a single upload. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:08 AM EST.*
