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

- **Classes** — name, base classes, line ranges, and all methods (including async detection and argument lists).
- **Functions** — top-level functions with arguments, return annotations, and line spans.
- **Routes** — detects FastAPI/Flask-style decorators (`@app.get`, `@router.post`, etc.) by inspecting `ast.Call` nodes whose attribute name matches an HTTP method. Extracts the route path, HTTP method, router owner, and handler name.
- **Syntax errors** — if `ast.parse` fails, the error message and line number are captured rather than crashing.

### Web Parser (`web_parser.py`)

Handles three web file types using specialized libraries:

- **HTML** — parsed with `BeautifulSoup`. Extracts element IDs, CSS classes, `data-*` attributes, `<script src>` references, and `<link>` stylesheets.
- **CSS** — parsed with `tinycss2`. Extracts custom properties (`--vars`), class selectors, and ID selectors from qualified and at-rules.
- **JavaScript** — parsed with `tree-sitter` (via `tree_sitter_javascript`). Walks the AST to find function declarations, `getElementById` / `querySelector` DOM references, and `fetch` / `EventSource` API calls with their URLs and HTTP methods.

### Config Parser (`config_parser.py`)

A lightweight parser for `.json` and YAML-style config files. For JSON, it loads the file and extracts top-level keys. For YAML/flat configs, it scans for `key: value` lines at the root indentation level, recording the key name and line number. Output is capped at 40 top-level keys to keep token counts low.

### Contract Builder (`contract.py`)

This is the cross-referencing engine. `build_contract_report()` takes all parsed results and performs three checks:

1. **HTML ID ↔ JS DOM references** — every `getElementById` or `#id` selector in JS is checked against the set of IDs found in HTML templates. Missing IDs produce `MISSING_HTML_ID` warnings.
2. **JS fetch endpoints ↔ Python routes** — every `fetch` or `EventSource` URL in JS is normalized (template expressions like `${id}` become `{param}`, query strings are stripped) and matched against discovered FastAPI route paths using regex. Unmatched endpoints produce `MISSING_API_ROUTE` warnings.
3. **Python syntax errors** — any file that failed AST parsing is surfaced as a `PYTHON_SYNTAX_ERROR` warning.

`render_markdown()` then produces a compact Markdown document listing all contract warnings, Python modules (routes, classes, methods, functions), HTML structure, CSS variables, and JS findings — formatted for maximum information density in minimal tokens.

## Data Flow

1. Client sends a `POST` with a tarball to `/map`.
2. `main.py` extracts the tarball, dispatches each file to `py_parser`, `web_parser`, or `config_parser` based on extension.
3. All parsed results are collected into a single dictionary.
4. `contract.py` cross-references the results and generates warnings.
5. The response includes both the raw structured JSON and the rendered Markdown summary.

The service is entirely stateless — no database, no caching, no persistent storage. Each request is self-contained, making it safe to scale horizontally or restart without data loss.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:08 AM EST.*
