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
- **`POST /map`** — The core endpoint. Accepts a tarball upload, computes a SHA-256 digest, and checks an in-memory LRU cache (`OrderedDict`, max 16 entries). On cache hit, it returns the stored result immediately. On miss, it iterates every file in the archive, dispatches to the appropriate parser by extension (`.py`, `.html`, `.css`, `.js`, `.json`, `.yml`, `.yaml`), builds a contract report, renders Markdown, and caches the full response.

Directories like `.git`, `__pycache__`, `venv`, `node_modules`, and dot-prefixed paths are skipped automatically.

### `contract.py` — Cross-Reference Engine

The contract module performs **static analysis of frontend↔backend alignment**:

- **HTML ID matching** — Collects all `id` attributes from parsed HTML templates, then checks every JS `getElementById` / `#id` selector against that set. Missing references produce `MISSING_HTML_ID` warnings.
- **API route matching** — Gathers all FastAPI route paths from Python AST parsing, then validates every JS `fetch()` or `EventSource` URL against those routes. Parameterized routes (e.g., `/items/{item_id}`) are matched via regex. Unmatched calls produce `MISSING_API_ROUTE` warnings.
- **Python syntax validation** — Flags any `.py` file that failed AST parsing with `PYTHON_SYNTAX_ERROR`.

The `render_markdown()` function assembles the final human-readable map with sections for contract warnings, Python modules (routes, classes, methods, functions with line numbers), and web assets.

### Parsers (modular, per-language)

| Parser | Input | Extracts |
|---|---|---|
| `py_parser` | `.py` files | Routes, classes, methods, functions, line ranges |
| `web_parser` | `.html`, `.css`, `.js` | DOM IDs, CSS rules, fetch/EventSource URLs |
| `config_parser` | `.json`, `.yml`, `.yaml` | Key-value config structure |

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) creates the `raphael` system user, provisions `/opt/raphael-mapper`, sets up an isolated Python venv, installs dependencies, copies the source tree, and enables `raphael-mapper.service`.
2. **Systemd** manages the process lifecycle — auto-restart on failure, starts at boot.
3. The service binds to **port 8003** on `orin-nano`.

### Data Flow

```
Caller (Raphael agent)
  │  POST /map  (tarball of repo)
  ▼
raphael-mapper :8003
  │  1. SHA-256 digest → LRU cache check
  │  2. Parse files → py_parser, web_parser, config_parser
  │  3. contract.py → cross-ref warnings
  │  4. render_markdown() → compact map
  ▼
JSON response { markdown, contract, parsed, sha256 }
```

### Neighbouring Services on `orin-nano`

| Service | Port | Role |
|---|---|---|
| `raphael-stt` | `8001` | Speech-to-text |
| `raphael-rag` | `8002` | Retrieval-augmented generation |
| `raphael-mapper` | `8003` | Repo AST & contract mapping |
| `otterwiki` | `8080` | Wiki frontend |
| `raphael-router` | `8085` | Request routing |
| `raphael-tts` | `8880` | Text-to-speech |

All services run under the `raphael` user on the same host, communicating over localhost HTTP. The mapper is consumed by the Raphael agent during code-editing sessions — it receives a repo tarball, returns a structured map, and the agent uses that map to plan surgical edits without reading full file contents.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:48 AM EST.*
