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

Uses Python's stdlib `ast` module to walk source files and extract classes, functions, imports, and decorators. Produces a compact AST map per file.

### 3. Web Parser (`parsers/web_parser.py`)

Handles three web languages:

- **`parse_html`** — Extracts structural elements, IDs, classes, and link/script references from `.html`/`.htm` files.
- **`parse_css`** — Pulls selectors, properties, and media queries from `.css` files.
- **`parse_js`** — Identifies functions, exports, and key patterns in `.js` files.

### 4. Config Parser (`parsers/config_parser.py`)

Parses `.json`, `.yml`, and `.yaml` files into a flat key map, exposing configuration structure without dumping full file contents.

### 5. Contract Builder (`contract.py`)

Cross-references parsed data across files to build a **contract report** — verifying that HTML templates reference CSS classes that actually exist, that JS imports match Python endpoints, and that config keys are consistent. Also provides:

- **`render_markdown`** — Converts the full parsed map + contract into LLM-ready Markdown.
- **`render_config_section`** — Appends a dedicated config summary section.

---

## How It Is Deployed & Wired Together

### Deployment Flow

The Ansible playbook `deploy_mapper.yml` handles provisioning:

1. Ensures the `raphael` system user exists (unprivileged, `nologin` shell).
2. Creates `/opt/raphael-mapper` and sets up an isolated Python `venv`.
3. Copies application source into the install directory.
4. Installs `requirements.txt` dependencies into the venv.
5. Registers and enables `raphael-mapper.service` as a systemd unit.

### Request Lifecycle

1. **Client** (Raphael's orchestrator) sends a `POST /map` with a `.tar.gz` archive of a repo.
2. **`main.py`** reads the raw bytes and computes a SHA-256 digest.
3. **Cache check** — If the digest exists in the in-memory LRU cache (max 16 entries), the cached response is returned immediately with `cache_hit: true`.
4. **Parse loop** — The tarball is extracted in memory. Files are filtered by extension (`.py`, `.html`, `.htm`, `.css`, `.js`, `.json`, `.yml`, `.yaml`) and directory (`.git`, `node_modules`, `venv`, etc. are skipped).
5. **Dispatch** — Each file is routed to the appropriate parser based on extension.
6. **Contract build** — `build_contract_report()` cross-references all parsed results.
7. **Markdown render** — `render_markdown()` + `render_config_section()` produce the LLM-ready output.
8. **Response** — JSON is returned containing `sha256`, `files_parsed`, `contract`, `parsed` (all maps), and `markdown`.

### Data Flow Summary

```
Tarball Upload → SHA-256 Cache Check
                      ↓ (miss)
              File Filter (ext + dir)
                      ↓
         ┌────────────┼────────────┐
         ↓            ↓            ↓
    py_parser    web_parser   config_parser
         ↓            ↓            ↓
         └────────────┼────────────┘
                      ↓
            build_contract_report()
                      ↓
            render_markdown()
                      ↓
         JSON Response + LRU Cache Store
```

### Key Design Decisions

- **Stateless & cache-only** — No database; the LRU cache (16 entries) is the only state, evicting oldest entries on overflow.
- **In-memory tarball processing** — Archives are never written to disk; everything is handled via `io.BytesIO`.
- **Extension whitelist** — Only recognized file types are parsed; unknown extensions are silently skipped.
- **Dotfile exclusion** — Any path component starting with `.` is skipped, preventing hidden config noise.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 09:48 PM EST.*
