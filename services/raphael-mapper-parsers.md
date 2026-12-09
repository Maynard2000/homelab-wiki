# Raphael Mapper Parser Architecture

## Overview

`raphael-mapper` is a stateless FastAPI microservice that serves as the **inspection engine** for Raphael's Scout & Surgeon code-editing pipeline. It accepts tarball uploads of entire source trees, dispatches each file to the appropriate language parser, cross-references the results into a contract report, and returns structured JSON plus a high-density Markdown summary — all in roughly 1.5k–3k tokens instead of reading entire files. The service is designed for multi-file project analysis with minimal context overhead, making it ideal for LLM-driven code editing workflows.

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

The FastAPI application is initialized with the title *"Raphael AST Repo & Web Contract Mapper"* (version 1.0.0). It accepts tarball uploads via `UploadFile`, extracts the archive in memory using `tarfile`, and iterates over each file. Files in ignored directories (`.git`, `__pycache__`, `venv`, `.venv`, `node_modules`, `.pytest_cache`) are skipped. Each file is routed to the correct parser based on its extension, and the aggregated results are passed to the contract builder and Markdown renderer.

### Python Parser (`py_parser.py`)

Uses Python's built-in `ast` module to parse `.py` files. It extracts:

- **Classes** — name, base classes, line ranges, and all methods (including `async` detection and argument lists)
- **Top-level functions** — name, arguments, return type, line range
- **HTTP routes** — detects decorators like `@app.get("/path")` or `@router.post(...)` by inspecting `ast.Call` nodes whose attribute name matches a known HTTP method (`get`, `post`, `put`, `delete`, `patch`, `options`, `head`, `websocket`). Records the method, path, router owner, handler name, and line number.
- **Syntax errors** — if `ast.parse` fails, the error message and line number are captured rather than crashing.

### Web Parser (`web_parser.py`)

Handles three web file types using specialized libraries:

- **HTML** (via `BeautifulSoup`) — extracts all element IDs, CSS classes, `data-*` attributes, `<script src>` references, and `<link>` stylesheets.
- **CSS** (via `tinycss2`) — walks the rule tree to collect CSS custom properties (`--var`), class selectors, and ID selectors, including nested at-rules.
- **JavaScript** (via `tree-sitter` + `tree_sitter_javascript`) — parses the AST to find function declarations, `getElementById` / `querySelector` DOM references, and `fetch` / `EventSource` API calls with their URLs and HTTP methods.

### Config Parser (`config_parser.py`)

A lightweight parser for `.json` and YAML-style config files. For JSON, it loads the file and lists top-level keys. For YAML/flat configs, it scans for top-level `key:` patterns (non-indented, non-comment lines) and records them with line numbers. Output is capped at 40 keys to keep token counts low.

### Contract Builder (`contract.py`)

The contract builder cross-references all parsed data to find **integration mismatches**:

- **`MISSING_HTML_ID`** — JS code queries a `#id` or `getElementById` that doesn't exist in any parsed HTML template.
- **`MISSING_API_ROUTE`** — JS code calls `fetch()` or `EventSource` on a URL that has no matching FastAPI route. URL normalization strips query params and replaces template expressions like `${id}` with `{param}` for matching against parameterized routes.
- **`PYTHON_SYNTAX_ERROR`** — any Python file that failed to parse is flagged.

The `render_markdown` function then produces a compact Markdown document with sections for contract warnings, Python modules (routes, classes, methods, functions), HTML elements, CSS variables, and JS references — giving the LLM a complete structural map in a fraction of the tokens.

## Data Flow

1. **Upload** → tarball of source tree arrives at the FastAPI endpoint
2. **Extract & Dispatch** → each file is routed to `py_parser`, `web_parser`, or `config_parser` by extension
3. **Aggregate** → all parse results are collected into a single dict keyed by language
4. **Contract** → `build_contract_report()` cross-references HTML IDs, API routes, and syntax errors
5. **Render** → `render_markdown()` produces the high-density summary; both JSON and Markdown are returned to the caller

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:02 AM EST.*
