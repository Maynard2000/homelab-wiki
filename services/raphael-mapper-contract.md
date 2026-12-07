# Raphael Mapper Contract & Orchestration

## Overview

`raphael-mapper` is a stateless FastAPI microservice that serves as the **eyes** of Raphael's Scout & Surgeon code-editing pipeline. It ingests a tarball of a live source repository, parses every relevant file into structured AST data, cross-references frontend and backend contracts, and returns a compact Markdown map — all in a single HTTP round-trip. This allows the downstream LLM stages (Scout and Surgeon) to reason about multi-file projects using ~1,500–3,000 tokens instead of reading entire files.

---

## 1. What Is Installed & Configured

| Item | Detail |
|---|---|
| **Target Host** | `orin-nano` (`192.168.1.116`) |
| **Port** | `8003` |
| **Install Directory** | `/opt/raphael-mapper` (isolated Python `venv`) |
| **System User** | `raphael` — unprivileged, `nologin` shell |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |
| **Framework** | FastAPI (`v1.0.0`) |
| **Python Parsers** | stdlib `ast`, BeautifulSoup, `tinycss2`, `tree-sitter-javascript` |

The service is deployed via Ansible, which provisions the venv, copies the source tree, and enables the systemd unit. The `raphael` system user ensures the process runs without root privileges.

---

## 2. What Each Component Does

### `main.py` — FastAPI Application & Cache Layer

The entry point. Exposes two endpoints:

- **`GET /health`** — Returns service status and current cache size. Used for liveness checks.
- **`POST /map`** — The core endpoint. Accepts a tarball upload, computes a SHA-256 digest, and checks an in-memory LRU cache (`OrderedDict`, max 16 entries). On cache hit, it returns the stored result immediately. On miss, it iterates every file in the tarball, dispatches to the appropriate parser by extension (`.py`, `.html`, `.css`, `.js`, `.json`, `.yml`, `.yaml`), builds a contract report, renders Markdown, and stores the full response in the cache.

Directories like `.git`, `__pycache__`, `venv`, `node_modules`, and dotfiles are skipped via `_should_skip()`.

### `parsers/py_parser.py` — Python AST Extractor

Uses Python's built-in `ast` module to extract:

- **Classes** with inheritance bases and exact `start_line`–`end_line` spans.
- **Functions/methods** (sync and async) with full argument signatures and line ranges.
- **FastAPI routes** (`@app`/`@router` decorators) with HTTP method, path, and handler name.
- **Syntax errors** — flags `PYTHON_SYNTAX_ERROR` if a file fails AST compilation.

### `parsers/web_parser.py` — HTML, CSS & JavaScript Extractor

Three parser functions:

- **`parse_html`** (BeautifulSoup): Maps element `id`, `class`, `data-*` attributes, `<script src>`, and `<link href>` references.
- **`parse_css`** (tinycss2): Maps `--custom-properties` (`:root` variables), `.class`, and `#id` selectors.
- **`parse_js`** (tree-sitter-javascript): Maps function declarations/arrow functions, `getElementById`, `querySelector(All)`, `fetch()`, and `EventSource` endpoints.

### `parsers/config_parser.py` — Config & Data Indexer

Indexes top-level keys from `.json`, `.yml`, and `.yaml` files, producing a flat config key map.

### `contract.py` — Cross-Reference Engine & Markdown Renderer

The contract module performs two critical jobs:

1. **`build_contract_report(parsed)`** — Cross-references all parsed data to detect broken contracts:
   - **JS → HTML:** Checks every `getElementById` / `#id` selector in JavaScript against HTML element IDs. Emits `MISSING_HTML_ID` warnings for unmatched references.
   - **JS → Python:** Checks every `fetch()` / `EventSource` URL in JavaScript against discovered FastAPI route paths. Uses `_route_matches()` which normalizes template expressions (`${id}` → `{param}`) and matches parameterized routes like `/items/{item_id}`. Emits `MISSING_API_ROUTE` warnings.
   - **Python syntax:** Propagates any `PYTHON_SYNTAX_ERROR` flags.

2. **`render_markdown(parsed, contract)`** — Renders the full structured map as Markdown with sections for Contract Warnings, Python Modules (routes, classes, methods, functions with line spans), HTML elements, CSS selectors, and JavaScript references. `render_config_section()` appends the config key map.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
Ansible (deploy_mapper.yml)
  └─► Creates /opt/raphael-mapper + venv
  └─► Copies source tree (main.py, contract.py, parsers/)
  └─► Installs pip dependencies (fastapi, beautifulsoup4, tinycss2, tree-sitter-javascript)
  └─► Enables raphael-mapper.service (systemd, user=raphael, port 8003)
```

### 3-Tier Pipeline Integration

The mapper is **Stage 1** of the Scout & Surgeon workflow:

| Stage | Host | Role |
|---|---|---|
| **1 — Map** | `orin-nano` (`192.168.1.116:8003`) | `mapper_client.build_repo_tarball()` packages the working directory (excluding `.git`, `venv`, `__pycache__`, `*.log`) and streams it to `POST /map`. Returns compact Markdown + structured line spans. |
| **2 — Scout** | `z170n` (`192.168.1.103:8080`, Qwen2.5-Coder-14B) | Receives the map and user task. Identifies which files and line ranges need editing. |
| **3 — Surgeon** | `z170n` | Applies surgical edits with deterministic syntax and cross-file contract verification before any file is modified on disk. |

### Data Flow (Single Request)

```
Client tarball ──► POST /map
                      │
                      ▼
              SHA-256 digest ──► LRU cache check
                      │                │
                   (miss)          (hit) ──► return cached response
                      │
                      ▼
              Iterate tar members
              Skip ignored dirs/dotfiles
                      │
                      ▼
         Dispatch by extension:
           .py   → parse_python()
           .html → parse_html()
           .css  → parse_css()
           .js   → parse_js()
           .json/.yml/.yaml → parse_config()
                      │
                      ▼
         build_contract_report()
           JS→HTML ID check
           JS→Python route check
           Python syntax errors
                      │
                      ▼
         render_markdown() + render_config_section()
                      │
                      ▼
         Store in LRU cache (evict oldest if >16)
                      │
                      ▼
         Return JSON: {sha256, cache_hit, files_parsed,
                       contract, parsed, markdown}
```

### Key Design Decisions

- **Stateless & ephemeral:** No database. The LRU cache is in-process memory only — restarting the service clears it. This keeps the service trivially deployable and restartable.
- **Single round-trip:** The client sends one tarball and receives everything (structured data + Markdown) in one response, minimizing network chatter across the homelab LAN.
- **Contract warnings as guardrails:** The `MISSING_HTML_ID` and `MISSING_API_ROUTE` checks give the Scout stage immediate visibility into broken frontend-backend wiring before any edits are attempted.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:31 PM EST.*
