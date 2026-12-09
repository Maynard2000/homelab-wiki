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

## How It Is Deployed & Wired Together

### Deployment

Following the homelab **Service Bringup SOP**, `raphael-mapper` was deployed via an Ansible playbook in `homelab-iac/playbooks/`. The standard procedure applies:

1. **Node selected** — `orin-nano` (`192.168.1.116`) chosen for its always-on availability and sufficient resources.
2. **Directory prepared** — `/opt/raphael-mapper` created on the node.
3. **Service deployed** — Ansible playbook copies the application code, sets up the Python `venv`, and installs dependencies.
4. **Service started** — systemd unit enabled and started on the node.
5. **Verified** — Health check confirmed the service responds on port `8003`.

### Data Flow

```
Raphael (orchestrator)
  │
  ├─► POST tarball ──► raphael-mapper:8003
  │                        │
  │                        ├─► py_parser.py    → AST map
  │                        ├─► web_parser.py   → Web Contract Map
  │                        └─► config_parser.py → Config Key Map
  │
  ◄── JSON response (1.5k–3k tokens) ◄──┘
```

Raphael sends a repository tarball via HTTP POST. The mapper extracts, parses, and returns a compact JSON summary. The in-process cache (keyed by content hash, max 16 entries) means repeated submissions of the same repo return instantly without re-parsing.

### Port & Network

- **Port `8003`** — FastAPI/uvicorn listens on this port on `orin-nano`. It is reachable only within the `192.168.1.0/24` homelab LAN; no external exposure is configured.

### Security Posture

- Runs as the `raphael` system user with a `nologin` shell—no interactive login possible.
- Python dependencies are isolated in a dedicated `venv`, preventing conflicts with system packages.
- The service is **stateless by design**: no persistent database or on-disk state beyond the in-memory cache, which is cleared on restart.

### Integration with the Broader Stack

`raphael-mapper` plugs into Raphael's tool-use pipeline. When the orchestrator needs to understand a codebase before making edits, it invokes the mapper as a tool call. The compact AST and contract maps feed directly into the **Scout** phase (identify what to change) and the **Surgeon** phase (apply targeted edits), keeping token usage well within the orchestrator's context window budget.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:09 AM EST.*
