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
- Decorators and type annotations

This produces a compact structural summary of every `.py` file without needing a full language server.

### 3. Web Parsers (`parsers/web_parser.py`)

Three sub-parsers for front-end files:

- **`parse_html`** — Extracts element IDs, classes, forms, and link targets from `.html`/`.htm` files
- **`parse_css`** — Extracts selectors and property declarations from `.css` files
- **`parse_js`** — Extracts function declarations, exports, and event bindings from `.js` files

### 4. Config Parser (`parsers/config_parser.py`)

Handles `.json`, `.yml`, and `.yaml` files to build a **Config Key Map** — a flat listing of all configuration keys and their nesting paths. This lets the AI pipeline understand project configuration without reading full config files.

### 5. Contract Builder (`contract.py`)

Assembles a **Contract Report** from all parsed data:

- `build_contract_report(parsed)` — Cross-references HTML element IDs against JS event bindings, CSS selectors against HTML classes, and Python imports against file structure to detect broken or dangling references
- `render_markdown(parsed, contract)` — Produces LLM-ready Markdown summarizing the entire repo
- `render_config_section(parsed)` — Appends a formatted config key listing

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) creates the `/opt/raphael-mapper` directory
2. Sets up an isolated Python `venv` and installs FastAPI + dependencies
3. Copies source files (`main.py`, `contract.py`, `parsers/`)
4. Registers and enables `raphael-mapper.service` under the `raphael` system user
5. Service binds to port `8003` on `orin-nano`

### Request Lifecycle

```
Tarball Upload → SHA-256 Hash → Cache Check
    ↓ (miss)
Tar Extract → File Filter → Per-Extension Parse
    ↓
Contract Report → Markdown Render → JSON Response
    ↓
Store in LRU Cache (max 16 entries)
```

### Internal Caching

The service maintains an in-memory **LRU cache** (`OrderedDict`) of up to 16 parsed results keyed by SHA-256 digest of the uploaded tarball. On a cache hit, it returns the stored response immediately with `"cache_hit": true`, skipping all parsing work. This is critical for repeated inspections of the same repo during iterative code-editing sessions.

### File Filtering

Directories are skipped via `IGNORE_DIRS`: `.git`, `__pycache__`, `venv`, `.venv`, `node_modules`, `.pytest_cache`, `.mypy_cache`. Only files with extensions `.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml` are processed.

### Data Flow in the Pipeline

```
Scout (raphael-router) → tarball → raphael-mapper:8003/map
                                          ↓
                              Structured JSON + Markdown
                                          ↓
                              Surgeon (LLM code-edit)
```

The mapper is purely a **read-only analysis layer** — it never modifies files. It provides the structural context that allows the Surgeon phase to make targeted edits with minimal token overhead.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure — a tree representation of source code structure that lets the AI understand code without reading every line |
| **API** | Application Programming Interface | The HTTP interface (`/health`, `/map`) through which other services communicate with the mapper |
| **LRU** | Least Recently Used | Cache eviction policy — oldest unused entries are dropped when the 16-entry limit is exceeded |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used to fingerprint tarballs for cache lookups — identical repos produce identical hashes |
| **JSON** | JavaScript Object Notation | The structured response format returned to the AI pipeline |
| **YAML** | YAML Ain't Markup Language | Config file format parsed by the config parser to build the Config Key Map |
| **venv** | Virtual Environment | Isolated Python environment preventing dependency conflicts with other services on `orin-nano` |
| **IaC** | Infrastructure as Code | The Ansible playbook approach — mapper deployment is declarative and reproducible |
| **LLM** | Large Language Model | The downstream consumer — mapper output is optimized for LLM token efficiency |
| **Tar** | Tape Archive | The upload format — repos are bundled as tarballs for single-request submission |
| **stdlib** | Standard Library | Python's built-in `ast` module requires no external dependencies for Python parsing |
| **HTTP** | HyperText Transfer Protocol | The transport protocol for all mapper endpoints |
| **UI** | User Interface | The Web Contract Map bridges UI elements (HTML/CSS/JS) so the AI can trace user-facing behavior |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:53 PM EST.*
