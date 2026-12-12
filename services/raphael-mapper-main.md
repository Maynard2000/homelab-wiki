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

Uses Python's stdlib `ast` module to walk every `.py` file in the tarball. Extracts:

- Function and class signatures (names, arguments, decorators)
- Import statements
- Top-level structure

This produces a compact AST summary per file — no full source code is returned.

### 3. Web Parsers (`parsers/web_parser.py`)

Three sub-parsers handle front-end files:

- **`parse_html`** — Processes `.html` / `.htm` files
- **`parse_css`** — Processes `.css` files
- **`parse_js`** — Processes `.js` files

These build the **Web Contract Map**, capturing structural relationships in front-end code.

### 4. Config Parser (`parsers/config_parser.py`)

Handles `.json`, `.yml`, and `.yaml` files. Builds the **Config Key Map** — a flat inventory of configuration keys and their locations across the repo.

### 5. Contract Builder (`contract.py`)

Three functions tie everything together:

- **`build_contract_report`** — Cross-references all parsed data into a unified contract report (e.g., detecting mismatches between API routes and handler functions)
- **`render_markdown`** — Converts the parsed data + contract into LLM-ready Markdown
- **`render_config_section`** — Appends a dedicated config key summary section

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** `deploy_mapper.yml` in `~/homelab-iac` pushes the codebase to `/opt/raphael-mapper` on `orin-nano`
2. An isolated Python `venv` is created (or reused) to avoid dependency conflicts
3. The `raphael-mapper.service` systemd unit is enabled and started, binding to port `8003`
4. The service runs as the unprivileged `raphael` user with `nologin` shell — no interactive access

### Request Lifecycle

```
Tarball Upload → SHA-256 Hash → Cache Check
                                    ↓ (miss)
                              Tar Extraction
                                    ↓
                          File Extension Routing
                         ┌──────────┼──────────┐
                        .py      .html/.css/.js    .json/.yml
                         ↓          ↓                ↓
                    py_parser   web_parser      config_parser
                         └──────────┼──────────┘
                                    ↓
                          Contract Builder
                                    ↓
                     JSON + Markdown Response
```

### Internal Cache

The service maintains an **LRU (Least Recently Used) cache** of up to **16 entries**, keyed by SHA-256 hash of the uploaded tarball. On a cache hit, the previous response is returned immediately with `"cache_hit": true` — no re-parsing occurs. This is an in-memory `OrderedDict`, so the cache is lost on service restart.

### File Filtering

The mapper skips directories like `.git`, `__pycache__`, `venv`, `node_modules`, and any dot-prefixed directories. Only files with extensions `.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml` are processed.

### Data Flow in the Pipeline

`raphael-mapper` is called by the **Scout & Surgeon** workflow:

1. **Scout** packages a target repo into a tarball
2. Tarball is POSTed to `raphael-mapper` on port `8003`
3. The structured JSON + Markdown response is fed to the LLM as context
4. **Surgeon** uses the compact map to plan and execute targeted code edits

This keeps token usage at ~1.5k–3k tokens per repo inspection instead of the tens of thousands that full-file reads would require.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure the mapper produces — a tree representation of source code structure without full text |
| **API** | Application Programming Interface | The HTTP interface (`/health`, `/map`) that other services call |
| **LRU** | Least Recently Used | Cache eviction strategy — oldest unused entries are dropped when the 16-entry limit is hit |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used to fingerprint tarballs for cache lookups and deduplication |
| **JSON** | JavaScript Object Notation | The structured output format returned alongside Markdown |
| **YAML** | YAML Ain't Markup Language | Config file format parsed by the config parser |
| **LLM** | Large Language Model | The AI model that consumes the mapper's compact output for code editing |
| **venv** | Virtual Environment | Isolated Python environment preventing dependency conflicts on the host |
| **HTTP** | HyperText Transfer Protocol | The communication protocol for all mapper endpoints |
| **URL** | Uniform Resource Locator | The address format used to reach the service (`http://192.168.1.116:8003`) |
| **IaC** | Infrastructure as Code | The Ansible playbook approach used to deploy and manage the service |
| **KV** | Key-Value | The config parser builds a key-value map of all configuration entries |
| **stdlib** | Standard Library | Python's built-in `ast` module — no external parsing dependency needed |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:32 AM EST.*
