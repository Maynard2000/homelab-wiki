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
- **`POST /map`** — The core endpoint. Accepts a tarball upload, computes a SHA-256 digest, and checks an in-memory LRU cache (`OrderedDict`, max 16 entries). On cache hit, it returns the stored result immediately. On miss, it iterates every file in the tarball, dispatches to the appropriate parser by extension (`.py`, `.html`, `.css`, `.js`, `.json`/`.yml`/`.yaml`), then calls `build_contract_report` and `render_markdown` to produce the final structured response.

Directories like `.git`, `node_modules`, `__pycache__`, and `venv` are skipped automatically.

### `contract.py` — Cross-Reference Engine

This module performs the **contract validation** that makes the mapper more than a simple file summarizer:

- **HTML ↔ JS check** — Collects all `id` attributes from parsed HTML templates, then verifies every `getElementById` / `#id` selector in JavaScript files resolves to a real HTML element. Missing references produce `MISSING_HTML_ID` warnings.
- **JS ↔ Python route check** — Gathers all FastAPI route paths from Python files, then validates every `fetch()` or `EventSource` URL in JavaScript against those routes. Unmatched calls produce `MISSING_API_ROUTE` warnings.
- **Python syntax check** — Flags any file that failed `ast.parse` with a `PYTHON_SYNTAX_ERROR` warning.

The `render_markdown` function then serializes the full parsed AST (routes, classes, methods, functions, HTML IDs, CSS rules, JS references) into a compact Markdown document suitable for LLM consumption.

### Parsers (`parsers/` package)

| Parser | Extracts |
|---|---|
| `py_parser` | Routes, classes, methods, functions, line ranges |
| `web_parser` | HTML IDs, CSS rules, JS DOM refs & fetch calls |
| `config_parser` | JSON/YAML key-value structure |

Each parser returns a structured dict that feeds into the contract engine and Markdown renderer.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) runs on `orin-nano` (`192.168.1.116`).
2. It creates `/opt/raphael-mapper`, provisions a Python venv, installs FastAPI and parser dependencies, and copies the source tree.
3. A **systemd unit** (`raphael-mapper.service`) is installed and enabled, running the FastAPI app under the unprivileged `raphael` user on port `8003`.

### Data Flow (Single Request)

1. **Caller** (Raphael orchestrator) sends `POST /map` with a tarball of the target repo.
2. **`main.py`** computes SHA-256 → checks LRU cache → on miss, extracts and parses each file.
3. **Parsers** produce structured dicts per file type.
4. **`contract.py`** cross-references HTML IDs, API routes, and syntax errors.
5. **`render_markdown`** produces the final compact Markdown map.
6. Response is cached and returned with `sha256`, `files_parsed`, `contract` warnings, raw `parsed` data, and the `markdown` string.

### Cache Behavior

- **Type:** In-memory `OrderedDict` LRU, max 16 entries.
- **Key:** SHA-256 of the raw tarball bytes.
- **Eviction:** Oldest entry popped when capacity exceeded.
- **Hit response:** Returns stored result with `cache_hit: true` flag.

This design means repeated mappings of unchanged repos return in milliseconds, while the first parse of any repo completes in a single HTTP round-trip with no persistent storage required.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:15 AM EST.*
