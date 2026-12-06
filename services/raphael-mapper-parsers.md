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

- **Classes** with inheritance bases, `start_line`–`end_line` spans, and all methods (sync/async, argument lists, return annotations).
- **Top-level functions** with the same metadata.
- **FastAPI routes** by inspecting decorators for HTTP method calls (`@app.get`, `@router.post`, etc.), capturing the method, path, router owner, handler name, and line number.
- **Syntax errors** are caught and flagged as `PYTHON_SYNTAX_ERROR` rather than crashing the parse.

### Web Parser (`parsers/web_parser.py`)

Handles three languages via specialized libraries:

| Language | Library | Extracts |
|---|---|---|
| **HTML** | `BeautifulSoup` | Element `id`, `class`, `data-*` attributes, `<script src>`, `<link href>` references |
| **CSS** | `tinycss2` | `--custom-properties` (`:root` variables), `.class` selectors, `#id` selectors |
| **JavaScript** | `tree-sitter-javascript` | Function declarations/arrow functions, `getElementById`, `querySelector(All)`, `fetch()`, `EventSource` endpoints |

The JS parser uses `tree-sitter` to build a concrete syntax tree, then walks nodes to find DOM queries and network calls — capturing the referenced ID or URL and the source line.

### Config Parser (`parsers/config_parser.py`)

A lightweight indexer for configuration and data files. For `.json` files, it extracts top-level keys via `json.loads`. For all other files (YAML, TOML, `.env`, etc.), it scans line-by-line for `key: value` patterns, recording the key name and line number. Output is capped at 40 top-level keys per file.

### Contract Builder (`contract.py`)

This module cross-references all parsed results to detect mismatches:

1. **HTML ID ↔ JS DOM queries** — If JavaScript calls `getElementById("foo")` but no HTML element has `id="foo"`, a `MISSING_HTML_ID` warning is emitted.
2. **JS fetch/EventSource ↔ FastAPI routes** — If JavaScript calls `fetch("/api/items")` but no Python route defines that path, a `MISSING_API_ROUTE` warning is emitted. Parameterized routes (e.g., `/items/{item_id}`) are matched via regex.
3. **Python syntax errors** — Any file that fails AST compilation produces a `PYTHON_SYNTAX_ERROR` warning.

The `render_markdown` function then formats everything into a compact Markdown document with sections for contract warnings, Python modules (routes, classes, functions with line ranges), HTML elements, CSS selectors, JavaScript symbols, and config keys — ready for direct injection into an LLM context window.

## Data Flow

```
Tarball Upload → main.py (extract, skip ignored dirs)
    ├── .py files      → py_parser.parse_python()
    ├── .html files    → web_parser.parse_html()
    ├── .css files     → web_parser.parse_css()
    ├── .js files      → web_parser.parse_js()
    └── other files    → config_parser.parse_config()
            ↓
    contract.build_contract_report(parsed)
            ↓
    contract.render_markdown(parsed, contract)
            ↓
    JSON Response { contract, parsed, markdown }
```

## Key Dependencies

| Package | Role |
|---|---|
| `fastapi` / `uvicorn` | HTTP framework and ASGI server |
| `beautifulsoup4` | HTML parsing |
| `tinycss2` | CSS parsing |
| `tree-sitter` + `tree-sitter-javascript` | JavaScript AST parsing |
| Python stdlib `ast` | Python source parsing |
| Python stdlib `tarfile` | In-memory tarball extraction |

The service is entirely self-contained within its `/opt/raphael-mapper` virtual environment, has no database or persistent state, and scales horizontally by spinning up additional instances behind a load balancer if needed.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 17:41 UTC.*
