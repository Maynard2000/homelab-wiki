# Raphael Mapper Contract & Orchestration

## Overview

`raphael-mapper` is a stateless FastAPI microservice that serves as the **eyes** of Raphael's Scout & Surgeon code-editing pipeline. It ingests a tarball of a live source repository, parses every relevant file into structured AST data, cross-references frontend and backend contracts, and returns a compact Markdown map — all in a single HTTP round-trip. This allows downstream LLM stages to reason about multi-file projects using ~1,500–3,000 tokens instead of reading entire files.

---

## 1. What Is Installed & Configured

| Item | Detail |
|---|---|
| **Target Host** | `orin-nano` (`192.168.1.116`) |
| **Port** | `8003` |
| **Install Dir** | `/opt/raphael-mapper` (isolated `venv`) |
| **System User** | `raphael` — unprivileged, `nologin` shell |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |
| **Framework** | FastAPI `v1.0.0` |

**Python Parsers (stdlib + lightweight deps):**

- `ast` — Python source parsing (routes, classes, functions)
- `BeautifulSoup` — HTML ID extraction
- `tinycss2` — CSS parsing
- `tree-sitter-javascript` — JS DOM/fetch reference extraction

The service is deployed via Ansible, which provisions the venv, copies the source tree, and enables the systemd unit. The `raphael` system user ensures the process runs without root privileges.

---

## 2. What Each Component Does

### `main.py` — FastAPI Application & Cache Layer

The entry point. Exposes two endpoints:

- **`GET /health`** — Returns service status and current cache size. Used for liveness checks.
- **`POST /map`** — The core endpoint. Accepts a tarball upload, computes a SHA-256 digest, and checks an in-memory LRU cache (`OrderedDict`, max 16 entries). On cache hit, it returns the stored result instantly. On miss, it:
  1. Extracts the tarball in memory (`io.BytesIO`, no disk writes).
  2. Skips ignored directories (`.git`, `node_modules`, `venv`, dotfiles).
  3. Routes each file by extension to the appropriate parser.
  4. Builds a contract report and renders Markdown.
  5. Caches the full response and returns it.

Supported file extensions: `.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml`.

### `parsers/py_parser.py` — Python AST Extraction

Uses the stdlib `ast` module to walk Python source files and extract:

- **Routes** — FastAPI/Flask route decorators (`@app.get`, `@router.post`, etc.) with method, path, handler name, and line number.
- **Classes** — Name, base classes, start/end lines, and all methods (including `async` detection).
- **Functions** — Top-level and nested functions with signatures and line ranges.
- **Syntax errors** — Captured gracefully so the contract report can flag broken files.

### `parsers/web_parser.py` — HTML, CSS, & JS Parsing

- **HTML** (`parse_html`) — Uses `BeautifulSoup` to extract all `id` attributes from elements.
- **CSS** (`parse_css`) — Uses `tinycss2` to parse stylesheets.
- **JS** (`parse_js`) — Uses `tree-sitter-javascript` to find:
  - `getElementById` / `#id` selector references (`dom_ids`).
  - `fetch()` and `EventSource` call URLs (`fetches`).

### `parsers/config_parser.py` — Config Key Extraction

Parses `.json`, `.yml`, and `.yaml` files to extract configuration keys, feeding a dedicated config section in the output Markdown.

### `contract.py` — Cross-Reference Engine & Markdown Renderer

This is the **contract checker** — the component that makes the mapper more than a simple parser. It performs three cross-reference validations:

1. **JS → HTML ID check** — Every `getElementById` or `#id` selector in JS is verified against the set of IDs found in HTML templates. Missing IDs produce `MISSING_HTML_ID` warnings.
2. **JS → Python route check** — Every `fetch()` or `EventSource` URL in JS is matched against FastAPI route paths (including parameterized routes like `/items/{item_id}`). Unmatched calls produce `MISSING_API_ROUTE` warnings.
3. **Python syntax check** — Files with syntax errors are flagged as `PYTHON_SYNTAX_ERROR`.

The `render_markdown()` function then produces a compact Markdown document with sections for contract warnings, Python modules (routes, classes, methods), HTML/CSS/JS summaries, and config keys. The `render_config_section()` appends parsed configuration data.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

The Ansible playbook `deploy_mapper.yml` targets `orin-n` (the `orin-nano` host group) and performs:

1. Creates the `/opt/raphael-mapper` directory.
2. Sets up an isolated Python `venv` under that path.
3. Copies the source tree (`main.py`, `contract.py`, `parsers/`).
4. Installs dependencies into the venv.
5. Enables and starts `raphael-mapper.service` via systemd.

### Data Flow (Single Request)

```
Caller (Raphael orchestrator)
  │
  │  POST /map  (tarball of repo)
  ▼
main.py ─── SHA-256 digest ──► LRU Cache hit? ──► Return cached
  │                                              │
  │ (miss)                                      ▼
  ▼
Tar extraction (in-memory)
  │
  ├── .py  ──► py_parser.py   ──► routes, classes, functions
  ├── .html──► web_parser.py  ──► element IDs
  ├── .css ──► web_parser.py  ──► stylesheets
  ├── .js  ──► web_parser.py  ──► DOM refs, fetch URLs
  └── .yml ──► config_parser  ──► config keys
  │
  ▼
contract.py ──► cross-ref warnings + Markdown render
  │
  ▼
JSON response {sha256, files_parsed, contract, parsed, markdown}
```

### Key Design Decisions

- **Stateless & ephemeral** — No database, no disk persistence. The LRU cache is in-process memory only; restarting the service clears it.
- **In-memory tarball processing** — The tarball is read into `io.BytesIO`, never written to disk. This keeps the attack surface minimal and avoids temp-file cleanup.
- **Unprivileged execution** — The `raphael` user has a `nologin` shell and no sudo access, following least-privilege principles.
- **Port 8003** — Dedicated port on `orin-nano`, separate from `raphael-web` (port `8090`) running on the AI master node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure — `raphael-mapper` parses source code into ASTs so LLMs can reason about code structure without reading raw text. |
| **API** | Application Programming Interface | The service exposes `/health` and `/map` as HTTP API endpoints for the orchestrator to call. |
| **LRU** | Least Recently Used | The cache eviction policy — when 16 entries are full, the oldest-accessed entry is dropped

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:03 AM EST.*
