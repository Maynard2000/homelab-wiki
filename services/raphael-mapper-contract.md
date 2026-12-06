# Raphael Mapper Contract & Orchestration

## Overview

`raphael-mapper` is a stateless FastAPI microservice that acts as the **eyes** of Raphael's code-editing pipeline. It ingests a tarball of a live source repository, parses every relevant file into structured AST data, cross-references frontend and backend contracts, and returns a compact Markdown map — all in a single HTTP round-trip. This allows the downstream LLM stages (Scout and Surgeon) to reason about multi-file projects using ~1,500–3,000 tokens instead of reading entire files.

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

Three sub-parsers in one module:

| Language | Library | What It Extracts |
|---|---|---|
| **HTML** | BeautifulSoup | Element `id`, `class`, `data-*` attributes, `<script src>`, `<link href>` references |
| **CSS** | `tinycss2` | `--custom-properties` (`:root` variables), `.class`, `#id` selectors |
| **JavaScript** | `tree-sitter-javascript` | Function declarations/arrow functions, `getElementById`, `querySelector(All)`, `fetch()`, `EventSource` endpoints |

### `parsers/config_parser.py` — Config & Data Indexer

Indexes top-level keys from `.json`, `.yml`, and `.yaml` files, producing a **Config Key Map** for quick reference.

### `contract.py` — Cross-File Contract Verification & Markdown Renderer

The glue layer. `build_contract_report()` cross-references parsed data and emits warnings:

- **`MISSING_HTML_ID`** — JS queries `#someId` via `getElementById` but no matching `id` exists in any HTML template.
- **`MISSING_API_ROUTE`** — JS calls `fetch()` or `EventSource` to a URL that has no matching FastAPI route. Uses `_route_matches()` with regex normalization to handle parameterized routes like `/items/{item_id}`.
- **`PYTHON_SYNTAX_ERROR`** — A `.py` file failed AST compilation.

`render_markdown()` then produces the final compact Markdown document with sections for warnings, Python modules (routes, classes, methods, functions), and config keys (via `render_config_section()`).

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
homelab-iac/deploy_mapper.yml (Ansible)
  └─► Provisions /opt/raphael-mapper on orin-nano
      ├─ Creates venv, installs dependencies
      ├─ Copies source tree (main.py, contract.py, parsers/)
      └─ Enables raphael-mapper.service (systemd, user=raphael)
```

### Request Lifecycle (Stage 1 of Scout & Surgeon)

```
lab-runner (z170n)                         orin-nano:8003
─────────────────                         ──────────────────
mapper_client.py
  │ build_repo_tarball()
  │  (excludes .git, venv,
  │   __pycache__, *.log)
  │
  ├─ POST /map ─────────────────────────►  main.py
  │   (tarball upload)                      │ sha256 digest
  │                                         │ LRU cache check
  │                                         │ (hit → return cached)
  │                                         │ (miss → parse all files)
  │                                         │
  │                                         ├─ py_parser.py    (.py)
  │                                         ├─ web_parser.py   (.html/.css/.js)
  │                                         ├─ config_parser.py(.json/.yml/.yaml)
  │                                         │
  │                                         ├─ contract.py
  │                                         │   build_contract_report()
  │                                         │   render_markdown()
  │                                         │
  │ ◄── JSON response ────────────────────  │
  │   {sha256, cache_hit, files_parsed,    │
  │    contract, parsed, markdown}         │
  │                                         │
  ├─ Stage 2: send markdown to             │
  │   Scout (Qwen2.5-Coder-14B            │
  │   on z170n:8080)                       │
```

### Data Flow Summary

| Stage | Host | What Happens |
|---|---|---|
| **Map** | `orin-nano:8003` | Tarball → parse → contract check → Markdown |
| **Scout** | `z170n:8080` | LLM receives compact map + task, identifies files/lines to edit |
| **Surgeon** | `z170n` | Applies edits with syntax and contract verification before writing to disk |

The mapper itself is **stateless** — the only state is the in-memory LRU cache (16 entries max, evicted FIFO). Restarting the service clears all cached maps. The SHA-256 digest ensures identical tarballs return instantly without re-parsing.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 18:06 UTC.*
