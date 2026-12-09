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

- **Classes** — name, base classes, line range, and all methods (including async detection and argument lists).
- **Functions** — name, async flag, arguments, return type annotation, and line range.
- **Routes** — detects FastAPI-style decorators (`@app.get`, `@router.post`, etc.) by inspecting decorator AST nodes for HTTP method attributes and extracting the path string argument.
- **Syntax errors** — if `ast.parse` fails, the error message and line number are captured rather than crashing.

### Web Parser (`web_parser.py`)

Handles three web file types using specialized libraries:

- **HTML** — parsed with `BeautifulSoup`; extracts element IDs, CSS classes, `data-*` attributes, `<script>` sources, and `<link>` stylesheets.
- **CSS** — parsed with `tinycss2`; extracts custom properties (`--vars`), class selectors, and ID selectors from qualified and at-rules.
- **JavaScript** — parsed with `tree-sitter` (via `tree_sitter_javascript`); walks the AST to find function declarations, `getElementById` / `querySelector` DOM references, and `fetch` / `EventSource` API calls with their URLs and line numbers.

### Config Parser (`config_parser.py`)

A lightweight parser for `.json` and YAML-style config files. For JSON, it loads the file and lists top-level keys. For YAML/INI-style files, it scans for top-level `key:` patterns (non-indented, non-comment lines) and records them with line numbers. Output is capped at 40 keys to keep token usage low.

### Contract Builder (`contract.py`)

This is the **cross-reference engine**. After all files are parsed, `build_contract_report()` performs three checks:

1. **HTML ID ↔ JS DOM references** — every `getElementById` or `#id` selector in JS is checked against the set of IDs found in HTML templates. Missing IDs produce `MISSING_HTML_ID` warnings.
2. **JS fetch ↔ FastAPI routes** — every `fetch()` or `EventSource` URL in JS is normalized (template expressions like `${id}` become `{param}`, query strings are stripped) and matched against discovered FastAPI route paths, including parameterized routes like `/items/{item_id}`. Unmatched calls produce `MISSING_API_ROUTE` warnings.
3. **Python syntax errors** — any file that failed to parse is flagged with `PYTHON_SYNTAX_ERROR`.

The `render_markdown()` function then produces a human-readable Markdown summary of all parsed modules, classes, functions, routes, HTML elements, CSS variables, JS functions, and contract warnings — designed to be consumed by an LLM in a single context window.

## Data Flow

1. **Upload** → tarball arrives at `POST /map` on port `8003`.
2. **Extract & Dispatch** → `tarfile` unpacks in memory; each file is routed by extension to `py_parser`, `web_parser`, or `config_parser`.
3. **Aggregate** → all parse results are collected into a single dictionary keyed by language.
4. **Contract** → `contract.py` cross-references HTML IDs, JS fetches, and Python routes to detect broken contracts.
5. **Respond** → the service returns both raw JSON and a rendered Markdown summary in one response.

The service is entirely stateless — no database, no caching, no persistent storage. Each request is self-contained, making it safe to scale horizontally or restart without data loss.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:56 AM EST.*
