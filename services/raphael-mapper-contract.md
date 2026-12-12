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
  1. Extracts the tarball in memory (`io.BytesIO`, no disk writes).
  2. Skips ignored directories (`.git`, `node_modules`, `venv`, etc.) and dot-prefixed paths.
  3. Routes each file by extension to the appropriate parser (`.py`, `.html`, `.css`, `.js`, `.json`/`.yml`/`.yaml`).
  4. Calls `build_contract_report()` to cross-reference parsed data.
  5. Calls `render_markdown()` + `render_config_section()` to produce the final Markdown output.
  6. Caches the full response dict and returns it.

The LRU eviction uses `popitem(last=False)` — oldest entries are dropped first when the cache exceeds 16 items.

### `contract.py` — Cross-Reference Engine & Markdown Renderer

This module performs **contract validation** — checking that frontend code references actually exist in the backend and vice versa:

- **JS → HTML check:** Every `getElementById` or `#id` selector in JavaScript is verified against HTML element IDs. Missing references produce `MISSING_HTML_ID` warnings.
- **JS → Python route check:** Every `fetch()` or `EventSource` URL in JavaScript is matched against FastAPI route paths defined in Python. Parameterized routes (e.g., `/items/{item_id}`) are handled via regex normalization. Mismatches produce `MISSING_API_ROUTE` warnings.
- **Python syntax check:** Files with syntax errors are flagged as `PYTHON_SYNTAX_ERROR`.

The `render_markdown()` function then produces a structured Markdown document with sections for contract warnings, Python modules (routes, classes, methods with line numbers), HTML elements, CSS selectors, and JavaScript references. `render_config_section()` appends parsed configuration keys.

### Parsers

| Parser | File | Extracts |
|---|---|---|
| Python | `parsers/py_parser.py` | Routes, classes, methods, functions, line ranges |
| HTML | `parsers/web_parser.py` | Element IDs via BeautifulSoup |
| CSS | `parsers/web_parser.py` | Selectors via tinycss2 |
| JS | `parsers/web_parser.py` | DOM IDs, fetch/EventSource URLs |
| Config | `parsers/config_parser.py` | Keys from JSON/YAML files |

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible** (`deploy_mapper.yml`) targets `orin-n` (orin-nano) and provisions `/opt/raphael-mapper` with an isolated Python venv.
2. Source files are copied into the install directory.
3. `raphael-mapper.service` (systemd) is enabled and started, running as the unprivileged `raphael` user on port `8003`.

### Data Flow (Single Request)

```
Raphael Orchestrator
  │  POST /map  (tarball of repo)
  ▼
raphael-mapper (port 8003)
  │  1. SHA-256 digest → LRU cache check
  │  2. Tarball → extract in memory
  │  3. Route files to parsers by extension
  │  4. build_contract_report() → cross-ref warnings
  │  5. render_markdown() → compact Markdown
  ▼
Response JSON: { sha256, cache_hit, files_parsed,
                 contract, parsed, markdown }
```

The orchestrator (Raphael's main agent) sends a tarball of the target repo, receives the Markdown map, and feeds it into the LLM context for code-editing decisions. The structured `parsed` dict is also available for programmatic use.

### Key Design Decisions

- **Stateless & ephemeral:** No database, no disk persistence. The in-memory LRU cache is the only state, and it's lost on restart.
- **In-memory tarball extraction:** Avoids writing to disk, keeping the service safe for the unprivileged user.
- **Extension-based routing:** Only `.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml` files are parsed — everything else is silently skipped.
- **Contract warnings are non-blocking:** The service always returns a 200 response; warnings are surfaced in the output for the LLM to reason about.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure — parsers convert source code into ASTs so the mapper can extract routes, classes, and functions without executing code. |
| **API** | Application Programming Interface | The service exposes `/health` and `/map` as HTTP API endpoints for the orchestrator to call. |
| **LRU** | Least Recently Used | The cache eviction policy — when 16 entries are full, the oldest-accessed entry is dropped to make room. |
| **SHA-256** | Secure Hash Algorithm (256-bit) | Used to fingerprint tarball contents for cache lookups — identical repos produce identical digests. |
| **DOM** | Document Object Model | JavaScript references to DOM elements (via `getElementById`) are checked against HTML IDs to catch broken frontend-backend contracts. |
| **URL** | Uniform Resource Locator | Fetch/EventSource URLs in JS are validated against known FastAPI route paths. |
| **JSON** | JavaScript Object Notation | The response format returned by the service, and one of the config file types parsed. |
| **YAML** | YAML Ain't Markup Language | Config files parsed for key extraction; also the format of Ansible playbooks. |
| **HTTP** | HyperText Transfer Protocol | The transport protocol for all mapper communication. |
| **venv**

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:21 PM EST.*
