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
- **`POST /map`** — The core endpoint. Accepts a tarball upload, computes a SHA-256 digest, and checks an in-memory LRU cache (`OrderedDict`, max 16 entries). On cache hit, it returns the stored result immediately. On miss, it extracts and parses every relevant file, builds the contract report, renders Markdown, and caches the full response.

Files are filtered by extension (`.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml`) and directory (`.git`, `__pycache__`, `venv`, `node_modules`, etc. are skipped).

### `contract.py` — Cross-Reference Engine

The contract module performs **static analysis across layers**:

- **HTML ↔ JS**: Checks that every `getElementById` / `#id` selector in JS files has a matching `id` attribute in the HTML templates.
- **JS ↔ Python**: Validates that every `fetch()` or `EventSource` URL in JS maps to a declared FastAPI route (including parameterized routes like `/items/{item_id}`).
- **Python syntax**: Flags files with syntax errors detected during AST parsing.

It outputs a structured report with `defined_html_ids`, `defined_api_routes`, and a list of `warnings` (e.g., `MISSING_HTML_ID`, `MISSING_API_ROUTE`, `PYTHON_SYNTAX_ERROR`).

### `render_markdown()` — Compact Output Renderer

Converts the full parsed AST + contract data into a human-readable Markdown document with sections for Python modules (routes, classes, methods), HTML structure, CSS rules, JS references, and contract warnings. This is the token-efficient payload consumed by downstream LLM stages.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) provisions `/opt/raphael-mapper`, creates the `venv`, installs dependencies, copies source, and enables `raphael-mapper.service`.
2. **Systemd** manages the process lifecycle — auto-restart on failure, starts at boot.
3. The service binds to **port 8003** on `orin-nano`.

### Data Flow

```
Caller (Raphael agent)
  │  POST /map  (tarball of repo)
  ▼
raphael-mapper :8003
  │  1. SHA-256 digest → LRU cache check
  │  2. Extract tar → parse .py/.html/.css/.js/.yml
  │  3. build_contract_report() → cross-ref warnings
  │  4. render_markdown() → compact map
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
| `raphael-router` | `8085` | Request routing/orchestration |
| `raphael-tts` | `8880` | Text-to-speech |

The mapper is called by the orchestration layer (via `raphael-router`) during code-editing tasks. It is stateless beyond its in-memory cache — restarting the service clears all cached maps with no data loss.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 09:17 PM EST.*
