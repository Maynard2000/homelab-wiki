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
- **`POST /map`** — The core endpoint. Accepts a tarball upload, computes a SHA-256 digest, and checks an in-memory LRU cache (`OrderedDict`, max 16 entries). On cache hit, it returns the stored result instantly. On miss, it:
  1. Extracts the tarball in memory (`io.BytesIO`)
  2. Skips ignored directories (`.git`, `node_modules`, `venv`, etc.)
  3. Routes each file by extension to the appropriate parser
  4. Builds a contract report and renders Markdown
  5. Caches and returns the full response

Supported file extensions: `.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml`.

### `contract.py` — Cross-Reference Engine

This is the "contract checker" that catches frontend-backend mismatches:

- **HTML ↔ JS check:** Every `getElementById` / `#id` selector in JS is validated against actual HTML element IDs. Missing targets produce `MISSING_HTML_ID` warnings.
- **JS ↔ Python route check:** Every `fetch()` or `EventSource` URL in JS is matched against FastAPI route paths (including parameterized routes like `/items/{item_id}`). Unmatched calls produce `MISSING_API_ROUTE` warnings.
- **Python syntax check:** Files with syntax errors are flagged as `PYTHON_SYNTAX_ERROR`.

The `render_markdown()` function then produces a human-readable Markdown document summarizing all parsed modules, classes, routes, and contract warnings — this is what gets fed to the LLM.

### Parsers

| Parser | File | Extracts |
|---|---|---|
| Python | `parsers/py_parser.py` | Routes, classes, methods, functions |
| HTML | `parsers/web_parser.py` | Element IDs via `BeautifulSoup` |
| CSS | `parsers/web_parser.py` | Rules via `tinycss2` |
| JS | `parsers/web_parser.py` | DOM refs, fetch/EventSource URLs |
| Config | `parsers/config_parser.py` | Keys from JSON/YAML files |

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible** (`deploy_mapper.yml`) targets `orin-nano` (`192.168.1.116`)
2. Creates the `raphael` system user (nologin, no home)
3. Provisions `/opt/raphael-mapper` with an isolated Python venv
4. Copies the source tree (main.py, contract.py, parsers/)
5. Installs dependencies into the venv
6. Enables and starts `raphael-mapper.service`

### Data Flow (Single Request)

```
Raphael Orchestrator
  → POST /map (tarball of repo)
    → SHA-256 digest → LRU cache check
    → [miss] Extract tar → Parse files → Build contract → Render Markdown
    → Return JSON {sha256, parsed, contract, markdown, cache_hit}
  → Orchestrator feeds `markdown` field to LLM for code-edit reasoning
```

### Port & Network

The service listens on port **8003** on `orin-nano`. It is not exposed externally — only the Raphael orchestrator (running on the AI master node) calls it internally over the LAN at `192.168.1.116:8003`.

### Caching Strategy

The in-memory LRU cache (max 16 entries) avoids re-parsing identical repo snapshots. Since the orchestrator often sends the same repo state across multiple reasoning turns, cache hits are frequent and reduce latency significantly.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure — parsers convert source code into ASTs so the LLM can reason about structure without reading raw text |
| **API** | Application Programming Interface | The `/map` and `/health` endpoints expose mapper functionality over HTTP |
| **LRU** | Least Recently Used | Cache eviction policy — oldest unused entries are dropped when the 16-entry limit is exceeded |
| **SHA-256** | Secure Hash Algorithm (256-bit) | Used as a cache key — identical tarballs produce identical digests, enabling instant cache hits |
| **DOM** | Document Object Model | JS references to DOM elements are cross-checked against HTML IDs to catch broken frontend code |
| **JSON** | JavaScript Object Notation | The response format returned by the mapper; also a parsed file type for config key extraction |
| **YAML** | YAML Ain't Markup Language | Config files parsed for key mapping; also the format of Ansible playbooks |
| **venv** | Virtual Environment | Isolated Python environment preventing dependency conflicts with other services on `orin-nano` |
| **LLM** | Large Language Model | The downstream consumer — receives the compact Markdown map to reason about code edits |
| **HTTP** | HyperText Transfer Protocol | The transport protocol for all mapper communication |
| **IaC** | Infrastructure as Code | The Ansible playbook approach — mapper deployment is declarative and reproducible |
| **Tarball** | Tape Archive | The input format — repos are packed into `.tar` archives for efficient single-file transfer |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:50 AM EST.*
