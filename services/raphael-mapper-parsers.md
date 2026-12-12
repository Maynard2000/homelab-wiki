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

The FastAPI application is initialized with the title *"Raphael AST Repo & Web Contract Mapper"* (version 1.0.0). It accepts tarball uploads via `UploadFile`, extracts the archive in memory using `tarfile`, and iterates over each file. Files in ignored directories (`.git`, `__pycache__`, `venv`, `.venv`, `node_modules`, `.pytest_cache`) are skipped. Each remaining file is dispatched to the correct parser based on its extension, and results are aggregated into a structured report.

### Python Parser (`parsers/py_parser.py`)

Uses Python's stdlib `ast` module to build an **Abstract Syntax Tree** from source code. It extracts:

- **Classes** with inheritance bases, `start_line`–`end_line` spans, and all methods (sync and async) with argument lists and return annotations.
- **Top-level functions** with the same metadata.
- **FastAPI routes** by inspecting decorators — it recognizes `@app.get`, `@router.post`, `@app.websocket`, etc., extracting the HTTP method, path, router owner, handler name, and line number.
- **Syntax errors** — if `ast.parse()` fails, the file is flagged with `PYTHON_SYNTAX_ERROR` including the line number and message.

The `_extract_route` helper inspects decorator AST nodes, checking if the decorator is a call on an attribute whose name matches a known HTTP method (`get`, `post`, `put`, `delete`, `patch`, `options`, `head`, `websocket`).

### Web Parser (`parsers/web_parser.py`)

Handles three web technologies using specialized libraries:

- **HTML** (via `BeautifulSoup`): Maps every `id="..."` attribute with its tag name and source line, collects all CSS classes, `data-*` attributes, `<script src>` references, and `<link href>` stylesheet references.
- **CSS** (via `tinycss2`): Walks the parsed stylesheet AST to extract `--custom-properties` (CSS variables declared in `:root` or anywhere), `.class` selectors, and `#id` selectors. Handles nested at-rules recursively.
- **JavaScript** (via `tree-sitter-javascript`): Parses JS into a concrete syntax tree and walks it to find function declarations/arrow functions, `getElementById` and `querySelector(All)` calls (capturing the DOM ID or selector string and line number), and `fetch()` / `EventSource` endpoint URLs.

### Config Parser (`parsers/config_parser.py`)

A lightweight parser for `.yaml`, `.yml`, `.json`, `.env`, `.toml`, and `.ini` files. It extracts the top-level keys (up to 40) with their line numbers, plus the total line count. For JSON files, it parses the full document and lists dictionary keys. For other formats, it scans for `key:` patterns at the start of lines (skipping comments and indented lines).

### Contract Report (`contract.py`)

This is the cross-referencing engine. `build_contract_report()` takes all parsed results and performs three checks:

1. **`MISSING_HTML_ID`** — Every `getElementById` or `#id` selector in JavaScript is checked against the set of IDs defined in HTML templates. If a JS file queries an ID that doesn't exist in any HTML file, a warning is generated.
2. **`MISSING_API_ROUTE`** — Every `fetch()` or `EventSource` URL in JavaScript is matched against the set of FastAPI route paths extracted from Python. The `_route_matches` function normalizes URLs (stripping query params, replacing template expressions like `${id}` with `{param}`) and handles parameterized FastAPI routes like `/items/{item_id}` via regex matching.
3. **`PYTHON_SYNTAX_ERROR`** — Any Python file that failed AST compilation is surfaced as a warning.

The `render_markdown()` function then produces a compact Markdown document with sections for contract warnings, Python modules (routes, classes, methods, functions with line spans), HTML elements, CSS selectors, and JavaScript references — all designed to fit within a tight token budget.

## Data Flow

1. **Client** sends a `POST` with a tarball of the source tree to `http://192.168.1.116:8003/`.
2. **`main.py`** extracts the tarball in memory, filters ignored directories, and dispatches each file by extension to the appropriate parser.
3. **Parsers** return structured dictionaries (classes, routes, IDs, selectors, fetches, etc.).
4. **`contract.py`** cross-references all parser outputs to detect broken contracts (missing IDs, missing routes, syntax errors).
5. **Response** is returned as JSON (full structured data) and/or rendered Markdown (compact summary for LLM consumption).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure produced by `py_parser.py` — a tree representation of source code that enables precise extraction of classes, functions, and routes without regex fragility. |
| **API** | Application Programming Interface | The service exposes a single HTTP API endpoint; the contract checker validates that JS `fetch()` calls match defined API routes. |
| **CSS** | Cascading Style Sheets | Parsed by `tinycss2` to extract custom properties and selectors for the contract map. |
| **DOM** | Document Object Model | JavaScript's `getElementById` and `querySelector` interact with the DOM; the contract checker validates these against actual HTML IDs. |
| **FastAPI** | — | The Python web framework used to build the microservice; its route decorators (`@app.get`, etc.) are specifically recognized by the parser. |
| **HTML** | HyperText Markup Language | Parsed via BeautifulSoup to extract element IDs, classes, and resource references. |
| **HTTP** | HyperText Transfer Protocol | The protocol for the service's API; route detection covers all standard HTTP methods. |
| **IaC** | Infrastructure as Code | The `deploy_mapper.yml` Ansible playbook is the IaC artifact that provisions and deploys the service. |
| **JSON** | JavaScript Object Notation | One of the supported config formats; also the structured output format of the service. |
| **LLM** | Large Language Model | The primary consumer of the Markdown summary — the compact output is designed to fit within LLM context windows. |
| **SDK** | Software Development

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:16 AM EST.*
