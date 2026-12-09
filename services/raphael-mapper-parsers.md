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

The FastAPI application is initialized with the title *"Raphael AST Repo & Web Contract Mapper"* (version 1.0.0). It accepts tarball uploads via `UploadFile`, extracts the archive in memory using `tarfile`, and iterates over each file. Files in ignored directories (`.git`, `__pycache__`, `venv`, `.venv`, `node_modules`, `.pytest_cache`) are skipped. Each file is routed to the correct parser based on its extension, and results are aggregated into a structured dictionary.

### Python Parser (`py_parser.py`)

Uses Python's built-in `ast` module to parse `.py` files. It extracts:

- **Classes** — name, base classes, line range, and all methods (with argument lists, return annotations, and async flags).
- **Top-level functions** — name, arguments, return type, async status, and line range.
- **HTTP routes** — detects decorators like `@app.get("/path")` or `@router.post(...)` by inspecting `ast.Call` nodes whose attribute name matches a known HTTP method (`get`, `post`, `put`, `delete`, `patch`, `options`, `head`, `websocket`). Records method, path, router owner, handler name, and line number.
- **Syntax errors** — if `ast.parse` fails, the error message and line number are captured rather than crashing.

### Web Parser (`web_parser.py`)

Handles three web file types using specialized libraries:

- **HTML** — parsed with `BeautifulSoup`. Extracts element IDs, CSS classes, `data-*` attributes, `<script src>` references, and `<link>` stylesheets.
- **CSS** — parsed with `tinycss2`. Walks qualified rules and at-rules to extract class selectors, ID selectors, and custom properties (`--var` declarations).
- **JavaScript** — parsed with `tree-sitter` (via `tree_sitter_javascript`). Walks the AST to find function declarations, `getElementById` / `querySelector` calls (DOM ID references), and `fetch` / `EventSource` calls (API endpoint references).

### Config Parser (`config_parser.py`)

A lightweight parser for `.json` and YAML-style config files. For JSON, it loads the file and lists top-level keys. For YAML-like files, it scans for top-level `key:` patterns (lines starting at column 0 with a colon, excluding comments). Returns the file path, line count, and up to 40 top-level keys.

### Contract Builder (`contract.py`)

This is the cross-referencing engine. It takes all parsed results and produces a **contract report** that detects integration mismatches:

- **`MISSING_HTML_ID`** — flags any JS `getElementById` or `#id` selector that references an ID not found in any HTML template.
- **`MISSING_API_ROUTE`** — flags any JS `fetch` or `EventSource` URL that has no matching FastAPI route. URL normalization strips query parameters and replaces template expressions like `${id}` with `{param}` for matching against parameterized routes.
- **`PYTHON_SYNTAX_ERROR`** — surfaces any Python file that failed to parse.

The `render_markdown` function then produces a compact Markdown summary organized by language, listing routes, classes, methods, functions, HTML IDs, CSS variables, and all contract warnings — giving the LLM a complete structural map in a fraction of the token cost.

## Data Flow

1. **Upload** → tarball arrives at the FastAPI endpoint.
2. **Extract & Dispatch** → each file is routed to `py_parser`, `web_parser`, or `config_parser` by extension.
3. **Aggregate** → parsed results are collected into a unified dictionary keyed by language.
4. **Contract** → `build_contract_report` cross-references JS DOM/API calls against HTML IDs and Python routes.
5. **Render** → `render_markdown` produces the high-density summary; both JSON and Markdown are returned to the caller.

The service is entirely stateless — no database, no caching, no persistent storage. Each request is self-contained, making it safe to scale horizontally or restart without data loss.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:15 PM EST.*
