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
- **`POST /map`** — The core endpoint. Accepts a tarball upload, computes a SHA-256 digest, and checks an in-memory LRU cache (`OrderedDict`, max 16 entries). On cache hit, it returns the stored result immediately with `cache_hit: true`. On miss, it:
  1. Extracts the tarball in memory (`io.BytesIO`)
  2. Skips ignored directories (`.git`, `__pycache__`, `venv`, `node_modules`, etc.)
  3. Routes each file by extension to the appropriate parser
  4. Builds a contract report and renders Markdown
  5. Caches the full response and returns it

Supported file extensions: `.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml`.

### `contract.py` — Cross-Reference Engine

This is the "surgeon's diagnostic" layer. It takes all parsed data and performs three contract checks:

- **`MISSING_HTML_ID`** — JS files that call `getElementById` or query `#id` selectors are checked against all HTML IDs found in templates. If a referenced ID doesn't exist in any HTML file, a warning is emitted.
- **`MISSING_API_ROUTE`** — JS `fetch()` or `EventSource` calls are matched against FastAPI route paths discovered in Python files. Parameterized routes (e.g., `/items/{item_id}`) are handled via regex normalization. Unmatched endpoints produce warnings.
- **`PYTHON_SYNTAX_ERROR`** — Any Python file that fails AST parsing is flagged with its syntax error message.

The `render_markdown()` function then produces a human-readable Markdown document with sections for contract warnings, Python modules (routes, classes, methods), and more. `render_config_section()` appends parsed configuration keys.

### Parsers

| Parser | File | Extracts |
|---|---|---|
| Python | `parsers/py_parser.py` | Routes, classes, methods, functions via stdlib `ast` |
| HTML | `parsers/web_parser.py` | Element IDs via `BeautifulSoup` |
| CSS | `parsers/web_parser.py` | Rules via `tinycss2` |
| JS | `parsers/web_parser.py` | DOM ID refs, fetch/EventSource URLs |
| Config | `parsers/config_parser.py` | Keys from `.json`, `.yml`, `.yaml` |

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible** (`deploy_mapper.yml`) targets `orin-nano` (`192.168.1.116`)
2. Creates the `raphael` system user (nologin, unprivileged)
3. Provisions `/opt/raphael-mapper` with an isolated Python `venv`
4. Copies the source tree (main.py, contract.py, parsers/)
5. Installs dependencies into the venv
6. Enables and starts `raphael-mapper.service` via systemd

### Data Flow (Single Request)

```
Caller (Raphael pipeline)
  │  POST /map  (tarball of repo)
  ▼
main.py ─── SHA-256 digest ──► LRU Cache hit? ──► Return cached
  │ (miss)
  ▼
Tarball extraction (in-memory)
  │
  ├── .py  ──► py_parser    ──► routes, classes, functions
  ├── .html ─► web_parser   ──► element IDs
  ├── .css  ─► web_parser   ──► style rules
  ├── .js   ─► web_parser   ──► DOM refs, fetch URLs
  └── .json/.yml ─► config_parser ──► config keys
  │
  ▼
contract.py ──► cross-reference checks ──► warnings
  │
  ▼
render_markdown() + render_config_section()
  │
  ▼
JSON response: { sha256, cache_hit, files_parsed,
                 contract, parsed, markdown }
```

### Key Design Decisions

- **Stateless & ephemeral** — No database. The LRU cache is in-process memory only; restarts clear it.
- **Single round-trip** — The entire repo analysis happens in one HTTP call, minimizing latency for the orchestration pipeline.
- **Token efficiency** — The Markdown output (~1.5k–3k tokens) replaces thousands of lines of raw source, making downstream LLM reasoning tractable.
- **Contract-first** — Rather than just listing files, the mapper actively finds broken references between frontend and backend, giving the LLM actionable warnings.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure — source code is parsed into a tree of syntactic nodes, enabling structured extraction of routes, classes, and functions without executing code. |
| **API** | Application Programming Interface | The service exposes its functionality via HTTP endpoints (`/health`, `/map`). |
| **LRU** | Least Recently Used | The cache eviction policy — when the 16-entry cache is full, the oldest unused entry is dropped. Keeps memory bounded. |
| **DOM** | Document Object Model | The browser's in-memory representation of HTML. The JS parser extracts DOM references (`getElementById`) to cross-check against actual HTML IDs. |
| **SHA-256** | Secure Hash Algorithm (256-bit) | Used as a content-addressable key for the cache. Identical tarballs produce the same digest, enabling instant cache hits. |
| **venv** | Virtual Environment | An isolated Python environment. Ensures `raphael-mapper`'s dependencies don't conflict with other services on `orin-nano`. |
| **IaC** | Infrastructure as Code | The Ansible playbook (`deploy_mapper.yml`) codifies the entire deployment — no manual SSH setup required. |
| **

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:36 PM EST.*
