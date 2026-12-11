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
- `POST /parse` — accepts a `.tar.gz` upload, extracts it, routes each file to the correct parser, runs the contract checker, and returns a structured JSON report plus a rendered Markdown summary.

### `py_parser.py` — Python AST Parser

Uses Python's stdlib `ast` module to walk each `.py` file and extract:

- **Classes** — name, base classes, methods (with argument lists, async flag, line ranges).
- **Functions** — name, arguments, return type, async flag, line ranges.
- **Routes** — detects FastAPI/Flask-style decorators (`@app.get`, `@router.post`, etc.) and records HTTP method, path, handler name, and line number.
- **Syntax errors** — catches `SyntaxError` and reports the line and message instead of crashing.

### `web_parser.py` — HTML, CSS, and JavaScript Parser

Handles front-end files:

- **HTML** — extracts element IDs via `beautifulsoup4`.
- **CSS** — parses stylesheets with `tinycss2`.
- **JavaScript** — uses `tree-sitter-javascript` to find `document.getElementById` / `#id` selector references and `fetch` / `EventSource` API call URLs.

### `config_parser.py` — Config Key Map

For `.json` and YAML-like config files, extracts top-level keys and line numbers (capped at 40 entries) to give a quick structural overview without dumping the full file.

### `contract.py` — Web Contract Checker

Cross-references parsed data to detect **broken contracts**:

- **MISSING_HTML_ID** — JS code queries a `#id` that doesn't exist in any HTML template.
- **MISSING_API_ROUTE** — JS `fetch`/`EventSource` calls a URL with no matching FastAPI route.
- **PYTHON_SYNTAX_ERROR** — any `.py` file that fails to parse.

It also renders a full Markdown report (`render_markdown`) with all routes, classes, functions, and warnings in a single document.

---

## How It Is Deployed & Wired Together

### Deployment Flow (Ansible)

The `deploy_mapper.yml` playbook handles everything:

1. **Creates system user** `raphael` with `nologin` shell.
2. **Creates** `/opt/raphael-mapper` and a Python venv inside it.
3. **Installs dependencies** via `pip` into the venv.
4. **Copies** application files from `files/raphael-mapper/` in the repo to the install directory.
5. **Writes** the systemd unit file to `/etc/systemd/system/raphael-mapper.service`.
6. **Enables and starts** the service.

### Systemd Unit

```ini
ExecStart=/opt/raphael-mapper/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8003
Restart=always
RestartSec=3
```

The service runs as the unprivileged `raphael` user, binds to all interfaces on port **8003**, and auto-restarts on failure with a 3-second backoff.

### Data Flow

1. **Raphael (Scout pipeline)** packages a target repo as a `.tar.gz` and POSTs it to `http://orin-nano:8003/parse`.
2. `main.py` extracts the tarball, hashes each file's content, checks the LRU cache, and dispatches to the correct parser based on file extension.
3. Parsed results are fed into `contract.py` to generate warnings.
4. The response includes both structured JSON and a rendered Markdown map — compact enough (~1.5k–3k tokens) for LLM consumption without exceeding context limits.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **AST** | Abstract Syntax Tree | The core output — a structured tree representation of source code that lets Raphael understand code without reading every line. |
| **API** | Application Programming Interface | The HTTP interface (`/parse`, `/health`) that other services call to use the mapper. |
| **LRU** | Least Recently Used | The cache eviction policy — oldest unused entries are dropped when the 16-entry limit is hit, keeping memory bounded. |
| **ASGI** | Asynchronous Server Gateway Interface | The Python web server spec that `uvicorn` implements, enabling async request handling. |
| **YAML** | Yet Another Markup Language | The format used for Ansible playbooks and many config files the mapper can parse. |
| **JSON** | JavaScript Object Notation | The structured output format of the mapper's API responses. |
| **CSS** | Cascading Style Sheets | One of the web asset types the mapper parses for structural overview. |
| **HTML** | HyperText Markup Language | Parsed to extract element IDs for contract checking against JS references. |
| **DOM** | Document Object Model | The tree structure JS manipulates; the mapper checks DOM ID references against actual HTML. |
| **Tarball** | Tape Archive (`.tar.gz`) | The upload format — repos are compressed into a single file for transport to the mapper. |
| **IaC** | Infrastructure as Code | The Ansible playbook approach — the entire service is defined declaratively in version-controlled YAML. |
| **LLM** | Large Language Model | The consumer of the mapper's output — compact AST summaries fit within LLM context windows. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:23 PM EST.*
