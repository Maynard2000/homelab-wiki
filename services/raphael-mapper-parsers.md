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

- **Classes** with inheritance bases, `start_line`–`end_line` spans, and all methods (sync/async) with argument lists and return annotations.
- **Top-level functions** with the same metadata.
- **FastAPI routes** by inspecting decorators for HTTP method calls (`@app.get`, `@router.post`, etc.), capturing the path, method, router owner, and handler name.
- **Syntax errors** — if `ast.parse()` fails, the file is flagged with `PYTHON_SYNTAX_ERROR` including the line number and message.

### Web Parser (`parsers/web_parser.py`)

Handles three web technologies using specialized libraries:

- **HTML** (via `BeautifulSoup`): Maps every `id="..."`, `class="..."`, `data-*` attribute, `<script src>` references, and `<link href>` stylesheet references.
- **CSS** (via `tinycss2`): Extracts `--custom-properties` (`:root` variables), `.class` selectors, and `#id` selectors from qualified rules and at-rules.
- **JavaScript** (via `tree-sitter-javascript`): Walks the JS AST to find function declarations/arrow functions, `getElementById` and `querySelector(All)` DOM queries, and `fetch()` / `EventSource` API calls with their URL targets.

### Config Parser (`parsers/config_parser.py`)

Parses `.yaml`, `.yml`, `.json`, `.toml`, `.ini`, `.env`, and similar config files. It extracts the top-level keys (up to 40) with line numbers, giving a quick structural overview without dumping full contents.

### Contract Report (`contract.py`)

This is where the cross-referencing magic happens. The `build_contract_report()` function takes all parsed results and checks for broken contracts:

- **`MISSING_HTML_ID`**: JavaScript queries a `#someId` that doesn't exist in any HTML template.
- **`MISSING_API_ROUTE`**: JavaScript calls `fetch('/some/endpoint')` but no matching FastAPI route is defined. URL normalization handles template expressions like `${id}` → `{param}` and matches parameterized routes like `/items/{item_id}`.
- **`PYTHON_SYNTAX_ERROR`**: Any Python file that failed AST compilation.

The `render_markdown()` function then produces a compact Markdown summary of the entire repo — routes, classes, methods, functions, CSS variables, JS fetches — formatted for LLM consumption.

## Data Flow

1. **Upload** → Tarball of source tree arrives at `POST /map`.
2. **Extract & Dispatch** → `tarfile` unpacks in memory; each file routed by extension to `py_parser`, `web_parser`, or `config_parser`.
3. **Aggregate** → All parser results collected into a unified dictionary.
4. **Contract Check** → `build_contract_report()` cross-references JS DOM queries against HTML IDs, JS fetch URLs against FastAPI routes, and flags syntax errors.
5. **Render** → `render_markdown()` produces a token-efficient summary; both JSON and Markdown returned to the caller.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure all parsers produce — a tree representation of code structure that enables programmatic inspection without executing code. |
| **API** | Application Programming Interface | The HTTP interface `raphael-mapper` exposes; also refers to the routes it discovers in Python code. |
| **DOM** | Document Object Model | The browser's tree representation of HTML; JS `getElementById` queries are checked against actual HTML IDs. |
| **JSON** | JavaScript Object Notation | The structured output format returned by the service. |
| **LLM** | Large Language Model | The consumer of mapper output — token-efficient summaries let LLMs inspect repos within context limits. |
| **URL** | Uniform Resource Locator | The endpoint paths that JS `fetch()` calls are validated against FastAPI routes. |
| **YAML** | YAML Ain't Markup Language | A config format parsed by `config_parser.py` for top-level key extraction. |
| **venv** | Virtual Environment | Isolated Python environment at `/opt/raphael-mapper` preventing dependency conflicts. |
| **IaC** | Infrastructure as Code | The Ansible playbook (`deploy_mapper.yml`) that automates full service provisioning. |
| **Tarball** | Tape Archive (`.tar.gz`) | The upload format — a compressed archive of the entire source tree sent in one request. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:31 AM EST.*
