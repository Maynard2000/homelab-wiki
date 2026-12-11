# Raphael AST Repo & Web Contract Mapper (`raphael-mapper`)

## What Is Installed & Where

`raphael-mapper` is a **stateless FastAPI microservice** that parses source repositories on the fly into an Abstract Syntax Tree (AST), Web Contract Map, and Config Key Map. It serves as a token-efficient code-inspection layer for Raphael's **Scout & Surgeon** code-editing pipeline—enabling multi-file project analysis using ~1.5k–3k tokens instead of reading entire files.

| Node | Install Path | Port |
|---|---|---|
| `orin-nano` (`192.168.1.116`) | `/opt/raphael-mapper` | `8003` |

The service runs under an **unprivileged system user** (`raphael`, `nologin` shell) inside an isolated Python `venv` at `/opt/raphael-mapper`. It is managed by a dedicated systemd unit (`raphael-mapper.service`) and is set to **enabled** state, meaning it starts automatically on boot.

## What Each Component Does (Plain English)

### Core Application (`main.py`)

The FastAPI app accepts a **tarball upload** of a source repository, extracts it in memory, and runs each file through the appropriate parser. It maintains a small in-process cache (up to **16 entries**) keyed by content hash to avoid re-parsing identical repos. Directories like `.git`, `__pycache__`, `venv`, `node_modules`, and `.pytest_cache` are ignored during traversal.

### Parsers

The mapper ships three parser modules, each targeting a different file family:

- **`parsers/py_parser.py`** — Uses Python's stdlib `ast` module to extract classes, functions, imports, and decorators from `.py` files. Produces structured per-file AST metadata.
- **`parsers/web_parser.py`** — Handles `.html`, `.css`, and `.js` files. Extracts HTML IDs, defined API routes, CSS selectors, and contract warnings from web assets.
- **`parsers/config_parser.py`** — Parses configuration files (YAML, TOML, INI, etc.) into a **Config Key Map**, giving Raphael a quick lookup of all configuration keys and their locations without reading full config files.

### Recent Enhancements (from Git history)

Recent commits have hardened the mapper and its surrounding pipeline:

- **4-Phase State Machine** — The harness was refactored into a `PLAN → VALIDATE → EXECUTE → UPDATE_STATE` state machine, improving reliability of code-edit operations that consume mapper output.
- **Incremental RAG Sync** — Deleted document paths are now sent during `sync_rag`, and OtterWiki is included in sync operations, keeping the Qdrant vector index current on every commit.
- **Tool Safety Invariant** — A safety policy (`harness_policy.MUTATING_TOOLS`) is synced with prompts to prevent unintended mutations.
- **Watchdog Hardening** — Two-stage stall abort, ticket deduplication, max-sequence IDs, and secret redaction were added to the watchdog and ticketing system.

## How It Is Deployed & Wired Together

### Deployment Pipeline

The mapper is deployed via **Ansible** using the playbook `~/homelab-iac/deploy_mapper.yml`. The standard bringup procedure follows the homelab SOP:

1. **Prepare directory** — `/opt/raphael-mapper` is created on `orin-nano`.
2. **Deploy via Ansible** — The playbook provisions the Python venv, copies source code, and configures the systemd unit.
3. **Start & enable** — `raphael-mapper.service` is started and set to `enabled` so it survives reboots.
4. **Verify** — Health check on port `8003` confirms the service is responding.

### Service Topology on `orin-nano`

`raphael-mapper` is one of several co-located services on `orin-nano`:

| Service | Port | Unit |
|---|---|---|
| `raphael-stt` | `8001` | `raphael-stt.service` |
| `raphael-rag` | `8002` | `raphael-rag.service` |
| `raphael-mapper` | `8003` | `raphael-mapper.service` |
| `otterwiki` | `8080` | `otterwiki.service` |
| `raphael-router` | `8085` | `raphael-router.service` |
| `raphael-tts` | `8880` | `raphael-tts.service` |

Additionally, `qdrant` (port `6333`) and `nfs-server` (port `2049`) run on the same node.

### Data Flow

1. **Raphael's Scout & Surgeon pipeline** packages a target repository as a tarball.
2. The tarball is **POSTed** to `raphael-mapper` on port `8003`.
3. The mapper parses each file, returning a compact AST / Web Contract / Config Key Map.
4. Raphael uses this structured output (~1.5k–3k tokens) to plan and execute multi-file code edits **without** reading entire source files into context.
5. The mapper is **stateless**—no persistent database. The in-process cache (16 entries, content-hash keyed) is the only memory retained between requests.

### Infrastructure as Code

All deployment configuration lives in the `homelab-iac` Git repository. The `profile_infra.yaml` file declares `raphael-mapper` with its port (`8003`), systemd unit name, and desired state (`enabled`). This means any drift (e.g., service stopped manually) can be detected and corrected by re-running the Ansible playbook.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core output of the mapper—structured code representation that saves tokens vs. raw source |
| **API** | Application Programming Interface | The mapper exposes a FastAPI HTTP endpoint for tarball uploads |
| **IaC** | Infrastructure as Code | Deployment is declarative via Ansible playbooks in `homelab-iac` |
| **RAG** | Retrieval-Augmented Generation | Mapper output feeds into RAG pipelines; `sync_rag` keeps Qdrant index current |
| **KV** | Key-Value | The in-process cache uses content hashes as keys for fast lookup |
| **YAML** | Yet Another Markup Language | Config format used in `profile_infra.yaml` and parsed by `config_parser.py` |
| **INI** | Initialization (file format) | Another config format the config parser supports |
| **TOML** | Tom's Obvious Minimal Language | Config format parsed by the config parser |
| **venv** | Virtual Environment | Python isolation ensuring mapper dependencies don't conflict with other services |
| **SOP** | Standard Operating Procedure | The documented bringup process followed for mapper deployment |
| **NFS** | Network File System | Runs on the same node (`orin-nano`), providing shared storage to other services |
| **ID** | Identifier | HTML IDs extracted by the web parser for contract mapping |
| **CSS** | Cascading Style Sheets | Web assets parsed by `web_parser.py` for selector extraction |
| **JS** | JavaScript | Web assets parsed by `web_parser.py` for API route discovery |
| **STT** | Speech-to-Text | Co-located service on `orin-nano` (port `8001`) |
| **TTS** | Text-to-Speech | Co-located service on `orin-nano` (port `8880`) |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:08 PM EST.*
