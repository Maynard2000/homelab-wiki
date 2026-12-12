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
- **`parsers/config_parser.py`** — Parses configuration files (YAML, JSON, `.env`, INI) to produce a **Config Key Map**, giving Raphael visibility into every tunable setting across a project without reading raw config files.

### Recent Architectural Changes

Recent commits have hardened the mapper's integration with the broader Raphael pipeline:

- **4-Phase State Machine** — The harness was refactored into a `PLAN → VALIDATE → EXECUTE → UPDATE_STATE` state machine, ensuring mapper output is validated before any code edits are executed.
- **Tool Safety Invariant** — A sync between `TOOL SAFETY INVARIANT` and `harness_policy.MUTATING_TOOLS` ensures the mapper's read-only analysis never accidentally triggers mutating operations.
- **RAG Sync Integration** — `sync_rag` now includes OtterWiki content and sends deleted document paths during incremental syncs, keeping the Qdrant vector index current with the mapper's knowledge base.
- **Secret Redaction & Ticket Dedup** — Watchdog and ticketing layers now redact secrets from mapper output and deduplicate tickets using max-sequence IDs.

## How It Is Deployed & Wired Together

### Deployment Pipeline

The mapper is deployed via the Ansible playbook `~/homelab-iac/deploy_mapper.yml`. The standard bringup procedure (per `service-bringup-sop.md`) follows these steps:

1. **Node Selection** — `orin-nano` (`192.168.1.116`) is chosen for its CPU/RAM profile.
2. **Directory Prep** — `/opt/raphael-mapper` is created with an isolated Python `venv`.
3. **Ansible Deploy** — The playbook copies source, installs dependencies, and configures the systemd unit.
4. **Service Start** — `raphael-mapper.service` is started and enabled via systemd.
5. **Verification** — Health check on port `8003` confirms the service is responding.

### Port & Service Map on `orin-nano`

The mapper coexists with several other Raphael services on the same node:

| Service | Port | Systemd Unit |
|---|---|---|
| `raphael-stt` | `8001` | `raphael-stt.service` |
| `raphael-rag` | `8002` | `raphael-rag.service` |
| `raphael-mapper` | `8003` | `raphael-mapper.service` |
| `otterwiki` | `8080` | `otterwiki.service` |
| `raphael-router` | `8085` | `raphael-router.service` |
| `raphael-tts` | `8880` | `raphael-tts.service` |

Additionally, `qdrant` (port `6333`) and `nfs-server` (port `2049`) run on the node as detected services.

### Data Flow

1. **Input** — A tarball of a source repo is POSTed to `raphael-mapper` on port `8003`.
2. **Parse** — Files are routed to the correct parser (Python, Web, or Config) based on extension.
3. **Cache** — Results are cached in-process (up to 16 entries, keyed by content hash).
4. **Output** — Structured AST/Contract/Config metadata is returned as JSON (~1.5k–3k tokens).
5. **Downstream** — The Scout & Surgeon pipeline consumes this output to plan and execute multi-file code edits. The 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) ensures edits are safe.
6. **RAG Sync** — On every commit, `sync_rag` pushes updated knowledge (including OtterWiki pages) into Qdrant, keeping the vector index aligned with the mapper's analysis.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core output of the mapper—structured code representation that saves tokens vs. raw source |
| **API** | Application Programming Interface | The FastAPI framework exposes the mapper as an HTTP API |
| **CLI** | Command-Line Interface | Used for Ansible and systemd management commands |
| **CSS** | Cascading Style Sheets | Parsed by `web_parser.py` to extract selectors and contract warnings |
| **ENV** | Environment Variables | Config parser handles `.env` files to map tunable settings |
| **GPU** | Graphics Processing Unit | Node selection criteria in the bringup SOP |
| **HTML** | HyperText Markup Language | Parsed by `web_parser.py` to extract IDs and routes |
| **HTTP** | HyperText Transfer Protocol | Transport protocol for the mapper's REST API |
| **INI** | Initialization File Format | One of the config file types parsed by `config_parser.py` |
| **JSON** | JavaScript Object Notation | Output format for mapper results |
| **KV** | Key-Value | The Config Key Map is essentially a structured KV store of project settings |
| **NFS** | Network File System | Runs on `orin-nano` (port `2049`) alongside the mapper |
| **RAM** | Random Access Memory | Node resource budget factor in service placement |
| **RAG** | Retrieval-Augmented Generation | The mapper's output feeds into Qdrant via `sync_rag` for retrieval |
| **REST** | Representational State Transfer | Architectural style of the mapper's API |
| **SOP** | Standard Operating Procedure | The documented bringup process for new services |
| **STT** | Speech-to-Text | Co-located service (`raphael-stt`, port `8001`) on the same node |
| **TTS** | Text-to-Speech | Co-located service (`raphael-tts`, port `8880`) on the same node |
| **venv** | Virtual Environment | Python isolation mechanism keeping mapper dependencies self

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:20 AM EST.*
