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

- **Classes** — name, base classes, line range, and all methods (with argument lists, async flag, return annotations).
- **Top-level functions** — name, arguments, async flag, return type, line range.
- **HTTP routes** — detects decorators like `@app.get(...)`, `@router.post(...)`, etc. by inspecting `ast.Call` nodes whose attribute name matches an HTTP method. Records method, path, router owner, handler name, and line number.
- **Syntax errors** — if `ast.parse` fails, the error message and line number are captured rather than crashing.

### Web Parser (`web_parser.py`)

Handles three web file types using specialized libraries:

- **HTML** (via `BeautifulSoup`) — extracts element IDs, CSS classes, `data-*` attributes, `<script src>` references, and `<link>` stylesheets.
- **CSS** (via `tinycss2`) — extracts custom properties (`--var`), class selectors, and ID selectors from qualified and at-rules.
- **JavaScript** (via `tree-sitter` + `tree_sitter_javascript`) — walks the AST to find function declarations, `getElementById` / `querySelector` DOM references, and `fetch` / `EventSource` API calls with their URLs and HTTP methods.

### Config Parser (`config_parser.py`)

A lightweight parser for `.json` and YAML-style config files. For JSON, it loads the file and lists top-level keys. For YAML/flat configs, it scans for top-level `key:` lines (non-indented, non-comment) and records them with line numbers. Output is capped at 40 keys to stay compact.

### Contract Builder (`contract.py`)

This is the cross-referencing engine. `build_contract_report()` takes all parsed results and performs three checks:

1. **HTML ID ↔ JS DOM references** — every `getElementById` or `#id` selector in JS is validated against IDs found in HTML templates. Missing IDs produce `MISSING_HTML_ID` warnings.
2. **JS fetch/EventSource ↔ Python routes** — every API call URL in JS is matched against discovered FastAPI route paths (with parameterized route support like `/items/{item_id}`). Unmatched calls produce `MISSING_API_ROUTE` warnings.
3. **Python syntax errors** — any file that failed to parse is surfaced as a `PYTHON_SYNTAX_ERROR` warning.

`render_markdown()` then produces a compact Markdown document listing contract warnings, Python modules (routes, classes, methods, functions), HTML elements, CSS variables, and JS functions — all with line numbers for precise navigation.

## Data Flow

1. Client uploads a `.tar.gz` of a project to `POST /map`.
2. `main.py` extracts the tarball, skips ignored directories, and dispatches each file by extension to `parse_python`, `parse_html`, `parse_css`, `parse_js`, or `parse_config`.
3. All parsed results are collected into a single dictionary keyed by language.
4. `build_contract_report()` cross-references the results and generates warnings.
5. The response includes both the raw JSON and a rendered Markdown summary.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:29 PM EST.*
