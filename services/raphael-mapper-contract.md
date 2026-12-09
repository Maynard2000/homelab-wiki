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
  3. Dispatches each file to the appropriate parser by extension (`.py`, `.html`, `.css`, `.js`, `.json`/`.yml`/`.yaml`)
  4. Calls `build_contract_report()` to cross-reference frontend ↔ backend
  5. Renders a Markdown summary via `render_markdown()` + `render_config_section()`
  6. Returns the full structured response and caches it

### `contract.py` — Cross-Reference Engine

This is where the "contract" logic lives. It performs three checks:

- **HTML ID ↔ JS DOM queries** — Every `getElementById` or `#id` selector in JS is validated against IDs actually defined in HTML templates. Mismatches produce `MISSING_HTML_ID` warnings.
- **JS fetch/EventSource ↔ FastAPI routes** — Every API call in JavaScript is matched against discovered Python route paths (including parameterized routes like `/items/{item_id}`). Unmatched calls produce `MISSING_API_ROUTE` warnings.
- **Python syntax errors** — Files that fail AST parsing are flagged with `PYTHON_SYNTAX_ERROR`.

The `render_markdown()` function then produces a human-readable map listing all Python modules (routes, classes, methods, functions), HTML templates, CSS selectors, JS references, and config files — plus the contract warnings at the top.

### Parser Modules

| Parser | File | Extracts |
|---|---|---|
| `py_parser` | `parsers/py_parser.py` | Routes, classes, methods, functions via `ast` |
| `web_parser` | `parsers/web_parser.py` | HTML IDs, CSS selectors, JS DOM/fetch refs |
| `config_parser` | `parsers/config_parser.py` | JSON/YAML config key structure |

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) runs against `orin-nano` (`192.168.1.116`)
2. Creates `/opt/raphael-mapper`, sets up an isolated Python venv
3. Copies the source tree (`main.py`, `contract.py`, `parsers/`)
4. Installs dependencies (FastAPI, uvicorn, BeautifulSoup, tinycss2, tree-sitter)
5. Writes and enables `raphael-mapper.service` (systemd unit running uvicorn on port `8003`)

### Data Flow (Single Request)

```
Caller (Raphael orchestrator)
  │  POST /map  (tarball of repo)
  ▼
raphael-mapper :8003
  │  1. SHA-256 digest → LRU cache check
  │  2. Extract tar → dispatch to parsers
  │  3. build_contract_report() → cross-ref warnings
  │  4. render_markdown() → compact map
  ▼
JSON response { markdown, contract, parsed, sha256 }
```

### Key Design Decisions

- **Stateless & cache-only** — No database. The LRU cache (16 entries) avoids re-parsing unchanged repos but is lost on restart.
- **Single round-trip** — The orchestrator sends one tarball and gets back everything it needs; no multi-step negotiation.
- **Token-efficient output** — The Markdown map is designed to fit in ~1,500–3,000 tokens, making it cheap for downstream LLM calls to consume.
- **Unprivileged execution** — The `raphael` user has no shell and no sudo, limiting blast radius if the service is compromised.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:27 AM EST.*
