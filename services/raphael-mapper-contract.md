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
- **`POST /map`** — The core endpoint. Accepts a tarball upload, computes a SHA-256 digest, and checks an in-memory LRU cache (`OrderedDict`, max 16 entries). On cache hit, it returns the stored result immediately. On miss, it:
  1. Extracts the tarball in memory (`io.BytesIO`)
  2. Skips ignored directories (`.git`, `node_modules`, `venv`, etc.)
  3. Dispatches each file to the appropriate parser by extension (`.py`, `.html`, `.css`, `.js`, `.json`/`.yml`/`.yaml`)
  4. Calls `build_contract_report()` to cross-reference parsed data
  5. Renders a Markdown summary via `render_markdown()` + `render_config_section()`
  6. Returns the full structured response and caches it

### `contract.py` — Cross-Reference Engine

This is the intelligence layer. It performs three contract checks:

- **HTML ID ↔ JS DOM queries** — Flags any `getElementById` or `#id` selector in JS that references an ID not defined in any HTML template (`MISSING_HTML_ID`).
- **JS fetch/EventSource ↔ FastAPI routes** — Validates that every API endpoint called from JavaScript has a matching FastAPI route, including parameterized routes like `/items/{item_id}` (`MISSING_API_ROUTE`).
- **Python syntax errors** — Surfaces any files that failed AST parsing (`PYTHON_SYNTAX_ERROR`).

It also renders the final Markdown map with sections for Python modules (routes, classes, methods), HTML templates, CSS, JS references, and config files.

### Parsers (`parsers/` package)

| Parser | Input | Extracts |
|---|---|---|
| `py_parser` | `.py` files | Routes, classes, methods, functions, line ranges |
| `web_parser` | `.html`, `.css`, `.js` | DOM IDs, CSS rules, fetch/EventSource calls |
| `config_parser` | `.json`, `.yml`, `.yaml` | Key-value config structure |

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) connects to `orin-nano` (`192.168.1.116`)
2. Creates the `raphael` system user (unprivileged, `nologin`)
3. Sets up `/opt/raphael-mapper` with an isolated Python venv
4. Copies the source tree (`main.py`, `contract.py`, `parsers/`)
5. Installs a systemd unit (`raphael-mapper.service`) that runs the FastAPI app on port `8003`
6. Enables and starts the service

### Data Flow (Single Request)

```
Caller (Scout/Surgeon)
  │  POST /map  (tarball of repo)
  ▼
main.py ─── SHA-256 digest ──► LRU Cache hit? ──► Return cached
  │ (miss)
  ▼
Extract tarball → dispatch by extension
  │
  ├── py_parser ──► routes, classes, functions
  ├── web_parser ──► HTML IDs, CSS, JS fetches
  └── config_parser ──► config keys
  │
  ▼
contract.py ──► cross-reference warnings
  │
  ▼
render_markdown() ──► compact Markdown map
  │
  ▼
Response JSON {sha256, files_parsed, contract, parsed, markdown}
```

### Key Design Decisions

- **Stateless & cache-only** — No database. The LRU cache (16 entries) avoids re-parsing unchanged repos but is lost on restart.
- **In-memory tarball processing** — No temp files written to disk; the entire repo is processed from `BytesIO`.
- **Extension-based dispatch** — Only `.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml` files are parsed; everything else is ignored.
- **Dotfile/dotdir skipping** — Any path component starting with `.` is excluded, along with explicit ignores like `node_modules` and `__pycache__`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:20 AM EST.*
