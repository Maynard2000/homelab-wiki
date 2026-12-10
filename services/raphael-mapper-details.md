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

After individual file parsing, the mapper performs **cross-file contract verification**—checking that API routes defined in Python backends are actually called by frontend assets, that config keys referenced in code exist in config files, and flagging mismatches as contract warnings.

## How It Is Deployed & Wired Together

### Deployment

The service is deployed via an **Ansible playbook** at `~/homelab-iac/deploy_mapper.yml`. The playbook:

1. Ensures the `raphael` system user exists (unprivileged, `nologin` shell)
2. Creates the `/opt/raphael-mapper` directory
3. Sets up an isolated Python `venv` and installs dependencies
4. Configures and enables the systemd unit

### Systemd Unit

| Unit Name | State | Port |
|---|---|---|
| `raphael-mapper.service` | enabled & running | `8003` |

The unit is registered in `homelab-iac/profile_infra.yaml` under the `orin-nano` node's service manifest, listed alongside other co-located services.

### Data Flow

1. **Input:** Raphael's code-editing pipeline sends a tarball of the target repository via HTTP POST to `192.168.1.116:8003`.
2. **Processing:** The service extracts, parses, and cross-verifies all relevant files in memory.
3. **Output:** Returns a compact JSON payload containing the AST, Web Contract Map, Config Key Map, and any contract warnings—typically 1.5k–3k tokens.
4. **Caching:** Identical repos (by content hash) are served from the in-process cache without re-parsing.

### Co-located Services on `orin-nano`

The mapper runs alongside several other services on the same node:

| Service | Port | Unit |
|---|---|---|
| `raphael-stt` | `8001` | running |
| `raphael-rag` | `8002` | running |
| `raphael-mapper` | `8003` | running |
| `otterwiki` | `8080` | running |
| `raphael-router` | `8085` | running |
| `raphael-tts` | `8880` | running |

### Post-Deployment Hygiene

Per the service bringup SOP, after any deployment or change:

- Commit updates to the `homelab-iac` repository
- Update the wiki `services/` section
- Run `wiki_manage` with `action="reindex"` to refresh the Qdrant RAG index

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:43 PM EST.*
