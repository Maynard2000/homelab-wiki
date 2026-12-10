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
- **`POST /map`** — The core endpoint. Accepts a tarball upload, computes a SHA-256 digest, and checks an in-memory LRU cache (`OrderedDict`, max 16 entries). On cache hit, it returns the stored result immediately. On miss, it iterates every file in the archive, dispatches to the appropriate parser, builds a contract report, renders Markdown, and caches the full response.

Files are filtered by extension (`.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml`) and directory (`.git`, `node_modules`, `venv`, etc. are skipped).

### `contract.py` — Cross-Reference Engine

This module performs **static contract verification** between frontend and backend:

- **HTML ↔ JS check**: Every `getElementById` / `#id` selector in JS is validated against actual HTML element IDs. Missing targets produce `MISSING_HTML_ID` warnings.
- **JS ↔ Python route check**: Every `fetch()` / `EventSource` URL in JS is matched against discovered FastAPI route paths (including parameterized routes like `/items/{item_id}`). Unmatched calls produce `MISSING_API_ROUTE` warnings.
- **Python syntax check**: Files with syntax errors are flagged as `PYTHON_SYNTAX_ERROR`.

The `render_markdown()` function then produces a human-readable Markdown document summarizing all parsed modules, classes, routes, and warnings — the compact map consumed by downstream LLM stages.

### `parsers/` — Language-Specific Extractors

| Parser | Extracts |
|---|---|
| `py_parser` | Routes, classes, methods, functions |
| `web_parser` | HTML IDs, CSS rules, JS DOM refs & fetches |
| `config_parser` | JSON/YAML config keys |

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) creates the `raphael` user, provisions `/opt/raphael-mapper`, sets up a Python venv, installs dependencies, copies source, and enables `raphael-mapper.service`.
2. **Systemd** manages the process lifecycle — auto-restart on failure, starts at boot.
3. The service binds to port **8003** on `orin-nano`.

### Data Flow

```
Caller (Raphael agent)
  │  POST /map  (tarball of repo)
  ▼
raphael-mapper :8003
  │  parse → contract → render
  ▼
JSON response { markdown, contract, parsed, sha256 }
```

### Neighboring Services on `orin-nano`

| Service | Port | Role |
|---|---|---|
| `raphael-stt` | `8001` | Speech-to-text |
| `raphael-rag` | `8002` | Retrieval-augmented generation |
| `raphael-mapper` | `8003` | Repo AST & contract mapping |
| `otterwiki` | `8080` | Wiki frontend |
| `raphael-router` | `8085` | Request routing |
| `raphael-tts` | `8880` | Text-to-speech |

All services run under the `raphael` user on `orin-nano` (`192.168.1.116`) and are managed by individual systemd units. The mapper is called by the Raphael agent during code-editing sessions to produce a compact structural overview before the LLM attempts any multi-file changes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:04 PM EST.*
