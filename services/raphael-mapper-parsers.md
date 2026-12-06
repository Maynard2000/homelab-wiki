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

- **Classes** with inheritance bases, `start_line`–`end_line` spans, and all methods (sync and async) with argument lists and return annotations.
- **Top-level functions** with the same metadata.
- **FastAPI/Flask routes** by inspecting decorators for HTTP method attributes (`get`, `post`, `put`, `delete`, `patch`, `options`, `head`, `websocket`), capturing the method, path, router owner, handler name, and line number.
- **Syntax errors** — if `ast.parse` fails, the file is flagged with `PYTHON_SYNTAX_ERROR` including the line and message.

### Web Parser (`parsers/web_parser.py`)

Handles three web technologies using specialized libraries:

| Technology | Library | Extracts |
|---|---|---|
| **HTML** | `BeautifulSoup` (html.parser) | Element `id` attributes, `class` values, `data-*` attributes, `<script src>` references, `<link href>` stylesheet references |
| **CSS** | `tinycss2` | `--custom-properties` (`:root` variables), `.class` selectors, `#id` selectors |
| **JavaScript** | `tree-sitter-javascript` | Function declarations/arrow functions, `getElementById` calls, `querySelector(All)` calls, `fetch()` URLs, `EventSource` endpoints |

The JavaScript parser uses tree-sitter for robust AST walking, extracting DOM ID references and fetch/EventSource endpoint URLs with line numbers.

### Config Parser (`parsers/config_parser.py`)

Indexes configuration and data files:

- **JSON files** — Parses and extracts top-level keys.
- **YAML/other** — Line-by-line scan for top-level `key:` patterns (non-indented, non-comment lines containing a colon), recording the key name and line number.

Returns the file path, total line count, and up to 40 top-level keys.

### Contract Builder (`contract.py`)

The contract module cross-references parsed results to detect mismatches:

1. **HTML ID checks** — Every `getElementById` or `#id` selector in JavaScript is validated against the set of `id` attributes found in HTML templates. Missing IDs produce `MISSING_HTML_ID` warnings.
2. **API route checks** — Every `fetch()` or `EventSource` URL in JavaScript is matched against FastAPI routes discovered in Python files. Parameterized routes (e.g., `/items/{item_id}`) are handled via regex normalization. Unmatched endpoints produce `MISSING_API_ROUTE` warnings.
3. **Syntax error propagation** — Any Python file with a syntax error is surfaced as a `PYTHON_SYNTAX_ERROR` warning.

The `render_markdown` function then formats the full parsed output into a compact Markdown document with sections for contract warnings, Python modules (routes, classes, methods, functions with line ranges), HTML elements, CSS selectors, JavaScript functions, and config keys — optimized for direct injection into an LLM context window.

## Data Flow

```
Tarball Upload → main.py (extract, skip ignored dirs)
    ├── .py files      → py_parser.py      → classes, functions, routes
    ├── .html files    → web_parser.py     → ids, classes, scripts, stylesheets
    ├── .css files     → web_parser.py     → vars, selectors
    ├── .js files      → web_parser.py     → functions, DOM refs, fetches
    ├── .json/.yaml    → config_parser.py  → top-level keys
    └── All results    → contract.py       → cross-reference warnings + Markdown
```

The entire pipeline is synchronous and stateless — no database, no persistent storage. Each request is self-contained: upload a tarball, receive structured analysis. The LRU cache (16 entries) provides a lightweight optimization for repeated uploads of the same repository without introducing statefulness concerns.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 19:47 UTC.*
