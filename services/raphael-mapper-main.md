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

This produces a compact structural summary of each `.py` file without needing to read the full source.

### 3. Web Parsers (`parsers/web_parser.py`)

Three sub-parsers for front-end files:

- **`parse_html`** — Extracts element IDs, classes, and structural hierarchy from `.html`/`.htm` files
- **`parse_css`** — Extracts selectors and property groupings from `.css` files
- **`parse_js`** — Extracts function declarations and module exports from `.js` files

### 4. Config Parser (`parsers/config_parser.py`)

Parses `.json`, `.yml`, and `.yaml` files to build a **Config Key Map** — a flat listing of all configuration keys and their nesting paths.

### 5. Contract Builder (`contract.py`)

Aggregates all parsed data into a **contract report** that identifies:

- Cross-file dependencies (imports, references)
- API endpoint definitions
- Potential breaking changes between files

Also provides `render_markdown()` and `render_config_section()` to produce LLM-ready Markdown output.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) provisions the service on `orin-nano`
2. Creates the `raphael` system user (nologin, unprivileged)
3. Sets up `/opt/raphael-mapper` with an isolated Python virtual environment
4. Installs FastAPI and dependencies into the venv
5. Registers and enables `raphael-mapper.service` via systemd

### Request Flow

```
Client (tarball) → POST /map → SHA-256 digest check
  ├─ Cache hit → return cached response
  └─ Cache miss → extract tar → parse files by extension
       → build contract → render markdown → cache → return JSON
```

### Internal Caching

The service maintains an **LRU cache** (OrderedDict, max 16 entries) keyed by SHA-256 hash of the uploaded tarball. Identical repositories return instantly without re-parsing.

### File Filtering

Directories are skipped: `.git`, `__pycache__`, `venv`, `.venv`, `node_modules`, `.pytest_cache`, `.mypy_cache`, and any dot-prefixed directories. Only files with extensions `.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml` are processed.

### Integration with Scout & Surgeon

The mapper is called by Raphael's orchestration layer during code-editing tasks. The pipeline:

1. **Scout** — tars up the target repo, sends it to `/map`
2. Mapper returns structured AST + contract + Markdown
3. **Surgeon** — uses the compact representation to plan and execute edits with minimal token usage

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure — a tree representation of code structure that lets the AI understand code without reading every line |
| **API** | Application Programming Interface | The HTTP interface (`/map`, `/health`) through which other services call the mapper |
| **LRU** | Least Recently Used | The cache eviction strategy — oldest unused entries are dropped when the 16-entry limit is hit |
| **JSON** | JavaScript Object Notation | The response format returned to callers — structured, machine-readable |
| **LLM** | Large Language Model | The downstream consumer — the Markdown output is optimized for LLM token efficiency |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used as a cache key — identical tarballs produce the same hash, enabling instant cache hits |
| **venv** | Virtual Environment | Python's isolated package environment — keeps mapper dependencies separate from system Python |
| **YAML** | YAML Ain't Markup Language | Config file format parsed by the config parser; also used in Ansible playbooks |
| **IaC** | Infrastructure as Code | The Ansible playbook approach — the entire service deployment is declarative and reproducible |
| **LRU Cache** | Least Recently Used Cache | In-memory dictionary that avoids re-parsing identical repos, saving CPU on repeated requests |
| **Tarball** | Tape Archive | The upload format — a compressed bundle of the entire repo sent in one HTTP request |
| **Systemd** | System Daemon | The init system that manages `raphael-mapper.service` — handles start, restart, and logging |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:45 PM EST.*
