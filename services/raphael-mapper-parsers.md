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

The FastAPI application is initialized with the title *"Raphael AST Repo & Web Contract Mapper"* (version 1.0.0). It accepts tarball uploads via `UploadFile`, extracts the archive in memory using `tarfile`, and iterates over each file. Files in ignored directories (`.git`, `__pycache__`, `venv`, `.venv`, `node_modules`, `.pytest_cache`) are skipped. Each remaining file is routed to the correct parser based on its extension, and results are aggregated into a structured dictionary.

### Python Parser (`parsers/py_parser.py`)

Uses Python's stdlib `ast` module to parse `.py` files. It extracts:

- **Classes** with inheritance bases, `start_line`–`end_line` spans, and all methods (sync and async) with argument lists and return annotations.
- **Top-level functions** with the same metadata.
- **FastAPI routes** by inspecting decorators for HTTP method calls (`@app.get`, `@router.post`, etc.), capturing the method, path, router owner, handler name, and line number.
- **Syntax errors** — if `ast.parse()` fails, the file is flagged with `PYTHON_SYNTAX_ERROR` including the line and message.

### Web Parser (`parsers/web_parser.py`)

Handles three web technologies using specialized libraries:

- **HTML** (via `BeautifulSoup`): Maps element `id`, `class`, `data-*` attributes, `<script src>` references, and `<link href>` stylesheet references.
- **CSS** (via `tinycss2`): Extracts `--custom-properties` (`:root` variables), `.class` selectors, and `#id` selectors from qualified rules and at-rules.
- **JavaScript** (via `tree-sitter-javascript`): Maps function declarations and arrow functions, `getElementById` / `querySelector(All)` DOM references, and `fetch()` / `EventSource` API endpoint calls.

### Config Parser (`parsers/config_parser.py`)

Parses `.json`, `.yaml`, `.yml`, `.toml`, `.ini`, `.cfg`, `.env`, and similar config files. For JSON, it loads the document and extracts top-level keys. For other formats, it scans line-by-line for `key: value` patterns, recording the key name and line number. Output is capped at 40 top-level keys per file.

### Contract Report (`contract.py`)

This is the cross-referencing engine. `build_contract_report()` takes all parsed results and performs three checks:

1. **JS DOM IDs vs. HTML IDs** — Every `getElementById` or `#id` selector in JavaScript is validated against the set of `id` attributes found in HTML templates. Missing references produce `MISSING_HTML_ID` warnings.
2. **JS fetch/EventSource vs. FastAPI routes** — Every API endpoint called in JavaScript is matched against discovered FastAPI route paths, including parameterized routes like `/items/{item_id}`. Unmatched calls produce `MISSING_API_ROUTE` warnings.
3. **Python syntax errors** — Any file that failed AST compilation is surfaced as a `PYTHON_SYNTAX_ERROR` warning.

The `render_markdown()` function then produces a human-readable Markdown summary with sections for contract warnings, Python modules (routes, classes, methods, functions with line spans), and web assets.

## Data Flow

1. **Upload** → Tarball of source tree sent to `POST /map`.
2. **Extract & Dispatch** → Each file routed to `py_parser`, `web_parser`, or `config_parser` by extension.
3. **Aggregate** → Parser results collected into a unified dictionary.
4. **Contract Check** → `build_contract_report()` cross-references JS↔HTML and JS↔Python routes.
5. **Render** → JSON response with structured data + Markdown summary returned to caller.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure produced by `py_parser.py` — a tree representation of source code that enables precise extraction of classes, functions, and routes without executing code. |
| **API** | Application Programming Interface | The contract between frontend JS `fetch()` calls and backend FastAPI routes — the contract report validates this linkage. |
| **DOM** | Document Object Model | The browser's in-memory tree of HTML elements; JS `getElementById` queries are checked against actual HTML IDs. |
| **CLI** | Command-Line Interface | Not directly used by mapper, but the service is invoked programmatically by Raphael's pipeline rather than interactively. |
| **venv** | Virtual Environment | An isolated Python environment at `/opt/raphael-mapper` preventing dependency conflicts with other services on `orin-nano`. |
| **IaC** | Infrastructure as Code | The `deploy_mapper.yml` Ansible playbook is IaC — the entire service deployment is declaratively defined and reproducible. |
| **JSON** | JavaScript Object Notation | The structured output format returned by the mapper, consumed by Raphael's LLM pipeline. |
| **YAML** | YAML Ain't Markup Language | A config format parsed by `config_parser.py`; also the format of Ansible playbooks. |
| **TTL** | Time To Live | Not used by mapper itself (it's stateless), but relevant to other homelab services like DNS and caching layers. |
| **OOM** | Out Of Memory | A risk when parsing large tarballs in memory; the service's stateless design and file-size awareness help mitigate this. |
| **FastAPI** | — | The async Python web framework powering the mapper's HTTP endpoint; its decorator-based routing is what `py_parser.py` inspects. |
| **tree-sitter** | — | An incremental parsing library used for JavaScript; produces a concrete syntax tree faster and more robustly than regex-based approaches. |
| **BeautifulSoup** | — | An HTML parsing library used to extract DOM structure from HTML files without executing JavaScript. |
| **tinycss2** | — | A CSS parsing library used to extract selectors and custom properties from stylesheets. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:47 PM EST.*
