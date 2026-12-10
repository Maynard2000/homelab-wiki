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

The FastAPI application is initialized with the title *"Raphael AST Repo & Web Contract Mapper"* (version 1.0.0). It accepts tarball uploads via `UploadFile`, extracts the archive in memory using `tarfile`, and iterates over each file. Files in ignored directories (`.git`, `__pycache__`, `venv`, `.venv`, `node_modules`, `.pytest_cache`) are skipped. Each file is dispatched to the correct parser based on its extension, and results are aggregated into a structured report.

### Python Parser (`py_parser.py`)

Uses Python's built-in `ast` module to parse `.py` files. It extracts:

- **Classes** — name, base classes, line range, and all methods (with async flag, arguments, return annotations)
- **Functions** — name, async flag, arguments, return type, line range
- **Routes** — detects FastAPI-style decorators (`@app.get`, `@router.post`, etc.) and records HTTP method, path, router owner, handler name, and line number
- **Syntax errors** — captures `SyntaxError` with line number and message instead of crashing

### Web Parser (`web_parser.py`)

Handles three web languages using specialized libraries:

- **HTML** — parsed via `BeautifulSoup`; extracts element IDs, CSS classes, `data-*` attributes, `<script>` sources, and stylesheet links
- **CSS** — parsed via `tinycss2`; extracts custom properties (`--vars`), class selectors, and ID selectors from qualified and at-rules
- **JavaScript** — parsed via `tree-sitter` with the `tree_sitter_javascript` grammar; extracts function declarations, `getElementById` / `querySelector` DOM references, and `fetch` / `EventSource` API call URLs

### Config Parser (`config_parser.py`)

A lightweight parser for `.json` and YAML-like config files. It extracts top-level keys (with line numbers for non-JSON formats) and the file's line count, capped at 40 keys to keep output compact.

### Contract Builder (`contract.py`)

This is the cross-reference engine. After all parsers run, `build_contract_report()` performs three verification passes:

1. **JS → HTML ID check** — every `getElementById` or `#id` selector in JS is matched against IDs found in HTML templates. Missing IDs produce `MISSING_HTML_ID` warnings.
2. **JS → API route check** — every `fetch` or `EventSource` URL in JS is matched against FastAPI routes discovered in Python files. Unmatched endpoints produce `MISSING_API_ROUTE` warnings. URL normalization strips query params and replaces template expressions like `${id}` with `{param}` for matching against parameterized routes.
3. **Python syntax check** — any file with a syntax error is flagged as `PYTHON_SYNTAX_ERROR`.

The `render_markdown()` function then produces a human-readable Markdown summary with sections for contract warnings, Python modules (routes, classes, functions), HTML elements, CSS selectors, and JS references.

## Data Flow

1. Client uploads a `.tar.gz` of a source tree to the `/` endpoint
2. `main.py` extracts and dispatches each file to `parse_python`, `parse_html`, `parse_css`, `parse_js`, or `parse_config`
3. All parsed results are collected into a dictionary keyed by language
4. `build_contract_report()` cross-references the results and generates warnings
5. The response includes both the raw structured JSON and the rendered Markdown summary

## Neighboring Services on `orin-nano`

| Service | Port | Unit |
|---|---|---|
| `raphael-stt` | `8001` | `raphael-stt.service` |
| `raphael-rag` | `8002` | `raphael-rag.service` |
| `raphael-mapper` | `8003` | `raphael-mapper.service` |
| `otterwiki` | `8080` | `otterwiki.service` |
| `raphael-router` | `8085` | `raphael-router.service` |
| `raphael-tts` | `8880` | `raphael-tts.service` |

All services above are enabled and running on `orin-nano` (`192.168.1.116`), alongside detected infrastructure services including NFS (`2049`) and Qdrant (`6333`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:46 PM EST.*
