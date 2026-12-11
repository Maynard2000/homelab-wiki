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

This produces a compact structural summary without needing to read full source files.

### 3. Web Parsers (`parsers/web_parser.py`)

Three sub-parsers for front-end files:

- **`parse_html`** — Extracts element structure, IDs, classes, and data attributes from `.html`/`.htm` files
- **`parse_css`** — Extracts selectors, properties, and media queries from `.css` files
- **`parse_js`** — Extracts function declarations, exports, and API calls from `.js` files

### 4. Config Parser (`parsers/config_parser.py`)

Parses `.json`, `.yml`, and `.yaml` files to build a **Config Key Map** — a flat listing of all configuration keys and their nesting paths. This helps the AI understand project configuration without reading full config files.

### 5. Contract Builder (`contract.py`)

Assembles a **contract report** from all parsed data:

- `build_contract_report(parsed)` — Cross-references parsed data to identify API endpoints, component boundaries, and configuration dependencies
- `render_markdown(parsed, contract)` — Produces LLM-ready Markdown summarizing the entire repo
- `render_config_section(parsed)` — Appends a dedicated config key section

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) provisions the service on `orin-nano`
2. Creates the `raphael` system user (unprivileged, `nologin`)
3. Sets up an isolated Python `venv` at `/opt/raphael-mapper`
4. Installs FastAPI and dependencies
5. Registers and enables `raphael-mapper.service` via systemd

### Data Flow

```
Client (Raphael AI pipeline)
  │
  ├─ POST /map (tarball upload)
  │       │
  │       ▼
  │   main.py receives tarball
  │       │
  │       ├─ SHA-256 digest check → cache hit? return cached
  │       │
  │       ├─ Extract tar → iterate files
  │       │       │
  │       │       ├─ .py  → py_parser.py  → AST map
  │       │       ├─ .html → web_parser.py → HTML structure
  │       │       ├─ .css  → web_parser.py → CSS selectors
  │       │       ├─ .js   → web_parser.py → JS functions
  │       │       └─ .json/.yml → config_parser.py → key map
  │       │
  │       ├─ contract.py → build_contract_report()
  │       ├─ contract.py → render_markdown()
  │       │
  │       └─ Return JSON response
  │
  └─ GET /health → liveness probe
```

### Internal Caching

The service maintains an **LRU cache** (OrderedDict, max 16 entries) keyed by SHA-256 digest of the uploaded tarball. Repeated submissions of the same archive return instantly with `cache_hit: true`.

### Ignored Directories

The parser automatically skips: `.git`, `__pycache__`, `venv`, `.venv`, `node_modules`, `.pytest_cache`, `.mypy_cache`, and any dot-prefixed directories.

### Supported File Extensions

| Extension | Parser | Output |
|---|---|---|
| `.py` | `py_parser.py` | AST (functions, classes, imports) |
| `.html`, `.htm` | `web_parser.py` | Element structure, IDs, classes |
| `.css` | `web_parser.py` | Selectors, properties |
| `.js` | `web_parser.py` | Functions, exports, API calls |
| `.json`, `.yml`, `.yaml` | `config_parser.py` | Config key map |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure — a tree representation of source code structure. `raphael-mapper` parses files into ASTs so the AI can understand code without reading every line. |
| **API** | Application Programming Interface | The `/map` and `/health` endpoints are the API surface other services call. |
| **LRU** | Least Recently Used | The cache eviction policy — when the 16-entry cache is full, the oldest unused entry is dropped. |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used to fingerprint tarballs for cache lookups. Same repo = same hash = instant cache hit. |
| **JSON** | JavaScript Object Notation | The response format — structured, machine-readable output the AI pipeline consumes. |
| **YAML** | YAML Ain't Markup Language | One of the config file formats parsed; also used in Ansible playbooks and `profile_infra.yaml`. |
| **venv** | Virtual Environment | Python's isolated package environment. Keeps `raphael-mapper` dependencies separate from system Python. |
| **LRU Cache** | Least Recently Used Cache | In-memory cache that speeds up repeated requests for the same repository tarball. |
| **TTL** | Time To Live | Not explicitly used here (cache is LRU-based, not TTL-based), but relevant concept — how long cached data remains valid. |
| **IaC** | Infrastructure as Code | The Ansible

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:18 AM EST.*
