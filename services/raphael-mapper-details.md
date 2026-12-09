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

Each parse request returns a single JSON payload containing:

- **AST summary** — per-file class/function signatures, import graph
- **Web contract map** — route definitions, DOM IDs, CSS selectors
- **Config key map** — flattened key paths with file origin

This compact output lets Raphael reason about an entire project structure in a single tool call, staying well within the 24,576-token context window.

## How It Is Deployed & Wired Together

### Deployment

The service follows the homelab's standard bringup SOP:

1. **Node selection** — Deployed on `orin-nano` (`192.168.1.116`), chosen for its always-on availability and sufficient resources for lightweight Python workloads.
2. **Directory preparation** — Service directory created at `/opt/raphael-mapper` with ownership assigned to the `raphael` user.
3. **Ansible playbook** — Deployed via a playbook in `~/homelab-iac/playbooks/`, which copies application code, sets up the Python `venv`, and installs dependencies.
4. **Systemd unit** — A dedicated systemd service unit starts the FastAPI app on boot and manages restarts. The unit runs as the unprivileged `raphael` user.
5. **Verification** — Post-deploy health check confirms the service responds on port `8003`.

### Data Flow

```
Raphael (tool call)
  → tarball of target repo
    → POST to orin-nano:8003
      → FastAPI extracts & routes files to parsers
        → JSON response (AST + Web + Config maps)
          → Raphael consumes compact output
```

### Integration Points

- **Orchestrator** — Recent commits (`350d283`) added a 4-zone KV cache architecture and a `create_tool` gate, meaning `raphael-mapper` is now invoked through the orchestrator's context-aware tool dispatch rather than direct calls.
- **Harness error handling** — Commit `44e802c` caps consecutive tool parse/lint errors at 2 retries, so if `raphael-mapper` returns malformed output, the harness will retry up to twice before escalating.
- **Wiki guard** — Commits `c1c32d0`, `5c1e1ca`, and `e81bcd5` added defensive tool JSON/Markdown parsing and error recovery in `_wiki_guard`, ensuring that mapper output consumed by wiki tooling is validated before rendering.

### Port & Network Summary

| Service | Endpoint | Protocol |
|---|---|---|
| `raphael-mapper` | `orin-nano:8003` | HTTP (FastAPI) |

The service is reachable only within the `192.168.1.0/24` homelab network. No external exposure is configured.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:15 PM EST.*
