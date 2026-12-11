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

Uses Python's stdlib `ast` module to parse `.py` files. It extracts:

- **Classes** — name, inheritance bases, and all methods with argument lists, return annotations, and exact `start_line`–`end_line` spans.
- **Functions** — top-level sync/async functions with the same metadata.
- **HTTP Routes** — detects FastAPI-style decorators (`@app.get`, `@router.post`, etc.) by inspecting decorator AST nodes for calls whose attribute name matches an HTTP method (`get`, `post`, `put`, `delete`, `patch`, `options`, `head`, `websocket`). Extracts the route path, router owner, handler name, and line number.
- **Syntax Errors** — if `ast.parse()` raises a `SyntaxError`, the file is flagged with `PYTHON_SYNTAX_ERROR` including the line number and message.

The `_unparse()` helper converts AST nodes back to readable strings (e.g., base class names, return annotations) using `ast.unparse()`.

### Web Parser (`parsers/web_parser.py`)

Handles three web technologies using specialized libraries:

- **HTML** (via `BeautifulSoup`): Maps every element's `id`, `class`, `data-*` attributes, `<script src>` references, and `<link href>` stylesheet references.
- **CSS** (via `tinycss2`): Walks the parsed stylesheet AST to extract `--custom-properties` (`:root` variables), `.class` selectors, and `#id` selectors. Handles nested at-rules recursively.
- **JavaScript** (via `tree-sitter-javascript`): Parses JS into a concrete syntax tree and walks it to find function declarations/arrow functions, `getElementById` calls, `querySelector`/`querySelectorAll` calls, `fetch()` URLs, and `EventSource` endpoints. Each reference is captured with its line number.

### Config Parser (`parsers/config_parser.py`)

Handles `.json`, `.yaml`, `.yml`, `.env`, `.toml`, `.ini`, and `.cfg` files. For JSON, it parses the file and extracts top-level keys. For other formats, it scans line-by-line for `key: value` patterns (skipping comments and indented lines), returning up to 40 top-level keys with line numbers. Every config file also reports its `line_count`.

### Contract Report (`contract.py`)

This is the cross-referencing engine. `build_contract_report()` takes all parsed results and performs three checks:

1. **JS → HTML ID Check**: Every `getElementById` or `#id` selector in JavaScript is verified against the set of `id` attributes found in HTML templates. Missing IDs produce `MISSING_HTML_ID` warnings.
2. **JS → API Route Check**: Every `fetch()` or `EventSource` URL in JavaScript is matched against the set of FastAPI route paths extracted from Python. The `_route_matches()` function normalizes URLs (stripping query params, replacing template expressions like `${id}` with `{param}`) and handles parameterized FastAPI routes like `/items/{item_id}` via regex. Unmatched calls produce `MISSING_API_ROUTE` warnings.
3. **Python Syntax Check**: Any file with a syntax error is surfaced as a `PYTHON_SYNTAX_ERROR` warning.

The `render_markdown()` function then produces a compact Markdown document titled *"Repo AST & Web Contract Map"* with sections for contract warnings, Python modules (routes, classes, methods, functions), and other parsed artifacts — all designed to fit within a tight token budget.

## Data Flow

1. **Upload** → Tarball of source tree sent to `POST /` on port `8003`.
2. **Extract & Dispatch** → `main.py` extracts files, routes by extension to `py_parser`, `web_parser`, or `config_parser`.
3. **Aggregate** → Parser results collected into a `parsed` dict keyed by language.
4. **Contract** → `contract.py` cross-references JS DOM queries against HTML IDs and JS fetch calls against Python routes.
5. **Render** → JSON response + Markdown summary returned to caller (Raphael's Scout & Surgeon pipeline).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree — a tree representation of code's syntactic structure | Core of all parsers; enables precise line-level code inspection without reading full files |
| **API** | Application Programming Interface | The contract between JS frontend fetch calls and Python backend routes |
| **CSS** | Cascading Style Sheets | Parsed to map selectors and custom properties for full-stack visibility |
| **DOM** | Document Object Model | JS queries DOM elements; contract checks verify those IDs exist in HTML |
| **FastAPI** | A modern Python web framework for building APIs | The framework `raphael-mapper` itself uses, and whose routes it inspects in target repos |
| **HTML** | HyperText Markup Language | Parsed for element IDs, classes, and script/style references |
| **HTTP** | HyperText Transfer Protocol | Route detection covers all standard HTTP methods |
| **IaC** | Infrastructure as Code — managing servers via declarative config files | The Ansible playbook (`deploy_mapper.yml`) is IaC; ensures reproducible deployments |
| **JSON** | JavaScript Object Notation — a lightweight data interchange format | The structured output format returned by the service |
| **LLM** | Large Language Model | The consumer of mapper output; token efficiency is the entire point |
| **SDK** | Software Development Kit | Not directly used, but the parsers act as SDK-like tools for the pipeline |
| **systemd** | Linux service manager | Manages `raphael-mapper.service` lifecycle (start, restart, logging) |
| **TLA** | Three-Letter Acronym | This glossary section itself |
| **venv** | Python Virtual Environment — an isolated dependency sandbox | Ensures `raphael-mapper`'s dependencies don

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:02 PM EST.*
