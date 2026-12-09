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
- **`parsers/config_parser.py`** — Parses configuration files (YAML, TOML, INI, etc.) into a **Config Key Map**, giving Raphael a quick lookup of available settings without reading raw config files.

### Output Contract

Each parse request returns a structured JSON payload containing:

- **AST summary** — per-file class/function signatures and import graphs
- **Web contract map** — route definitions, element IDs, and CSS selectors
- **Config key map** — flattened key-value inventory of all config files

This compact representation lets Raphael reason about an entire project within a few thousand tokens, dramatically reducing context-window pressure during code-editing sessions.

## How It Is Deployed & Wired Together

### Deployment

The service follows the homelab's standard **Service Bringup SOP**:

1. **Node selection** — Deployed on `orin-nano` (`192.168.1.116`), chosen for its always-on availability and sufficient resources.
2. **Directory preparation** — Service directory created at `/opt/raphael-mapper` with ownership set to the `raphael` user.
3. **Ansible playbook** — Deployed via `~/homelab-iac/playbooks/` using an Ansible playbook that copies application code, sets up the Python `venv`, and installs dependencies.
4. **Systemd unit** — A dedicated systemd service unit manages the FastAPI process (typically via `uvicorn`), ensuring the service starts on boot and restarts on failure.
5. **Verification** — Post-deploy health check confirms the service responds on port `8003`.

### Data Flow

```
Raphael (orchestrator)
  │
  ├─► tarball POST ──► raphael-mapper:8003
  │                        │
  │                        ├─ extract & traverse repo
  │                        ├─ route files to parsers
  │                        │   ├─ py_parser.py  (.py)
  │                        │   ├─ web_parser.py (.html/.css/.js)
  │                        │   └─ config_parser.py (YAML/TOML/INI)
  │                        │
  │                        └─ return JSON (AST + contracts + config keys)
  │
  └─► uses structured output for Scout & Surgeon edits
```

### Key Design Decisions

- **Stateless by design** — No persistent database. The in-process LRU cache (16 entries) is ephemeral and lost on restart, keeping the service simple and crash-safe.
- **Unprivileged execution** — The `raphael` user has a `nologin` shell, limiting blast radius if the service is compromised.
- **Content-hash caching** — Identical repos submitted in quick succession skip re-parsing, reducing latency for iterative development workflows.
- **Directory pruning** — Standard noise directories (`.git`, `__pycache__`, `venv`, `node_modules`, `.pytest_cache`) are excluded at traversal time, keeping parse times low and output focused on source code.

### Integration with the Broader Stack

`raphael-mapper` operates as a **tool service** within Raphael's orchestrator. When Raphael needs to understand a codebase before making edits, it packages the target repo as a tarball and POSTs it to the mapper. The structured JSON response feeds directly into the **Scout** phase (analysis) and **Surgeon** phase (targeted edits), enabling precise, multi-file code modifications without loading entire files into the LLM context window.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:56 AM EST.*
