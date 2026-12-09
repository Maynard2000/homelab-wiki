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

### Output Contract

Each parse request returns a structured JSON payload containing:

- **AST summary** — per-file class/function signatures and import graphs
- **Web contract map** — route definitions, DOM IDs, and CSS selectors
- **Config key map** — flattened key paths with file origins

This compact output is what gets injected into Raphael's context window during code-editing sessions, replacing raw file reads.

## How It Is Deployed & Wired Together

### Deployment

The service follows the standard **Service Bringup SOP**:

1. **Node selected:** `orin-nano` (`192.168.1.116`) — chosen for its always-on availability and sufficient resources for lightweight parsing workloads.
2. **Directory prepared:** `/opt/raphael-mapper` created on the node.
3. **Ansible playbook:** Deployed via `~/homelab-iac/playbooks/` using the standard playbook pattern.
4. **Systemd unit:** The service is started and enabled via a dedicated systemd unit, ensuring it survives reboots and restarts on failure.
5. **Verification:** Health check and log review confirm the service is operational on port `8003`.

### Data Flow

```
Raphael (orchestrator)
  │
  ├─► POST tarball ──► raphael-mapper:8003
  │                        │
  │                        ├─ Extract in memory
  │                        ├─ Route files to parsers
  │                        ├─ Cache result (LRU, 16 entries)
  │                        │
  │◄── JSON response ─────┘
  │
  └─► Inject compact AST/contract into LLM context
```

The mapper is **stateless by design**—no database, no persistent storage. The in-process LRU cache is the only state, and it evaporates on restart. This keeps the service simple to deploy, monitor, and roll back.

### Integration with the Broader Stack

- **Orchestrator integration:** Recent commits show the orchestrator now uses a **4-zone KV cache architecture** with thread lifecycle management and a context-aware `create_tool` gate. The mapper's output feeds into this pipeline as a tool result, allowing Raphael to reason about code structure without consuming the full 24,576-token context window on raw source.
- **Error resilience:** The harness caps consecutive tool parse/lint errors at **2 retries**, preventing runaway loops if the mapper returns malformed output.
- **Wiki guard alignment:** The `_wiki_guard` module enforces a max 4-column mobile table linter and centralizes path/markdown linting—ensuring documentation about the mapper (and all services) stays consistent and mobile-friendly.

### Post-Deployment Hygiene

Per the SOP, after any change to `raphael-mapper`:

- Commit updates to the `homelab-iac` repository
- Update the wiki page in `services/`
- Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:51 AM EST.*
