# Raphael AST Repo & Web Contract Mapper (`raphael-mapper`)

## What Is Installed & Where

`raphael-mapper` is a **stateless FastAPI microservice** that parses source repositories on the fly into an Abstract Syntax Tree (AST), Web Contract Map, and Config Key Map. It serves as a token-efficient code-inspection layer for Raphael's **Scout & Surgeon** code-editing pipeline—enabling multi-file project analysis using ~1.5k–3k tokens instead of reading entire files.

| Node | Install Path | Port |
|---|---|---|
| `orin-nano` (`192.168.1.116`) | `/opt/raphael-mapper` | `8003` |

The service runs under an **unprivileged system user** (`raphael`, `nologin` shell) inside an isolated Python `venv` at `/opt/raphael-mapper`. It is managed by a dedicated systemd unit (`raphael-mapper.service`), set to **enabled** state so it starts automatically on boot.

## What Each Component Does (Plain English)

### Core Application (`main.py`)

The FastAPI app accepts a **tarball upload** of a source repository, extracts it in memory, and runs each file through the appropriate parser. It maintains a small in-process cache (up to **16 entries**) keyed by content hash to avoid re-parsing identical repos. Directories like `.git`, `__pycache__`, `venv`, `node_modules`, and `.pytest_cache` are ignored during traversal.

### Parsers

The mapper ships three parser modules, each targeting a different file family:

- **`parsers/py_parser.py`** — Uses Python's stdlib `ast` module to extract classes, functions, imports, and decorators from `.py` files. Produces structured per-file AST metadata.
- **`parsers/web_parser.py`** — Handles `.html`, `.css`, and `.js` files. Extracts HTML IDs, defined API routes, CSS selectors, and contract warnings from web assets.
- **`parsers/config_parser.py`** — Parses configuration files (YAML, JSON, `.env`, etc.) to produce a **Config Key Map**, giving Raphael visibility into settings, feature flags, and environment variables across a project.

### Role in the Scout & Surgeon Pipeline

When Raphael needs to edit code across multiple files, it doesn't blindly read every file. Instead, it sends a repo tarball to `raphael-mapper`, which returns a compact structural summary. The **Scout** phase uses this summary to identify which files and symbols are relevant. The **Surgeon** phase then reads only those specific files for targeted edits. This two-phase approach dramatically reduces token consumption.

## How It Is Deployed & Wired Together

### Deployment

The service is deployed via the Ansible playbook `~/homelab-iac/deploy_mapper.yml`. The playbook follows the standard **Service Bringup SOP**:

1. Creates the `/opt/raphael-mapper` directory on `orin-nano`.
2. Sets up an isolated Python `venv` and installs dependencies.
3. Configures the `raphael-mapper.service` systemd unit.
4. Enables and starts the service.

### Service Topology on `orin-nano`

`raphael-mapper` runs alongside several other services on `orin-nano`:

| Service | Port | Systemd Unit |
|---|---|---|
| `raphael-mapper` | `8003` | `raphael-mapper.service` |
| `raphael-router` | `8085` | `raphael-router.service` |
| `raphael-tts` | `8880` | `raphael-tts.service` |
| `otterwiki` | `8080` | `otterwiki.service` |

### Data Flow

1. **Raphael (LLM agent)** sends a tarball of the target repo to `http://192.168.1.116:8003`.
2. `raphael-mapper` parses, caches, and returns a structured JSON summary (AST + web contracts + config keys).
3. Raphael's Scout phase consumes this summary to plan edits.
4. The Surgeon phase reads only the flagged files for surgical changes.

The mapper is **stateless by design**—no database, no persistent storage. The in-memory cache (16 entries, content-hash keyed) is the only state, and it evaporates on restart. This keeps the service footprint minimal and eliminates backup/migration concerns.

### Recent Changes

Recent commits show active hardening and integration work:

- **4-phase state machine refactor** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) for the harness that drives mapper-adjacent workflows.
- **Incremental RAG sync** now sends deleted document paths, keeping the Qdrant vector index in sync with repo changes.
- **OtterWiki integration** added to `sync_rag` and Qdrant sync on every commit.
- **Tool safety invariant** synced with `harness_policy.MUTATING_TOOLS` to prevent unsafe operations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core output of `raphael-mapper`—a structured tree representation of source code that lets Raphael understand code structure without reading full files. |
| **API** | Application Programming Interface | The HTTP interface `raphael-mapper` exposes for Raphael to query repo structure. |
| **YAML** | YAML Ain't Markup Language | Config format used in `profile_infra.yaml` and `deploy_mapper.yml` for declarative service definitions. |
| **JSON** | JavaScript Object Notation | The response format `raphael-mapper` returns after parsing a repo. |
| **SOP** | Standard Operating Procedure | The documented bringup process (`service-bringup-sop.md`) that governs how new services like `raphael-mapper` are deployed. |
| **venv** | Virtual Environment | Python's isolated package environment, keeping `raphael-mapper` dependencies separate from system Python. |
| **RAG** | Retrieval-Augmented Generation | The pattern where Raphael queries a vector database (Qdrant) for relevant context; `raphael-mapper` feeds into this by keeping repo docs synced. |
| **IaC** | Infrastructure as Code | The `homelab-iac` repo and Ansible playbooks that define all service deployments declaratively. |
| **TTS** | Text-to-Speech | A sibling service (`raphael-tts`, port `8880`) on `orin-nano` that converts text to audio for Raphael's voice output. |
| **FastAPI** | — | The Python web framework used to build `raphael-mapper`'s HTTP server; chosen for async support and automatic docs. |
| **systemd** | — | Linux's init system; `raphael-mapper.service` ensures the mapper starts on boot and restarts on failure. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:06 PM EST.*
