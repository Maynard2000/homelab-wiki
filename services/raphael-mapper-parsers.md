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

- **Classes** — name, inheritance bases, `start_line`–`end_line` spans, and all methods (sync/async) with argument lists and return annotations.
- **Top-level functions** — name, async flag, arguments, return type, and line spans.
- **HTTP routes** — detects FastAPI-style decorators (`@app.get`, `@router.post`, etc.) by inspecting `ast.Call` nodes whose attribute name matches an HTTP method (`get`, `post`, `put`, `delete`, `patch`, `options`, `head`, `websocket`). Extracts the route path, router owner, handler name, and line number.
- **Syntax errors** — if `ast.parse()` raises a `SyntaxError`, the file is flagged with `PYTHON_SYNTAX_ERROR` including the line and message.

### Web Parser (`parsers/web_parser.py`)

Handles three web technologies using specialized libraries:

- **HTML** (via `BeautifulSoup`): Maps every `id="..."`, collects all CSS classes, `data-*` attributes, `<script src>` references, and `<link href>` stylesheet references.
- **CSS** (via `tinycss2`): Extracts `--custom-properties` (CSS variables in `:root`), `.class` selectors, and `#id` selectors by walking the parsed rule tree, including nested at-rules.
- **JavaScript** (via `tree-sitter-javascript`): Parses the full JS AST to find function declarations/arrow functions, `getElementById` and `querySelector(All)` calls (capturing the DOM ID referenced), and `fetch()` / `EventSource` endpoint URLs.

### Config Parser (`parsers/config_parser.py`)

Handles `.json`, `.yaml`, `.yml`, `.toml`, `.ini`, `.cfg`, `.env`, and similar config files. For JSON, it parses the file and extracts top-level keys. For other formats, it scans line-by-line for `key:` patterns (skipping comments and indented lines), returning up to 40 top-level keys with line numbers.

### Contract Report (`contract.py`)

After all files are parsed, `build_contract_report()` cross-references the results to find **broken contracts**:

- **`MISSING_HTML_ID`** — JavaScript queries a `#someId` via `getElementById` or `querySelector` that doesn't exist in any parsed HTML template.
- **`MISSING_API_ROUTE`** — JavaScript calls `fetch()` or `EventSource` to a URL path that has no matching FastAPI route. The matcher normalizes template expressions like `${id}` to `{param}` and handles parameterized FastAPI routes like `/items/{item_id}`.
- **`PYTHON_SYNTAX_ERROR`** — Any Python file that failed AST compilation.

The `render_markdown()` function then produces a compact Markdown document with sections for contract warnings, Python modules (routes, classes, methods, functions with line spans), and web assets — all designed to fit within a tight token budget.

## Data Flow

1. **Upload** → Tarball of source tree sent to `POST /map` on port `8003`.
2. **Extract & Dispatch** → `tarfile` extracts in memory; each file routed to `py_parser`, `web_parser`, or `config_parser` by extension.
3. **Aggregate** → Parsed results collected into a dictionary keyed by language.
4. **Contract Check** → `contract.py` cross-references JS DOM queries against HTML IDs and JS fetch URLs against FastAPI routes.
5. **Render** → JSON response with structured data + Markdown summary returned to caller.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure all parsers produce — a tree representation of code structure that enables precise extraction of classes, functions, and routes without executing code. |
| **API** | Application Programming Interface | The HTTP interface `raphael-mapper` exposes; also the routes it discovers in FastAPI projects. |
| **DOM** | Document Object Model | The browser's tree of HTML elements; JS `getElementById` calls are checked against it for contract validation. |
| **CSS** | Cascading Style Sheets | Parsed to find custom properties and selectors that may be referenced by JS or HTML. |
| **HTML** | HyperText Markup Language | Parsed to extract element IDs, classes, and asset references for contract checking. |
| **JS** | JavaScript | Parsed via tree-sitter to find DOM queries and API calls that must match backend routes. |
| **URL** | Uniform Resource Locator | The endpoint paths in `fetch()` calls that are validated against FastAPI routes. |
| **venv** | Virtual Environment | Isolated Python environment at `/opt/raphael-mapper` preventing dependency conflicts with other services. |
| **IaC** | Infrastructure as Code | The Ansible playbook (`deploy_mapper.yml`) that automates full deployment — no manual setup needed. |
| **LLM** | Large Language Model | The consumer of mapper output; the token-efficient summary lets the LLM understand a repo without reading every file. |
| **FastAPI** | A Python web framework | The framework `raphael-mapper` is built on, and also the framework whose routes are detected in parsed projects. |
| **tree-sitter** | An incremental parsing library | Used for JavaScript parsing — produces a concrete syntax tree far more reliably than regex-based approaches. |
| **stdlib** | Standard Library | Python's built-in `ast` module requires no external dependencies for Python parsing. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:54 PM EST.*
