# Raphael Mapper Parser Architecture

## Overview

`raphael-mapper` is a **stateless FastAPI microservice** that serves as the inspection engine for Raphael's Scout & Surgeon code-editing pipeline. It accepts tarball uploads of entire source trees, dispatches each file to the appropriate language parser, cross-references the results into a contract report, and returns structured JSON plus a high-density Markdown summary — all in roughly 1.5k–3k tokens instead of reading entire files. This makes it ideal for LLM-driven code-editing workflows where context window budget is precious.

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

- **Classes** — name, inheritance bases, `start_line`–`end_line` spans, and all methods (sync/async, argument lists, return annotations).
- **Top-level functions** — name, async flag, arguments, return type, line spans.
- **HTTP routes** — detects FastAPI-style decorators (`@app.get`, `@router.post`, etc.) by inspecting decorator AST nodes for calls whose attribute name matches an HTTP method (`get`, `post`, `put`, `delete`, `patch`, `options`, `head`, `websocket`). Extracts the route path, method, router owner, and handler name.
- **Syntax errors** — if `ast.parse()` raises a `SyntaxError`, the file is flagged with `PYTHON_SYNTAX_ERROR` including the line number and message.

### Web Parser (`parsers/web_parser.py`)

Handles three web technologies using specialized libraries:

- **HTML** (via `BeautifulSoup`): Maps every `id` attribute, collects CSS `class` names, `data-*` attributes, `<script src>` references, and `<link href>` stylesheet references.
- **CSS** (via `tinycss2`): Walks the parsed stylesheet AST to extract `--custom-properties` (`:root` variables), `.class` selectors, and `#id` selectors. Handles nested at-rules recursively.
- **JavaScript** (via `tree-sitter-javascript`): Parses the JS source into a concrete syntax tree and walks it to find function declarations/arrow functions, `getElementById` and `querySelector(All)` DOM references, and `fetch()` / `EventSource` API call URLs.

### Config Parser (`parsers/config_parser.py`)

Handles `.yaml`, `.yml`, `.json`, `.toml`, `.ini`, `.cfg`, `.env`, and similar config files. It extracts the top-level keys (up to 40) with their line numbers. For JSON files, it uses `json.loads()` to get dictionary keys; for other formats, it does a lightweight line scan for `key:` patterns.

### Contract Report (`contract.py`)

After all parsers run, `build_contract_report()` cross-references the parsed data to find **broken contracts**:

- **`MISSING_HTML_ID`** — JavaScript queries a `#someId` that doesn't exist in any HTML template.
- **`MISSING_API_ROUTE`** — JavaScript calls `fetch()` or `EventSource` on a URL that has no matching FastAPI route (with support for parameterized route matching like `/items/{item_id}`).
- **`PYTHON_SYNTAX_ERROR`** — Any Python file that failed AST compilation.

The `render_markdown()` function then produces a compact Markdown summary of the entire repo — Python modules with routes, classes, and functions; HTML/CSS/JS maps; config keys; and contract warnings — all formatted for LLM consumption.

## Data Flow

1. **Upload** → Tarball of source tree sent to `POST /parse` on port `8003`.
2. **Extract & Dispatch** → `tarfile` extracts in memory; each file routed to `py_parser`, `web_parser`, or `config_parser` by extension.
3. **Aggregate** → Parsed results collected into a dictionary keyed by language.
4. **Contract Check** → `build_contract_report()` cross-references JS DOM/API calls against HTML IDs and Python routes.
5. **Render** → JSON response with structured data + Markdown summary returned to caller.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure all parsers produce — a tree representation of code structure that enables precise extraction of classes, functions, and routes without executing code. |
| **API** | Application Programming Interface | The service exposes HTTP endpoints; the contract checker validates that frontend API calls match backend routes. |
| **DOM** | Document Object Model | JavaScript's in-memory representation of HTML; the parser tracks `getElementById`/`querySelector` calls to verify DOM references exist. |
| **JSON** | JavaScript Object Notation | The structured output format of the service and one of the config file types parsed. |
| **LLM** | Large Language Model | The consumer of mapper output — Raphael uses the compact Markdown/JSON to understand codebases within tight context windows. |
| **TLD** | Top-Level Domain | Not used here, but noted: the service is purely internal (IP-based), no DNS needed. |
| **venv** | Virtual Environment | Python's isolated package environment; keeps `raphael-mapper` dependencies separate from system Python. |
| **IaC** | Infrastructure as Code | The Ansible playbook (`deploy_mapper.yml`) that automates deployment — part of the homelab's IaC philosophy. |
| **FastAPI** | — | The Python web framework used to build the microservice; its decorator-based routing is also what the parser detects. |
| **tree-sitter** | — | An incremental parsing library used for JavaScript; produces a concrete syntax tree for accurate JS analysis. |
| **tarball** | — | A `.tar.gz` archive; the upload format for sending entire source trees to the mapper in one request. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:44 AM EST.*
