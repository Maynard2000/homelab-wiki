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

- **Classes** with inheritance bases, `start_line`–`end_line` spans, and all methods (sync/async, argument lists, return annotations).
- **Top-level functions** with the same metadata.
- **FastAPI routes** by inspecting decorators for HTTP method calls (`@app.get`, `@router.post`, etc.), capturing the method, path, router owner, handler name, and line number.
- **Syntax errors** are caught and flagged as `PYTHON_SYNTAX_ERROR` rather than crashing the parse.

### Web Parser (`parsers/web_parser.py`)

Handles three languages via specialized libraries:

| Language | Library | Extracts |
|---|---|---|
| **HTML** | `BeautifulSoup` | Element `id`, `class`, `data-*` attributes, `<script src>`, `<link href>` references |
| **CSS** | `tinycss2` | `--custom-properties` (`:root` variables), `.class` selectors, `#id` selectors |
| **JavaScript** | `tree-sitter-javascript` | Function declarations/arrow functions, `getElementById`, `querySelector(All)`, `fetch()`, `EventSource` endpoints |

### Config Parser (`parsers/config_parser.py`)

Indexes top-level keys from `.json` and YAML-like config files. For JSON, it parses the document and lists dictionary keys. For other formats, it scans for `key: value` patterns at the top indentation level, recording the key name and line number (capped at 40 entries).

### Contract Builder (`contract.py`)

Cross-references parsed results to detect mismatches:

- **`MISSING_HTML_ID`** — JavaScript queries a `#id` that doesn't exist in any HTML template.
- **`MISSING_API_ROUTE`** — JavaScript `fetch()` or `EventSource` calls a URL with no matching FastAPI route (parameterized routes like `/items/{item_id}` are matched via regex).
- **`PYTHON_SYNTAX_ERROR`** — Any Python file failed AST compilation.

The `render_markdown` function produces a compact symbol map with line ranges, class hierarchies, route definitions, and contract warnings — optimized for LLM context windows.

## Data Flow

```
Tarball Upload → main.py (extract, skip ignored dirs)
  ├─ .py files → py_parser.py → classes, functions, routes, syntax errors
  ├─ .html files → web_parser.py (parse_html) → ids, classes, scripts, stylesheets
  ├─ .css files → web_parser.py (parse_css) → vars, selectors
  ├─ .js files → web_parser.py (parse_js) → functions, DOM refs, fetch calls
  ├─ .json/.yaml files → config_parser.py → top-level keys
  └─ All results → contract.py → build_contract_report() + render_markdown()
       └─ JSON response: { contract, parsed, markdown }
```

## Key Dependencies

- **FastAPI** — ASGI framework for the HTTP endpoint
- **BeautifulSoup4** — HTML parsing
- **tinycss2** — CSS parsing
- **tree-sitter + tree-sitter-javascript** — Incremental JS parsing
- **Python stdlib `ast`** — Python source introspection

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 15:43 UTC.*
