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

- **Classes** with inheritance bases, `start_line`–`end_line` spans, and all methods (sync and async) with argument lists and return annotations.
- **Top-level functions** with the same metadata.
- **HTTP routes** by inspecting decorators for `@app.get`, `@router.post`, etc. (all standard HTTP methods plus `websocket`). Route metadata includes method, path, router owner, handler name, and line number.
- **Syntax errors** — if `ast.parse()` fails, the file is flagged with `PYTHON_SYNTAX_ERROR` including the line number and message.

### Web Parser (`parsers/web_parser.py`)

Handles three web technologies using specialized libraries:

- **HTML** (via `BeautifulSoup`): Maps every `id` attribute, CSS `class` names, `data-*` attributes, `<script src>` references, and `<link href>` stylesheet references.
- **CSS** (via `tinycss2`): Extracts `--custom-properties` (CSS variables defined in `:root`), `.class` selectors, and `#id` selectors by walking the parsed rule tree including nested at-rules.
- **JavaScript** (via `tree-sitter-javascript`): Parses the JS AST to find function declarations/arrow functions, `getElementById` and `querySelector(All)` calls (capturing the DOM ID referenced), and `fetch()` / `EventSource` endpoint URLs.

### Config Parser (`parsers/config_parser.py`)

Handles `.json`, `.yaml`, `.yml`, `.toml`, `.ini`, `.cfg`, `.env`, and similar config files. It extracts the top-level keys (up to 40) with line numbers, plus the total line count. For JSON files it uses `json.loads()`; for other formats it scans for `key:` patterns at the start of lines.

### Contract Report (`contract.py`)

This is the cross-referencing engine. It takes all parsed results and produces **warnings** for broken contracts:

- **`MISSING_HTML_ID`**: JavaScript queries a `#someId` that doesn't exist in any HTML template.
- **`MISSING_API_ROUTE`**: JavaScript calls `fetch()` or `EventSource` to a URL that has no matching FastAPI route (with support for parameterized route matching like `/items/{item_id}`).
- **`PYTHON_SYNTAX_ERROR`**: A Python file failed AST compilation.

The `render_markdown()` function then produces a compact Markdown document listing all Python modules (routes, classes, methods, functions), HTML IDs, CSS variables, JS functions, and contract warnings — the high-density summary that Raphael's LLM consumes.

## Data Flow

1. **Client uploads tarball** → `main.py` extracts files in memory.
2. **File dispatch** → extension-based routing to `py_parser`, `web_parser`, or `config_parser`.
3. **Aggregation** → all parser results collected into a `parsed` dict keyed by language.
4. **Contract check** → `contract.py` cross-references JS DOM queries against HTML IDs, JS fetch URLs against Python routes, and flags syntax errors.
5. **Response** → structured JSON + rendered Markdown returned to the caller.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure all parsers produce — a tree representation of code structure that enables precise extraction of classes, functions, and routes without executing code. |
| **API** | Application Programming Interface | The HTTP interface `raphael-mapper` exposes; also the endpoints it cross-checks JS calls against. |
| **CSS** | Cascading Style Sheets | Parsed to map selectors and custom properties for contract validation. |
| **DOM** | Document Object Model | The in-browser tree of HTML elements; JS `getElementById` calls are checked against it. |
| **FastAPI** | — | The Python web framework used to serve the microservice; its route decorators are specifically detected by the parser. |
| **HTML** | HyperText Markup Language | Parsed for element IDs, classes, and script/style references. |
| **HTTP** | HyperText Transfer Protocol | The protocol for both the service's own endpoints and the routes it discovers in Python code. |
| **IaC** | Infrastructure as Code | The Ansible playbook (`deploy_mapper.yml`) that automates deployment — no manual setup needed. |
| **JSON** | JavaScript Object Notation | The structured output format returned by the service. |
| **LLM** | Large Language Model | The consumer of the mapper's output; the token-efficient summaries let LLMs inspect codebases within context limits. |
| **RAG** | Retrieval-Augmented Generation | The mapper's output feeds into RAG pipelines for code-aware retrieval. |
| **SDK** | Software Development Kit | Not directly used, but the parser libraries (`tinycss2`, `tree-sitter`) serve as SDKs for their respective languages. |
| **systemd** | — | The init system managing `raphael-mapper.service` — handles startup, restarts, and logging. |
| **TLA** | Three-Letter Acronym | This very glossary section's name. |
| **venv** | Virtual Environment | Python's isolated package environment at `/opt/raphael-mapper` preventing dependency conflicts. |
| **YAML** | YAML Ain't Markup Language | Config format parsed by `config_parser.py` alongside TOML, JSON, and INI. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:28 AM EST.*
