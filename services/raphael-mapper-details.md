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
- **`parsers/config_parser.py`** — Parses configuration files (YAML, TOML, INI, etc.) into a **Config Key Map**, giving Raphael a quick lookup of all configuration keys and their locations across a project.

### Recent Architectural Changes

Recent commits reveal significant internal evolution:

- **4-Phase State Machine:** The harness was refactored into a strict `PLAN → VALIDATE → EXECUTE → UPDATE_STATE` pipeline, ensuring every code edit passes through validation before execution.
- **Tool Safety Invariant:** A safety layer now syncs with `harness_policy.MUTATING_TOOLS`, preventing destructive operations from running without explicit guardrails.
- **2-Stage Stall Abort & Ticket Dedup:** The watchdog system gained a two-stage abort mechanism for stalled operations, along with ticket deduplication, max-sequence IDs, and secret redaction in logs.
- **RAG Sync Integration:** The mapper now participates in `sync_rag` workflows—sending deleted document paths during incremental syncs and syncing with Qdrant on every commit.

## How It Is Deployed & Wired Together

### Deployment Pipeline

The service is deployed via an **Ansible playbook** at `~/homelab-iac/deploy_mapper.yml`. Following the homelab's standard bringup SOP:

1. **Node Selection:** `orin-nano` (`192.168.1.116`) was chosen for its resource profile.
2. **Directory Prep:** `/opt/raphael-mapper` created with an isolated Python `venv`.
3. **Playbook Deploy:** Ansible pushes code, installs dependencies, and configures the systemd unit.
4. **Service Start:** `raphael-mapper.service` is started and enabled.
5. **Verification:** Health check and log review confirm the service is running.

### Systemd & Port Configuration

From `profile_infra.yaml`, the service is tracked as:

- **Unit:** `raphael-mapper.service`
- **Port:** `8003`
- **State:** `enabled` (starts on boot)

The service sits alongside other Raphael components on `orin-nano`:

| Service | Port | Unit |
|---|---|---|
| `raphael-stt` | `8001` | `raphael-stt.service` |
| `raphael-rag` | `8002` | `raphael-rag.service` |
| `raphael-mapper` | `8003` | `raphael-mapper.service` |
| `raphael-router` | `8085` | `raphael-router.service` |

### Data Flow

1. **Input:** Raphael's Scout & Surgeon pipeline sends a tarball of the target repository to `http://orin-nano:8003`.
2. **Processing:** The mapper extracts, parses, and returns structured AST/contract/config metadata.
3. **Output:** The token-efficient summary is fed back into the LLM context window, replacing full file reads.
4. **RAG Sync:** On every commit, the mapper's output is synced to **Qdrant** (port `6333`) via `sync_rag`, keeping the vector index current for retrieval-augmented generation.

### Infrastructure as Code Tracking

The `homelab-iac` repository tracks `raphael-mapper` in `profile_infra.yaml` with its port, unit name, and enabled state. Any changes to the service configuration should be committed here and redeployed via Ansible to maintain consistency.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure the mapper produces—represents code structure without full source text, saving tokens. |
| **API** | Application Programming Interface | The FastAPI framework exposes HTTP endpoints for tarball upload and structured output retrieval. |
| **IaC** | Infrastructure as Code | Ansible playbooks and `profile_infra.yaml` ensure reproducible, version-controlled deployments. |
| **RAG** | Retrieval-Augmented Generation | The mapper's output syncs to Qdrant so Raphael can retrieve code context during generation. |
| **YAML** | YAML Ain't Markup Language | Config format used in `profile_infra.yaml` and parsed by `config_parser.py`. |
| **INI** | Initialization File | Legacy config format supported by the config parser for older projects. |
| **TOML** | Tom's Obvious, Minimal Language | Modern config format (e.g., `pyproject.toml`) parsed into the Config Key Map. |
| **venv** | Virtual Environment | Isolated Python environment preventing dependency conflicts with other services. |
| **SOP** | Standard Operating Procedure | The documented bringup process ensuring consistent, safe service deployment. |
| **KV** | Key-Value | The Config Key Map is essentially a structured KV store of all config keys in a repo. |
| **LLM** | Large Language Model | The downstream consumer of mapper output—receives token-efficient code summaries instead of raw files. |
| **HTTP** | HyperText Transfer Protocol | The transport protocol for the FastAPI service on port `8003`. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:32 AM EST.*
