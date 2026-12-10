# Raphael AST Repo & Web Contract Mapper (`raphael-mapper`)

## What Is Installed & Where

`raphael-mapper` is a **stateless FastAPI microservice** that parses source repositories on the fly into an Abstract Syntax Tree (AST), Web Contract Map, and Config Key Map. It serves as a token-efficient code-inspection layer for Raphael's **Scout & Surgeon** code-editing pipeline—enabling multi-file project analysis using ~1.5k–3k tokens instead of reading entire files.

| Node | Install Path | Port |
|---|---|---|
| `orin-nano` (`192.168.1.116`) | `/opt/raphael-mapper` | `8003` |

The service runs under an **unprivileged system user** (`raphael`, `nologin` shell) inside an isolated Python `venv` at `/opt/raphael-mapper`. It is managed by a dedicated systemd unit.

## What Each Component Does (Plain English)

### Core Application (`main.py`)

The FastAPI app accepts a **tarball upload** of a source repository, extracts it in memory, and runs each file through the appropriate parser. It maintains a small in-process cache (up to **16 entries**) keyed by content hash to avoid re-parsing identical repos. Directories like `.git`, `__pycache__`, `venv`, `node_modules`, and `.pytest_cache` are ignored during traversal.

### Parsers

The mapper ships three parser modules, each targeting a different file family:

- **`parsers/py_parser.py`** — Uses Python's stdlib `ast` module to extract classes, functions, imports, and decorators from `.py` files. Produces structured per-file AST metadata.
- **`parsers/web_parser.py`** — Handles `.html`, `.css`, and `.js` files. Extracts HTML IDs, defined API routes, CSS selectors, and contract warnings from web assets.
- **`parsers/config_parser.py`** — Parses configuration files (YAML, TOML, INI, etc.) into a **Config Key Map**, giving Raphael a quick lookup of available settings without reading full config files.

## How It Is Deployed & Wired Together

### Deployment

Following the **Service Bringup SOP**, the mapper is deployed via an Ansible playbook from `homelab-iac`. The playbook:

1. Creates `/opt/raphael-mapper` on `orin-nano` (`192.168.1.116`).
2. Sets up the isolated Python `venv` and installs dependencies.
3. Deploys the systemd unit file and enables the service.

### Data Flow

```
Raphael (tool call)
  → POST tarball to orin-nano:8003
    → FastAPI extracts & dispatches to parsers
      → Returns structured AST / Web Contract / Config Map
        → Raphael consumes ~1.5k–3k tokens of metadata
```

The service is **stateless by design**—no database, no persistent storage. Each request is self-contained. The in-process LRU cache (16 entries, keyed by content hash) provides short-term deduplication only.

### Port & Network

| Aspect | Detail |
|---|---|
| Listen port | `8003` |
| Protocol | HTTP (FastAPI/uvicorn) |
| Auth | None (internal-only, LAN-bound) |
| Bind | `0.0.0.0:8003` on `orin-nano` |

### Systemd Unit

The service runs as a dedicated systemd unit under the `raphael` user. Standard operations:

- **Start/stop:** `systemctl start/stop raphael-mapper`
- **Logs:** `journalctl -u raphael-mapper`
- **Health check:** `curl http://192.168.1.116:8003/docs` (FastAPI auto-docs)

### Integration with Other Services

The mapper is consumed by Raphael's tool-calling layer during code-editing sessions. When Raphael needs to understand a repository's structure before making changes, it packages the repo as a tarball and POSTs it to the mapper. The returned structured metadata replaces the need to read individual files, dramatically reducing token consumption.

Recent orchestrator work (commit `350d283`) added a **4-zone KV cache architecture** and **thread lifecycle management**, which means the mapper's output feeds into a more sophisticated context-window management system. The harness also now caps consecutive tool parse/lint errors at 2 retries (commit `44e802c`), providing resilience if the mapper returns unexpected structures.

### Post-Deployment Hygiene

Per the SOP:

1. Commit any playbook changes to `homelab-iac`.
2. Update the wiki `services/` section with this runbook.
3. Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index so the mapper's documentation is searchable via semantic vector retrieval.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:47 PM EST.*
