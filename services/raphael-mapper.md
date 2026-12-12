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

### `py_parser.py` — Python Source Parser

Uses Python's stdlib `ast` module to walk the syntax tree of every `.py` file. It extracts:

- **Classes** — name, base classes, methods (with argument lists, async flag, line ranges).
- **Top-level functions** — name, arguments, return type, async flag, line range.
- **HTTP routes** — detects decorators like `@app.get("/path")` and records method, path, router owner, handler name, and line number.
- **Syntax errors** — captures `SyntaxError` with line number instead of crashing.

### `web_parser.py` — HTML, CSS, and JavaScript Parser

Handles front-end files:

- **HTML** — extracts element IDs via `beautifulsoup4`.
- **CSS** — parses selectors using `tinycss2`.
- **JavaScript** — uses `tree-sitter-javascript` to find `document.getElementById` calls, `fetch()` / `EventSource` endpoint URLs, and DOM ID references.

### `config_parser.py` — Config Key Map

For `.json` and YAML-like config files, it extracts the top-level keys (capped at 40) and the file's line count. This gives Raphael a quick inventory of configuration surface area without reading the full file.

### `contract.py` — Web Contract Checker & Markdown Renderer

This is the glue that turns parsed data into actionable intelligence:

- **`build_contract_report()`** cross-references parsed data to detect mismatches:
  - `MISSING_HTML_ID` — JS queries a `#id` that doesn't exist in any HTML template.
  - `MISSING_API_ROUTE` — JS calls `fetch()` or `EventSource` on a URL with no matching FastAPI route.
  - `PYTHON_SYNTAX_ERROR` — a `.py` file failed to parse.
- **`render_markdown()`** produces a human-readable Markdown document summarizing all modules, routes, classes, functions, and contract warnings — the compact output consumed by the Scout & Surgeon pipeline.
- **`render_config_section()`** appends config key maps to the Markdown report.

---

## How It Is Deployed & Wired Together

### Deployment Flow (Ansible)

The `deploy_mapper.yml` playbook automates the full lifecycle:

1. **Create system user** `raphael` with `nologin` shell and no home directory.
2. **Create install directory** `/opt/raphael-mapper` owned by `raphael`.
3. **Create Python venv** at `/opt/raphael-mapper/venv`.
4. **Install dependencies** via `pip` into the venv.
5. **Copy application files** from `files/raphael-mapper/` in the IaC repo to the install directory.
6. **Write systemd unit** to `/etc/systemd/system/raphael-mapper.service`.
7. **Enable and start** the service with `daemon_reload`.

Handlers restart the service on file changes and reload systemd on unit changes.

### Systemd Unit Details

The unit runs `uvicorn main:app --host 0.0.0.0 --port 8003` as the `raphael` user. It is configured with `Restart=always` and `RestartSec=3`, so any crash or OOM kill triggers an automatic restart after 3 seconds. The unit starts after `network.target` and is enabled at `multi-user.target`.

### Data Flow

1. **Raphael (Scout pipeline)** packages a target repository into a `.tar.gz` tarball.
2. It `POST`s the tarball to `http://192.168.1.116:8003/parse`.
3. `main.py` extracts the tarball, hashes each file's content, and checks the LRU cache.
4. Uncached files are dispatched to `py_parser`, `web_parser`, or `config_parser` based on extension.
5. `contract.py` cross-references all parsed results and generates warnings.
6. The response contains both structured JSON and a rendered Markdown summary (~1.5k–3k tokens).
7. Raphael's Scout & Surgeon pipeline consumes this compact map to plan and execute code edits without reading full source files.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Full Name | Why It Matters Here |
|------|-----------|---------------------|
| **AST** | Abstract Syntax Tree | A tree representation of source code's syntactic structure. `raphael-mapper` parses files into ASTs so Raphael can understand code structure without reading raw text. |
| **API** | Application Programming Interface | The HTTP interface (`/parse`, `/health`) that other services call to use the mapper. |
| **ASGI** | Asynchronous Server Gateway Interface | The Python spec for async web servers. `uvicorn` is an ASGI server that runs the FastAPI app. |
| **CSS** | Cascading Style Sheets | Stylesheet language parsed by `tinycss2` to extract selectors from front-end code. |
| **DOM** | Document Object Model | The tree of HTML elements in a browser. The JS parser finds `getElementById` calls that reference DOM IDs. |
| **HTML** | HyperText Markup Language | Markup language for web pages. The parser extracts element IDs for contract checking. |
| **HTTP** | HyperText Transfer Protocol | The protocol used by the mapper's API endpoints. |
| **IaC** | Infrastructure as Code | The practice of defining infrastructure in version-controlled files. The `deploy_mapper.yml` Ansible playbook is this homelab's IaC for the mapper. |
| **JSON** | JavaScript Object Notation | Data format used for API responses

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:58 PM EST.*
