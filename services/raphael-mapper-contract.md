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
- **`POST /map`** — The core endpoint. Accepts a tarball upload, computes a SHA-256 digest, and checks an in-memory LRU cache (`OrderedDict`, max 16 entries). On cache hit, it returns the stored result instantly. On miss, it:
  1. Extracts the tarball in memory (`io.BytesIO`)
  2. Skips ignored directories (`.git`, `venv`, `node_modules`, dotfiles)
  3. Dispatches each file to the appropriate parser by extension (`.py`, `.html`, `.css`, `.js`, `.json`, `.yml`, `.yaml`)
  4. Runs `build_contract_report()` to cross-reference parsed data
  5. Renders a Markdown summary via `render_markdown()` + `render_config_section()`
  6. Returns structured JSON with `sha256`, `files_parsed`, `contract`, `parsed`, and `markdown`

The LRU cache evicts the oldest entry when capacity exceeds 16, keeping memory bounded.

### `contract.py` — Cross-Reference Engine

This module performs **contract validation** — checking that frontend code references actually exist in backend routes and HTML templates. It produces three types of warnings:

- **`MISSING_HTML_ID`** — A JavaScript file calls `getElementById` or uses a `#id` selector for an element that doesn't exist in any HTML template.
- **`MISSING_API_ROUTE`** — A JavaScript `fetch()` or `EventSource` call targets a URL that has no matching FastAPI route.
- **`PYTHON_SYNTAX_ERROR`** — A Python file failed to parse due to a syntax error.

The `_route_matches()` function normalizes URLs by stripping query parameters and replacing template expressions (`${id}`) with `{param}`, then performs regex matching against parameterized FastAPI routes like `/items/{item_id}`.

### `render_markdown()` — Compact Output Formatter

Converts the full parsed AST + contract data into a human-readable Markdown document. This is the artifact consumed by downstream LLM stages. It includes:

- Contract warnings (if any)
- Python modules: routes, classes with methods, standalone functions
- HTML/CSS/JS summaries
- Config key maps

### Parsers (`parsers/`)

| Parser | Input | Extracts |
|---|---|---|
| `py_parser.py` | `.py` files | Routes, classes, methods, functions, line ranges |
| `web_parser.py` | `.html`, `.css`, `.js` | DOM IDs, CSS selectors, fetch/EventSource URLs |
| `config_parser.py` | `.json`, `.yml`, `.yaml` | Configuration key-value pairs |

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

1. **Ansible** (`deploy_mapper.yml`) targets `orin-n` (orin-nano), creates `/opt/raphael-mapper`, sets up an isolated Python venv, copies source files, and enables `raphael-mapper.service`.
2. **Systemd** manages the process lifecycle — auto-restart on failure, runs as the unprivileged `raphael` user.
3. The service listens on port **8003** on `orin-nano` (`192.168.1.116`).

### Data Flow in the Pipeline

```
Raphael Orchestrator
  → creates tarball of target repo
  → POST /map to orin-nano:8003
  → receives Markdown + structured JSON
  → feeds compact map into LLM context window
  → LLM generates code edits (Surgeon phase)
```

The mapper is **stateless by design** — it holds no persistent database. The only state is the in-memory LRU cache, which is lost on restart. This keeps the service simple, fast, and easy to redeploy.

### Relationship to Other Services

- **`raphael-web`** runs on `gb` (`192.168.1.100`) at port `8090` — the user-facing web interface.
- **`raphael-mapper`** runs on `orin-nano` (`192.168.1.116`) at port `8003` — the backend analysis engine.
- The orchestrator (Raphael's harness) calls the mapper as an internal tool during the Scout phase of code editing.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure — the mapper parses source code into ASTs so LLMs can reason about code structure without reading raw files. |
| **API** | Application Programming Interface | The service exposes `/health` and `/map` as HTTP endpoints for the orchestrator to call. |
| **LRU** | Least Recently Used | The cache eviction policy — oldest unused entries are dropped first, keeping memory bounded at 16 entries. |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used to fingerprint tarball contents for cache lookups — identical repos produce identical digests. |
| **DOM** | Document Object Model | The JS parser extracts DOM references (`getElementById`, selectors) to cross-check against HTML templates. |
| **venv** | Virtual Environment | Python's isolated package environment — ensures mapper dependencies don't conflict with other services on orin-nano. |
| **IaC** | Infrastructure as Code | The Ansible playbook (`deploy_mapper.yml`) is the IaC artifact that provisions and configures the service. |
| **URL** | Uniform Resource Locator | The contract engine validates that JS fetch URLs match actual backend routes. |
| **JSON** | JavaScript Object Notation | The structured response format returned alongside the Markdown summary. |
| **HTTP** | HyperText Transfer Protocol | The transport protocol for all mapper communication. |
| **CSS** | Cascading Style Sheets | Parsed via `tinycss2` to extract selectors that may reference DOM elements. |
| **KV**

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:48 AM EST.*
