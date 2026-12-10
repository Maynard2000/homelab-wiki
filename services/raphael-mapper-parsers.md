# Raphael Mapper Parser Architecture

## Overview

`raphael-mapper` is a stateless FastAPI microservice that serves as the **inspection engine** for Raphael's code-editing pipeline. It accepts tarball uploads of entire source trees, dispatches each file to the appropriate language parser, cross-references the results into a contract report, and returns structured JSON plus a high-density Markdown summary — all in roughly 1.5k–3k tokens instead of reading entire files. The service is designed for multi-file project analysis with minimal context overhead, making it ideal for LLM-driven code-editing workflows.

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

The FastAPI application is initialized with the title *"Raphael AST Repo & Web Contract Mapper"* (version 1.0.0). It accepts tarball uploads via `UploadFile`, extracts the archive in memory using `tarfile`, and iterates over each file. Files in ignored directories (`.git`, `__pycache__`, `venv`, `.venv`, `node_modules`, `.pytest_cache`) are skipped. Each file is dispatched to the correct parser based on its extension, and results are aggregated into a structured dictionary.

### Python Parser (`py_parser.py`)

Uses Python's built-in `ast` module to parse `.py` files. It extracts:

- **Classes** — name, base classes, line range, and all methods (with argument lists, return types, and async flags)
- **Functions** — top-level functions with the same detail
- **Routes** — detects FastAPI-style decorators (`@app.get`, `@router.post`, etc.) by inspecting decorator AST nodes for HTTP method calls, extracting the route path and handler name

If a file has a syntax error, the parser captures the error message and line number rather than crashing.

### Web Parser (`web_parser.py`)

Handles three web technologies using specialized libraries:

- **HTML** — parsed via `BeautifulSoup`; extracts element IDs, CSS classes, `data-*` attributes, `<script>` sources, and `<link>` stylesheets
- **CSS** — parsed via `tinycss2`; extracts custom properties (`--vars`), class selectors, and ID selectors from qualified and at-rules
- **JavaScript** — parsed via `tree-sitter` with the `tree_sitter_javascript` grammar; walks the AST to find function declarations, `getElementById`/`querySelector` DOM references, and `fetch`/`EventSource` API calls with their URLs and line numbers

### Config Parser (`config_parser.py`)

A lightweight parser for `.json` and YAML-style config files. For JSON, it loads the file and extracts top-level keys. For YAML, it scans for top-level `key: value` lines (non-indented, non-comment). Returns the file path, line count, and up to 40 top-level keys.

### Contract Builder (`contract.py`)

The contract module cross-references all parsed results to detect inconsistencies:

- **MISSING_HTML_ID** — JavaScript queries a `#id` that doesn't exist in any HTML template
- **MISSING_API_ROUTE** — JavaScript calls `fetch()` or `EventSource` to a URL that has no matching FastAPI route (with support for parameterized routes like `/items/{item_id}`)
- **PYTHON_SYNTAX_ERROR** — any Python file that failed to parse

The `render_markdown()` function produces a compact Markdown report listing all contract warnings, Python modules (routes, classes, methods, functions), HTML structure, CSS variables/selectors, and JavaScript functions/DOM references/fetch calls.

## Data Flow

1. **Upload** → Tarball received at the FastAPI endpoint
2. **Extract** → `tarfile` unpacks in memory; ignored directories are filtered
3. **Dispatch** → Each file routed to `parse_python`, `parse_html`, `parse_css`, `parse_js`, or `parse_config` by extension
4. **Aggregate** → Results collected into a `parsed` dict keyed by language
5. **Contract** → `build_contract_report()` cross-references HTML IDs, API routes, and syntax errors
6. **Render** → JSON response returned with both structured data and Markdown summary

## Key Dependencies

- `fastapi` / `uvicorn` — HTTP framework and ASGI server
- `beautifulsoup4` — HTML parsing
- `tinycss2` — CSS parsing
- `tree-sitter` + `tree-sitter-javascript` — JavaScript AST parsing
- `tarfile` (stdlib) — archive extraction

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:15 PM EST.*
