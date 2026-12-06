# Raphael Mapper Parser Architecture

## Overview

`raphael-mapper` is a stateless FastAPI microservice that acts as the inspection engine for Raphael's **Scout & Surgeon** code-editing pipeline. It accepts tarball uploads of source trees, dispatches each file to the appropriate language parser, cross-references the results into a contract report, and returns structured JSON plus a high-density Markdown summary — all in roughly 1.5k–3k tokens instead of reading entire files. The service is designed for multi-file project analysis with minimal context overhead, making it ideal for LLM-driven code editing workflows.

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

- **Classes** with inheritance bases, `start_line`–`end_line` spans, and all methods (including `async` detection and argument lists).
- **Top-level functions** with signatures, return annotations, and line spans.
- **FastAPI/Flask routes** by inspecting decorators for HTTP method calls (`@app.get`, `@router.post`, etc.), capturing the method, path, router owner, handler name, and line number.
- **Syntax errors** — if a file fails `ast.parse`, the error is captured as `PYTHON_SYNTAX_ERROR` with the offending line.

### Web Parser (`parsers/web_parser.py`)

Handles three web technologies using specialized libraries:

| Language | Library | Extracts |
|---|---|---|
| **HTML** | `BeautifulSoup` | Element `id`, `class`, `data-*` attributes, `<script src>`, `<link href>` references |
| **CSS** | `tinycss2` | `--custom-properties` (`:root` variables), `.class` selectors, `#id` selectors |
| **JavaScript** | `tree-sitter-javascript` | Function declarations/arrow functions, `getElementById`, `querySelector(All)`, `fetch()`, `EventSource` endpoints |

### Config Parser (`parsers/config_parser.py`)

Indexes top-level keys from `.json` and YAML-like config files. For JSON, it parses the document and lists dictionary keys. For other formats, it scans for `key: value` patterns at the top indentation level, recording the key name and line number. Results are capped at 40 keys per file.

### Contract Builder (`contract.py`)

The contract module cross-references parsed results to detect mismatches:

1. **HTML ID checks** — Every `getElementById` or `#id` selector in JavaScript is validated against the set of defined HTML `id` attributes. Missing targets produce `MISSING_HTML_ID` warnings.
2. **API route checks** — Every `fetch()` or `EventSource` URL in JavaScript is matched against defined FastAPI routes (including parameterized routes like `/items/{item_id}`). Unmatched calls produce `MISSING_API_ROUTE` warnings.
3. **Syntax error propagation** — Any Python file with a syntax error is surfaced as a `PYTHON_SYNTAX_ERROR` warning.

The `render_markdown` function then formats all parsed data into a compact Markdown document with sections for contract warnings, Python modules (routes, classes, methods, functions with line ranges), HTML elements, CSS selectors, JavaScript functions, and config keys.

## Data Flow

```
Tarball Upload → main.py (extract & dispatch)
    ├── .py files      → py_parser.py    → AST (classes, functions, routes)
    ├── .html files    → web_parser.py   → DOM (ids, classes, scripts)
    ├── .css files     → web_parser.py   → Selectors & custom properties
    ├── .js files      → web_parser.py   → Functions, DOM queries, fetch calls
    └── .json/.yaml    → config_parser.py → Top-level keys
         │
         ▼
    contract.py → Cross-reference warnings + Markdown rendering
         │
         ▼
    JSON response { contract, parsed, markdown }
```

## How It Is Wired Together

The Ansible playbook `deploy_mapper.yml` handles end-to-end provisioning on `orin-nano`: it creates the `/opt/raphael-mapper` directory, sets up an isolated Python virtual environment, installs dependencies (`fastapi`, `uvicorn`, `beautifulsoup4`, `tinycss2`, `tree-sitter`, `tree-sitter-javascript`), copies the application source, and enables `raphael-mapper.service` under the `raphael` system user. The service listens on port `8003` and is stateless — no database or persistent storage is required. Each request is self-contained: the tarball is parsed, analyzed, and the response returned immediately. The in-memory LRU cache (16 entries) provides short-term reuse for repeated uploads of the same repository without any external cache layer.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:44 UTC.*
