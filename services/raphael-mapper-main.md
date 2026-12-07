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
- **Defined CSS selectors** vs. **HTML usage** (detects dead styles)
- **Defined API routes** vs. **JavaScript `fetch()` calls** (detects missing endpoints)
- Contract warnings for any mismatches

Also provides `render_markdown()` and `render_config_section()` to produce a high-density symbol and line-range map formatted for LLM context injection.

---

## How It Is Deployed & Wired Together

### Deployment Flow

The service is deployed via the Ansible playbook `~/homelab-iac/deploy_mapper.yml`, which:

1. Creates the isolated install directory at `/opt/raphael-mapper`
2. Sets up a dedicated Python `venv` with all dependencies (FastAPI, BeautifulSoup, `tinycss2`, `tree-sitter-javascript`)
3. Registers the systemd unit `raphael-mapper.service` running under the unprivileged `raphael` user (`nologin` shell)
4. Binds the service to port `8003` on `orin-nano`

### Request Lifecycle (Data Flow)

```
┌─────────────────────────────────────────────────────────────────┐
│  Stage 1 — Map (orin-nano :8003)                                │
│                                                                 │
│  mapper_client.build_repo_tarball()                            │
│    → packages working dir (excludes .git, venv, __pycache__)   │
│    → streams tarball to POST /map                              │
│                                                                 │
│  main.py receives tarball:                                     │
│    1. SHA-256 digest computed → cache lookup (LRD, max 16)     │
│    2. Tar extracted in-memory (io.BytesIO, no disk writes)     │
│    3. Files dispatched by extension to parsers:                │
│       .py → parse_python()                                     │
│       .html/.htm → parse_html()                                │
│       .css → parse_css()                                       │
│       .js → parse_js()                                         │
│       .json/.yml/.yaml → parse_config()                        │
│    4. build_contract_report() cross-references all parsers     │
│    5. render_markdown() + render_config_section() → LLM output │
│    6. Response cached by digest (OrderedDict, LRU eviction)    │
│                                                                 │
│  Returns: {sha256, cache_hit, files_parsed, contract,          │
│            parsed, markdown}                                    │
└─────────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────┐
│  Stage 2 — Scout (z170n :8080, Qwen2.5-Coder-14B)             │
│  Receives compact Markdown map + user task, identifies edits    │
└─────────────────────────────────────────────────────────────────┘
```

### Key Design Decisions

| Decision | Rationale |
|---|---|
| **Stateless, in-memory tarball processing** | No disk I/O; safe for ephemeral containers; no leftover artifacts |
| **LRU cache (max 16 entries, SHA-256 keyed)** | Avoids re-parsing identical repos during iterative editing sessions |
| **Extension-based dispatch** | Simple routing; skips irrelevant files (`.md`, `.txt`, binaries) |
| **`IGNORE_DIRS` filter** | Skips `.git`, `__pycache__`, `venv`, `node_modules`, dotfiles — keeps parse scope tight |
| **Unprivileged `raphael` user** | Limits blast radius; service has no shell access |

### Port & Network Summary

| Service | Host | Port | Role |
|---|---|---|---|
| `raphael-mapper` | `orin-nano` (192.168.1.116) | `8003` | AST/Contract mapping |
| `Qwen2.5-Coder-14B` | `z170n` (192.168.1.103) | `8080` | Scout (code analysis) |

The mapper is the **first stage** of the 3-tier Scout & Surgeon pipeline. It produces the compact token-efficient representation that downstream LLM stages consume, eliminating the need to feed entire source files into context windows.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:11 PM EST.*
