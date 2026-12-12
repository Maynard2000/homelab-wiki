# Raphael Mapper Contract & Orchestration

## Overview

`raphael-mapper` is a stateless FastAPI microservice that serves as the **eyes** of Raphael's Scout & Surgeon code-editing pipeline. It ingests a tarball of a live source repository, parses every relevant file into structured AST data, cross-references frontend and backend contracts, and returns a compact Markdown map — all in a single HTTP round-trip. This allows downstream LLM stages to reason about multi-file projects using ~1,500–3,000 tokens instead of reading entire files.

---

## 1. What Is Installed & Configured

| Item | Detail |
|---|---|
| **Target Host** | `orin-nano` (`192.168.1.116`) |
| **Port** | `8003` |
| **Install Dir** | `/opt/raphael-mapper` (isolated `venv`) |
| **System User** | `raphael` — unprivileged, `nologin` shell |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |
| **Framework** | FastAPI `v1.0.0` |

**Python Parsers (stdlib + lightweight deps):**

- `ast` — Python source parsing (routes, classes, functions)
- `BeautifulSoup` — HTML ID extraction
- `tinycss2` — CSS parsing
- `tree-sitter-javascript` — JS DOM/fetch reference extraction

The service is deployed via Ansible, which provisions the venv, copies the source tree, and enables the systemd unit. The `raphael` system user ensures the process runs without root privileges.

---

## 2. What Each Component Does

### `main.py` — FastAPI Application & Cache Layer

The entry point. Exposes two endpoints:

- **`GET /health`** — Returns service status and current cache size. Used for liveness checks.
- **`POST /map`** — The core endpoint. Accepts a tarball upload, computes a SHA-256 digest, and checks an in-memory LRU cache (`OrderedDict`, max 16 entries). On cache hit, it returns the stored result immediately. On miss, it:
  1. Extracts the tarball in memory (`io.BytesIO`)
  2. Skips ignored directories (`.git`, `node_modules`, `venv`, etc.)
  3. Dispatches each file to the appropriate parser by extension (`.py`, `.html`, `.css`, `.js`, `.json`, `.yml`, `.yaml`)
  4. Runs the contract cross-reference engine
  5. Renders a Markdown summary
  6. Caches and returns the full response

### `contract.py` — Cross-Reference Engine

This is the "contract checker." It takes all parsed data and produces warnings when frontend code references things that don't exist in the backend (or vice versa):

- **`MISSING_HTML_ID`** — A JS file calls `getElementById('foo')` but no HTML template defines `id="foo"`
- **`MISSING_API_ROUTE`** — A JS `fetch()` or `EventSource` call targets a URL that has no matching FastAPI route
- **`PYTHON_SYNTAX_ERROR`** — A Python file fails to parse

It also renders the final Markdown map with sections for Python modules (routes, classes, methods), HTML IDs, CSS selectors, JS references, and config keys.

### Parsers

| Parser | File | Extracts |
|---|---|---|
| Python | `parsers/py_parser.py` | Routes, classes, methods, functions |
| HTML | `parsers/web_parser.py` | Element IDs via BeautifulSoup |
| CSS | `parsers/web_parser.py` | Selectors via tinycss2 |
| JS | `parsers/web_parser.py` | DOM IDs, fetch/EventSource URLs |
| Config | `parsers/config_parser.py` | Key-value pairs from JSON/YAML |

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) targets `orin-nano`
2. Creates the `raphael` system user (nologin, no home)
3. Provisions `/opt/raphael-mapper` with an isolated Python venv
4. Copies the source tree (main.py, contract.py, parsers/)
5. Installs dependencies (FastAPI, uvicorn, BeautifulSoup, tinycss2, tree-sitter)
6. Enables and starts `raphael-mapper.service`

### Data Flow (Single Request)

```
Raphael Orchestrator
  → POST http://192.168.1.116:8003/map
    (tarball of repo files)
  → raphael-mapper parses & cross-references
  → Returns JSON with:
      • sha256 digest
      • cache_hit flag
      • files_parsed count
      • contract warnings
      • parsed AST data
      • rendered Markdown map
```

### Key Design Decisions

- **Stateless & cache-only**: No database. The LRU cache (16 entries) avoids re-parsing identical repos but is lost on restart — acceptable for a read-only analysis service.
- **In-memory tarball extraction**: Files are never written to disk, reducing I/O and eliminating cleanup concerns.
- **Extension-based dispatch**: Only `.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml` are processed; everything else is silently skipped.
- **Contract warnings as actionable output**: The Markdown map leads with warnings, giving the downstream LLM immediate signal about broken frontend↔backend links before it sees the full structure.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure — parsers convert source code into ASTs so the LLM can reason about code structure without reading raw text |
| **API** | Application Programming Interface | The `/map` and `/health` endpoints that expose the service |
| **LRU** | Least Recently Used | Cache eviction policy — oldest unused repo maps are dropped first when the 16-entry limit is hit |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used as the cache key — identical tarballs produce the same digest, enabling instant cache hits |
| **DOM** | Document Object Model | JS parsers extract `getElementById` calls to cross-reference against HTML element IDs |
| **IaC** | Infrastructure as Code | The Ansible playbook that provisions and deploys the service reproducibly |
| **venv** | Virtual Environment | Isolated Python environment preventing dependency conflicts with other services on `orin-nano` |
| **JSON** | JavaScript Object Notation | The response format returned to the orchestrator |
| **YAML** | YAML Ain't Markup Language | Config file format parsed alongside JSON for key-value extraction |
| **HTTP** | HyperText Transfer Protocol | The transport protocol for the FastAPI service |
| **URL** | Uniform Resource Locator | JS fetch targets are validated against known FastAPI route paths |
| **CSS** | Cascading Style Sheets | Parsed to extract selectors that may reference HTML IDs |
| **HTML** | HyperText Markup Language | Parsed to extract element IDs that JS code references |
| **JS** | JavaScript | Parsed for DOM queries and API fetch calls to detect broken contracts |
| **LLM** | Large Language Model | The downstream consumer that receives the compact Markdown map for code-editing reasoning |
| **Tarball** | Tape Archive | The compressed input format — a `.tar` of the repo sent in a single HTTP request |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:36 AM EST.*
