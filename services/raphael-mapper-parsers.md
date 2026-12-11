# Raphael Mapper Parser Architecture

## Overview

`raphael-mapper` is a **stateless FastAPI microservice** that acts as the inspection engine for Raphael's Scout & Surgeon code-editing pipeline. It accepts tarball uploads of entire source trees, dispatches each file to the appropriate language parser, cross-references the results into a contract report, and returns structured JSON plus a high-density Markdown summary — all in roughly 1.5k–3k tokens instead of reading entire files. This makes it ideal for LLM-driven code-editing workflows where context window budget is precious.

## Deployment & Service Specs

| Attribute | Value |
|---|---|
| **Target Host** | `orin-nano` (`192.168.1.116`) |
| **Port** | `8003` |
| **Install Directory** | `/opt/raphael-mapper` (isolated `venv`) |
| **System User** | `raphael` (unprivileged, `nologin`) |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |

The service runs under a dedicated unprivileged system account with no login shell, managed by systemd. Deployment is fully automated via the `deploy_mapper.yml` Ansible playbook, which provisions the virtual environment, installs dependencies, and enables the systemd unit on `orin-nano`. A quick health check confirms the service is live:

```bash
curl -s "http://192.168.1.116:8003/health"
```

## Component Breakdown

### Application Entry Point (`main.py`)

The FastAPI application is initialized with the title *"Raphael AST Repo & Web Contract Mapper"* (version 1.0.0). It accepts tarball uploads via `UploadFile`, extracts the archive in memory using `tarfile`, and iterates over each file. Files in ignored directories (`.git`, `__pycache__`, `venv`, `.venv`, `node_modules`, `.pytest_cache`) are skipped. Each remaining file is dispatched to the correct parser based on its extension, and all results are aggregated into a single parsed dictionary.

### Python Parser (`parsers/py_parser.py`)

Uses Python's stdlib `ast` module to build an Abstract Syntax Tree from source code. For each `.py` file it extracts:

- **Classes** — name, inheritance bases, `start_line`–`end_line` spans, and all methods (sync/async, argument lists, return annotations)
- **Top-level functions** — name, async flag, arguments, return type, line spans
- **HTTP routes** — detects FastAPI-style decorators (`@app.get`, `@router.post`, etc.) by inspecting decorator AST nodes for attribute names matching HTTP methods (`get`, `post`, `put`, `delete`, `patch`, `options`, `head`, `websocket`)
- **Syntax errors** — flags `PYTHON_SYNTAX_ERROR` with line number if `ast.parse()` fails

### Web Parser (`parsers/web_parser.py`)

Handles three languages via specialized libraries:

- **HTML** (via `BeautifulSoup`): Maps element `id="..."`, `class="..."`, `data-*` attributes, `<script src>` references, and `<link href>` stylesheet references.
- **CSS** (via `tinycss2`): Maps `--custom-properties` (`:root` variables), `.class` selectors, and `#id` selectors by walking the parsed rule tree recursively.
- **JavaScript** (via `tree-sitter-javascript`): Parses the JS AST to extract function declarations/arrow functions, `getElementById` and `querySelector(All)` DOM references, and `fetch()` / `EventSource` API call endpoints.

### Config Parser (`parsers/config_parser.py`)

Handles `.json`, `.yaml`, `.yml`, `.toml`, `.ini`, `.cfg`, `.env`, and similar config files. For JSON it parses the top-level keys; for other formats it scans for `key: value` patterns at the top indentation level, returning up to 40 top-level keys with line numbers.

### Contract Report (`contract.py`)

After all parsers run, `build_contract_report()` cross-references the results to detect broken contracts:

- **`MISSING_HTML_ID`** — JavaScript queries a `#id` that doesn't exist in any HTML template
- **`MISSING_API_ROUTE`** — JavaScript calls `fetch()` or `EventSource` on a URL with no matching FastAPI route (supports parameterized route matching like `/items/{item_id}`)
- **`PYTHON_SYNTAX_ERROR`** — any Python file failed AST compilation

The `render_markdown()` function then produces a compact Markdown summary of all parsed modules, routes, classes, functions, and warnings — the high-density output that Raphael consumes instead of raw file contents.

## Data Flow

1. Client uploads a `.tar.gz` of the project to `POST /parse`
2. `main.py` extracts the tarball, skips ignored directories
3. Each file is routed to `parse_python`, `parse_html`, `parse_css`, `parse_js`, or `parse_config` by extension
4. All parsed results are collected into a unified dictionary
5. `build_contract_report()` cross-references HTML IDs, API routes, and syntax errors
6. Response returns both structured JSON and a rendered Markdown summary

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure — Python's `ast` module and `tree-sitter` both produce ASTs to extract structured code information without executing it |
| **API** | Application Programming Interface | The service exposes a REST API; the contract checker validates that frontend API calls match backend routes |
| **DOM** | Document Object Model | JavaScript's `getElementById`/`querySelector` references are checked against HTML element IDs to catch broken UI bindings |
| **LLM** | Large Language Model | The entire service exists to give LLMs a compressed, structured view of codebases within tight context windows |
| **IaC** | Infrastructure as Code | The `deploy_mapper.yml` Ansible playbook provisions the service declaratively |
| **venv** | Virtual Environment | An isolated Python environment at `/opt/raphael-mapper` preventing dependency conflicts with other services |
| **JSON** | JavaScript Object Notation | The structured output format returned alongside Markdown |
| **CSS** | Cascading Style Sheets | Parsed to map custom properties and selectors for full-stack contract validation |
| **HTML** | HyperText Markup Language | Parsed to extract element IDs and asset references that JavaScript depends on |
| **REST** | Representational State Transfer | The architectural style of the FastAPI endpoints (`GET /health`, `POST /parse`) |
| **Tarball** | `.tar.gz` archive | The upload format — entire project trees are compressed into a single file for transport |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:59 AM EST.*
