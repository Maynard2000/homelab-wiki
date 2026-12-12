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
- **`POST /map`** — The core endpoint. Accepts a tarball upload, computes a SHA-256 digest, and checks an in-memory LRU cache (`OrderedDict`, max 16 entries). On cache hit, it returns the stored result instantly with `cache_hit: true`. On miss, it:
  1. Extracts the tarball in memory (`io.BytesIO`, no disk writes).
  2. Skips ignored directories (`.git`, `node_modules`, `venv`, etc.) and dot-files.
  3. Routes each file by extension to the appropriate parser.
  4. Runs `build_contract_report()` to cross-reference frontend/backend.
  5. Renders a Markdown summary via `render_markdown()` + `render_config_section()`.
  6. Returns a JSON payload containing `sha256`, `files_parsed`, `contract`, `parsed` (structured data), and `markdown`.

The LRU cache evicts the oldest entry when capacity exceeds 16, keeping memory bounded.

### `contract.py` — Cross-Reference Engine

This module performs **contract validation** — checking that frontend code actually references things that exist in the backend (and vice versa):

- **HTML ↔ JS check:** Every `getElementById` or `#id` selector in JS is verified against IDs defined in HTML templates. Missing IDs produce `MISSING_HTML_ID` warnings.
- **JS ↔ Python route check:** Every `fetch()` or `EventSource` URL in JS is matched against FastAPI route paths extracted from Python. Unmatched calls produce `MISSING_API_ROUTE` warnings.
- **Python syntax check:** Files with syntax errors are flagged as `PYTHON_SYNTAX_ERROR`.

The `render_markdown()` function then produces a human-readable map with sections for Python modules (routes, classes, methods), HTML IDs, CSS selectors, JS references, and contract warnings.

### Parsers

| Parser | File | Extracts |
|---|---|---|
| Python | `parsers/py_parser.py` | Routes, classes, methods, functions |
| HTML | `parsers/web_parser.py` | Element IDs via BeautifulSoup |
| CSS | `parsers/web_parser.py` | Selectors via tinycss2 |
| JS | `parsers/web_parser.py` | DOM IDs, fetch/EventSource URLs |
| Config | `parsers/config_parser.py` | Keys from JSON/YAML files |

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) targets `orin-nano` (`192.168.1.116`).
2. Creates the `raphael` system user (nologin, no home).
3. Provisions `/opt/raphael-mapper` with an isolated Python venv.
4. Copies the source tree (main.py, contract.py, parsers/).
5. Installs dependencies (FastAPI, uvicorn, BeautifulSoup, tinycss2, tree-sitter).
6. Enables and starts `raphael-mapper.service` (systemd unit).

### Data Flow (Single Request)

```
Raphael Orchestrator
  │  POST /map (tarball of repo)
  ▼
raphael-mapper :8003
  │  1. SHA-256 digest → LRU cache check
  │  2. Extract tarball in memory
  │  3. Route files → parsers (py, html, css, js, config)
  │  4. build_contract_report() → cross-ref warnings
  │  5. render_markdown() → compact map
  ▼
JSON response {sha256, parsed, contract, markdown}
  │
  ▼
Downstream LLM stage (Scout/Surgeon)
  consumes ~1.5k–3k token Markdown map
```

### Network & Security

- Listens on port `8003` on `orin-nano` only (not exposed externally).
- Runs as unprivileged `raphael` user — no root access needed.
- No persistent storage — all state is in-memory (cache is ephemeral, lost on restart).
- Tarball is processed entirely in memory; no files are written to disk.

### Integration with Other Services

The mapper is called by Raphael's orchestration layer (running on `gb` / the AI master node at port `8090` via `raphael-web.service`). When the orchestrator needs to understand a repository, it:

1. Creates a tarball of the target repo.
2. POSTs it to `http://192.168.1.116:8003/map`.
3. Receives the structured map and feeds the Markdown into the LLM context window.

The SHA-256 cache means repeated analyses of the same repo state (e.g., during iterative code edits) return instantly without re-parsing.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure — parsers convert source code into ASTs so the mapper can extract routes, classes, and functions without executing code. |
| **API** | Application Programming Interface | The `/map` and `/health` endpoints are the API surface other services call. |
| **LRU** | Least Recently Used | The cache eviction policy — oldest unused repo maps are dropped first, keeping memory bounded at 16 entries. |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used as a content-addressable key for the cache. Same tarball bytes → same digest → instant cache hit. |
| **JSON** | JavaScript Object Notation | The response format — structured data the orchestrator can programmatically consume. |
| **YAML** | Yet Another Markup Language | Config files parsed by `config_parser.py`; also the format of Ansible playbooks. |
| **DOM** | Document Object Model | JS references to DOM elements (via `getElementById`) are checked against HTML IDs for contract validation

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:01 AM EST.*
