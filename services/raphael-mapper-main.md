# Raphael Mapper — AST Repo & Web Contract Mapper

## Overview

`raphael-mapper` is a stateless FastAPI microservice that serves as the **mapping layer** in Raphael's Scout & Surgeon code-editing pipeline. It parses source repositories on the fly into an Abstract Syntax Tree (AST) map, Web Contract Map, and Config Key Map, enabling Raphael's AI pipeline to inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files.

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
| **Framework** | FastAPI (v1.0.0) |

---

## Service Components & Their Roles

### 1. FastAPI Application (`main.py`)

The entrypoint. Exposes two endpoints:

- **`GET /health`** — Returns service status and current cache size. Used for quick verification:
  ```bash
  curl -s "http://192.168.1.116:8003/health"
  ```
- **`POST /map`** — Accepts a tarball upload of a repository, parses all relevant files, and returns a structured response containing the AST map, contract report, and LLM-ready Markdown.

### 2. Python Parser (`parsers/py_parser.py`)

Uses Python's stdlib `ast` module to extract:
- Classes, inheritance bases
- Sync/async function signatures with exact `start_line`–`end_line` spans
- FastAPI `@app`/`@router` HTTP route decorators
- Flags `PYTHON_SYNTAX_ERROR` if any file fails AST compilation

### 3. Web Parser (`parsers/web_parser.py`)

Handles three web technologies:

| Language | Library | What It Extracts |
|---|---|---|
| **HTML** | BeautifulSoup | `id`, `class`, `data-*` attributes, `<script src>`, `<link href>` references |
| **CSS** | `tinycss2` | `--custom-properties` (`:root` variables), `.class`, `#id` selectors |
| **JavaScript** | `tree-sitter-javascript` | Function declarations/arrow functions, `getElementById`, `querySelector(All)`, `fetch()`, `EventSource` endpoints |

### 4. Config Parser (`parsers/config_parser.py`)

Indexes top-level keys from `.json`, `.yml`, and `.yaml` files, producing a Config Key Map for cross-file reference checking.

### 5. Contract Builder (`contract.py`)

Cross-references all parsed data to produce:
- **Defined HTML IDs** vs. **JavaScript references** (detects broken DOM bindings)
- **Defined API routes** and contract warnings
- **`render_markdown()`** — High-density symbol and line-range map formatted for LLM context injection
- **`render_config_section()`** — Appends config key summaries to the Markdown output

---

## How It Is Deployed & Wired Together

### Deployment Flow

The service is deployed via the Ansible playbook `~/homelab-iac/deploy_mapper.yml`, which:

1. Creates the `raphael` system user (unprivileged, `nologin` shell)
2. Sets up `/opt/raphael-mapper` with an isolated Python `venv`
3. Installs the application code and dependencies
4. Registers and enables `raphael-mapper.service` as a systemd unit on port `8003`

### Request Lifecycle (Data Flow)

The mapper sits in **Stage 1** of the 3-tier Scout & Surgeon pipeline:

```
┌─────────────────────────────────────────────────────────────────┐
│  Stage 1 — Map (orin-nano :8003)                                │
│                                                                 │
│  mapper_client.build_repo_tarball()                             │
│    → packages working dir (excludes .git, venv, __pycache__)    │
│    → streams tarball to POST /map                               │
│    → returns compact Markdown AST/Contract map + line spans     │
└─────────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────┐
│  Stage 2 — Scout (z170n :8080 — Qwen2.5-Coder-14B)             │
│    → receives compact map + user task                           │
│    → identifies omissions and generates surgical edits          │
└─────────────────────────────────────────────────────────────────┘
```

### Internal Processing (`POST /map`)

When a tarball arrives at `/map`:

1. **Deduplication** — The raw bytes are SHA-256 hashed. If the digest exists in `_CACHE` (an `OrderedDict` capped at 16 entries), the cached response is returned immediately with `cache_hit: true`.
2. **Tarball Extraction** — The archive is opened in memory (`io.BytesIO`). Files are iterated; directories matching `IGNORE_DIRS` (`.git`, `__pycache__`, `venv`, `.venv`, `node_modules`, `.pytest_cache`, `.mypy_cache`) or dot-prefixed paths are skipped.
3. **Extension Routing** — Only `.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml` files are processed. Each is dispatched to the appropriate parser.
4. **Contract Assembly** — `build_contract_report(parsed)` cross-references all parsed results.
5. **Markdown Rendering** — `render_markdown()` + `render_config_section()` produce the LLM-ready output.
6. **Response** — Returns `{sha256, cache_hit, files_parsed, contract, parsed, markdown}`. The response is stored in `_CACHE`; oldest entries are evicted when the cache exceeds 16 items.

### Key Ports & Network

| Service | Host | Port | Role |
|---|---|---|---|
| `raphael-mapper` | `orin-nano` (192.168.1.116) | `8003` | AST/Contract mapping |
| `Qwen2.5-Coder-14B` | `z170n` (192.168.1.103) | `8080` | Scout LLM inference |

The mapper is called by `mapper_client.py` (in `~/lab-runner`) which packages the live working directory and streams it over HTTP. The mapper itself is stateless — it holds no persistent database and relies entirely on the in-memory LRU cache for repeated identical requests.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:33 PM EST.*
