# Raphael Mapper Parser Architecture

## Overview

`raphael-mapper` is a stateless FastAPI microservice that serves as the inspection engine for Raphael's **Scout & Surgeon** code-editing pipeline. It accepts tarball uploads of source trees, dispatches each file to the appropriate language parser, cross-references the results into a contract report, and returns structured JSON plus a high-density Markdown summary — all in roughly 1.5k–3k tokens instead of reading entire files. The service is designed for multi-file project analysis with minimal context overhead, making it ideal for LLM-driven code editing workflows.

## Deployment & Service Specs

| Attribute | Value |
|---|---|
| **Target Host** | `orin-nano` (`192.168.1.116`) |
| **Port** | `8003` |
| **Install Directory** | `/opt/raphael-mapper` (isolated Python `venv`) |
| **System User** | `raphael` (unprivileged, `nologin`) |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |

The service runs under a dedicated unprivileged system account with no login shell, managed by systemd. Deployment is fully automated via the `deploy_mapper.yml` Ansible playbook, which provisions the virtual environment, installs dependencies, and enables the systemd unit on `orin-nano`. A quick health check confirms the service is live:

```bash
curl -s "http://192.168.1.116:8003/health"
```

## Component Breakdown

### Application Entry Point (`main.py`)

The FastAPI application is initialized with the title "Raphael AST Repo & Web Contract Mapper" (version 1.0.0). It accepts tarball uploads via `UploadFile`, extracts the archive in memory using `tarfile`, and iterates over each file. Files in ignored directories (`.git`, `__pycache__`, `venv`, `.venv`, `node_modules`, `.pytest_cache`, `.mypy_cache`, and any dot-prefixed directory) are skipped via the `_should_skip` function. Parsed results are cached in an LRU `OrderedDict` capped at 16 entries, keyed by a hash of the uploaded content.

The response payload includes three sections:

- **`contract`** — Defined HTML IDs, defined API routes, and contract warnings (mismatches between frontend and backend).
- **`parsed`** — Structured per-file AST/DOM/config metadata.
- **`markdown`** — High-density symbol and line-range map formatted for direct LLM context injection.

### Python Parser (`parsers/py_parser.py`)

Uses Python's stdlib `ast` module to parse `.py` files. It extracts:

- **Classes** with inheritance bases, method signatures (sync/async), argument lists, return types, and exact `start_line`–`end_line` spans.
- **Top-level functions** with the same metadata.
- **FastAPI routes** by inspecting decorators for HTTP method calls (`@app.get`, `@router.post`, etc.), capturing the method, path, router owner, handler name, and line number.
- **Syntax errors** — if a file fails `ast.parse`, the error is captured as `PYTHON_SYNTAX_ERROR` with the offending line number and message.

### Web Parser (`parsers/web_parser.py`)

Handles three languages via specialized libraries:

| Language | Library | Extracts |
|---|---|---|
| **HTML** | `BeautifulSoup` | Element `id`, `class`, `data-*` attributes, `<script src>`, `<link href>` references |
| **CSS** | `tinycss2` | `--custom-properties` (`:root` variables), `.class` selectors, `#id` selectors |
| **JavaScript** | `tree-sitter-javascript` | Function declarations/arrow functions, `getElementById`, `querySelector(All)`, `fetch()`, `EventSource` endpoints |

The JS parser uses tree-sitter for robust AST walking, extracting DOM ID references and fetch/EventSource URLs with line numbers for contract cross-referencing.

### Config Parser (`parsers/config_parser.py`)

Indexes top-level keys from configuration files:

- **JSON files** — parses the document and extracts top-level dictionary keys.
- **YAML/other** — line-by-line scan for `key:` patterns at the top indentation level, skipping comments. Returns up to 40 keys with line numbers.

### Contract Engine (`contract.py`)

The contract builder cross-references parsed results to detect mismatches:

1. **HTML ID ↔ JS DOM references** — flags `MISSING_HTML_ID` when JavaScript queries an element ID that doesn't exist in any HTML template.
2. **JS fetch/EventSource ↔ FastAPI routes** — flags `MISSING_API_ROUTE` when a frontend call targets a URL with no matching backend route. Uses parameterized matching (e.g., `/items/{item_id}` matches `/items/42`).
3. **Python syntax errors** — surfaces any `PYTHON_SYNTAX_ERROR` from the parser.

The `render_markdown` function produces a compact symbol map with contract warnings at the top, followed by per-module sections listing routes, classes, methods, and functions with line ranges — optimized for LLM context windows.

## Data Flow

```
Tarball Upload → main.py (extract, skip ignored dirs)
    ├── .py files → py_parser.py → classes, functions, routes, syntax errors
    ├── .html files → web_parser.parse_html → ids, classes, scripts, stylesheets
    ├── .css files → web_parser.parse_css → vars, selectors
    ├── .js files → web_parser.parse_js → functions, dom_ids, fetches
    └── config files → config_parser.py → top_keys
         ↓
    contract.py → build_contract_report (cross-reference warnings)
         ↓
    Response JSON: { contract, parsed, markdown }
```

## Key Dependencies

| Package | Purpose |
|---|---|
| `fastapi` | HTTP framework and request handling |
| `beautifulsoup4` | HTML parsing |
| `tinycss2` | CSS parsing |
| `tree-sitter` + `tree-sitter-javascript` | JavaScript AST parsing |
| `uvicorn` | ASGI server (implied by FastAPI deployment) |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 07:49 AM EST.*
