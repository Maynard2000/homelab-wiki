# Raphael AST Repo & Web Contract Mapper

## Overview

`raphael-mapper` is a stateless FastAPI microservice that parses source code repositories on the fly into structured **Abstract Syntax Tree (AST)** summaries, **Web Contract Maps**, and **Config Key Maps**. Its purpose is to enable Raphael's **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using roughly 1.5k–3k tokens instead of reading entire files verbatim. It runs as a dedicated systemd service on the `orin-nano` host.

---

## What Is Installed & Configured

| Item | Detail |
|------|--------|
| **Target Host** | `orin-nano` (`192.168.1.116`) |
| **Install Directory** | `/opt/raphael-mapper` |
| **System User** | `raphael` (unprivileged, `/usr/sbin/nologin`, no home) |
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
- `POST /parse` — accepts a `.tar.gz` upload, returns the full AST + contract report.

### `py_parser.py` — Python AST Parser

Uses Python's stdlib `ast` module to extract:

- **Classes** — name, base classes, methods (with async flag, args, return type, line ranges).
- **Top-level functions** — name, args, return type, async flag, line ranges.
- **Routes** — detects decorators matching HTTP methods (`@app.get`, `@router.post`, etc.) and records method, path, router owner, handler name, and line number.
- **Syntax errors** — captures `SyntaxError` with line number and message instead of crashing.

### `web_parser.py` — HTML, CSS, and JavaScript Parser

Handles three file types:

- **HTML** — extracts element IDs via `beautifulsoup4`.
- **CSS** — parses selectors using `tinycss2`.
- **JavaScript** — uses `tree-sitter` with the `tree-sitter-javascript` grammar to extract DOM ID references (`getElementById`, `#id` selectors) and `fetch`/`EventSource` endpoint URLs.

### `config_parser.py` — Config Key Map

Produces a lightweight inventory of top-level keys from `.json` and YAML-like config files. For JSON it parses the full document; for YAML-style files it scans for `key:` patterns at the top indentation level. Caps output at 40 keys per file.

### `contract.py` — Web Contract Validator

Cross-references parsed data to detect broken contracts:

- **`MISSING_HTML_ID`** — JS code queries a `#id` that doesn't exist in any HTML template.
- **`MISSING_API_ROUTE`** — JS `fetch`/`EventSource` calls a URL with no matching FastAPI route (supports parameterized routes like `/items/{item_id}`).
- **`PYTHON_SYNTAX_ERROR`** — flags files that fail to parse.

Outputs a structured report with `defined_html_ids`, `defined_api_routes`, and a `warnings` list. The `render_markdown` function produces a human-readable Markdown summary for LLM consumption.

---

## How It Is Deployed & Wired Together

### Deployment Flow (Ansible)

The `deploy_mapper.yml` playbook orchestrates everything:

1. **Creates system user** `raphael` with `nologin` shell and no home directory.
2. **Creates install directory** `/opt/raphael-mapper` owned by `raphael`.
3. **Creates Python venv** at `/opt/raphael-mapper/venv`.
4. **Installs dependencies** via `ansible.builtin.pip` into the venv.
5. **Copies application files** from `files/raphael-mapper/` to the install directory.
6. **Writes systemd unit** to `/etc/systemd/system/raphael-mapper.service`.
7. **Enables and starts** the service with `daemon_reload`.

Handlers trigger `daemon_reload` and service restart on file changes.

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

The service binds to all interfaces on port `8003`, restarts automatically on failure with a 3-second backoff, and starts after network is available.

### Data Flow

1. **Raphael's harness** packages a target repository as a `.tar.gz` tarball.
2. **Tarball is POSTed** to `http://192.168.1.116:8003/parse`.
3. **`main.py`** extracts the tarball, skips ignored directories, and hashes each file's content.
4. **Files are dispatched** to the correct parser based on extension (`.py` → `py_parser`, `.html` → HTML parser, `.js` → JS parser, `.css` → CSS parser, `.json`/`.yml` → config parser).
5. **`contract.py`** cross-references all parsed results to produce warnings.
6. **A Markdown summary** is rendered and returned to the caller — typically 1.5k–3k tokens representing the entire repo's structure.

### Recent Changes

Recent commits have focused on:

- **Harness state machine** — refactored into a 4-phase model (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`).
- **Watchdog hardening** — 2-stage stall abort, ticket deduplication, max-seq IDs, and secret redaction.
- **RAG sync** — incremental sync now sends deleted document paths; OtterWiki included in sync; Qdrant synced on every commit.
- **Tool safety** — `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **AST** | Abstract Syntax Tree | The core output — a structured tree representation of source code that lets the LLM understand code without reading every line. |
| **API** | Application Programming Interface | The HTTP interface (`/parse`, `/health`) that other services call to use the mapper. |
| **LRU** | Least Recently Used | Cache eviction strategy — keeps the 16 most-recently-parsed repos in memory, discarding older ones. |
| **ASGI** | Asynchronous Server Gateway Interface | The Python web server spec that `uvicorn` implements, enabling async request handling. |
| **DOM** | Document Object Model | Browser's tree representation of HTML — the mapper checks JS DOM queries against actual

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:06 AM EST.*
