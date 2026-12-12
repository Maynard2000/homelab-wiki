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

Uses Python's stdlib `ast` module to walk every `.py` file in the tarball. Extracts classes, functions, imports, and decorators — producing a compact structural summary without needing a full language server.

### 3. Web Parsers (`parsers/web_parser.py`)

Three sub-parsers for front-end files:

- **`parse_html`** — Processes `.html` / `.htm` files
- **`parse_css`** — Processes `.css` files
- **`parse_js`** — Processes `.js` files

### 4. Config Parser (`parsers/config_parser.py`)

Handles `.json`, `.yml`, and `.yaml` files, extracting key-value configuration structures.

### 5. Contract Builder (`contract.py`)

- **`build_contract_report`** — Cross-references parsed data to produce a contract report (e.g., API route definitions, config key usage).
- **`render_markdown`** — Converts parsed structures into LLM-ready Markdown.
- **`render_config_section`** — Appends a dedicated config summary section.

---

## How It Works Under the Hood

### Request Flow

1. **Tarball Upload** — The caller (Raphael's Scout pipeline) sends a `.tar` archive via `POST /map`.
2. **SHA-256 Dedup** — The raw bytes are hashed. If the digest exists in the in-memory LRU cache (`OrderedDict`, max 16 entries), the cached result is returned immediately with `cache_hit: true`.
3. **Tar Extraction** — The archive is opened in-memory (`io.BytesIO`). Files in ignored directories (`.git`, `__pycache__`, `venv`, `node_modules`, etc.) are skipped.
4. **Extension Filter** — Only `.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml` files are processed.
5. **Dispatch to Parsers** — Each file is routed to the appropriate parser based on extension. Results accumulate in a `parsed` dict keyed by language type.
6. **Contract & Markdown** — `build_contract_report()` runs on the parsed data, then Markdown is rendered for LLM consumption.
7. **Cache & Return** — The full response (SHA, file count, contract, parsed structures, Markdown) is stored in the LRU cache and returned as JSON.

### Response Shape

```json
{
  "sha256": "<hash>",
  "cache_hit": false,
  "files_parsed": 42,
  "contract": { ... },
  "parsed": { "python": [...], "html": [...], ... },
  "markdown": "# Repo Map\n..."
}
```

### Deployment & Wiring

- **Ansible** (`deploy_mapper.yml`) provisions the `/opt/raphael-mapper` directory, creates the isolated `venv`, installs dependencies, and deploys the systemd unit.
- **systemd** (`raphael-mapper.service`) runs the FastAPI app via `uvicorn` on port `8003`, bound to the `raphael` user.
- The service is **stateless by design** — the only state is the in-memory LRU cache, which is ephemeral and resets on restart. No database or persistent storage is required.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure — a tree representation of source code syntax. `raphael-mapper` parses repos into ASTs so the LLM can reason about code structure without reading every line. |
| **API** | Application Programming Interface | The HTTP interface (`/health`, `/map`) that other Raphael services call to use the mapper. |
| **LRU** | Least Recently Used | The cache eviction policy — when the 16-entry cache is full, the oldest unused entry is dropped. Keeps memory bounded. |
| **LLM** | Large Language Model | The consumer of the mapper's Markdown output. Compact AST maps let the LLM understand a repo within tight token budgets. |
| **SHA** | Secure Hash Algorithm | SHA-256 is used to fingerprint tarball contents for cache deduplication — identical repos return instantly. |
| **venv** | Virtual Environment | An isolated Python environment at `/opt/raphael-mapper` preventing dependency conflicts with other services on `orin-nano`. |
| **IaC** | Infrastructure as Code | The Ansible playbook (`deploy_mapper.yml`) that provisions and configures the service automatically. |
| **JSON** | JavaScript Object Notation | The structured response format returned by the API. |
| **YAML** | YAML Ain't Markup Language | Config file format parsed by the config parser; also used in Ansible playbooks and `profile_infra.yaml`. |
| **stdlib** | Standard Library | Python's built-in `ast` module — no external parsing dependency needed for Python files. |
| **Tar** | Tape Archive | The input format — repositories are packed into `.tar` archives and uploaded to the mapper. |
| **HTTP** | HyperText Transfer Protocol | The transport protocol for the FastAPI endpoints. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:52 PM EST.*
