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

- **Classes** with inheritance bases, method signatures (sync/async), argument lists, return annotations, and exact `start_line`–`end_line` spans.
- **Top-level functions** with the same metadata.
- **FastAPI routes** by inspecting decorators for HTTP method calls (`@app.get`, `@router.post`, etc.), capturing the method, path, router owner, handler name, and line number.
- **Syntax errors** — if `ast.parse()` fails, the file is flagged with `PYTHON_SYNTAX_ERROR` including the line number and message.

### Web Parser (`parsers/web_parser.py`)

Handles three languages via specialized libraries:

| Language | Library | Extracts |
|---|---|---|
| **HTML** | `BeautifulSoup` | Element `id`, `class`, `data-*` attributes, `<script src>`, `<link href>` references |
| **CSS** | `tinycss2` | `--custom-properties` (`:root` variables), `.class` selectors, `#id` selectors |
| **JavaScript** | `tree-sitter-javascript` | Function declarations/arrow functions, `getElementById`, `querySelector(All)`, `fetch()`, `EventSource` endpoints |

The JS parser uses tree-sitter to walk the concrete syntax tree, extracting DOM ID references, selector queries, and network call URLs with their line numbers.

### Config Parser (`parsers/config_parser.py`)

A lightweight indexer for configuration files. For `.json` files, it parses the document and extracts top-level keys. For other formats (YAML, `.env`, etc.), it scans for `key: value` patterns at the start of lines (no leading whitespace, not comments), recording the key name and line number. Output is capped at 40 top-level keys per file.

### Contract Engine (`contract.py`)

The contract engine cross-references parsed results to detect frontend–backend mismatches:

1. **HTML ID checks** — Every `getElementById` or `#id` selector in JavaScript is validated against the set of `id` attributes found in HTML templates. Missing IDs produce `MISSING_HTML_ID` warnings.
2. **API route checks** — Every `fetch()` or `EventSource` URL in JavaScript is matched against discovered FastAPI route paths. Parameterized routes (e.g., `/items/{item_id}`) are handled via regex normalization. Unmatched calls produce `MISSING_API_ROUTE` warnings.
3. **Syntax error propagation** — Any Python file with a syntax error is surfaced as a `PYTHON_SYNTAX_ERROR` warning.

The `render_markdown` function then formats everything into a compact Markdown document with sections for contract warnings, Python modules (routes, classes, functions with line ranges), HTML elements, CSS selectors, JavaScript symbols, and config keys — ready for direct injection into an LLM context window.

## Data Flow

```
Tarball Upload → main.py (extract, skip ignored dirs)
    ├── .py files      → py_parser.py   → AST metadata
    ├── .html files    → web_parser.py  → DOM map
    ├── .css files     → web_parser.py  → selector map
    ├── .js files      → web_parser.py  → symbol & fetch map
    └── config files   → config_parser.py → key index
         │
         ▼
    contract.py → cross-reference warnings + Markdown render
         │
         ▼
    JSON response { contract, parsed, markdown }
```

## Key Dependencies

| Package | Purpose |
|---|---|
| `fastapi` / `uvicorn` | HTTP framework and ASGI server |
| `beautifulsoup4` | HTML parsing |
| `tinycss2` | CSS parsing |
| `tree-sitter` + `tree-sitter-javascript` | Incremental JS syntax tree parsing |
| `ast` (stdlib) | Python AST analysis |
| `tarfile` (stdlib) | In-memory tarball extraction |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:35 AM EST.*
