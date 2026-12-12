# Raphael Mapper — AST Repo & Web Contract Mapper

## Overview

`raphael-mapper` is a **stateless FastAPI microservice** that serves as the mapping layer in Raphael's **Scout & Surgeon** code-editing pipeline. It accepts a tarball of a source repository, parses all relevant files into an Abstract Syntax Tree (AST) map, Web Contract Map, and Config Key Map, then returns structured JSON plus LLM-ready Markdown. This lets Raphael's AI pipeline inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files.

---

## What Is Installed & Where

| Attribute | Value |
|---|---|
| **Target Host** | `orin-nano` (`192.168.1.116`) |
| **Port** | `8003` |
| **Install Dir** | `/opt/raphael-mapper` (isolated Python `venv`) |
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

- Function and class definitions with signatures
- Import statements
- Decorators and docstrings

This produces a compact structural summary of every `.py` file without needing a full language server.

### 3. Web Parsers (`parsers/web_parser.py`)

Three sub-parsers handle front-end files:

- **`parse_html`** — Extracts element IDs, classes, and structural hierarchy from `.html`/`.htm` files
- **`parse_css`** — Pulls selectors, properties, and media queries from `.css` files
- **`parse_js`** — Identifies function declarations, exports, and event bindings in `.js` files

### 4. Config Parser (`parsers/config_parser.py`)

Handles `.json`, `.yml`, and `.yaml` files to build a **Config Key Map** — a flat listing of all configuration keys and their nesting paths. This lets the AI pipeline understand project configuration without reading full config files.

### 5. Contract Builder (`contract.py`)

Assembles the **Web Contract Map** by cross-referencing parsed HTML, CSS, and JS. It identifies:

- API endpoints referenced in front-end code
- CSS class usage vs. definition
- Potential broken references between layers

It also renders the final **LLM-ready Markdown** via `render_markdown()` and `render_config_section()`.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) provisions the service on `orin-nano`
2. Creates the `raphael` system user (nologin, unprivileged)
3. Sets up `/opt/raphael-mapper` with an isolated Python `venv`
4. Installs FastAPI and dependencies
5. Registers and enables `raphael-mapper.service` via systemd

### Request Lifecycle

```
Tarball Upload → SHA-256 Hash → Cache Check
                                    ↓ (miss)
                            Tar Extraction
                                    ↓
                        File Extension Routing
                         ↓         ↓         ↓
                    .py files  .html/.css/.js  .json/.yml
                         ↓         ↓         ↓
                    py_parser  web_parser  config_parser
                         ↓         ↓         ↓
                    Contract Builder → Markdown Renderer
                                    ↓
                            JSON Response
```

### Internal Caching

The service maintains an **LRU cache** (OrderedDict, max 16 entries) keyed by SHA-256 of the uploaded tarball. On cache hit, it returns the stored response immediately with `"cache_hit": true` — avoiding re-parsing identical repositories.

### Directory Filtering

The mapper skips common noise directories:

- `.git`, `__pycache__`, `venv`, `.venv`, `node_modules`, `.pytest_cache`, `.mypy_cache`
- Any path component starting with `.`

### Data Flow in the Broader Pipeline

1. **Scout phase**: Raphael's orchestrator packages a repo as a tarball
2. **Mapper call**: Tarball is POSTed to `orin-nano:8003/map`
3. **Response**: Structured JSON + Markdown returned to the orchestrator
4. **Surgeon phase**: The AI uses the compact map to plan and execute targeted code edits

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure — a tree representation of code structure that lets the AI understand code without reading every line |
| **API** | Application Programming Interface | The `/map` and `/health` endpoints that expose mapper functionality |
| **LRU** | Least Recently Used | The cache eviction strategy — oldest unused entries are dropped when the 16-entry limit is hit |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used to fingerprint tarballs for cache deduplication |
| **JSON** | JavaScript Object Notation | The structured response format returned to the AI pipeline |
| **YAML** | YAML Ain't Markup Language | Config file format parsed by the config parser |
| **venv** | Virtual Environment | Isolated Python environment preventing dependency conflicts with other services |
| **IaC** | Infrastructure as Code | The Ansible playbook approach — mapper deployment is declarative and reproducible |
| **LRU Cache** | Least Recently Used Cache | In-memory store that avoids re-parsing identical repos, saving compute on resource-constrained hardware |
| **Tarball** | Tape Archive | The compressed repository format uploaded to the mapper for parsing |
| **Systemd** | System Daemon | The init system managing `raphael-mapper.service` lifecycle (start, restart, enable) |
| **FastAPI** | FastAPI Web Framework | Modern Python web framework providing async request handling and automatic docs |
| **LLM** | Large Language Model | The downstream consumer of mapper output — receives compact Markdown instead of raw source files |
| **Token** | LLM Token | Unit of text the AI processes; mapper reduces token usage from ~50k+ (full repo) to ~1.5k–3k |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:07 AM EST.*
