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
- Import statements (dependency graph)
- Decorators and docstrings

This produces a compact structural summary of every `.py` file without executing any code.

### 3. Web Parsers (`parsers/web_parser.py`)

Three sub-parsers for front-end files:
- **`parse_html`** — Extracts element structure, IDs, classes, and data attributes from `.html`/`.htm` files
- **`parse_css`** — Pulls selectors, properties, and media queries from `.css` files
- **`parse_js`** — Identifies function declarations, exports, and event listeners in `.js` files

### 4. Config Parser (`parsers/config_parser.py`)

Handles `.json`, `.yml`, and `.yaml` files to build a **Config Key Map** — a flat listing of all configuration keys and their nesting paths. This lets the AI pipeline understand project configuration without reading full config files.

### 5. Contract Builder (`contract.py`)

The `build_contract_report()` function cross-references parsed data to detect:
- **Broken imports** — references to modules that don't exist in the repo
- **Missing web contracts** — HTML elements referencing CSS classes or JS functions that aren't defined
- **Config drift** — keys referenced in code but absent from config files

`render_markdown()` and `render_config_section()` produce LLM-ready Markdown output optimized for token efficiency.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) provisions the service on `orin-nano`
2. Creates the `raphael` system user (unprivileged, `nologin`)
3. Sets up an isolated Python `venv` at `/opt/raphael-mapper`
4. Installs FastAPI and dependencies
5. Registers and enables `raphael-mapper.service` via systemd
6. Service binds to port `8003`

### Request Lifecycle

```
Tarball Upload → SHA-256 Hash → Cache Check
    ├─ HIT  → Return cached response (cache_hit: true)
    └─ MISS → Parse tar → Route by extension → Build contract → Render markdown → Cache & return
```

### In-Memory Cache

The service maintains an `OrderedDict`-based LRU cache (max **16 entries**) keyed by SHA-256 of the uploaded tarball. Identical repos return instantly without re-parsing. Eviction uses `popitem(last=False)` to drop the oldest entry.

### Ignored Paths

The parser skips directories: `.git`, `__pycache__`, `venv`, `.venv`, `node_modules`, `.pytest_cache`, `.mypy_cache`, and any dot-prefixed directories. Only files with extensions `.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml` are processed.

### Data Flow in the Pipeline

```
Raphael AI Pipeline
  → POST tarball to raphael-mapper:8003/map
  ← Receives JSON: {sha256, files_parsed, contract, parsed, markdown}
  → Feeds compact markdown (~1.5k–3k tokens) to LLM for code editing
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | Tree representation of code structure; lets the mapper extract functions/classes/imports without executing code |
| **API** | Application Programming Interface | The HTTP interface (`/health`, `/map`) through which the pipeline communicates with the service |
| **LRU** | Least Recently Used | Cache eviction strategy — oldest entries are dropped when the 16-entry limit is exceeded |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used to fingerprint tarballs for cache lookups; identical repos produce identical hashes |
| **JSON** | JavaScript Object Notation | The structured response format returned to the AI pipeline |
| **LLM** | Large Language Model | The downstream consumer of the mapper's compact Markdown output |
| **venv** | Virtual Environment | Isolated Python environment preventing dependency conflicts with other services on `orin-nano` |
| **YAML** | YAML Ain't Markup Language | Config file format parsed by the config parser for key mapping |
| **CSS** | Cascading Style Sheets | Front-end styling files parsed to map selectors and detect missing style definitions |
| **HTML** | HyperText Markup Language | Web page structure parsed to extract elements, IDs, and classes for contract checking |
| **JS** | JavaScript | Client-side scripting files parsed for function declarations and exports |
| **HTTP** | HyperText Transfer Protocol | The transport protocol for all mapper endpoints |
| **IaC** | Infrastructure as Code | The Ansible playbook approach used to deploy and configure the service reproducibly |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:49 AM EST.*
