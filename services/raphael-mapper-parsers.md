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

- **Classes** — name, base classes, line range, and all methods (with async flag, arguments, return types, and line spans)
- **Top-level functions** — name, async flag, arguments, return type, line range
- **HTTP routes** — detected by inspecting decorators for calls like `@app.get(...)`, `@router.post(...)`, etc. It captures the HTTP method, path, router owner, handler name, and line number

If a file has a syntax error, the parser records it rather than crashing, returning a `syntax_error` field with the line number and message.

### Web Parser (`web_parser.py`)

Handles three web file types using specialized libraries:

- **HTML** — parsed with `BeautifulSoup`; extracts element IDs, CSS classes, `data-*` attributes, `<script>` sources, and `<link>` stylesheets
- **CSS** — parsed with `tinycss2`; extracts custom properties (`--vars`), class selectors, and ID selectors
- **JavaScript** — parsed with `tree-sitter` (via `tree_sitter_javascript`); extracts function declarations, `getElementById` / `querySelector` DOM references, and `fetch` / `EventSource` API calls with their URLs and kinds

### Config Parser (`config_parser.py`)

A lightweight parser for `.json` and YAML-style config files. For JSON, it loads the file and lists top-level keys. For YAML-like files, it scans for top-level `key:` patterns (non-indented, non-comment lines) and records them with line numbers. Returns the file path, line count, and up to 40 top-level keys.

### Contract Builder (`contract.py`)

This is the cross-referencing engine. After all files are parsed, `build_contract_report()` performs three checks:

1. **HTML ID validation** — every `getElementById` or `#id` selector in JS is checked against the set of IDs defined in HTML templates. Missing IDs produce `MISSING_HTML_ID` warnings.
2. **API route validation** — every `fetch()` or `EventSource()` URL in JS is matched against discovered FastAPI routes. Parameterized routes (e.g., `/items/{item_id}`) are handled via regex matching. Unmatched calls produce `MISSING_API_ROUTE` warnings.
3. **Python syntax errors** — any file with a recorded syntax error surfaces as a `PYTHON_SYNTAX_ERROR` warning.

The `render_markdown()` function then produces a compact Markdown document summarizing all parsed modules, routes, classes, functions, and contract warnings — designed to fit within a tight token budget for LLM consumption.

## Data Flow

1. Client sends a `POST` with a `.tar.gz` upload to the mapper endpoint
2. `main.py` extracts the tarball, filters ignored paths, and dispatches each file by extension to `parse_python`, `parse_html`, `parse_css`, `parse_js`, or `parse_config`
3. All parsed results are collected into a single dictionary keyed by language
4. `build_contract_report()` cross-references JS DOM/API calls against HTML IDs and Python routes
5. The service returns both the raw JSON structure and a rendered Markdown summary

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:21 PM EST.*
