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
  1. Extracts the tarball in memory (no disk writes).
  2. Skips `.git`, `__pycache__`, `venv`, `node_modules`, dotfiles, and other noise directories.
  3. Routes each file by extension (`.py`, `.html`, `.css`, `.js`, `.json`, `.yml`, `.yaml`) to the appropriate parser.
  4. Calls `build_contract_report()` to cross-reference parsed data.
  5. Renders a Markdown summary via `render_markdown()` + `render_config_section()`.
  6. Returns a JSON response containing `sha256`, `files_parsed`, `contract`, `parsed` (raw AST data), and `markdown`.

### `contract.py` — Cross-File Contract Verification

This module performs **static consistency checks** between frontend and backend code:

- **HTML ↔ JS ID matching** — Collects all `getElementById` / `#id` selectors from JS files and verifies each one exists in the parsed HTML templates. Missing references produce `MISSING_HTML_ID` warnings.
- **JS ↔ Python route matching** — Extracts `fetch()` and `EventSource` URLs from JS, normalizes template expressions (`${id}` → `{param}`), and checks them against FastAPI route paths (including parameterized routes like `/items/{item_id}`). Unmatched calls produce `MISSING_API_ROUTE` warnings.
- **Python syntax error detection** — Flags any Python file that failed AST parsing with a `PYTHON_SYNTAX_ERROR` warning.

The `render_markdown()` function then formats all parsed modules (Python routes/classes/functions, HTML IDs, CSS rules, JS references) and contract warnings into a single Markdown document.

### Parsers

| Parser | Input | Extracts |
|---|---|---|
| `py_parser` | `.py` files | Routes, classes, methods, functions, line ranges |
| `web_parser` | `.html`, `.css`, `.js` | DOM IDs, CSS rules, fetch/EventSource calls |
| `config_parser` | `.json`, `.yml`, `.yaml` | Key-value config maps |

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) runs on `orin-nano`:
   - Ensures the `raphael` system user exists (unprivileged, `nologin`).
   - Creates `/opt/raphael-mapper` and sets up an isolated Python `venv`.
   - Copies the source tree (`main.py`, `contract.py`, `parsers/`) into the install directory.
   - Installs dependencies into the venv.
   - Enables and starts `raphael-mapper.service`.

2. **Systemd unit** (`raphael-mapper.service`) runs the FastAPI app via `uvicorn` on port `8003`, bound to the `raphael` user.

### Data Flow (Single Request)

```
Caller (Raphael orchestrator)
  │  POST /map  (tarball of repo)
  ▼
main.py
  ├─ SHA-256 digest → LRU cache check
  ├─ Tarball extraction (in-memory)
  ├─ File routing by extension
  │    ├─ .py  → py_parser   → routes, classes, functions
  │    ├─ .html → web_parser → DOM IDs
  │    ├─ .css  → web_parser → CSS rules
  │    ├─ .js   → web_parser → fetch/DOM refs
  │    └─ .json/.yml → config_parser → key-value map
  ├─ contract.py → cross-reference warnings
  ├─ render_markdown() → compact Markdown
  └─ JSON response {sha256, parsed, contract, markdown}
```

### Key Design Decisions

- **Stateless & ephemeral** — No database, no disk persistence. The LRU cache (16 entries) is in-process memory only; restarts clear it.
- **Single round-trip** — The orchestrator sends one tarball and receives everything it needs (AST data + contract warnings + Markdown) in one response, minimizing network overhead.
- **Token-efficient output** — The Markdown map compresses a full repo into ~1,500–3,000 tokens, making it practical for LLM context windows.
- **Contract-first** — Rather than just listing files, the service actively verifies that frontend references (JS fetch calls, DOM IDs) match backend definitions (FastAPI routes, HTML templates), surfacing integration bugs before the LLM even sees the code.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:33 PM EST.*
