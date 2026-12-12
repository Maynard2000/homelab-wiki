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

- **Classes** — name, inheritance bases, and all methods with argument lists, return annotations, and exact `start_line`–`end_line` spans.
- **Top-level functions** — name, async flag, arguments, return type, line spans.
- **HTTP routes** — detects FastAPI-style decorators (`@app.get`, `@router.post`, etc.) by inspecting `ast.Call` decorator nodes, extracting the HTTP method, path string, router owner, and handler name.
- **Syntax errors** — if `ast.parse()` raises a `SyntaxError`, the file is flagged with `PYTHON_SYNTAX_ERROR` including the line number and message.

### Web Parser (`parsers/web_parser.py`)

Handles three web technologies using specialized libraries:

- **HTML** (via `BeautifulSoup`): Maps every `id="..."`, collects CSS classes, `data-*` attributes, `<script src>` references, and `<link href>` stylesheet references.
- **CSS** (via `tinycss2`): Extracts `--custom-properties` (`:root` variables), `.class` selectors, and `#id` selectors from qualified rules and at-rules.
- **JavaScript** (via `tree-sitter-javascript`): Parses the JS AST to find function declarations/arrow functions, `getElementById` and `querySelector(All)` DOM lookups, and `fetch()` / `EventSource` API call URLs.

### Config Parser (`parsers/config_parser.py`)

Handles `.json`, `.yaml`, `.yml`, `.toml`, `.ini`, `.cfg`, `.env`, and similar config files. For JSON, it loads the document and extracts top-level keys. For line-based formats, it scans for `key:` patterns at the start of lines (skipping comments and indented lines), returning up to 40 top-level keys with line numbers.

### Contract Builder (`contract.py`)

This is the cross-referencing engine. After all parsers run, `build_contract_report()` performs three checks:

1. **`MISSING_HTML_ID`** — Every `getElementById` or `#id` selector in JavaScript is checked against the set of `id` attributes found in HTML templates. If a JS file queries an ID that doesn't exist in any HTML file, a warning is emitted.
2. **`MISSING_API_ROUTE`** — Every `fetch()` or `EventSource` URL in JavaScript is matched against the set of FastAPI route paths extracted from Python. URL normalization strips query parameters and replaces template expressions like `${id}` with `{param}`. Parameterized routes (e.g., `/items/{item_id}`) are matched via regex.
3. **`PYTHON_SYNTAX_ERROR`** — Any Python file that failed AST compilation is surfaced.

The `render_markdown()` function then produces a compact Markdown document titled *"Repo AST & Web Contract Map"* with sections for contract warnings, Python modules (routes, classes, methods, functions with line spans), and web assets.

## Data Flow

1. **Client** sends a `POST` with a tarball of the source tree to port `8003`.
2. **`main.py`** extracts the tarball, routes each file by extension to `py_parser`, `web_parser`, or `config_parser`.
3. All parsed results are collected into a dictionary keyed by language.
4. **`contract.py`** cross-references JS DOM queries against HTML IDs and JS fetch URLs against Python API routes.
5. The response returns both structured JSON and a rendered Markdown summary.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure all parsers produce — a tree representation of code structure that enables precise extraction of classes, functions, and routes without executing code. |
| **API** | Application Programming Interface | The contract between frontend JS `fetch()` calls and backend FastAPI routes; the contract builder validates this linkage. |
| **DOM** | Document Object Model | The browser's in-memory tree of HTML elements; JS `getElementById` queries are checked against DOM IDs found in HTML. |
| **FastAPI** | — | The Python web framework whose route decorators (`@app.get`, etc.) the parser detects to build the API route map. |
| **JSON** | JavaScript Object Notation | Both the output format of the mapper service and one of the config file types it parses. |
| **venv** | Virtual Environment | An isolated Python environment at `/opt/raphael-mapper` ensuring dependency isolation from the host system. |
| **IaC** | Infrastructure as Code | The Ansible playbook (`deploy_mapper.yml`) that automates full deployment — no manual setup required. |
| **LLM** | Large Language Model | The consumer of the mapper's output; the token-efficient summaries let LLMs inspect entire repos within context window limits. |
| **CSS** | Cascading Style Sheets | Parsed via `tinycss2` to extract custom properties and selectors for the web contract map. |
| **HTML** | HyperText Markup Language | Parsed via `BeautifulSoup` to extract element IDs, classes, and asset references. |
| **URL** | Uniform Resource Locator | The endpoint strings in JS `fetch()` calls that are validated against known FastAPI routes. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:01 PM EST.*
