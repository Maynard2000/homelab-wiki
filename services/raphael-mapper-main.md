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

Uses Python's stdlib `ast` module to walk each `.py` file and extract:

- Function and class definitions with signatures
- Import statements (dependency graph)
- Decorators and type annotations

This produces a compact structural summary instead of raw source code.

### 3. Web Parsers (`parsers/web_parser.py`)

Three sub-parsers handle front-end files:

- **`parse_html`** — Extracts element IDs, classes, form actions, and link targets from `.html`/`.htm` files.
- **`parse_css`** — Pulls selector names and property declarations from `.css` files.
- **`parse_js`** — Identifies function declarations, exports, and fetch/API call patterns in `.js` files.

### 4. Config Parser (`parsers/config_parser.py`)

Handles `.json`, `.yml`, and `.yaml` files. Extracts top-level keys and nested structure to build a **Config Key Map** — useful for understanding project configuration without reading full config files.

### 5. Contract Builder (`contract.py`)

Aggregates all parsed data into a **contract report** that cross-references:

- Which HTML forms post to which Python endpoints
- Which JS fetch calls target which API routes
- Which config keys are referenced in code

Also provides `render_markdown()` and `render_config_section()` to produce LLM-ready Markdown output.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) copies the source tree to `/opt/raphael-mapper` on `orin-nano`.
2. A **Python virtual environment** is created inside that directory, isolating dependencies from the system Python.
3. A **systemd unit** (`raphael-mapper.service`) is installed and enabled, running the FastAPI app via `uvicorn` on port `8003`.
4. The service runs as the unprivileged `raphael` user with `nologin` shell — no interactive access possible.

### Request Data Flow

```
Client (tarball) ──POST /map──▶ FastAPI (port 8003)
                                    │
                                    ▼
                              SHA-256 digest check
                                    │
                          ┌─── cache hit? ───┐
                          │ Yes              │ No
                          ▼                  ▼
                    Return cached      Parse tarball
                    JSON response      ├─ py_parser
                                       ├─ web_parser (html/css/js)
                                       └─ config_parser
                                              │
                                              ▼
                                       build_contract_report()
                                       render_markdown()
                                              │
                                              ▼
                                       Store in LRU cache
                                       Return JSON response
```

### Internal Caching

The service maintains an **LRU (Least Recently Used) cache** of up to **16 entries**, keyed by the SHA-256 hash of the uploaded tarball. If the same repository tarball is submitted again, the cached result is returned instantly with `"cache_hit": true`. This avoids redundant parsing for iterative development workflows.

### File Filtering

The parser skips directories like `.git`, `__pycache__`, `venv`, `node_modules`, and any dot-prefixed directories. Only files with extensions `.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, and `.yaml` are processed.

### Integration with the Pipeline

`raphael-mapper` is called by Raphael's orchestrator during the **Scout phase** — before any code edits are proposed. The structured JSON and Markdown output give the LLM a token-efficient "map" of the entire project, enabling it to reason about cross-file dependencies without consuming thousands of tokens reading raw source.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure — a tree representation of code structure that lets the mapper extract functions, classes, and imports without reading raw text. |
| **API** | Application Programming Interface | The HTTP interface (`/health`, `/map`) through which other services call the mapper. |
| **LRU** | Least Recently Used | The cache eviction policy — oldest unused entries are dropped when the 16-entry limit is exceeded. |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used to fingerprint tarball content for cache lookups; identical content always produces the same hash. |
| **JSON** | JavaScript Object Notation | The structured response format returned by the service, consumable by both programs and LLMs. |
| **venv** | Virtual Environment | Python's built-in isolated package environment, keeping mapper dependencies separate from system packages. |
| **IaC** | Infrastructure as Code | The Ansible playbook approach — the entire service deployment is defined in version-controlled YAML, not manual steps. |
| **YAML** | YAML Ain't Markup Language | The config format for Ansible playbooks and many project config files that the mapper parses. |
| **HTTP** | HyperText Transfer Protocol | The communication protocol underlying all service-to-service calls in the homelab. |
| **Uvicorn** | ASGI Uvicorn Server | The lightweight Python server that runs the FastAPI application and binds it to port 8003. |
| **Tarball** | Tape Archive | The compressed repository upload format — the mapper receives a `.tar` archive of the entire project. |
| **systemd** | System Daemon | The init system managing `raphael-mapper.service` — handles startup, restart-on-failure, and logging. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:34 AM EST.*
