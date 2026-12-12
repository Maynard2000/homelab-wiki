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
- **`POST /map`** — The core endpoint. Accepts a tarball upload, computes a SHA-256 digest, and checks an in-memory LRU cache (`OrderedDict`, max 16 entries). On cache hit, it returns the stored result immediately. On miss, it:
  1. Extracts the tarball in memory (`io.BytesIO`)
  2. Skips ignored directories (`.git`, `venv`, `node_modules`, dotfiles)
  3. Routes each file by extension to the appropriate parser
  4. Runs `build_contract_report()` to cross-reference frontend ↔ backend
  5. Renders a compact Markdown map via `render_markdown()`
  6. Caches the full response keyed by digest

Supported file extensions: `.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml`.

### `contract.py` — Cross-Reference Engine

This module is the **contract checker**. It takes the parsed output from all parsers and produces a warnings list:

- **`MISSING_HTML_ID`** — A JavaScript file calls `getElementById` or uses a `#id` selector for an element that doesn't exist in any HTML template.
- **`MISSING_API_ROUTE`** — A JavaScript `fetch()` or `EventSource` call targets a URL path that has no matching FastAPI route.
- **`PYTHON_SYNTAX_ERROR`** — A Python file failed to parse due to a syntax error.

It also normalizes URLs (stripping query params, replacing `${id}` templates with `{param}`) and performs regex-based matching against parameterized FastAPI routes like `/items/{item_id}`.

The `render_markdown()` function produces the final compact output with sections for Python modules (routes, classes, methods), HTML IDs, CSS selectors, JS references, and config keys.

### Parsers

| Parser | File | Extracts |
|---|---|---|
| Python | `parsers/py_parser.py` | Routes, classes, methods, functions, line ranges |
| HTML | `parsers/web_parser.py` | Element IDs via BeautifulSoup |
| CSS | `parsers/web_parser.py` | Selectors via tinycss2 |
| JavaScript | `parsers/web_parser.py` | DOM IDs, fetch/EventSource URLs |
| Config | `parsers/config_parser.py` | Keys from JSON/YAML files |

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) targets `orin-nano` (`192.168.1.116`)
2. Creates the `raphael` system user (nologin, no home)
3. Provisions `/opt/raphael-mapper` with an isolated Python venv
4. Copies the source tree (main.py, contract.py, parsers/)
5. Installs dependencies (FastAPI, uvicorn, BeautifulSoup, tinycss2, tree-sitter)
6. Enables and starts `raphael-mapper.service`

### Data Flow (Single Request)

```
Raphael Orchestrator
  → POST /map (tarball of repo)
    → SHA-256 digest check (LRU cache hit/miss)
      → Tar extraction → File routing by extension
        → Parsers (py, html, css, js, config)
          → contract.py cross-reference
            → Markdown render
  ← JSON response {sha256, parsed, contract, markdown}
```

### Port & Network

The service listens on port `8003` on `orin-nano`. It is not exposed externally — only the Raphael orchestrator (running on the AI master node) calls it internally over the `192.168.1.0/24` LAN.

### Recent Changes (from commits)

- **4-phase state machine** (`PLAN→VALIDATE→EXECUTE→UPDATE_STATE`) — refactored harness logic
- **Tool safety invariant** synced with `harness_policy.MUTATING_TOOLS`
- **2-stage stall abort** in watchdog with ticket dedup and secret redaction
- **Incremental RAG sync** now sends deleted document paths and includes OtterWiki

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure — parsers convert source code into ASTs so the LLM can reason about structure without reading raw text |
| **API** | Application Programming Interface | The HTTP interface (`/map`, `/health`) through which the orchestrator communicates with the mapper |
| **LRU** | Least Recently Used | Cache eviction policy — oldest entries are dropped when the 16-entry limit is exceeded |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used as the cache key — identical repo tarballs produce the same digest, enabling instant cache hits |
| **DOM** | Document Object Model | JavaScript references to DOM elements are checked against HTML IDs to catch broken frontend code |
| **JSON** | JavaScript Object Notation | The response format returned by the service |
| **YAML** | YAML Ain't Markup Language | Config files parsed alongside JSON for key mapping |
| **venv** | Virtual Environment | Isolated Python environment preventing dependency conflicts on the shared host |
| **IaC** | Infrastructure as Code | The Ansible playbook that deploys the service — ensures reproducible, version-controlled setup |
| **RAG** | Retrieval-Augmented Generation | The mapper feeds structured repo context into RAG pipelines for code-aware LLM responses |
| **FastAPI** | — | The async Python web framework chosen for its speed, auto-docs, and type safety |
| **tarball** | Tape Archive | The compressed repository format sent to `/map` — a single file containing the entire project tree |
| **systemd** | — | Linux service manager that keeps `raphael-mapper` running and restarts it on failure |
| **regex** | Regular Expression | Used in contract matching to handle parameterized route patterns like

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:07 PM EST.*
