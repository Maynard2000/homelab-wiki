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
- **`parsers/config_parser.py`** — Parses configuration files (YAML, JSON, `.env`) to produce a **Config Key Map**, giving Raphael visibility into settings, feature flags, and environment variables across a project.

### Role in the Scout & Surgeon Pipeline

When Raphael needs to understand or edit code across multiple files, it does not read every file verbatim (which would blow the context window). Instead, it uploads the repo tarball to `raphael-mapper`, which returns a compact structural summary. The **Scout** phase uses this summary to identify which files and symbols are relevant. The **Surgeon** phase then reads only the targeted files for precise edits. This two-phase approach keeps token usage in the ~1.5k–3k range even for large codebases.

## How It Is Deployed & Wired Together

### Deployment via Ansible

The service is deployed using the Ansible playbook `~/homelab-iac/deploy_mapper.yml`. Following the standard **Service Bringup SOP**, the playbook:

1. Creates the `/opt/raphael-mapper` directory on `orin-nano`.
2. Sets up an isolated Python `venv` and installs dependencies.
3. Configures the `raphael` system user (unprivileged, `nologin`).
4. Installs and enables `raphael-mapper.service` via systemd.

### Systemd Unit

The unit `raphael-mapper.service` is **enabled** (starts on boot) and **running**. It manages the FastAPI process on port `8003`.

### Network & Data Flow

- **Inbound:** HTTP requests on port `8003` (tarball uploads, health checks).
- **Outbound:** None required at runtime—the mapper is fully stateless and self-contained.
- **Upstream callers:** Raphael's orchestration layer (via `raphael-router` on port `8085`) dispatches code-inspection tasks to the mapper.
- **Downstream consumers:** The Scout & Surgeon pipeline receives structured AST/contract data and feeds it into the LLM context.

### Service Inventory on `orin-nano`

The mapper runs alongside several other services on the same node:

| Service | Port | State |
|---|---|---|
| `raphael-stt` | `8001` | running |
| `raphael-rag` | `8002` | running |
| `raphael-mapper` | `8003` | running |
| `otterwiki` | `8080` | running |
| `raphael-router` | `8085` | running |
| `raphael-tts` | `8880` | running |

### Recent Development Activity

Recent commits show active hardening and integration work:

- **Harness refactor:** Extracted a 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) for safer tool execution.
- **Watchdog & tickets:** 2-stage stall abort, ticket deduplication, max-seq IDs, and secret redaction.
- **RAG sync:** `sync_rag` now includes OtterWiki and sends deleted document paths during incremental syncs to Qdrant.
- **Tool safety:** `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core output of `raphael-mapper`—a structured tree representation of source code that lets Raphael understand code structure without reading raw text. |
| **API** | Application Programming Interface | The HTTP interface `raphael-mapper` exposes for receiving tarballs and returning parsed results. |
| **venv** | Virtual Environment | Python's isolated package environment; keeps `raphael-mapper` dependencies separate from system Python. |
| **SOP** | Standard Operating Procedure | The documented bringup process (`service-bringup-sop.md`) that governs how new services like the mapper are deployed. |
| **YAML** | YAML Ain't Markup Language | Config format used in `profile_infra.yaml` to declare service ports, units, and states. |
| **RAG** | Retrieval-Augmented Generation | The pattern where the mapper's output feeds into Raphael's knowledge retrieval pipeline for code-aware responses. |
| **KV** | Key-Value | The content-hash-keyed cache inside the mapper that avoids redundant parsing. |
| **TTS** | Text-to-Speech | A sibling service (`raphael-tts`, port `8880`) on the same node—context for understanding the full service mesh. |
| **STT** | Speech-to-Text | A sibling service (`raphael-stt`, port `8001`) on the same node. |
| **IaC** | Infrastructure as Code | The `homelab-iac` repo and Ansible playbooks that define and deploy the mapper declaratively. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:46 AM EST.*
