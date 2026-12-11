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
  1. Extracts the tarball in memory (`io.BytesIO`, no disk writes).
  2. Skips ignored directories (`.git`, `node_modules`, `venv`, etc.) and dot-files.
  3. Routes each file by extension to the appropriate parser.
  4. Calls `build_contract_report()` to cross-reference parsed data.
  5. Renders a Markdown summary via `render_markdown()` + `render_config_section()`.
  6. Returns a JSON response containing `sha256`, `files_parsed`, `contract`, `parsed`, and `markdown`.

The LRU cache evicts the oldest entry when capacity exceeds 16, keeping memory bounded.

### `contract.py` — Cross-Reference Engine

This module performs **contract validation** — checking that frontend code actually references things the backend provides, and vice versa:

- **HTML ↔ JS check:** Every `getElementById` or `#id` selector in JS is verified against IDs defined in HTML templates. Missing IDs produce `MISSING_HTML_ID` warnings.
- **JS ↔ Python route check:** Every `fetch()` or `EventSource` URL in JS is matched against FastAPI route paths extracted from Python. Unmatched calls produce `MISSING_API_ROUTE` warnings. URL normalization strips query params and replaces template expressions like `${id}` with `{param}` for flexible matching.
- **Python syntax check:** Files with syntax errors are flagged as `PYTHON_SYNTAX_ERROR`.

The `render_markdown()` function then produces a human-readable Markdown document listing all Python modules (routes, classes, methods, functions), HTML IDs, CSS selectors, JS references, and contract warnings — the compact map that downstream LLM stages consume.

### Parsers

| Parser | File | Extracts |
|---|---|---|
| Python | `parsers/py_parser.py` | Routes, classes, methods, functions, syntax errors |
| HTML | `parsers/web_parser.py` | Element IDs via BeautifulSoup |
| CSS | `parsers/web_parser.py` | Selectors via tinycss2 |
| JS | `parsers/web_parser.py` | DOM IDs, fetch/EventSource URLs |
| Config | `parsers/config_parser.py` | Keys from JSON/YAML files |

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) targets `orin-nano` (`192.168.1.116`).
2. It creates the `raphael` system user (nologin, unprivileged).
3. It provisions `/opt/raphael-mapper` with an isolated Python venv.
4. It copies the source tree into the install directory.
5. It enables and starts `raphael-mapper.service` via systemd.

### Data Flow (Single Request)

```
Caller (Raphael orchestrator)
  │  POST /map  (tarball of repo)
  ▼
main.py  ──►  SHA-256 digest  ──►  LRU cache check
  │                                    │
  │ (miss)                            │ (hit → return cached)
  ▼                                    ▼
Tarball extraction (in-memory)    JSON response
  │
  ├──► py_parser.py    → routes, classes, functions
  ├──► web_parser.py   → HTML IDs, CSS selectors, JS refs
  ├──► config_parser.py → config keys
  │
  ▼
contract.py  ──►  cross-reference warnings
  │
  ▼
render_markdown()  ──►  compact Markdown map
  │
  ▼
JSON response {sha256, files_parsed, contract, parsed, markdown}
```

### Port & Network

The service listens on port **8003** on `orin-nano`. It is not exposed externally — only the Raphael orchestrator (running on the AI master node) calls it internally over the LAN at `192.168.1.116:8003`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure — parsers convert source code into ASTs so the contract engine can reason about code structure without reading raw text. |
| **API** | Application Programming Interface | The `/health` and `/map` endpoints are the API surface that the orchestrator calls. |
| **LRU** | Least Recently Used | The cache eviction policy — oldest unused entries are dropped first, keeping memory bounded at 16 entries. |
| **DOM** | Document Object Model | JS parsers extract DOM references (`getElementById`) to cross-check against HTML templates. |
| **JSON** | JavaScript Object Notation | The response format for all API endpoints. |
| **YAML** | Yet Another Markup Language | Config files parsed alongside JSON; also the format of Ansible playbooks. |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used as the cache key — identical tarballs produce the same digest, enabling instant cache hits. |
| **venv** | Virtual Environment | Isolates the service's Python dependencies from the system Python, preventing conflicts. |
| **IaC** | Infrastructure as Code | The Ansible playbook that deploys the service is itself version-controlled, making deployments reproducible. |
| **URL** | Uniform Resource Locator | JS fetch URLs are normalized and matched against backend routes to detect broken API contracts. |
| **CSS** | Cascading Style Sheets | Parsed for selectors that may reference HTML IDs, completing the frontend contract check. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:19 AM EST.*
