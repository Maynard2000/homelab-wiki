# Raphael Mapper Contract & Orchestration

## Overview

`raphael-mapper` is a stateless FastAPI microservice that serves as the **eyes** of Raphael's Scout & Surgeon code-editing pipeline. It ingests a tarball of a live source repository, parses every relevant file into structured AST data, cross-references frontend and backend contracts, and returns a compact Markdown map — all in a single HTTP round-trip. This allows the downstream LLM stages to reason about multi-file projects using ~1,500–3,000 tokens instead of reading entire files.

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
- **`POST /map`** — The core endpoint. Accepts a tarball upload, computes a SHA-256 digest, and checks an in-memory LRU cache (`OrderedDict`, max 16 entries). On cache hit, it returns the stored result immediately. On miss, it iterates every file in the tarball, dispatches to the appropriate parser by extension, builds a contract report, renders Markdown, and caches the full response.

**Ignored directories:** `.git`, `__pycache__`, `venv`, `.venv`, `node_modules`, `.pytest_cache`, `.mypy_cache`, and any dot-prefixed directory.

**Accepted extensions:** `.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml`.

### `contract.py` — Cross-Reference Engine

This module performs the critical **frontend ↔ backend contract validation**:

- **`build_contract_report(parsed)`** — Collects all HTML element IDs and all FastAPI route paths from parsed data, then cross-checks:
  - **JS DOM references** (`getElementById`, `#id` selectors) against defined HTML IDs → emits `MISSING_HTML_ID` warnings.
  - **JS fetch/EventSource endpoints** against FastAPI route paths → emits `MISSING_API_ROUTE` warnings.
  - **Python syntax errors** detected during parsing → emits `PYTHON_SYNTAX_ERROR` warnings.
- **`_route_matches(js_url, route_paths)`** — Normalizes URLs by stripping query params and replacing template expressions (`${id}` → `{param}`), then matches against parameterized FastAPI routes like `/items/{item_id}`.
- **`render_markdown(parsed, contract)`** — Produces a compact Markdown document with sections for contract warnings, Python modules (routes, classes, methods), HTML templates, CSS, and JS references.

### Parser Modules

| Parser | File | Extracts |
|---|---|---|
| `py_parser` | `parsers/py_parser.py` | Routes, classes, methods, functions |
| `web_parser` | `parsers/web_parser.py` | HTML IDs, CSS rules, JS DOM/fetch refs |
| `config_parser` | `parsers/config_parser.py` | JSON/YAML config keys |

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) provisions `/opt/raphael-mapper`, creates an isolated Python venv, installs dependencies, and copies the source tree.
2. **Systemd unit** (`raphael-mapper.service`) starts the FastAPI app under the unprivileged `raphael` user on port `8003`.
3. The service is stateless — no database, no persistent storage. All caching is in-memory and ephemeral.

### Data Flow

```
Tarball Upload → SHA-256 Digest → LRU Cache Check
    ↓ (miss)
Tar Extraction → File Dispatch by Extension
    ↓
Parsers (py / html / css / js / config)
    ↓
Contract Cross-Reference (contract.py)
    ↓
Markdown Rendering → JSON Response → Cache Store
```

### Key Design Decisions

- **Single round-trip:** The entire repo map is built in one HTTP call, avoiding multiple file-by-file requests.
- **LRU cache:** Identical tarballs (same SHA-256) return instantly, critical for repeated edits to unchanged repos.
- **Contract warnings:** The mapper doesn't just describe code — it actively detects broken frontend-backend wiring, catching bugs before the LLM even sees the code.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:48 PM EST.*
