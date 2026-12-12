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

Uses Python's stdlib `ast` module to walk every `.py` file and extract:

- Function and class signatures (names, arguments, decorators)
- Import statements (what each file depends on)
- Top-level assignments and constants

This produces a compact structural summary without needing to ship the full source to an LLM.

### 3. Web Parsers (`parsers/web_parser.py`)

Three sub-parsers handle front-end files:

- **`parse_html`** — Extracts element IDs, classes, and structural hierarchy from `.html`/`.htm` files.
- **`parse_css`** — Pulls selector names and property blocks from `.css` files.
- **`parse_js`** — Identifies function declarations, exports, and key patterns in `.js` files.

### 4. Config Parser (`parsers/config_parser.py`)

Handles `.json`, `.yml`, and `.yaml` files, extracting key-value pairs and nested structure into a flat map. This feeds the **Config Key Map** used by the contract report.

### 5. Contract Builder (`contract.py`)

Three functions tie everything together:

- **`build_contract_report`** — Cross-references parsed data to detect broken imports, missing CSS selectors, orphaned routes, and other contract violations.
- **`render_markdown`** — Produces LLM-ready Markdown from the parsed structures and contract findings.
- **`render_config_section`** — Appends a formatted config summary to the Markdown output.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) SSHes into `orin-nano` (`192.168.1.116`).
2. Creates `/opt/raphael-mapper`, sets up an isolated Python `venv`, and copies source files.
3. Installs the `raphael-mapper.service` systemd unit running under the unprivileged `raphael` user.
4. Enables and starts the service on port `8003`.

### Request Lifecycle

1. A caller (typically the Scout & Surgeon pipeline) sends a `POST /map` with a `.tar.gz` archive of the target repo.
2. `main.py` computes a **SHA-256** hash of the raw bytes. If the hash matches a cached entry, it returns the cached result immediately (`cache_hit: true`).
3. On cache miss, the tarball is extracted in memory (`io.BytesIO`), skipping ignored directories (`.git`, `node_modules`, `venv`, etc.) and dot-prefixed paths.
4. Each file is dispatched to the appropriate parser by extension (`.py`, `.html`, `.css`, `.js`, `.json`, `.yml`, `.yaml`).
5. The contract builder cross-references all parsed data and generates a violation report.
6. The response — containing `sha256`, `files_parsed`, `contract`, `parsed`, and `markdown` — is cached in an **LRU cache** (max 16 entries) and returned.

### Data Flow Diagram

```
Tarball Upload → SHA-256 Dedup → Tar Extract → Parser Dispatch
    → AST / HTML / CSS / JS / Config Maps
    → Contract Report (cross-ref violations)
    → Markdown Render → JSON Response (+ LRU Cache)
```

### Key Design Decisions

- **Stateless by design**: No database or persistent storage. The in-memory LRU cache (`OrderedDict`, max 16 entries) provides fast repeat lookups but is lost on restart.
- **Memory-only extraction**: Tarballs are read into `io.BytesIO` — nothing is written to disk, keeping the attack surface minimal.
- **Token efficiency**: The entire point is to compress a multi-file repo into ~1.5k–3k tokens of structured Markdown that an LLM can reason over, avoiding the cost of reading every file individually.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure — a tree representation of source code structure. `raphael-mapper` walks ASTs to extract signatures and imports without reading full files. |
| **API** | Application Programming Interface | The HTTP interface (`/health`, `/map`) that other services call to use the mapper. |
| **LRU** | Least Recently Used | The cache eviction policy — when the 16-entry cache is full, the oldest unused entry is dropped first. |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used to fingerprint tarball contents for deduplication. Same repo = same hash = instant cache hit. |
| **JSON** | JavaScript Object Notation | The response format — structured, machine-readable output that both programs and LLMs can consume. |
| **YAML** | YAML Ain't Markup Language | One of the config file formats parsed by the config parser (`.yml`/`.yaml`). |
| **LLM** | Large Language Model | The downstream consumer — the Markdown output is formatted specifically for LLM token efficiency. |
| **venv** | Virtual Environment | Python's isolated package environment. Keeps `raphael-mapper`'s dependencies separate from other services on `orin-nano`. |
| **IaC** | Infrastructure as Code | The Ansible playbook (`deploy_mapper.yml`) that provisions and configures the service automatically. |
| **TTL** | Time to Live | Not explicitly used here, but relevant to caching concepts. The LRU cache has no TTL — entries persist until evicted by capacity or service restart

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:38 PM EST.*
