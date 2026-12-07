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

Three sub-parsers:

- **HTML** (via BeautifulSoup): Maps element `id`, `class`, `data-*` attributes, `<script src>`, and `<link href>` references.
- **CSS** (via `tinycss2`): Maps `--custom-properties` (`:root` variables), `.class`, and `#id` selectors.
- **JavaScript** (via `tree-sitter-javascript`): Maps function declarations/arrow functions, `getElementById`, `querySelector(All)`, `fetch()`, and `EventSource` endpoints.

### `parsers/config_parser.py` — Config & Data Indexer

Indexes top-level keys from `.json`, `.yml`, and `.yaml` files, producing a flat config key map.

### `contract.py` — Cross-Reference Engine & Markdown Renderer

The contract layer performs two critical cross-file checks:

1. **JS → HTML ID check:** Every `getElementById` / `querySelector` reference in JavaScript is validated against the set of `id` attributes found in HTML templates. Missing IDs produce `MISSING_HTML_ID` warnings.
2. **JS → Python route check:** Every `fetch()` or `EventSource` URL in JavaScript is matched against the set of FastAPI route paths extracted from Python. The `_route_matches()` function normalizes template expressions (e.g., `${id}` → `{param}`) and handles parameterized routes like `/items/{item_id}`. Unmatched calls produce `MISSING_API_ROUTE` warnings.

The `render_markdown()` function then assembles the full Markdown report with sections for Contract Warnings, Python Modules (routes, classes, methods), and other parsed data. `render_config_section()` appends the config key map.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
Ansible (deploy_mapper.yml)
  └─► Creates /opt/raphael-mapper + venv
  └─► Copies source tree (main.py, contract.py, parsers/)
  └─► Installs pip dependencies (fastapi, uvicorn, beautifulsoup4, tinycss2, tree-sitter)
  └─► Enables raphael-mapper.service (systemd, user=raphael, port 8003)
```

### Data Flow in the Scout & Surgeon Pipeline

The mapper is **Stage 1** of a 3-tier pipeline:

| Stage | Host | Role |
|---|---|---|
| **1 — Map** | `orin-nano` (`192.168.1.116:8003`) | `mapper_client.build_repo_tarball()` packages the working directory (excluding `.git`, `venv`, `__pycache__`, `*.log`) and streams it to `POST /map`. Returns compact Markdown + structured line spans. |
| **2 — Scout** | `z170n` (`192.168.1.103:8080`) | `Qwen2.5-Coder-14B` receives the map and user task, identifies which files need edits. |
| **3 — Surgeon** | (downstream) | Applies surgical edits with deterministic syntax and cross-file contract verification before any file is modified on disk. |

### Request Lifecycle (single `POST /map` call)

1. Client streams tarball → FastAPI reads raw bytes into memory.
2. SHA-256 digest computed → LRU cache checked (max 16 entries, `OrderedDict`).
3. **Cache hit:** Return stored response with `cache_hit: true`.
4. **Cache miss:** Open tarball in-memory (`io.BytesIO`), iterate members, skip ignored dirs/dotfiles, dispatch each file to its parser by extension.
5. `build_contract_report()` cross-references JS DOM queries against HTML IDs and JS fetch calls against Python routes.
6. `render_markdown()` + `render_config_section()` produce the final Markdown string.
7. Response dict (`sha256`, `files_parsed`, `contract`, `parsed`, `markdown`) is cached and returned.

### Key Ports & Networking

| Service | Port | Protocol |
|---|---|---|
| `raphael-mapper` | `8003` | HTTP (FastAPI/uvicorn) |
| Scout LLM (`z170n`) | `8080` | HTTP (inference server) |

The mapper is purely internal — no reverse proxy or external exposure. It communicates only with the lab-runner orchestration layer on the private `192.168.1.0/24` network.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 08:11 AM EST.*
