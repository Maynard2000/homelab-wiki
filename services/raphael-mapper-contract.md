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
- **`POST /map`** — The core endpoint. Accepts a tarball upload, computes a SHA-256 digest, and checks an in-memory LRU cache (`OrderedDict`, max 16 entries). On cache hit, it returns the stored result immediately. On miss, it:
  1. Extracts the tarball in memory (`io.BytesIO`, no disk writes).
  2. Skips ignored directories (`.git`, `node_modules`, `venv`, etc.).
  3. Routes each file by extension to the appropriate parser.
  4. Builds a contract report and renders Markdown.
  5. Caches and returns the full response.

**Supported file extensions:** `.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml`.

### `parsers/py_parser.py` — Python AST Extraction

Uses the stdlib `ast` module to extract:

- **Routes** — FastAPI/Flask route decorators (`@app.get`, `@router.post`, etc.) with method, path, handler name, and line number.
- **Classes** — Name, base classes, line range, and all methods (including `async` detection).
- **Functions** — Top-level functions with signatures and line ranges.
- **Syntax errors** — Reports parse failures gracefully rather than crashing.

### `parsers/web_parser.py` — HTML, CSS, & JS Parsing

- **HTML** (`parse_html`): Extracts all `id` attributes via `BeautifulSoup` for DOM contract checking.
- **CSS** (`parse_css`): Parses stylesheets via `tinycss2` for selector extraction.
- **JS** (`parse_js`): Uses `tree-sitter-javascript` to find:
  - `getElementById` / `#id` selector references (`dom_ids`).
  - `fetch()` and `EventSource` URL calls (`fetches`) with HTTP method and line number.

### `parsers/config_parser.py` — Config Key Extraction

Parses `.json`, `.yml`, and `.yaml` files to extract configuration keys and values, enabling the Config Key Map section of the output.

### `contract.py` — Cross-Reference Engine & Markdown Renderer

This is the **contract validation** brain. It cross-references parsed data to find mismatches:

- **`MISSING_HTML_ID`** — JS code queries a `#id` that doesn't exist in any HTML template.
- **`MISSING_API_ROUTE`** — JS `fetch`/`EventSource` calls a URL with no matching FastAPI route.
- **`PYTHON_SYNTAX_ERROR`** — A Python file failed to parse.

The `render_markdown()` function produces the final compact Markdown document with sections for contract warnings, Python modules (routes, classes, functions), and web assets. `render_config_section()` appends the config key map.

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

1. **Ansible** (`deploy_mapper.yml`) targets `orin-nano`, creates the `raphael` system user, provisions `/opt/raphael-mapper` with an isolated Python venv, copies the source tree, and enables `raphael-mapper.service`.
2. **Systemd** manages the process lifecycle — start, restart on failure, and boot-time activation.
3. The service binds to port `8003` on `orin-nano`.

### Data Flow (Single Request)

```
Raphael Orchestrator
  │  POST /map (tarball of repo)
  ▼
raphael-mapper (orin-nano:8003)
  │  1. SHA-256 digest → LRU cache check
  │  2. Tarball → in-memory extraction
  │  3. File routing by extension → parsers
  │  4. contract.py → cross-reference warnings
  │  5. render_markdown() → compact map
  ▼
JSON response {sha256, cache_hit, files_parsed, contract, parsed, markdown}
```

### Key Design Decisions

- **Stateless & ephemeral** — No database, no disk persistence. The LRU cache is in-memory only and lost on restart. This keeps the service simple and predictable.
- **In-memory tarball processing** — The entire repo tarball is read into `io.BytesIO` and never written to disk, reducing I/O and avoiding cleanup.
- **LRU cache with SHA-256 keys** — Identical repo snapshots return instantly without re-parsing. The cache holds up to 16 entries, evicting the oldest on overflow.
- **Graceful degradation** — Syntax errors in Python files are reported as warnings rather than crashing the parse. Missing files or invalid tarballs return HTTP 400.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure — `raphael-mapper` parses source code into ASTs to extract routes, classes, and functions without executing code. |
| **API** | Application Programming Interface | The service exposes its functionality via HTTP API endpoints (`/health`, `/map`). |
| **LRU** | Least Recently Used | The cache eviction policy — when the 16-entry cache is full, the least recently accessed entry is removed. |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used to fingerprint tarball contents for cache lookups — identical repos produce identical digests. |
| **DOM** | Document Object Model | The browser's in-memory representation of HTML. JS `getElementById` calls are checked against actual DOM IDs. |
| **JS** | JavaScript | One of the parsed languages — JS fetch/DOM references are cross-checked against backend routes and HTML templates. |
| **IaC** | Infrastructure as Code | The Ansible playbook (`deploy_mapper.yml`) is the IaC artifact that provisions and deploys the service. |
| **venv** | Virtual Environment | An isolated Python environment ensuring `raphael-m

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:14 PM EST.*
