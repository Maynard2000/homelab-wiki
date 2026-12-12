# Raphael Mapper — AST Repo & Web Contract Mapper

## Overview

`raphael-mapper` is a **stateless FastAPI microservice** that serves as the mapping layer in Raphael's **Scout & Surgeon** code-editing pipeline. It accepts a tarball of a source repository, parses all relevant files into an Abstract Syntax Tree (AST) map, Web Contract Map, and Config Key Map, then returns structured JSON plus LLM-ready Markdown. This lets Raphael's AI pipeline inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files.

---

## What Is Installed & Where

| Attribute | Value |
|---|---|
| **Target Host** | `orin-nano` (`192.168.1.116`) |
| **Port** | `8003` |
| **Install Dir** | `/opt/raphael-mapper` (isolated Python `venv`) |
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

Uses Python's stdlib `ast` module to walk every `.py` file in the tarball. Extracts:

- Function and class signatures (names, arguments, decorators)
- Import statements
- Top-level assignments

This produces a compact structural summary without needing to send full source code to an LLM.

### 3. Web Parsers (`parsers/web_parser.py`)

Three sub-parsers handle front-end files:

- **`parse_html`** — Extracts element IDs, classes, and structural hierarchy from `.html`/`.htm` files.
- **`parse_css`** — Pulls selector definitions and property blocks from `.css` files.
- **`parse_js`** — Identifies function declarations, exports, and key patterns from `.js` files.

### 4. Config Parser (`parsers/config_parser.py`)

Handles `.json`, `.yml`, and `.yaml` files. Extracts key-value pairs and nested structure, producing a **Config Key Map** that tells the AI pipeline what configuration knobs exist in a project.

### 5. Contract Builder (`contract.py`)

Three functions tie everything together:

- **`build_contract_report`** — Cross-references parsed data to detect mismatches (e.g., a CSS selector referencing a non-existent HTML ID, or a JS function calling an undefined Python endpoint).
- **`render_markdown`** — Converts the full parsed structure into LLM-ready Markdown for token-efficient prompting.
- **`render_config_section`** — Appends a dedicated config summary section.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible** runs `deploy_mapper.yml` from `~/homelab-iac/`, which:
   - Creates `/opt/raphael-mapper` on `orin-nano`
   - Sets up an isolated Python `venv`
   - Copies source files and installs dependencies
   - Creates the `raphael` system user (unprivileged, `nologin`)
   - Installs and enables `raphael-mapper.service` via systemd

2. **Systemd** manages the process lifecycle — auto-start on boot, restart on failure.

### Request Flow

```
Client (tarball) → POST /map → FastAPI
  → SHA-256 digest check (LRU cache, max 16 entries)
  → Cache hit? Return cached response
  → Cache miss? Extract tar → route files by extension
    → .py  → py_parser (AST)
    → .html/.htm → parse_html
    → .css → parse_css
    → .js  → parse_js
    → .json/.yml/.yaml → parse_config
  → build_contract_report (cross-reference)
  → render_markdown + render_config_section
  → Return JSON response
```

### Key Design Decisions

- **Stateless with LRU cache**: The service holds no persistent state. An in-memory `OrderedDict` caches up to 16 recent results keyed by SHA-256 digest of the uploaded tarball. Repeated submissions of the same repo return instantly.
- **Directory filtering**: `.git`, `__pycache__`, `venv`, `node_modules`, and dotfiles are automatically skipped via `IGNORE_DIRS` and `_should_skip()`.
- **Extension whitelist**: Only `.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml` files are parsed — everything else is ignored.
- **Token efficiency**: The Markdown output is designed to be fed directly into an LLM prompt, replacing thousands of lines of source code with ~1.5k–3k tokens of structured summaries.

### Integration with Scout & Surgeon

The mapper is the **Scout** phase's primary tool. When Raphael needs to edit code in a repository:

1. The orchestrator tars the target repo and POSTs it to `/map`
2. The mapper returns a compact structural view
3. The LLM reasons over this map to plan edits
4. The **Surgeon** phase applies targeted changes using the map as context

This avoids the cost and context-window limitations of sending entire files to the model.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure — a tree representation of source code structure. The mapper builds ASTs to summarize code without sending full files to the LLM. |
| **API** | Application Programming Interface | The service exposes HTTP endpoints (`/health`, `/map`) that other Raphael components call programmatically. |
| **LRU** | Least Recently Used | The cache eviction policy — when the 16-entry cache is full, the oldest-accessed entry is dropped to make room. |
| **LLM** | Large Language Model | The AI model that consumes the mapper's Markdown output to understand codebases before making edits. |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used to fingerprint tarball contents for cache lookups — identical repos produce identical digests. |
| **JSON** | JavaScript Object Notation | The response format — structured key-value data that both machines and humans can read. |
| **YAML** | YAML Ain't Markup Language | A config file format the mapper parses alongside JSON to build the Config Key Map. |
| **CSS** | Cascading Style Sheets | Front-end styling files parsed to extract selectors and properties for the Web Contract Map. |
| **JS** | JavaScript | Client-side scripting files parsed for function declarations and exports. |
| **HTTP** | HyperText Transfer Protocol | The communication protocol — the mapper is an

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:21 AM EST.*
