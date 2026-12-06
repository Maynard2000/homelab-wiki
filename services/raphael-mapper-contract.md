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

### `parsers/web_parser.py` — HTML, CSS & JavaScript Parser

Three sub-parsers:

| Language | Library | Extracts |
|---|---|---|
| **HTML** | BeautifulSoup | `id`, `class`, `data-*` attributes, `<script src>`, `<link href>` references |
| **CSS** | `tinycss2` | `--custom-properties` (`:root` variables), `.class` and `#id` selectors |
| **JavaScript** | `tree-sitter-javascript` | Function declarations/arrow functions, `getElementById`, `querySelector(All)`, `fetch()`, `EventSource` endpoints |

### `parsers/config_parser.py` — Config & Data Indexer

Indexes top-level keys from `.json`, `.yml`, and `.yaml` files, producing a structured config map.

### `contract.py` — Cross-File Contract Verification

This is the **critical glue**. `build_contract_report()` performs three checks:

1. **`MISSING_HTML_ID`** — Every JS `getElementById` / `#id` selector is verified against HTML-defined IDs. If a JS file queries `#foo` but no HTML template defines `id="foo"`, a warning is emitted.
2. **`MISSING_API_ROUTE`** — Every JS `fetch()` or `EventSource` URL is matched against known FastAPI route paths (including parameterized routes like `/items/{item_id}`). Unmatched calls produce warnings.
3. **`PYTHON_SYNTAX_ERROR`** — Any Python file that failed AST compilation is flagged.

`render_markdown()` then produces the final compact Markdown document with sections for warnings, Python modules (routes, classes, methods, functions), and config keys — the exact payload consumed by the Scout stage.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
homelab-iac/deploy_mapper.yml (Ansible)
  └─► Provisions /opt/raphael-mapper on orin-nano
      ├─ Creates Python venv
      ├─ Copies source (main.py, contract.py, parsers/)
      ├─ Installs dependencies (fastapi, beautifulsoup4, tinycss2, tree-sitter)
      └─ Enables raphael-mapper.service (systemd, user=raphael, port=8003)
```

### 3-Tier Scout & Surgeon Data Flow

The mapper is **Stage 1** of a three-stage pipeline:

| Stage | Host | Port | Role |
|---|---|---|---|
| **1 — Map** | `orin-nano` (`192.168.1.116`) | `8003` | `mapper_client.build_repo_tarball()` packages the working directory in memory (excluding `.git`, `venv`, `__pycache__`, `*.log`) and streams it to `POST /map`. Returns compact Markdown + structured line spans. |
| **2 — Scout** | `z170n` (`192.168.1.103`) | `8080` | Runs `Qwen2.5-Coder-14B`. Receives the compact map and user task, identifies which files need editing. |
| **3 — Surgeon** | `z170n` | `8080` | Applies surgical edits using the line spans from Stage 1, with deterministic syntax and cross-file contract verification before any file is modified on disk. |

### Request Lifecycle (Single `/map` Call)

1. Client sends `POST /map` with a tarball of the repo.
2. SHA-256 digest computed → cache lookup.
3. On miss: tarball is extracted in memory (`io.BytesIO`), each file dispatched to its parser.
4. All parsed results fed into `build_contract_report()` for cross-reference checks.
5. `render_markdown()` + `render_config_section()` produce the final Markdown.
6. Full response (parsed data, contract, Markdown, file count) cached and returned.

The LRU cache (16 entries) means repeated mappings of unchanged repos return instantly — critical when the Scout/Surgeon pipeline iterates on the same codebase across multiple edit attempts.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 17:57 UTC.*
