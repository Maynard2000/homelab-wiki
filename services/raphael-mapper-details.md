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
- **`parsers/config_parser.py`** — Parses configuration files (YAML, JSON, `.env`) to produce a **Config Key Map**, giving Raphael visibility into settings, feature flags, and environment variables without reading raw files.

### Role in the Scout & Surgeon Pipeline

When Raphael needs to understand or edit a codebase, it packages the repo into a tarball and POSTs it to `raphael-mapper`. The mapper returns a compact structural summary—function signatures, class hierarchies, route definitions, config keys—consuming roughly **1.5k–3k tokens** instead of the tens of thousands that raw file reads would require. This summary feeds directly into the **Scout** phase (locate the right files) and the **Surgeon** phase (make targeted edits).

## How It Is Deployed & Wired Together

### Deployment via Ansible

The service is deployed using the Ansible playbook `~/homelab-iac/deploy_mapper.yml`. The playbook follows the standard **Service Bringup SOP**:

1. **Prepare directory** — Creates `/opt/raphael-mapper` on `orin-nano`.
2. **Set up venv** — Installs an isolated Python virtual environment with FastAPI and dependencies.
3. **Deploy code** — Copies the application source into the install directory.
4. **Configure systemd** — Installs `raphael-mapper.service` and sets it to `enabled`.
5. **Verify** — Health check confirms the service is listening on port `8003`.

### Systemd Unit

The unit `raphael-mapper.service` is declared in `profile_infra.yaml` with:

- **Port:** `8003`
- **State:** `enabled` (starts on boot)
- **Runtime state:** `running` (confirmed in detected services)

### Data Flow

```
Raphael (Scout/Surgeon)
  │
  ├─ POST /parse  (tarball of repo)
  ▼
raphael-mapper (:8003 on orin-nano)
  │
  ├─ Extract tarball in memory
  ├─ Route files → py_parser / web_parser / config_parser
  ├─ Cache result (LRU, 16 entries, keyed by hash)
  │
  └─ Return compact AST + Contract + Config summary
       │
       ▼
  Raphael consumes summary (~1.5k–3k tokens)
```

### Recent Changes (from Git)

Recent commits have focused on **harness hardening** and **RAG sync improvements**:

- **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) extracted into the harness for safer tool execution.
- **Tool Safety Invariant** synced with `harness_policy.MUTATING_TOOLS` to prevent unintended mutations.
- **Watchdog & ticket improvements** — 2-stage stall abort, ticket deduplication, max-seq IDs, and secret redaction.
- **RAG sync** — `sync_rag` now sends deleted document paths during incremental syncs, includes OtterWiki, and syncs Qdrant on every commit.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core output of `raphael-mapper`—a structured tree representation of source code that lets Raphael understand code structure without reading raw files. |
| **API** | Application Programming Interface | The HTTP interface through which Raphael sends tarballs and receives parsed summaries. |
| **CLI** | Command-Line Interface | How operators interact with services during debugging and deployment. |
| **DNS** | Domain Name Service | Resolves hostnames like `orin-nano` to IP addresses across the homelab network. |
| **FastAPI** | — (framework name) | The Python web framework powering `raphael-mapper`; chosen for async support and automatic OpenAPI docs. |
| **HTTP** | HyperText Transfer Protocol | The protocol used for all communication between Raphael and the mapper service. |
| **IaC** | Infrastructure as Code | The `homelab-iac` repo and Ansible playbooks that define how `raphael-mapper` is deployed—ensuring reproducible, version-controlled setups. |
| **JSON** | JavaScript Object Notation | A data format used in config files parsed by `config_parser.py` and in API request/response bodies. |
| **LRU** | Least Recently Used | The eviction strategy for the mapper's in-process cache (16 entries); oldest unused entries are dropped first. |
| **RAG** | Retrieval-Augmented Generation | The pattern of indexing knowledge into a vector store (Qdrant) so Raphael can retrieve relevant context—`sync_rag` keeps this index current. |
| **SOP** | Standard Operating Procedure | The documented bringup checklist (`service-bringup-sop.md`) that governs how new services like `raphael-mapper` are deployed. |
| **SSH** | Secure Shell | The protocol used to access `orin-nano` for manual troubleshooting and log review. |
| **systemd** | — (init system name) | The service manager on `orin-nano` that keeps `raphael-mapper.service` running and auto-starts it on boot. |
| **tarball** | — (archive format) | A `.tar.gz` archive of a source repository—the input format `raphael-mapper` accepts for parsing. |
| **TLA** | Three-Letter Acronym | A shorthand abbreviation (like AST, RAG, IaC) used throughout homelab documentation for brevity. |
| **venv** | Virtual Environment | An isolated Python environment at `/opt/raphael-mapper` preventing dependency conflicts with other services on `orin-nano`. |
| **VRAM** | Video RAM | GPU memory budgeted per node during service placement decisions in the bringup SOP. |
| **YAML** | YAML Ain't Markup Language | The format used in `profile_infra.yaml` and Ansible playbooks to declare service configs and deployment steps. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:35 AM EST.*
