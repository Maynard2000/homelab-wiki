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

- **Classes** with inheritance bases, method signatures (sync/async), argument lists, return types, and exact `start_line`–`end_line` spans.
- **Top-level functions** with the same metadata.
- **FastAPI routes** by inspecting decorators for HTTP method calls (`@app.get`, `@router.post`, etc.), capturing the method, path, router owner, handler name, and line number.
- **Syntax errors** — if a file fails `ast.parse`, a `PYTHON_SYNTAX_ERROR` is flagged with the offending line and message.

### Web Parser (`parsers/web_parser.py`)

Handles three languages via specialized libraries:

| Language | Library | Extracts |
|---|---|---|
| **HTML** | `BeautifulSoup` | Element `id`, `class`, `data-*` attributes, `<script src>`, `<link href>` references |
| **CSS** | `tinycss2` | `--custom-properties` (`:root` variables), `.class` selectors, `#id` selectors |
| **JavaScript** | `tree-sitter-javascript` | Function declarations/arrow functions, `getElementById`, `querySelector(All)`, `fetch()`, `EventSource` endpoints |

The JS parser uses `tree-sitter` for proper AST-level analysis rather than regex, walking the syntax tree to find function declarations, DOM queries, and network calls with byte-accurate source extraction.

### Config Parser (`parsers/config_parser.py`)

Indexes top-level keys from configuration files:

- **JSON files** — parsed with `json.loads`, extracting dictionary keys.
- **YAML/other** — line-by-line scan for `key:` patterns at the top level (no indentation, not comments), recording the key name and line number.

Returns the file path, total line count, and up to 40 top-level keys.

### Contract Engine (`contract.py`)

Cross-references parsed results to detect mismatches:

1. **HTML ID ↔ JS DOM queries** — Every `getElementById` or `#id` selector in JS is checked against the set of IDs found in HTML. Missing targets produce `MISSING_HTML_ID` warnings.
2. **JS fetch/EventSource ↔ FastAPI routes** — Every API call URL in JS is normalized (template expressions like `${id}` become `{param}`, query strings stripped) and matched against discovered FastAPI route paths, including parameterized route patterns. Unmatched calls produce `MISSING_API_ROUTE` warnings.
3. **Python syntax errors** — Surfaced directly as `PYTHON_SYNTAX_ERROR` warnings.

The `render_markdown` function then formats everything into a compact Markdown document with sections for contract warnings, Python modules (routes, classes, methods with line ranges), and other parsed metadata — ready for direct injection into an LLM context window.

## Data Flow

```
Tarball Upload → main.py (extract, skip ignored dirs)
    ├── .py files      → py_parser.py   → classes, functions, routes, syntax errors
    ├── .html files    → web_parser.py  → ids, classes, scripts, stylesheets
    ├── .css files     → web_parser.py  → vars, selectors
    ├── .js files      → web_parser.py  → functions, DOM queries, fetches
    └── config files   → config_parser.py → top-level keys
         ↓
    contract.py → build_contract_report() → cross-reference warnings
         ↓
    contract.py → render_markdown() → LLM-ready summary
         ↓
    JSON response { contract, parsed, markdown }
```

## How It's Wired Together

The Ansible playbook (`deploy_mapper.yml`) handles end-to-end provisioning on `orin-nano`:

1. Creates the `raphael` system user (unprivileged, `nologin` shell).
2. Sets up `/opt/raphael-mapper` with an isolated Python virtual environment.
3. Installs dependencies: `fastapi`, `uvicorn`, `beautifulsoup4`, `tinycss2`, `tree-sitter`, `tree-sitter-javascript`.
4. Deploys the application source files (`main.py`, `contract.py`, `parsers/`).
5. Enables and starts `raphael-mapper.service` under systemd, binding to port `8003`.

The service is entirely stateless — no database, no persistent storage. Each request is self-contained: upload a tarball, get back structured analysis. The in-memory LRU cache (16 entries) provides short-term deduplication for repeated uploads of the same content, but nothing survives a restart.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 05:42 AM EST.*
