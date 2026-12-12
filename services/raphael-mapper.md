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

### `parsers/py_parser.py` — Python AST Parser

Uses Python's stdlib `ast` module to walk each `.py` file and extract:

- **Classes** with their base classes, methods (including `async` detection), argument lists, and line ranges.
- **Top-level functions** with the same metadata.
- **HTTP routes** by detecting decorators like `@app.get(...)`, `@router.post(...)`, etc., extracting the method, path, router owner, and handler name.
- **Syntax errors** are caught and reported rather than crashing the parse.

### `parsers/web_parser.py` — HTML, CSS & JS Parser

Handles three file types:

- **HTML** (via `beautifulsoup4`): extracts all `id` attributes from elements.
- **CSS** (via `tinycss2`): parses stylesheets for structural awareness.
- **JavaScript** (via `tree-sitter`): extracts `getElementById` / `#id` DOM references, `fetch()` and `EventSource` endpoint URLs, and their line numbers.

### `parsers/config_parser.py` — Config Key Map

For `.json` files, it loads the JSON and extracts top-level keys. For YAML-like or other config files, it scans for `key: value` patterns at the top indentation level, recording the key name and line number (capped at 40 keys).

### `contract.py` — Web Contract Checker & Report Renderer

This is the intelligence layer that cross-references parsed data:

- **MISSING_HTML_ID**: flags any JS `getElementById` or `#id` selector that has no matching `id` in the HTML templates.
- **MISSING_API_ROUTE**: flags any JS `fetch()` or `EventSource` URL that doesn't match a discovered FastAPI route (handles parameterized routes like `/items/{item_id}`).
- **PYTHON_SYNTAX_ERROR**: surfaces any file that failed to parse.

It also renders the full **Markdown report** with sections for contract warnings, Python modules (routes, classes, methods, functions), HTML IDs, JS references, CSS, and config keys.

---

## How It Is Deployed & Wired Together

### Deployment via Ansible

The `deploy_mapper.yml` playbook targets `orin-nano` and performs these steps:

1. **Creates the `raphael` system user** with `nologin` shell and no home directory.
2. **Creates `/opt/raphael-mapper`** owned by `raphael`.
3. **Builds a Python venv** at `/opt/raphael-mapper/venv`.
4. **Installs pip dependencies** into the venv.
5. **Copies application files** from `files/raphael-mapper/` in the IaC repo to the install directory.
6. **Writes the systemd unit** to `/etc/systemd/system/raphael-mapper.service`.
7. **Enables and starts** the service.

### Systemd Unit Details

The unit runs:

```
ExecStart=/opt/raphael-mapper/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8003
```

- **Type**: `simple` (foreground process)
- **Restart policy**: `always` with 3-second delay
- **User/Group**: `raphael` (unprivileged)
- **Wanted by**: `multi-user.target` (starts on boot)

### Data Flow

1. A client (typically the Scout & Surgeon pipeline) sends a `POST /parse` with a `.tar.gz` tarball of the target repository.
2. `main.py` extracts the tarball, computes a SHA hash of the content, and checks the LRU cache.
3. On cache miss, each file is dispatched: `.py` → `py_parser`, `.html` → `web_parser`, `.js` → `web_parser`, `.css` → `web_parser`, `.json`/config → `config_parser`.
4. All parsed results feed into `contract.py`'s `build_contract_report()` for cross-reference checks.
5. The final Markdown report is returned to the caller — compact enough to fit in an LLM context window.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **AST** | Abstract Syntax Tree | The core data structure — a tree representation of source code that lets Raphael understand code structure without reading every line. |
| **API** | Application Programming Interface | The HTTP interface (`/parse`, `/health`) that other services call to use the mapper. |
| **LRU** | Least Recently Used | The cache eviction policy — oldest unused entries are dropped when the 16-entry cache is full. |
| **ASGI** | Asynchronous Server Gateway Interface | The Python web server spec that `uvicorn` implements, enabling async request handling. |
| **IaC** | Infrastructure as Code | The Ansible playbook approach — the entire service is defined in version-controlled YAML, not configured by hand. |
| **venv** | Virtual Environment | An isolated Python environment so `raphael-mapper`'s dependencies don't conflict with system packages. |
| **DOM** | Document Object Model | The browser's tree representation of HTML — the JS parser looks for DOM queries to cross-check against actual HTML. |
| **SHA** | Secure Hash Algorithm | Used to hash file content for cache keys, ensuring identical uploads skip re-parsing. |
| **YAML** | YAML Ain't Markup Language | The config format used by Ansible playbooks and parsed by `config_parser.py`. |
| **JSON** | JavaScript Object Notation | A structured data format parsed by `config_parser.py` for top

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:39 PM EST.*
