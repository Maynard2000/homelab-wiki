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
- **`parsers/config_parser.py`** — Parses configuration files (YAML, TOML, INI, etc.) into a **Config Key Map**, giving Raphael a quick lookup of all configuration keys across a project.

### Cross-File Contract Verification

After individual file parsing, the mapper runs a **contract verification pass** that cross-references extracted symbols, routes, and config keys across files. This catches broken imports, missing route definitions, and dangling config references—surfacing them as structured warnings rather than requiring Raphael to read every file.

## How It Is Deployed & Wired Together

### Deployment Pipeline

The service is deployed via an **Ansible playbook** at `~/homelab-iac/deploy_mapper.yml`. The playbook performs these steps in order:

1. Ensures the `raphael` system user exists (unprivileged, `nologin` shell).
2. Creates the `/opt/raphael-mapper` directory.
3. Sets up an isolated Python `venv` and installs dependencies.
4. Configures and enables the `raphael-mapper.service` systemd unit.
5. Starts the service and verifies it is running.

### Systemd Unit

| Property | Value |
|---|---|
| Unit name | `raphael-mapper.service` |
| State | `enabled` (starts on boot) |
| Runtime state | `running` |

The unit runs the FastAPI app under the `raphael` user, bound to port **8003** on `orin-nano`.

### Network & Port Layout

`raphael-mapper` listens on port `8003` on `orin-nano`. It sits alongside several other services on the same node:

| Service | Port |
|---|---|
| `raphael-stt` | `8001` |
| `raphael-rag` | `8002` |
| `raphael-mapper` | `8003` |
| `otterwiki` | `8080` |
| `raphael-router` | `8085` |

Additionally, `orin-nano` runs infrastructure services detected on standard ports:

- **NFS server** on port `2049`
- **Qdrant** (vector DB) on port `6333`
- **raphael-tts** on port `8880`

### Data Flow

1. **Input:** Raphael's code-editing pipeline packages a target repository as a tarball and POSTs it to `raphael-mapper` on port `8003`.
2. **Processing:** The service extracts the tarball in memory, routes each file to the correct parser based on extension, and builds the AST, Web Contract Map, and Config Key Map.
3. **Cache:** Results are cached in-process (up to 16 entries, keyed by content hash). Identical repos return instantly without re-parsing.
4. **Output:** The structured maps are returned as JSON—compact enough (~1.5k–3k tokens) for Raphael to consume directly in context without reading raw source files.

### Infrastructure Registration

The service is registered in `homelab-iac/profile_infra.yaml` under `orin-nano`'s service profile, ensuring it is tracked in inventory and monitored. The `service-bringup-sop.md` governs any future redeployment or migration: select node, prepare directory, deploy via Ansible, verify health, commit to `homelab-iac`, and reindex the Qdrant RAG store.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:27 AM EST.*
