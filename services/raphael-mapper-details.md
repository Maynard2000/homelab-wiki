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
- **`parsers/config_parser.py`** — Parses configuration files (YAML, TOML, INI, etc.) into a **Config Key Map**, giving Raphael a quick lookup of all tunable keys and their current values across a project.

### Output Contract

Every parse request returns a single JSON payload containing:

- **AST summary** — file-by-file class/function signatures and import graph
- **Web contract map** — route definitions, DOM IDs, and CSS selectors
- **Config key map** — flattened key-value inventory of all config files

This compact output is what feeds into Raphael's orchestrator tool-calling loop, keeping token usage low during multi-file code edits.

## How It Is Deployed & Wired Together

### Deployment

The service follows the standard **Service Bringup SOP**:

1. **Node selected:** `orin-nano` (`192.168.1.116`) — chosen for its always-on availability and sufficient CPU/RAM for lightweight parsing workloads.
2. **Directory prepared:** `/opt/raphael-mapper` created on the target node.
3. **Ansible playbook** deploys the application code, creates the `venv`, and installs dependencies.
4. **Systemd unit** starts and enables the service on boot.
5. **Verification:** Health check endpoint confirmed, logs reviewed.

### Data Flow

```
Raphael Orchestrator
  │
  ├─► POST tarball ──► raphael-mapper:8003
  │                        │
  │                        ├─ Extract & traverse repo
  │                        ├─ Route files to parsers
  │                        │   ├─ py_parser.py   (.py)
  │                        │   ├─ web_parser.py  (.html/.css/.js)
  │                        │   └─ config_parser.py (YAML/TOML/INI)
  │                        │
  │                        ├─ Cache result (LRU, 16 entries)
  │                        └─ Return JSON (AST + contracts + config)
  │
  └─► Receives compact JSON ──► Feeds into Scout/Surgeon edit pipeline
```

### Key Design Decisions

- **Stateless by design:** No persistent database. The in-process LRU cache is ephemeral—restarts clear it. This keeps the service simple and easy to redeploy.
- **Unprivileged execution:** The `raphael` user has no login shell and minimal filesystem permissions, reducing blast radius if the service is compromised.
- **Port 8003:** Dedicated port on `orin-nano`, verified available per the pre-flight checklist before deployment.

### Integration with the Broader Stack

`raphael-mapper` is one of several specialized tools in Raphael's orchestrator. Recent orchestrator updates (commit `350d283`) introduced a **4-zone KV cache architecture** and a **context-aware `create_tool` gate**, meaning tool invocations like mapper calls are now gated by context relevance. The harness also caps consecutive tool parse/lint errors at **2 retries** (commit `44e802c`), preventing runaway loops if a repo fails to parse cleanly.

The mapper complements the **Semantic Vector RAG** system (planned for `z170n` / `192.168.1.103` and `sandbox` / `192.168.1.99`), which handles runbook retrieval. Together they give Raphael both **code-level understanding** (via mapper) and **operational knowledge** (via vector RAG) without exceeding the 24,576-token context window.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:02 AM EST.*
