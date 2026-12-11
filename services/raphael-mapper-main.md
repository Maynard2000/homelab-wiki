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
- Decorators
- Module-level constants

This produces a compact structural summary of every `.py` file without needing to read full source.

### 3. Web Parsers (`parsers/web_parser.py`)

Three sub-parsers for front-end files:

- **`parse_html`** — Extracts element structure, IDs, classes, and data attributes from `.html`/`.htm` files
- **`parse_css`** — Extracts selectors, properties, and media queries from `.css` files
- **`parse_js`** — Extracts function declarations, exports, and event bindings from `.js` files

### 4. Config Parser (`parsers/config_parser.py`)

Parses `.json`, `.yml`, and `.yaml` files to build a **Config Key Map** — a flat inventory of all configuration keys and their values across the project.

### 5. Contract Builder (`contract.py`)

Assembles the parsed data into:

- **`build_contract_report`** — Cross-references parsers to detect broken links (e.g., HTML referencing a CSS class that doesn't exist, JS calling an undefined function)
- **`render_markdown`** — Produces LLM-ready Markdown summarizing the entire repo structure
- **`render_config_section`** — Appends a config key summary section

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) SSHes into `orin-nano`
2. Creates `/opt/raphael-mapper` with an isolated Python `venv`
3. Copies source files (`main.py`, `parsers/`, `contract.py`) into the install directory
4. Installs dependencies (FastAPI, uvicorn) into the venv
5. Writes and enables `raphael-mapper.service` as a systemd unit running under the `raphael` user
6. Service binds to port `8003`

### Data Flow (Request Lifecycle)

1. **Caller** (Raphael's Scout pipeline) sends a `POST /map` with a `.tar.gz` archive of the target repo
2. **`main.py`** computes a SHA-256 digest of the raw bytes
3. **Cache check** — if the digest exists in the in-memory LRU cache (max 16 entries), returns the cached result immediately with `cache_hit: true`
4. **On cache miss** — extracts the tarball, iterates members, skips ignored directories (`.git`, `node_modules`, `venv`, etc.), and dispatches each file to the appropriate parser by extension
5. **Contract builder** cross-references all parsed output to detect inconsistencies
6. **Response** returns JSON with: `sha256`, `files_parsed`, `contract`, `parsed` (all parser output), and `markdown` (LLM-ready summary)

### Key Design Decisions

- **Stateless** — no database; the LRU cache is in-process memory only, lost on restart
- **Tarball-based** — avoids needing git access or filesystem mounts on the target host
- **Extension-filtered** — only processes `.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml`
- **Token-efficient** — the Markdown output is designed to fit within ~1.5k–3k tokens for LLM consumption

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure — a tree representation of source code structure that lets the mapper summarize code without reading every line |
| **API** | Application Programming Interface | The HTTP interface (`/health`, `/map`) through which other services call the mapper |
| **LRU** | Least Recently Used | Cache eviction policy — when the 16-entry cache is full, the oldest unused entry is dropped |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used to fingerprint tarball content for cache lookups — identical repos produce identical digests |
| **JSON** | JavaScript Object Notation | The response format — structured, machine-readable output consumed by the AI pipeline |
| **LLM** | Large Language Model | The downstream consumer — the Markdown output is formatted specifically for LLM token windows |
| **venv** | Virtual Environment | Python's isolated package environment — keeps mapper dependencies separate from system Python |
| **YAML** | YAML Ain't Markup Language | Config file format parsed by the config parser; also used in Ansible playbooks |
| **IaC** | Infrastructure as Code | The Ansible playbook approach — mapper deployment is declarative and reproducible |
| **TTL** | Time To Live | Not explicitly used here, but relevant to cache design — this service uses LRU eviction instead of TTL-based expiry |

**Why this matters in the homelab:** The mapper is the "eyes" of the Scout & Surgeon pipeline. Without it, the AI would need to read entire files (expensive in tokens and latency). By pre-parsing into compact AST maps and contract reports, it reduces context window usage by ~10x while preserving structural understanding — making multi-file code edits feasible on resource-constrained hardware like the Orin Nano.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:07 PM EST.*
