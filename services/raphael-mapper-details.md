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
- **`parsers/config_parser.py`** — Parses configuration files (YAML, JSON, TOML, INI) to produce a **Config Key Map**, giving Raphael visibility into every tunable setting across a project.

### Why It Matters

When Raphael needs to understand or edit a multi-file codebase, reading every file raw would burn tens of thousands of tokens. The mapper compresses that structural knowledge into a compact JSON payload—typically **1.5k–3k tokens**—that the Scout & Surgeon pipeline can consume in a single prompt. This is the difference between a practical code-editing workflow and an impossible one.

## How It Is Deployed & Wired Together

### Deployment via Ansible

The service is deployed through the Ansible playbook `~/homelab-iac/deploy_mapper.yml`. The playbook follows the standard homelab bringup SOP:

1. **Prepare directory** — Creates `/opt/raphael-mapper` on `orin-nano`.
2. **Provision venv** — Sets up an isolated Python virtual environment.
3. **Install systemd unit** — Writes `raphael-mapper.service` and enables it.
4. **Start & verify** — Ensures the service is running and healthy on port `8003`.

### Service Profile in `profile_infra.yaml`

The `raphael-mapper` entry in `profile_infra.yaml` declares:

- **Port:** `8003`
- **Unit:** `raphael-mapper.service`
- **State:** `enabled` (auto-start on boot)

It appears in both the `managed` and `detected` sections, confirming Ansible owns the configuration and the service is verified as running.

### Data Flow

```
Client (Raphael pipeline)
  │  tarball upload (POST)
  ▼
raphael-mapper :8003 (orin-nano)
  │  extract → parse → cache
  ▼
JSON response (AST + Web Contract + Config Key Map)
```

The mapper is **stateless by design**—no database, no persistent storage. Each request is self-contained: upload a repo tarball, receive structured metadata. The in-process LRU cache (16 entries, keyed by content hash) provides a minor optimization for repeated requests of the same repo but is not a durability mechanism.

### Integration with Other Homelab Services

- **`raphael-rag`** (`192.168.1.116:8002`) — The mapper's output feeds into RAG indexing. Recent commits show `sync_rag` now includes deleted document paths and OtterWiki content, keeping the Qdrant vector store current.
- **`raphael-router`** (`192.168.1.116:8085`) — Routes incoming requests to the appropriate backend service, including the mapper.
- **Qdrant** (`192.168.1.116:6333`) — Vector database that stores embeddings of parsed content for retrieval-augmented generation.

### Recent Git Changes

Recent commits have focused on **harness hardening** and **RAG sync improvements**:

- **4-phase state machine** (`PLAN→VALIDATE→EXECUTE→UPDATE_STATE`) — Refactored the harness for safer tool execution.
- **Tool safety invariant sync** — Aligned `TOOL SAFETY INVARIANT` with `harness_policy.MUTATING_TOOLS`.
- **Incremental RAG sync** — Deleted document paths are now sent during `sync_rag`, and OtterWiki is included in every commit sync to Qdrant.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core output of the mapper—a structured tree representation of source code that lets Raphael understand code structure without reading raw files. |
| **API** | Application Programming Interface | The mapper exposes a FastAPI-based HTTP API for tarball upload and structured response. |
| **LRU** | Least Recently Used | The cache eviction policy—oldest entries are dropped first when the 16-entry cache is full. |
| **IaC** | Infrastructure as Code | The entire deployment (Ansible playbook, systemd unit, venv) is defined in code, not configured by hand. |
| **RAG** | Retrieval-Augmented Generation | The mapper's parsed output feeds the RAG pipeline, enabling Raphael to retrieve relevant code context during generation. |
| **venv** | Virtual Environment | Python's isolated package environment—keeps the mapper's dependencies separate from system Python. |
| **SOP** | Standard Operating Procedure | The documented bringup process the mapper deployment follows. |
| **YAML** | YAML Ain't Markup Language | The format used in `profile_infra.yaml` and many config files the mapper parses. |
| **JSON** | JavaScript Object Notation | The response format the mapper returns—compact, machine-readable structured data. |
| **HTTP** | HyperText Transfer Protocol | The transport protocol for the mapper's REST API on port 8003. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:52 PM EST.*
