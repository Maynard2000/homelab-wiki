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

Three parser functions, each targeting a web technology:

- **`parse_html`** (BeautifulSoup): Maps element `id="..."`, `class="..."`, `data-*` attributes, `<script src>`, and `<link href>` references.
- **`parse_css`** (tinycss2): Maps `--custom-properties` (`:root` variables), `.class`, and `#id` selectors.
- **`parse_js`** (tree-sitter-javascript): Maps function declarations/arrow functions, `getElementById`, `querySelector(All)`, `fetch()`, and `EventSource` endpoints.

### `parsers/config_parser.py` — Config & Data Indexer

Indexes top-level keys from `.json`, `.yml`, and `.yaml` files, producing a structured config key map.

### `contract.py` — Cross-File Contract Verification & Markdown Renderer

The contract engine performs three checks:

1. **JS DOM references vs. HTML IDs** — Every `getElementById` / `#id` selector in JavaScript is validated against IDs found in HTML templates. Mismatches produce `MISSING_HTML_ID` warnings.
2. **JS fetch/EventSource endpoints vs. FastAPI routes** — Every `fetch()` or `EventSource` URL in JavaScript is matched against discovered Python route paths using parameterized matching (e.g., `/items/{item_id}` matches `/items/42`). Mismatches produce `MISSING_API_ROUTE` warnings.
3. **Python syntax errors** — Any file that failed AST compilation surfaces as `PYTHON_SYNTAX_ERROR`.

`render_markdown()` then produces the final compact Markdown document with sections for Contract Warnings, Python Modules (routes, classes, methods with line spans), and config data via `render_config_section()`.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
homelab-iac/deploy_mapper.yml (Ansible)
  └─► Provisions /opt/raphael-mapper on orin-nano
      ├─ Creates isolated Python venv
      ├─ Copies source tree (main.py, contract.py, parsers/)
      ├─ Installs dependencies (FastAPI, BeautifulSoup, tinycss2, tree-sitter-javascript)
      └─ Enables raphael-mapper.service (systemd, user=raphael, port 8003)
```

### Request Data Flow (Scout & Surgeon Pipeline)

```
Stage 1 — Map (orin-nano :8003)
  mapper_client.build_repo_tarball()
    └─► POST /map (tarball upload)
        └─► main.py: SHA-256 digest → cache check → parse all files
            └─► contract.py: build_contract_report() → render_markdown()
                └─► Returns { markdown, contract, parsed, sha256, files_parsed }

Stage 2 — Scout (z170n :8080, Qwen2.5-Coder-14B)
  Receives compact Markdown map + user task → identifies needed edits

Stage 3 — Surgeon
  Applies edits with deterministic syntax/contract verification
```

### Port & Network Summary

| Service | Host | Port | Role |
|---|---|---|---|
| `raphael-mapper` | `orin-nano` (192.168.1.116) | `8003` | AST parsing & contract mapping |
| Scout LLM | `z170n` (192.168.1.103) | `8080` | Code-edit planning |

The mapper is purely stateless from the caller's perspective — the only state is the in-memory LRU cache (16 entries max, evicted FIFO). Identical tarballs hit the cache and return instantly with `cache_hit: true`, avoiding redundant parsing.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 10:23 AM EST.*
