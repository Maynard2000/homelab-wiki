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

- **Classes** with inheritance bases, `start_line`–`end_line` spans, and all methods (including `async` detection and argument lists).
- **Top-level functions** with signatures, return types, and line spans.
- **FastAPI routes** by inspecting decorators for HTTP method calls (`@app.get`, `@router.post`, etc.), capturing the method, path, router owner, handler name, and line number.
- **Syntax errors** — if `ast.parse` fails, the file is flagged with `PYTHON_SYNTAX_ERROR` including the line number and message.

### Web Parser (`parsers/web_parser.py`)

Handles three languages using specialized libraries:

| Language | Library | Extracts |
|---|---|---|
| **HTML** | `BeautifulSoup` | Element `id`, `class`, `data-*` attributes, `<script src>`, `<link href>` references |
| **CSS** | `tinycss2` | `--custom-properties` (`:root` variables), `.class` selectors, `#id` selectors |
| **JavaScript** | `tree-sitter-javascript` | Function declarations/arrow functions, `getElementById`, `querySelector(All)`, `fetch()`, `EventSource` endpoints |

The JS parser uses tree-sitter for proper AST walking rather than regex, enabling accurate extraction of DOM queries and network calls with line numbers.

### Config Parser (`parsers/config_parser.py`)

Indexes top-level keys from configuration files:

- **JSON files** — parsed via `json.loads`, top-level dict keys extracted.
- **YAML/other** — line-by-line scan for `key: value` patterns at the root indentation level, capturing the key name and line number.

Results are capped at 40 keys per file to keep output compact.

### Contract Builder (`contract.py`)

The contract module cross-references parsed results to detect mismatches:

1. **`MISSING_HTML_ID`** — JavaScript `getElementById` or `#id` selectors that reference IDs not present in any HTML template.
2. **`MISSING_API_ROUTE`** — JavaScript `fetch()` or `EventSource` calls targeting URLs with no matching FastAPI route (supports parameterized route matching like `/items/{item_id}`).
3. **`PYTHON_SYNTAX_ERROR`** — Any Python file that failed AST compilation.

The `render_markdown` function produces a structured Markdown document with sections for contract warnings, Python modules (routes, classes, methods with line ranges), HTML elements, CSS selectors, and JavaScript functions — formatted for direct injection into an LLM context window.

## Data Flow

```
Tarball Upload → main.py (extract, skip ignored dirs)
    ├── .py files      → py_parser.parse_python()
    ├── .html files    → web_parser.parse_html()
    ├── .css files     → web_parser.parse_css()
    ├── .js files      → web_parser.parse_js()
    └── .json/.yaml    → config_parser.parse_config()
            ↓
    contract.build_contract_report()  ← cross-reference JS↔HTML, JS↔Python
            ↓
    contract.render_markdown()        ← LLM-ready summary
            ↓
    JSON response: { contract, parsed, markdown }
```

## Key Dependencies

| Package | Purpose |
|---|---|
| `fastapi` | HTTP framework and request handling |
| `beautifulsoup4` | HTML parsing |
| `tinycss2` | CSS parsing |
| `tree-sitter` + `tree-sitter-javascript` | JavaScript AST parsing |

All dependencies are installed into the isolated `/opt/raphael-mapper` venv by the Ansible playbook, keeping the service self-contained on `orin-nano` without polluting the system Python environment.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 23:41 UTC.*
