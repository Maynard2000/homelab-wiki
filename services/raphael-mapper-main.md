# Raphael Mapper — AST Repo & Web Contract Mapper

## Overview

`raphael-mapper` is a stateless FastAPI microservice that serves as the **mapping layer** in Raphael's code-editing pipeline. It accepts a tarball of a source repository, parses all relevant files into an Abstract Syntax Tree (AST) map, Web Contract Map, and Config Key Map, then returns a structured JSON response plus LLM-ready Markdown. This lets Raphael's AI pipeline inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files.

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
| **HTML** | Element tags, IDs, classes, `src`/`href` references |
| **CSS** | Selectors, property declarations, media queries |
| **JavaScript** | Function declarations, `fetch`/`axios` calls, DOM queries |

### 4. Config Parser (`parsers/config_parser.py`)

Parses `.json`, `.yml`, and `.yaml` files to extract key-value configuration pairs. This feeds the **Config Key Map** so the AI pipeline knows what settings exist without reading full config files.

### 5. Contract Builder (`contract.py`)

Three key functions:

- **`build_contract_report(parsed)`** — Cross-references all parsed data to produce a structured contract report (API routes, component relationships, config keys).
- **`render_markdown(parsed, contract)`** — Generates LLM-ready Markdown summarizing the entire repo in a compact format.
- **`render_config_section(parsed)`** — Appends a config summary section to the Markdown output.

---

## How It Is Wired Together

### Request Flow

1. **Tarball upload** → `POST /map` receives a `.tar.gz` or `.tar` archive via multipart form.
2. **SHA-256 dedup** → The raw bytes are hashed. If the digest matches a cached entry, the cached response is returned immediately with `cache_hit: true`.
3. **Tar extraction** → The archive is opened in-memory (`io.BytesIO`). Each member file is checked against skip rules (`.git`, `__pycache__`, `venv`, `node_modules`, dotfiles).
4. **Extension filter** → Only `.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml` files are processed.
5. **Dispatch to parsers** → Each file is routed to the appropriate parser based on extension. Results accumulate in a `parsed` dict keyed by language.
6. **Contract + Markdown** → `build_contract_report()` and `render_markdown()` produce the final structured output.
7. **Cache store** → The response is stored in an `OrderedDict` LRU cache (max 16 entries). Oldest entries are evicted on overflow.

### Response Shape

```json
{
  "sha256": "<hash>",
  "cache_hit": false,
  "files_parsed": 42,
  "contract": { ... },
  "parsed": { "python": [...], "html": [...], ... },
  "markdown": "..."
}
```

### Deployment Details

- **Ansible playbook** (`deploy_mapper.yml`) provisions the `/opt/raphael-mapper` directory, creates the isolated `venv`, installs dependencies, and deploys the systemd unit.
- **Systemd unit** (`raphael-mapper.service`) runs the FastAPI app via `uvicorn` on port `8003`, bound to `0.0.0.0`.
- **System user** `raphael` is unprivileged with `nologin` shell — the service runs in a locked-down context.
- **No external database** — all state is in-process memory (the LRU cache). Restarting the service clears the cache.

### Key Design Decisions

- **Stateless by design** — The cache is a performance optimization, not a source of truth. Any node can serve any request.
- **In-memory tar handling** — Archives are never written to disk; everything flows through `io.BytesIO`, reducing I/O and cleanup complexity.
- **Token-efficient output** — The Markdown rendering is specifically tuned so the AI pipeline can consume it within a 1.5k–3k token budget, avoiding the need to read entire source files.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:02 PM EST.*
