# Raphael AST Repo & Web Contract Mapper (`raphael-mapper`)

## What Is Installed & Where

`raphael-mapper` is a **stateless FastAPI microservice** that parses source repositories on the fly into an Abstract Syntax Tree (AST), Web Contract Map, and Config Key Map. It serves as a token-efficient code-inspection layer for Raphael's code-editing pipeline—enabling multi-file project analysis using ~1.5k–3k tokens instead of reading entire files.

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
- **`parsers/config_parser.py`** — Parses configuration files (YAML, TOML, INI, etc.) into a **Config Key Map**, giving Raphael a quick lookup of all configuration keys and their locations across the repo.

### Cross-File Contract Verification

After all files are parsed, the mapper runs a **contract verification pass** that cross-references the AST, web contract, and config key map. This catches inconsistencies—e.g., a route defined in Python but referenced in a template, or a config key used in code but never declared.

## How It Is Deployed & Wired Together

### Deployment via Ansible

The service is deployed using the Ansible playbook `~/homelab-iac/deploy_mapper.yml`. The playbook performs these steps in order:

1. **Create system user** — Ensures the `raphael` user exists with `nologin` shell and no password.
2. **Create install directory** — Sets up `/opt/raphael-mapper` with correct ownership.
3. **Provision Python venv** — Creates an isolated virtual environment and installs dependencies.
4. **Deploy systemd unit** — Installs and enables `raphael-mapper.service`.
5. **Start & verify** — Starts the service and confirms it is active.

### Systemd Unit

The service is managed by **`raphael-mapper.service`**, which is configured and enabled to start on boot. It runs the FastAPI app under the `raphael` user on port **8003**.

### Data Flow

```
Client (Raphael pipeline)
  │
  │  POST /upload (tarball of repo)
  ▼
raphael-mapper (orin-nano:8003)
  │
  ├─ Extract tarball in memory
  ├─ Route files → py_parser / web_parser / config_parser
  ├─ Build AST + Web Contract + Config Key Map
  ├─ Run cross-file contract verification
  └─ Return structured JSON response
```

### Health Check

Verify the service is running:

```bash
curl -s "http://192.168.1.116:8003/health"
```

### Recent Capability Additions

Per recent commits, the mapper ecosystem now includes:

- **`code_audit_indexer`** — A tool for indexing and auditing codebases.
- **`hardware-agnostic scan_source_directories`** — Scans source directories without hardware-specific assumptions.
- **Agent mutation confirmation gate** — A safety gate requiring confirmation before destructive mutations.
- **Context routing** — Heavy audit/scan tasks are routed to `agx-orin` with 65K context; policy questions skip tool invocation.

## Quick Reference

| Item | Value |
|---|---|
| Host | `orin-nano` (`192.168.1.116`) |
| Port | `8003` |
| Systemd unit | `raphael-mapper.service` |
| Install path | `/opt/raphael-mapper` |
| System user | `raphael` (nologin) |
| Deploy playbook | `~/homelab-iac/deploy_mapper.yml` |
| Health endpoint | `GET /health` |
| Upload endpoint | `POST /upload` (tarball) |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 12:22 AM EST.*
