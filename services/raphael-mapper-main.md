# Raphael Mapper — AST Repo & Web Contract Mapper

## Overview

`raphael-mapper` is a stateless FastAPI microservice that serves as the **mapping layer** in Raphael's Scout & Surgeon code-editing pipeline. It parses source repositories on the fly into an Abstract Syntax Tree (AST), Web Contract Map, and Config Key Map, enabling Raphael's AI pipeline to inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files.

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
- **Defined API routes** vs. **frontend fetch calls** (detects missing endpoints)
- **Contract warnings** for mismatches

### 6. In-Memory LRU Cache

The service maintains an `OrderedDict` cache (max 16 entries) keyed by SHA-256 hash of the uploaded tarball. Identical repositories return instantly with `cache_hit: true`.

---

## How It's Wired Together — Data Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  Stage 1: Map (orin-nano:8003)                                  │
│                                                                 │
│  mapper_client.build_repo_tarball()                             │
│       │                                                         │
│       ▼                                                         │
│  POST /map  ──tarball──►  raphael-mapper                       │
│                              │                                  │
│                              ├─► py_parser.py    (.py files)    │
│                              ├─► web_parser.py   (.html/.css/.js)│
│                              ├─► config_parser.py (.json/.yml)  │
│                              │                                  │
│                              ▼                                  │
│                    contract.py (cross-ref)                      │
│                              │                                  │
│                              ▼                                  │
│                    render_markdown() → LLM-ready output         │
└─────────────────────────────────────────────────────────────────┘
         │
         ▼  compact Markdown map (~1.5k–3k tokens)
┌─────────────────────────────────────────────────────────────────┐
│  Stage 2: Scout (z170n:8080 — Qwen2.5-Coder-14B)              │
│  Receives map + task → identifies files to edit                 │
└─────────────────────────────────────────────────────────────────┘
```

### Request Lifecycle (`POST /map`)

1. **Upload** — Client streams a tar archive of the working directory (excluding `.git`, `venv`, `__pycache__`, `node_modules`, `*.log`).
2. **Cache Check** — SHA-256 digest computed; if cached, response returned immediately.
3. **Parse Loop** — Tarball extracted in memory (`io.BytesIO`); each file routed to the appropriate parser by extension (`.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml`).
4. **Contract Build** — `build_contract_report()` cross-references all parsed symbols.
5. **Render** — `render_markdown()` + `render_config_section()` produce high-density symbol/line-range maps formatted for LLM context injection.
6. **Response** — JSON containing `sha256`, `cache_hit`, `files_parsed`, `contract`, `parsed` (structured per-file metadata), and `markdown` (LLM-ready output).

### Deployment

The service is deployed via the Ansible playbook `~/homelab-iac/deploy_mapper.yml`, which:
- Creates the `raphael` system user (unprivileged, `nologin`)
- Sets up `/opt/raphael-mapper` with an isolated Python virtual environment
- Installs the systemd unit `raphael-mapper.service` to manage the process lifecycle
- Binds the service to port `8003` on `orin-nano`

---

## Key Design Decisions

- **Stateless & ephemeral** — No database; all state lives in the in-memory LRU cache (max 16 entries). Restarts clear everything.
- **Token-efficient** — The Markdown output is specifically formatted to fit within ~1.5k–3k tokens, making it practical for LLM context windows.
- **3-tier architecture** — Mapping runs on `orin-nano` (edge), inference on `z170n` (workstation), keeping GPU resources dedicated to model serving rather than parsing.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:02 PM EST.*
