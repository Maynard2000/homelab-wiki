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
- **`parsers/config_parser.py`** — Parses configuration files (YAML, TOML, INI, etc.) into a **Config Key Map**, giving Raphael a quick lookup of available settings and their current values without reading full config files.

## How It Is Deployed & Wired Together

### Deployment

Following the **Service Bringup SOP**, the mapper was deployed via an Ansible playbook in `homelab-iac/playbooks/`. The standard flow:

1. **Node selected:** `orin-nano` (`192.168.1.116`) — chosen for its always-on availability and sufficient resources.
2. **Directory prepared:** `/opt/raphael-mapper` created on the target node.
3. **Service deployed:** Ansible playbook copies the application code, creates the Python `venv`, and installs dependencies.
4. **Systemd unit:** A dedicated unit file manages the FastAPI process (via `uvicorn`), ensuring it starts on boot and restarts on failure.
5. **Verification:** Health check against port `8003` confirms the service is responding.

### Data Flow

```
Raphael (orchestrator)
  │
  ├─► POST tarball ──► raphael-mapper:8003
  │                        │
  │                        ├─► py_parser.py    → AST metadata
  │                        ├─► web_parser.py   → Web Contract Map
  │                        ├─► config_parser.py → Config Key Map
  │                        │
  │◄── JSON response ──────┘
  │    (structured, ~1.5k–3k tokens)
```

Raphael sends a repository tarball via HTTP POST. The mapper parses every relevant file, caches the result by content hash, and returns a compact JSON payload. This lets Raphael reason about an entire project's structure without consuming its full context window on raw source code.

### Port & Network

| Endpoint | Port | Protocol |
|---|---|---|
| `orin-nano` (`192.168.1.116`) | `8003` | HTTP (FastAPI/uvicorn) |

The service is reachable only on the local `192.168.1.0/24` network. No external exposure is configured.

### Integration with the Broader Stack

- **Orchestrator:** The recent commit `350d283` added a **4-zone KV cache architecture** with thread lifecycle and a context-aware `create_tool` gate. The mapper is one of the tools Raphael can invoke during code-analysis phases.
- **Harness error handling:** Commit `44e802c` caps consecutive tool parse/lint errors at **2 retries**, preventing runaway loops if the mapper returns malformed output.
- **Wiki & RAG:** The mapper's output feeds into Raphael's reasoning but is not itself indexed in the Semantic Vector RAG store (which lives on `sandbox` (`192.168.1.99`) using sqlite-vec). The mapper is a **runtime tool**, not a persistent knowledge source.

### Key Design Decisions

- **Stateless by design:** No database, no persistent storage beyond the in-process LRU cache. Restarts lose nothing critical.
- **Unprivileged user:** Runs as `raphael` with `nologin` shell—no interactive access, minimal attack surface.
- **Token efficiency:** The entire point is compression. A 50-file repo that would cost ~50k tokens to read raw comes back as ~2k tokens of structured metadata.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:21 PM EST.*
