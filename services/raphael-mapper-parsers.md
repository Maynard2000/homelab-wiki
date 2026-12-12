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

Uses Python's stdlib `ast` module to parse `.py` files into an **Abstract Syntax Tree**. It extracts:

- **Classes** — name, inheritance bases, and all methods with argument lists, return types, and exact `start_line`–`end_line` spans.
- **Functions** — top-level sync/async functions with the same metadata.
- **HTTP Routes** — detects FastAPI-style decorators (`@app.get`, `@router.post`, etc.) by inspecting decorator AST nodes for known HTTP method names (`get`, `post`, `put`, `delete`, `patch`, `options`, `head`, `websocket`). Records method, path, router owner, handler name, and line number.
- **Syntax Errors** — if `ast.parse()` raises a `SyntaxError`, the file is flagged with `PYTHON_SYNTAX_ERROR` including the line number and message.

### Web Parser (`parsers/web_parser.py`)

Handles three web technologies using specialized libraries:

- **HTML** (via `BeautifulSoup`): Maps every `id="..."`, collects all CSS `class` names, `data-*` attributes, `<script src>` references, and `<link href>` stylesheet references.
- **CSS** (via `tinycss2`): Walks the parsed stylesheet AST to extract `--custom-properties` (`:root` variables), `.class` selectors, and `#id` selectors, including nested at-rules.
- **JavaScript** (via `tree-sitter-javascript`): Parses JS into a concrete syntax tree and walks it to find function declarations/arrow functions, `getElementById` calls, `querySelector`/`querySelectorAll` calls, `fetch()` URLs, and `EventSource` endpoints.

### Config Parser (`parsers/config_parser.py`)

Handles `.json`, `.yaml`, `.yml`, `.toml`, `.ini`, `.cfg`, `.env`, and similar config files. For JSON, it loads the file and extracts top-level keys. For line-based formats (YAML, TOML, INI), it scans for `key:` patterns at the top indentation level, skipping comments and indented lines. Returns the file path, line count, and up to 40 top-level keys.

### Contract Engine (`contract.py`)

This is the cross-referencing brain. After all parsers run, `build_contract_report()` performs three checks:

1. **JS → HTML ID Check**: Every `getElementById` or `#id` selector in JavaScript is verified against the set of `id` attributes found in HTML templates. Mismatches produce `MISSING_HTML_ID` warnings.
2. **JS → API Route Check**: Every `fetch()` or `EventSource` URL in JavaScript is matched against the set of FastAPI route paths from Python. Parameterized routes like `/items/{item_id}` are handled via regex normalization. Mismatches produce `MISSING_API_ROUTE` warnings.
3. **Python Syntax Check**: Any file that failed AST compilation surfaces a `PYTHON_SYNTAX_ERROR` warning.

The `render_markdown()` function then produces a compact Markdown document with sections for Contract Warnings, Python Modules (routes, classes, methods, functions with line spans), and web asset summaries.

## Data Flow

1. **Upload** → Tarball of source tree arrives at `POST /map`.
2. **Extract & Dispatch** → `tarfile` extracts in memory; each file routed to `py_parser`, `web_parser`, or `config_parser` by extension.
3. **Aggregate** → Parsed results collected into a dict keyed by language.
4. **Contract** → `build_contract_report()` cross-references JS DOM queries against HTML IDs and JS fetch calls against Python routes.
5. **Render** → `render_markdown()` produces the summary; both JSON and Markdown returned to the caller.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure all parsers produce — a tree representation of code structure that enables precise extraction of classes, functions, and routes without executing code. |
| **API** | Application Programming Interface | The contract between frontend JS `fetch()` calls and backend FastAPI routes; the contract engine validates this linkage. |
| **DOM** | Document Object Model | The browser's in-memory tree of HTML elements; JS `getElementById` queries are checked against actual DOM IDs found in HTML templates. |
| **CSS** | Cascading Style Sheets | Parsed for custom properties and selectors to map the styling layer of web projects. |
| **HTML** | HyperText Markup Language | Parsed for element IDs, classes, and asset references that form the frontend contract surface. |
| **JS** | JavaScript | Parsed via tree-sitter for DOM queries and API calls that must match backend routes and HTML IDs. |
| **venv** | Virtual Environment | Isolated Python environment at `/opt/raphael-mapper` preventing dependency conflicts with other services on `orin-nano`. |
| **IaC** | Infrastructure as Code | The `deploy_mapper.yml` Ansible playbook is IaC — it declaratively provisions and configures the mapper service. |
| **LLM** | Large Language Model | The consumer of mapper output; the token-efficient Markdown summary is designed to fit within LLM context windows. |
| **FastAPI** | — | The async Python web framework powering the microservice; its decorator-based routing is a primary parsing target. |
| **tree-sitter** | — | An incremental parsing library used for JavaScript; produces a concrete syntax tree faster and more robustly than regex-based approaches. |
| **BeautifulSoup** | — | A Python HTML parsing library used to extract structured data from HTML templates. |
| **tinycss2** | — | A CSS parsing library that tokenizes stylesheets into an AST for reliable selector and variable extraction. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:41 AM EST.*
