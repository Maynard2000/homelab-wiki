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
- **`parsers/config_parser.py`** — Parses configuration files (YAML, TOML, INI, etc.) into a **Config Key Map**, giving Raphael a quick lookup of every setting key and its location without reading the full file.

### Recent Architectural Changes

Recent commits have hardened the mapper's integration with the broader Raphael pipeline:

- **4-Phase State Machine** — The harness was refactored into a `PLAN → VALIDATE → EXECUTE → UPDATE_STATE` state machine, ensuring mapper output is consumed in a structured, auditable flow.
- **Incremental RAG Sync** — Deleted document paths are now sent during incremental `sync_rag`, and OtterWiki is included in both `sync_rag` and Qdrant sync on every commit, keeping the vector index fresh.
- **Tool Safety Invariant** — The prompt layer now syncs `TOOL SAFETY INVARIANT` with `harness_policy.MUTATING_TOOLS`, preventing the mapper's output from triggering unintended mutations.

## How It Is Deployed & Wired Together

### Deployment

The service is deployed via the Ansible playbook `~/homelab-iac/deploy_mapper.yml`. Following the standard bringup SOP:

1. **Prepare directory** — `/opt/raphael-mapper` is created on `orin-nano`.
2. **Deploy via Ansible** — The playbook copies source, sets up the isolated `venv`, and installs dependencies.
3. **Systemd unit** — `raphael-mapper.service` is registered, enabled, and started. The unit runs as the `raphael` system user with a `nologin` shell for security isolation.
4. **Verify** — Health check on port `8003` confirms the service is responding.

### Service Integration on `orin-nano`

`raphael-mapper` runs alongside several other services on the same node:

| Service | Port | Unit |
|---|---|---|
| `raphael-stt` | `8001` | `raphael-stt.service` |
| `raphael-rag` | `8002` | `raphael-rag.service` |
| `raphael-mapper` | `8003` | `raphael-mapper.service` |
| `otterwiki` | `8080` | `otterwiki.service` |
| `raphael-router` | `8085` | `raphael-router.service` |
| `raphael-tts` | `8880` | `raphael-tts.service` |

Additional services detected on the node include **Qdrant** (port `6333`, vector database for RAG) and **NFS server** (port `2049`).

### Data Flow

1. **Input** — A source repository is tarballed and uploaded to `raphael-mapper` on port `8003`.
2. **Parse** — Files are routed to the correct parser (Python, Web, or Config) based on extension.
3. **Output** — Structured AST, Web Contract Map, and Config Key Map are returned as compact JSON (~1.5k–3k tokens).
4. **Consumption** — The Scout & Surgeon pipeline uses this output to plan and execute multi-file code edits without loading full source files into the LLM context.
5. **RAG Sync** — On every commit, `sync_rag` pushes updated document paths (including deletions) to Qdrant, keeping the vector index aligned with the latest codebase state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core output of the mapper—a structured tree representation of source code that lets Raphael understand code structure without reading every line. |
| **API** | Application Programming Interface | The FastAPI framework powers the mapper's HTTP endpoints; also refers to routes extracted by the web parser. |
| **RAG** | Retrieval-Augmented Generation | The mapper's output feeds into RAG pipelines; `sync_rag` keeps the Qdrant vector index current with latest code. |
| **KV** | Key-Value | The mapper's in-process cache uses content hashes as keys to avoid redundant parsing. |
| **YAML** | YAML Ain't Markup Language | Config files parsed by `config_parser.py`; also the format for Ansible playbooks and infra profiles. |
| **INI** | Initialization (file format) | Another config format the config parser handles, common in older Python projects. |
| **TOML** | Tom's Obvious, Minimal Language | Config format (used by Rust/Python projects) supported by the config parser. |
| **JSON** | JavaScript Object Notation | The structured output format returned by the mapper's API endpoints. |
| **SOP** | Standard Operating Procedure | The documented bringup process followed when deploying the mapper. |
| **NFS** | Network File System | Detected on `orin-nano` (port `2049`); enables shared filesystem access across homelab nodes. |
| **venv** | Virtual Environment (Python) | Isolates the mapper's Python dependencies from the system, preventing version conflicts. |
| **IaC** | Infrastructure as Code | The `homelab-iac` repo and Ansible playbooks that define and deploy the mapper declaratively. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:22 PM EST.*
