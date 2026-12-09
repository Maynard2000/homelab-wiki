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
  3. Dispatches each file to the appropriate parser by extension (`.py`, `.html`, `.css`, `.js`, `.json`, `.yml`, `.yaml`)
  4. Calls `build_contract_report()` to cross-reference frontend/backend
  5. Calls `render_markdown()` + `render_config_section()` to produce the compact map
  6. Caches and returns the full response

### `contract.py` — Cross-Reference Engine

This is where the "contract" logic lives. It performs three checks:

- **JS → HTML ID matching**: Every `getElementById` or `#id` selector in JS files is validated against IDs actually defined in HTML templates. Missing IDs produce `MISSING_HTML_ID` warnings.
- **JS → FastAPI route matching**: Every `fetch()` or `EventSource` call in JS is matched against registered FastAPI route paths. URL normalization strips query params and replaces template expressions (`${id}` → `{param}`). Parameterized routes like `/items/{item_id}` are matched via regex. Unmatched calls produce `MISSING_API_ROUTE` warnings.
- **Python syntax validation**: Files with syntax errors are flagged as `PYTHON_SYNTAX_ERROR`.

The output is a structured report with `defined_html_ids`, `defined_api_routes`, and a `warnings` list.

### `render_markdown()` — Compact Map Generator

Produces the final Markdown document consumed by downstream LLM stages. Sections include:

- **Contract Warnings** (if any)
- **Python Modules** — routes, classes (with bases), methods (with async markers and line ranges), standalone functions
- **HTML/CSS/JS summaries** and config file contents

This is the token-efficient representation that replaces raw file reads.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) runs against `orin-nano`
2. Creates the `raphael` system user (unprivileged, `nologin`)
3. Provisions `/opt/raphael-mapper` with an isolated Python venv
4. Copies the source tree (`main.py`, `contract.py`, `parsers/`)
5. Installs dependencies (FastAPI, uvicorn, BeautifulSoup, tinycss2, tree-sitter)
6. Writes and enables `raphael-mapper.service` (systemd unit)
7. Service starts on port `8003`

### Data Flow (Single Request)

```
Caller (Scout/Surgeon)
  │  POST /map  (tarball of repo)
  ▼
raphael-mapper :8003
  │  1. SHA-256 digest → LRU cache check
  │  2. Tar extraction → file dispatch by extension
  │  3. Parsers: py_parser, web_parser, config_parser
  │  4. contract.py → cross-reference warnings
  │  5. render_markdown() → compact map
  ▼
Response JSON: { sha256, cache_hit, files_parsed, contract, parsed, markdown }
```

### Key Design Decisions

- **Stateless & cache-only**: No database. The LRU cache (16 entries) is purely a performance optimization — restarts lose it harmlessly.
- **In-memory tarball processing**: No temp files on disk. The tarball is read into `BytesIO`, keeping the service clean and container-friendly.
- **Extension-based dispatch**: Only `.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml` files are parsed. Everything else is silently skipped.
- **Defensive parsing**: Files are decoded with `errors="replace"`, and tar errors raise HTTP 400 rather than crashing the service.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:39 PM EST.*
