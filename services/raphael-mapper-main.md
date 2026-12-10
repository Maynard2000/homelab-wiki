# Raphael Mapper — AST Repo & Web Contract Mapper

## Overview

`raphael-mapper` is a **stateless FastAPI microservice** that acts as the mapping layer in Raphael's code-editing pipeline. It accepts a tarball of a source repository, parses all relevant files into an Abstract Syntax Tree (AST) map, Web Contract Map, and Config Key Map, then returns structured JSON plus LLM-ready Markdown. This lets Raphael's AI pipeline inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files.

---

## What Is Installed & Where

| Attribute | Value |
|---|---|
| **Target Host** | `orin-nano` (`192.168.1.116`) |
| **Port** | `8003` |
| **Install Directory** | `/opt/raphael-mapper` (isolated Python `venv`) |
| **System User** | `raphael` (unprivileged, `nologin`) |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |
| **Framework** | FastAPI v1.0.0 |

---

## Service Components & Their Roles

### 1. FastAPI Application (`main.py`)

The entrypoint. Exposes two endpoints:

- **`GET /health`** — Returns service status and current cache size. Quick liveness check:
  ```bash
  curl -s "http://192.168.1.116:8003/health"
  ```
- **`POST /map`** — Accepts a tarball upload of a repository, parses all relevant files, and returns a structured response containing the AST map, contract report, and LLM-ready Markdown.

### 2. Python Parser (`parsers/py_parser.py`)

Uses Python's stdlib `ast` module to extract:

- Classes and inheritance bases
- Sync/async function signatures with exact `start_line`–`end_line` spans
- FastAPI `@app`/`@router` HTTP route decorators
- Flags `PYTHON_SYNTAX_ERROR` if any file fails AST compilation

### 3. Web Parser (`parsers/web_parser.py`)

Handles three web technologies:

| Language | What It Extracts |
|---|---|
| **HTML** | Element tags, IDs, classes, `src`/`href` attributes |
| **CSS** | Selectors, property declarations, media queries |
| **JavaScript** | Function declarations, `fetch`/`XMLHttpRequest` calls, imports |

### 4. Config Parser (`parsers/config_parser.py`)

Parses `.json`, `.yml`, and `.yaml` files to build a **Config Key Map** — a flat inventory of all configuration keys and their values across the repo.

### 5. Contract Builder (`contract.py`)

Cross-references parsed data to produce a **Contract Report**:

- Verifies that HTML `id`/`class` references have matching CSS selectors
- Checks that JS `fetch` URLs align with declared FastAPI routes
- Flags broken or orphaned references

Also provides:
- `render_markdown()` — Generates LLM-ready Markdown summarizing the full AST + contract
- `render_config_section()` — Appends a config key summary section

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) runs on the control node targeting `orin-nano`.
2. It ensures the `raphael` system user exists (unprivileged, `nologin` shell).
3. Creates `/opt/raphael-mapper` and sets up an isolated Python `venv`.
4. Copies application source into the install directory.
5. Installs a **systemd unit** (`raphael-mapper.service`) that binds to port `8003` and runs under the `raphael` user.
6. Enables and starts the service.

### Request Data Flow

```
Client (tarball) ──POST /map──▶ FastAPI (port 8003)
                                    │
                                    ▼
                              SHA-256 digest check
                                    │
                          ┌─── cache hit? ───┐
                          │ Yes              │ No
                          ▼                  ▼
                    Return cached      Extract tar members
                    JSON response      Filter by extension
                          │            (.py .html .css .js .json .yml .yaml)
                          │                  │
                          │                  ▼
                          │         Dispatch to parsers
                          │         (py, web, config)
                          │                  │
                          │                  ▼
                          │         build_contract_report()
                          │         render_markdown()
                          │                  │
                          │                  ▼
                          │         Store in LRU cache (max 16)
                          │                  │
                          └──────────────────┘
                                    │
                                    ▼
                            JSON response returned
```

### Caching

The service maintains an **in-memory LRU cache** (max 16 entries) keyed by SHA-256 of the uploaded tarball bytes. Identical repos return instantly with `"cache_hit": true`.

### Ignored Paths

Directories like `.git`, `__pycache__`, `venv`, `node_modules`, and any dot-prefixed directories are skipped during tarball extraction to avoid noise.

---

## Quick Reference

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Liveness + cache stats |
| `/map` | POST | Full repo parse & contract |

**Base URL:** `http://192.168.1.116:8003`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:33 PM EST.*
