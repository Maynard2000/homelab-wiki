# Raphael Mapper Parser Architecture

## Overview

`raphael-mapper` is a stateless FastAPI microservice that parses source repositories on the fly into an Abstract Syntax Tree (AST), Web Contract Map, and Config Key Map. It serves as the inspection engine for Raphael's **Scout & Surgeon** code-editing pipeline, enabling multi-file project analysis using approximately 1.5k–3k tokens instead of reading entire files. The service accepts tarball uploads of source trees, dispatches each file to the appropriate language parser, cross-references the results into a contract report, and returns both structured JSON and a high-density Markdown summary ready for LLM context injection.

## Deployment & Service Specs

| Attribute | Value |
|---|---|
| **Target Host** | `orin-nano` (`192.168.1.116`) |
| **Port** | `8003` |
| **Install Directory** | `/opt/raphael-mapper` (isolated Python `venv`) |
| **System User** | `raphael` (unprivileged, `nologin`) |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |

The service runs under a dedicated unprivileged system account and is managed by systemd. Deployment is fully automated via the `deploy_mapper.yml` Ansible playbook, which provisions the virtual environment, installs dependencies, and enables the systemd unit on `orin-nano`.

## Component Breakdown

### Application Entry Point (`main.py`)

The FastAPI application is initialized with the title "Raphael AST Repo & Web Contract Mapper" (version 1.0.0). It accepts tarball uploads via `UploadFile`, extracts the archive in memory using `tarfile`, and iterates over each file. Files in ignored directories (`.git`, `__pycache__`, `venv`, `.venv`, `node_modules`, `.pytest_cache`, `.mypy_cache`, and any dot-prefixed directory) are skipped. Parsed results are cached in an LRU `OrderedDict` capped at 16 entries, keyed by a hash of the uploaded content.

The response payload includes three sections:

- **`contract`** — Defined HTML IDs, defined API routes, and contract warnings (mismatches between frontend and backend).
- **`parsed`** — Structured per-file AST/DOM/config metadata.
- **`markdown`** — High-density symbol and line-range map formatted for direct LLM context injection.

### Python Parser (`parsers/py_parser.py`)

Uses Python's stdlib `ast` module to parse `.py` files. It extracts:

- **Classes** with inheritance bases, `start_line`–`end_line` spans, and all methods (sync and async) with argument lists and return annotations.
- **Top-level functions** with the same metadata.
- **FastAPI routes** by inspecting decorators for HTTP method calls (`get`, `post`, `put`, `delete`, `patch`, `options`, `head`, `websocket`), capturing the method, path, router owner, handler name, and line number.
- **Syntax errors** — if a file fails `ast.parse`, a `PYTHON_SYNTAX_ERROR` is flagged with the line number and message.

### Web Parser (`parsers/web_parser.py`)

Handles three languages via specialized libraries:

| Language | Library | Extracts |
|---|---|---|
| **HTML** | `BeautifulSoup` | Element `id` attributes (with tag name and line), `class` values, `data-*` attributes, `<script src>` references, `<link href>` stylesheet references |
| **CSS** | `tinycss2` | `--custom-properties` (`:root` variables), `.class` selectors, `#id` selectors |
| **JavaScript** | `tree-sitter-javascript` | Function declarations and arrow functions, `getElementById` calls, `querySelector`/`querySelectorAll` calls, `fetch()` and `EventSource` endpoint URLs |

### Config Parser (`parsers/config_parser.py`)

Indexes top-level keys from configuration files. For JSON files, it parses the structure and lists dictionary keys. For other formats (YAML, INI-style), it scans for top-level `key:` patterns, recording the key name and line number. Output is capped at 40 keys per file.

### Contract Engine (`contract.py`)

The contract module cross-references parsed results to detect integration mismatches:

1. **HTML ID Validation** — Every `getElementById` or `#id` selector in JavaScript is checked against the set of `id` attributes found in HTML templates. Missing IDs produce `MISSING_HTML_ID` warnings.
2. **API Route Validation** — Every `fetch()` or `EventSource` URL in JavaScript is matched against FastAPI route paths discovered in Python files. Parameterized routes (e.g., `/items/{item_id}`) are handled via regex normalization. Unmatched endpoints produce `MISSING_API_ROUTE` warnings.
3. **Syntax Error Propagation** — Any `PYTHON_SYNTAX_ERROR` from the Python parser is surfaced in the contract report.

The `render_markdown` function formats the full parsed output into a structured Markdown document with sections for contract warnings, Python modules (routes, classes, methods with line ranges), and other parsed artifacts.

## Data Flow

```
Tarball Upload → main.py (extract & filter)
    ├── .py files → py_parser.py → AST (classes, functions, routes)
    ├── .html files → web_parser.parse_html() → DOM metadata
    ├── .css files → web_parser.parse_css() → selectors & variables
    ├── .js files → web_parser.parse_js() → functions, DOM refs, fetches
    └── config files → config_parser.py → top-level keys
            ↓
    contract.py → cross-reference & warnings
            ↓
    Response: { contract, parsed, markdown }
```

## Quick Verification

```bash
curl -s "http://192.168.1.116:8003/health"
```

This confirms the service is running and responsive on `orin-nano`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:55 UTC.*
