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
- `POST /parse` — accepts a `.tar.gz` upload, extracts it, routes each file to the correct parser, runs contract checks, and returns a structured JSON report plus a rendered Markdown summary.

### `py_parser.py` — Python AST Parser

Uses Python's stdlib `ast` module to walk each `.py` file and extract:

- **Classes** — name, base classes, methods (with argument lists, async flag, line ranges).
- **Top-level functions** — name, arguments, return type, async flag, line ranges.
- **HTTP routes** — detects decorators like `@app.get("/path")` and records method, path, router owner, handler name, and line number.
- **Syntax errors** — captures `SyntaxError` with line number and message.

### `web_parser.py` — HTML, CSS & JavaScript Parser

Handles three file types:

- **HTML** — extracts all `id` attributes via BeautifulSoup.
- **CSS** — parses stylesheets via `tinycss2`.
- **JavaScript** — uses `tree-sitter` with the JavaScript grammar to find:
  - `getElementById` / `#id` DOM references.
  - `fetch()` and `EventSource` endpoint URLs.

### `config_parser.py` — Config Key Map

For `.json` and YAML-like files, extracts top-level keys with line numbers (capped at 40 entries) and the total line count. This gives Raphael a quick inventory of configuration surface area without reading the full file.

### `contract.py` — Web Contract Checker & Markdown Renderer

This is the **cross-reference engine**. After all parsers run, `build_contract_report()` performs three checks:

1. **MISSING_HTML_ID** — JS files reference `#someId` that doesn't exist in any HTML template.
2. **MISSING_API_ROUTE** — JS `fetch()` or `EventSource` calls a URL that has no matching FastAPI route (parameterized routes like `/items/{id}` are handled via regex matching).
3. **PYTHON_SYNTAX_ERROR** — any `.py` file that failed to parse.

`render_markdown()` then produces a human-readable Markdown document summarizing all parsed modules, routes, classes, functions, and contract warnings.

---

## How It Is Deployed & Wired Together

### Deployment Flow (Ansible)

The `deploy_mapper.yml` playbook runs against the `orin-nano` host with `become: true` (root):

1. **Creates system user** `raphael` with `/usr/sbin/nologin` shell.
2. **Creates** `/opt/raphael-mapper` directory owned by `raphael`.
3. **Builds Python venv** at `/opt/raphael-mapper/venv`.
4. **Installs pip dependencies** into the venv.
5. **Copies application files** from `files/raphael-mapper/` into the install directory.
6. **Writes systemd unit** to `/etc/systemd/system/raphael-mapper.service`.
7. **Enables and starts** the service.

### Systemd Unit Details

```ini
ExecStart=/opt/raphael-mapper/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8003
Restart=always
RestartSec=3
```

The service runs as the unprivileged `raphael` user, binds to all interfaces on port **8003**, and auto-restarts on failure with a 3-second backoff.

### Data Flow

1. **Raphael (Scout pipeline)** packages a target repository into a `.tar.gz` and POSTs it to `http://orin-nano:8003/parse`.
2. `main.py` extracts the tarball, hashes each file's content, checks the LRU cache, and dispatches to the correct parser based on file extension.
3. Parsed results are collected into a dictionary, passed through `contract.py` for cross-reference checks, and returned as JSON + Markdown.
4. Raphael's Surgeon pipeline consumes the compact AST summary (~1.5k–3k tokens) to plan surgical code edits without loading entire files into context.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Full Name | Why It Matters Here |
|------|-----------|---------------------|
| **AST** | Abstract Syntax Tree | The core data structure — a tree representation of source code that lets Raphael understand code structure without reading raw text. |
| **API** | Application Programming Interface | The HTTP interface (`/parse`, `/health`) that other services call to use the mapper. |
| **LRU** | Least Recently Used | The cache eviction policy — oldest unused entries are dropped when the 16-entry cache is full. |
| **ASGI** | Asynchronous Server Gateway Interface | The Python web server spec that `uvicorn` implements, enabling async request handling. |
| **venv** | Virtual Environment | An isolated Python environment so mapper dependencies don't conflict with system packages. |
| **IaC** | Infrastructure as Code | The Ansible playbook (`deploy_mapper.yml`) that provisions and configures the service declaratively. |
| **DOM** | Document Object Model | The browser's tree of HTML elements — JS `getElementById` calls are checked against actual DOM IDs. |
| **YAML** | YAML Ain't Markup Language | A config file format parsed by `config_parser.py` for top-level key extraction. |
| **JSON** | JavaScript Object Notation | The response format returned by the mapper API and also parsed by the config parser. |
| **CSS** | Cascading Style Sheets | Parsed via `tinycss2` to map stylesheet structure alongside HTML and JS. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:38 AM EST.*
