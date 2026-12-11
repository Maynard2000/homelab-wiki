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
- **`POST /map`** — The core endpoint. Accepts a tarball upload, computes a SHA-256 digest, and checks an in-memory LRU cache (`OrderedDict`, max 16 entries). On cache hit, it returns the stored result immediately with `cache_hit: true`. On miss, it:
  1. Extracts the tarball in memory (`io.BytesIO`), skipping `.git`, `__pycache__`, `venv`, `node_modules`, and dotfiles.
  2. Routes each file by extension (`.py`, `.html`, `.css`, `.js`, `.json`, `.yml`, `.yaml`) to the appropriate parser.
  3. Calls `build_contract_report()` to cross-reference parsed data.
  4. Renders a Markdown summary via `render_markdown()` + `render_config_section()`.
  5. Caches the full response and evicts the oldest entry if over capacity.

### `contract.py` — Cross-Reference Engine

This is the "contract checker" that catches frontend-backend mismatches:

- **HTML ↔ JS check:** Every `getElementById` or `#id` selector in JS is validated against IDs actually present in HTML templates. Missing IDs produce `MISSING_HTML_ID` warnings.
- **JS ↔ Python route check:** Every `fetch()` or `EventSource` URL in JS is matched against FastAPI route paths extracted from Python. Unmatched calls produce `MISSING_API_ROUTE` warnings. URL normalization strips query params and replaces template expressions (`${id}` → `{param}`) for parameterized route matching.
- **Python syntax errors:** Files with parse failures are flagged as `PYTHON_SYNTAX_ERROR`.

The `render_markdown()` function then produces a human-readable map with sections for Python modules (routes, classes, methods), HTML IDs, CSS selectors, JS references, and contract warnings.

### Parsers

| Parser | File | Extracts |
|---|---|---|
| `py_parser.py` | `.py` files | Routes, classes, methods, functions, line ranges |
| `web_parser.py` | `.html`, `.js`, `.css` | DOM IDs, fetch URLs, CSS selectors |
| `config_parser.py` | `.json`, `.yml`, `.yaml` | Config key maps |

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_mapper.yml`) targets `orin-nano` (`192.168.1.116`).
2. It creates the `raphael` system user (nologin, no home), provisions `/opt/raphael-mapper` with an isolated Python venv, copies the source tree, and installs dependencies.
3. The `raphael-mapper.service` systemd unit is enabled and started, binding to port `8003`.

### Data Flow (Single Request)

```
Raphael Orchestrator
  │  POST /map (tarball of repo)
  ▼
raphael-mapper :8003
  │  1. SHA-256 digest → LRU cache check
  │  2. Tarball → extract → parse by extension
  │  3. contract.py cross-references
  │  4. Render Markdown
  ▼
JSON response { markdown, contract, parsed, sha256 }
```

The orchestrator (running on `gb` / the AI master node) sends a tarball of the target repository. The mapper returns structured data plus a compact Markdown map. Downstream LLM stages consume the Markdown — never raw source files — keeping token usage minimal.

### Key Design Decisions

- **Stateless & cache-only:** No database. The LRU cache is purely an optimization; restarting the service loses nothing.
- **In-memory tarball processing:** No temp files written to disk — the entire archive is processed from `BytesIO`, reducing I/O and cleanup concerns.
- **Extension-based routing:** Only known file types are parsed; everything else is silently skipped, keeping the map focused on code-relevant content.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure — parsers convert source code into ASTs so Raphael can reason about code structure without reading raw text. |
| **API** | Application Programming Interface | The `/map` and `/health` endpoints are the API surface the orchestrator calls. |
| **LRU** | Least Recently Used | The cache eviction policy — oldest unused entries are dropped first when the 16-entry limit is hit. |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used as a content-addressable key for the cache; identical tarballs produce the same digest, enabling instant cache hits. |
| **DOM** | Document Object Model | JS references to DOM IDs (`getElementById`) are checked against actual HTML elements to catch broken frontend code. |
| **IaC** | Infrastructure as Code | The Ansible playbook that deploys the mapper is part of the homelab's IaC — reproducible, version-controlled infrastructure. |
| **venv** | Virtual Environment | An isolated Python environment ensuring `raphael-mapper`'s dependencies don't conflict with other services on `orin-nano`. |
| **JSON** | JavaScript Object Notation | The response format — structured data the orchestrator can programmatically consume alongside the Markdown. |
| **URL** | Uniform Resource Locator | Fetch URLs in JS are validated against backend routes to detect missing API endpoints. |
| **HTTP** | HyperText Transfer Protocol | The transport protocol for all mapper communication (POST for mapping, GET for health). |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:22 PM EST.*
