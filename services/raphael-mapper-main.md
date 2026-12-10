# Raphael Mapper — AST Repo & Web Contract Mapper

## Overview

`raphael-mapper` is a **stateless FastAPI microservice** that acts as the mapping layer in Raphael's code-editing pipeline. It accepts a tarball of a source repository, parses all relevant files into an Abstract Syntax Tree (AST) map, Web Contract Map, and Config Key Map, then returns structured JSON plus LLM-ready Markdown. This lets Raphael's AI pipeline inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files.

---

## What Is Installed & Where

| Attribute | Value |
|---|---|
| **Target Host** | `orin-nano` (`192.168.1.116`) |
| **Port** | `8003` |
| **Install Directory** | `/opt/raphael-mapper` (isolated Python `venv`) |
| **System User** | `raphael` (unprivileged, `nologin`) |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |
| **Framework** | FastAPI v1.0.0 |

The service is **enabled and running** on `orin-nano`, confirmed by `profile_infra.yaml` detection. It sits alongside other Raphael services on the same host:

- `raphael-stt` — port `8001`
- `raphael-rag` — port `8002`
- `raphael-mapper` — port `8003`
- `otterwiki` — port `8080`
- `raphael-router` — port `8085`
- `raphael-tts` — port `8880`

---

## Service Components & Their Roles

### 1. FastAPI Application (`main.py`)

The entrypoint. Exposes two endpoints:

- **`GET /health`** — Returns service status and current cache size. Quick liveness check:
  ```bash
  curl -s "http://192.168.1.116:8003/health"
  ```
- **`POST /map`** — Accepts a tarball upload of a repository, parses all relevant files, and returns a structured response containing the AST map, contract report, and LLM-ready Markdown.

### 2. Python Parser (`parsers/py_parser.py`)

Uses Python's stdlib `ast` module to walk source files and extract:

- Function and class signatures (name, args, decorators, line numbers)
- Import statements for cross-file dependency tracking
- Docstrings for quick summarization

### 3. Web Parser (`parsers/web_parser.py`)

Handles three web file types:

- **HTML** (`parse_html`) — Extracts element structure, IDs, classes, and data attributes
- **CSS** (`parse_css`) — Extracts selectors, properties, and media queries
- **JavaScript** (`parse_js`) — Extracts function definitions, exports, and DOM references

### 4. Config Parser (`parsers/config_parser.py`)

Parses `.json`, `.yml`, and `.yaml` files into a flat key-value map, useful for quickly understanding project configuration without reading full files.

### 5. Contract Builder (`contract.py`)

Cross-references all parsed files to build a **contract report**:

- Verifies that HTML element IDs referenced in JS actually exist
- Checks that CSS selectors match HTML elements
- Flags broken cross-file references

Also provides:

- `render_markdown()` — Produces LLM-ready Markdown summarizing the entire repo
- `render_config_section()` — Appends a config key summary section

---

## How It Is Deployed & Wired Together

### Deployment Flow

The Ansible playbook `deploy_mapper.yml` handles:

1. Ensuring the `raphael` system user exists (unprivileged, `nologin`)
2. Creating `/opt/raphael-mapper` directory
3. Setting up an isolated Python `venv`
4. Installing FastAPI and dependencies
5. Configuring and enabling `raphael-mapper.service` via systemd

### Data Flow

```
Tarball Upload → SHA-256 Digest Check → Cache Hit? → Return Cached
                                    ↓ (miss)
                         Extract & Parse Files
                                    ↓
                    ┌───────────────┼───────────────┐
                    ↓               ↓               ↓
              Python AST      Web (HTML/CSS/JS)   Config
                    ↓               ↓               ↓
                    └───────────────┼───────────────┘
                                    ↓
                          Contract Report
                                    ↓
                     Markdown + JSON Response
```

### Caching

- LRU cache with **16 entries** max (`MAX_CACHE_ENTRIES = 16`)
- Keyed by SHA-256 of the uploaded tarball bytes
- Cache hits return immediately with `cache_hit: true`

### Ignored Directories

The parser skips `.git`, `__pycache__`, `venv`, `.venv`, `node_modules`, `.pytest_cache`, `.mypy_cache`, and any dot-prefixed directories.

### Supported File Extensions

| Language | Extensions |
|---|---|
| Python | `.py` |
| HTML | `.html`, `.htm` |
| CSS | `.css` |
| JavaScript | `.js` |
| Config | `.json`, `.yml`, `.yaml` |

---

## Quick Reference

```bash
# Health check
curl -s http://192.168.1.116:8003/health

# Map a repository
curl -s -X POST http://192.168.1.116:8003/map \
  -F "archive=@repo.tar.gz"

# Check service status
ssh raphael@192.168.1.116 "systemctl status raphael-mapper.service"

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:30 PM EST.*
