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

The service is **enabled and running** on `orin-nano`, confirmed by `profile_infra.yaml` detection. It sits alongside other Raphael services on the same host:

- `raphael-stt` — port `8001`
- `raphael-rag` — port `8002`
- `raphael-mapper` — port `8003`
- `otterwiki` — port `8080`
- `raphael-router` — port `8085`
- `raphael-tts` — port `8880`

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
| **HTML** | Element tags, IDs, classes, `src`/`href` references |
| **CSS** | Selectors, property declarations, media queries |
| **JavaScript** | Function declarations, `fetch`/`axios` calls, DOM queries |

### 4. Config Parser (`parsers/config_parser.py`)

Parses `.json`, `.yml`, and `.yaml` files into a flat key-value map, enabling Raphael to understand configuration surfaces without reading full config files.

### 5. Contract Builder (`contract.py`)

Cross-references parsed data across languages to build a **contract report** — for example, verifying that a JavaScript `fetch("/api/users")` call matches a FastAPI `@app.get("/api/users")` route. Also renders the final **LLM-ready Markdown** and config sections.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) provisions the service on `orin-nano`:
   - Creates the `raphael` system user (unprivileged, `nologin`)
   - Creates `/opt/raphael-mapper` and sets up an isolated Python `venv`
   - Copies source files into the install directory
   - Installs dependencies (FastAPI, uvicorn)
   - Registers and enables `raphael-mapper.service` as a systemd unit

2. **Systemd** manages the process lifecycle — starts on boot, restarts on failure, runs as the `raphael` user on port `8003`.

### Request Data Flow

```
Tarball upload → POST /map
  → SHA-256 digest computed
  → Cache check (OrderedDict, max 16 entries)
  → If miss: extract tar, skip .git/venv/node_modules/dotfiles
  → Dispatch by extension:
      .py        → parse_python()
      .html/.htm → parse_html()
      .css       → parse_css()
      .js        → parse_js()
      .json/.yml/.yaml → parse_config()
  → build_contract_report() cross-references all parsed data
  → render_markdown() + render_config_section() produce LLM-ready output
  → Response cached, returned as JSON
```

### Key Design Decisions

- **Stateless with LRU cache**: An `OrderedDict` holds up to 16 recent parse results keyed by SHA-256 of the tarball bytes. Cache hits return instantly with `"cache_hit": true`.
- **Ignored directories**: `.git`, `__pycache__`, `venv`, `.venv`, `node_modules`, `.pytest_cache`, `.mypy_cache`, and any dot-prefixed directories are skipped during extraction.
- **Supported extensions only**: `.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml` — all other files are ignored.
- **Error resilience**: Invalid tar archives return HTTP 400; empty payloads are rejected; UTF-8 decode errors are replaced rather than fatal.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:14 AM EST.*
