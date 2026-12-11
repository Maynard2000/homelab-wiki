# Raphael Mapper Parser Architecture

## Overview

`raphael-mapper` is a **stateless FastAPI microservice** that serves as the inspection engine for Raphael's **Scout & Surgeon** code-editing pipeline. It accepts tarball uploads of entire source trees, dispatches each file to the appropriate language parser, cross-references the results into a contract report, and returns structured JSON plus a high-density Markdown summary — all in roughly 1.5k–3k tokens instead of reading entire files. This makes it ideal for LLM-driven code-editing workflows where context window budget is precious.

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

The FastAPI application is initialized with the title *"Raphael AST Repo & Web Contract Mapper"* (version 1.0.0). It accepts tarball uploads via `UploadFile`, extracts the archive in memory using `tarfile`, and iterates over each file. Files in ignored directories (`.git`, `__pycache__`, `venv`, `.venv`, `node_modules`, `.pytest_cache`) are skipped. Each remaining file is dispatched to the correct parser based on its extension, and results are aggregated into a structured dictionary.

### Python Parser (`parsers/py_parser.py`)

Uses Python's stdlib `ast` module to parse `.py` files. It extracts:

- **Classes** with inheritance bases, method signatures, and exact `start_line`–`end_line` spans
- **Functions** (sync and async) with argument lists and return annotations
- **HTTP routes** by detecting decorators like `@app.get(...)`, `@router.post(...)` — it checks for any `ast.Attribute` whose name matches an HTTP method (`get`, `post`, `put`, `delete`, `patch`, `options`, `head`, `websocket`)
- **Syntax errors** — if `ast.parse()` raises a `SyntaxError`, the file is flagged with `PYTHON_SYNTAX_ERROR` including the line number and message

### Web Parser (`parsers/web_parser.py`)

Handles three web technologies using specialized libraries:

- **HTML** (via `BeautifulSoup`): Maps element `id="..."`, `class="..."`, `data-*` attributes, `<script src>` references, and `<link href>` stylesheet references
- **CSS** (via `tinycss2`): Maps `--custom-properties` (`:root` variables), `.class` selectors, and `#id` selectors, including nested at-rules
- **JavaScript** (via `tree-sitter-javascript`): Maps function declarations/arrow functions, `getElementById` and `querySelector(All)` DOM references, `fetch()` calls, and `EventSource` endpoints

### Config Parser (`parsers/config_parser.py`)

Parses `.json` and YAML-style config files. For JSON, it loads the document and extracts top-level keys. For YAML-like files, it scans for unindented `key:` lines (skipping comments), capturing the key name and line number. Results are capped at 40 top-level keys to keep output compact.

### Contract Engine (`contract.py`)

This is the cross-referencing layer that ties all parsers together. It builds a **contract report** by checking consistency across layers:

- **`MISSING_HTML_ID`**: Flags any JavaScript `getElementById` or `#id` selector that references an ID not found in any HTML template
- **`MISSING_API_ROUTE`**: Flags any JavaScript `fetch()` or `EventSource` URL that doesn't match a known FastAPI route path (with support for parameterized routes like `/items/{item_id}`)
- **`PYTHON_SYNTAX_ERROR`**: Surfaces any Python file that failed AST compilation

The `render_markdown()` function then produces a human-readable Markdown summary with sections for contract warnings, Python modules (routes, classes, methods, functions with line spans), and web assets.

## Data Flow

1. **Upload** → Tarball of source tree sent to `POST /` on port `8003`
2. **Extract & Dispatch** → `tarfile` extracts in memory; each file routed to `py_parser`, `web_parser`, or `config_parser` by extension
3. **Aggregate** → Parser results collected into a `parsed` dict keyed by language
4. **Contract Check** → `build_contract_report()` cross-references JS DOM queries against HTML IDs and JS fetch URLs against FastAPI routes
5. **Render** → `render_markdown()` produces a compact Markdown summary; both JSON and Markdown returned to caller

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure all parsers produce — a tree representation of code structure that enables precise line-span extraction without executing code |
| **API** | Application Programming Interface | The service exposes a FastAPI HTTP interface; the contract engine also validates that frontend API calls match backend routes |
| **DOM** | Document Object Model | JavaScript's in-memory representation of HTML; the contract engine checks that DOM queries reference real HTML element IDs |
| **JSON** | JavaScript Object Notation | The structured output format returned by the service and parsed by `config_parser` |
| **YAML** | YAML Ain't Markup Language | Config file format parsed by `config_parser` for top-level key extraction |
| **HTTP** | HyperText Transfer Protocol | The protocol for the service's endpoints and the routes detected in Python decorators |
| **URL** | Uniform Resource Locator | JavaScript `fetch()` URLs are validated against known FastAPI route paths |
| **CSS** | Cascading Style Sheets | Parsed for custom properties and selectors to map the styling layer |
| **HTML** | HyperText Markup Language | Parsed for element IDs, classes, and script/style references |
| **venv** | Virtual Environment | Isolated Python environment at `/opt/raphael-mapper` preventing dependency conflicts |
| **IaC** | Infrastructure as Code | The `deploy_mapper.yml` Ansible playbook automates full service provisioning |
| **LLM** | Large Language Model | The consumer of mapper output — token-efficient summaries let LLMs inspect repos within context limits |
| **tarball** | Tape Archive (`.tar.gz`) | The upload format — a compressed archive of the entire source tree sent in one request |
| **stdlib** | Standard Library | Python's built-in `ast` module used by `py_parser` — no external dependency needed |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:16 PM EST.*
