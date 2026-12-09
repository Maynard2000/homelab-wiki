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
  1. Extracts the tarball in memory (no disk writes).
  2. Skips ignored directories (`.git`, `__pycache__`, `venv`, `node_modules`, etc.).
  3. Routes each file by extension to the appropriate parser.
  4. Builds a contract report and renders Markdown.
  5. Caches and returns the full response.

**Parsed file types:** `.py`, `.html`/`.htm`, `.css`, `.js`, `.json`, `.yml`/`.yaml`.

### `contract.py` — Cross-Reference Engine

This is the intelligence layer. It takes all parsed data and produces a **contract report** that flags mismatches between frontend and backend:

- **HTML ↔ JS check:** Every `getElementById` or `#id` selector in JS is validated against IDs actually defined in HTML templates. Missing IDs produce `MISSING_HTML_ID` warnings.
- **JS ↔ Python route check:** Every `fetch()` or `EventSource` URL in JS is matched against FastAPI route paths extracted from Python. Unmatched calls produce `MISSING_API_ROUTE` warnings. URL normalization strips query params and replaces template expressions (`${id}` → `{param}`) before matching against parameterized routes like `/items/{item_id}`.
- **Python syntax check:** Files with syntax errors are flagged as `PYTHON_SYNTAX_ERROR`.

The `render_markdown()` function then produces a human-readable Markdown document summarizing all Python modules (routes, classes, methods, functions), HTML templates, CSS rules, JS references, and contract warnings — the compact map consumed by downstream LLM stages.

### Parsers (`parsers/`)

| Parser Module | Input | Extracts |
|---|---|---|
| `py_parser.py` | `.py` files | Routes, classes, methods, functions, syntax errors |
| `web_parser.py` | `.html`, `.css`, `.js` | DOM IDs, CSS rules, fetch/EventSource URLs |
| `config_parser.py` | `.json`, `.yml`, `.yaml` | Config key-value structures |

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) targets `orin-nano` (`192.168.1.116`).
2. Creates the `raphael` system user (unprivileged, `nologin`).
3. Provisions `/opt/raphael-mapper` with an isolated Python `venv`.
4. Copies the source tree (`main.py`, `contract.py`, `parsers/`) into the install directory.
5. Installs dependencies into the venv.
6. Writes and enables `raphael-mapper.service` as a systemd unit.
7. Service starts on **port 8003**.

### Data Flow (Single Request)

```
Caller (Scout/Surgeon)
  │  POST /map  (tarball of repo)
  ▼
main.py
  ├── SHA-256 digest → LRU cache check
  │     └── HIT → return cached response
  │     └── MISS ↓
  ├── Extract tarball in memory
  ├── Route files by extension → parsers/
  ├── contract.py → build_contract_report()
  ├── contract.py → render_markdown() + render_config_section()
  └── Return JSON {sha256, parsed, contract, markdown}
```

### Key Design Decisions

- **Stateless & ephemeral:** No database, no disk persistence. The LRU cache is in-process memory only — restarts clear it.
- **In-memory tarball extraction:** Archives are never written to disk, reducing I/O and attack surface.
- **Single round-trip:** The entire parse → contract → render pipeline completes in one HTTP call, minimizing latency for the orchestrating LLM.
- **Unprivileged execution:** The `raphael` user has no shell access and no sudo, following least-privilege principles.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:33 PM EST.*
