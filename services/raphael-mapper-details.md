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
- **`parsers/config_parser.py`** — Parses configuration files (YAML, TOML, INI, etc.) into a **Config Key Map**, giving Raphael a quick lookup of all configuration keys and their values across a project.

### Output Maps

| Map Type | Source Files | Purpose |
|---|---|---|
| AST Map | `.py` | Classes, functions, imports |
| Web Contract Map | `.html`, `.css`, `.js` | Routes, selectors, warnings |
| Config Key Map | YAML, TOML, INI | Key/value lookup |

## How It Is Deployed & Wired Together

### Deployment Pipeline

The service is deployed via an **Ansible playbook** at `~/homelab-iac/deploy_mapper.yml`. The playbook follows the homelab's standard bringup SOP:

1. **Prepare directory** — Creates `/opt/raphael-mapper` on `orin-nano`.
2. **Set up venv** — Installs an isolated Python virtual environment with FastAPI and parser dependencies.
3. **Deploy systemd unit** — Installs `raphael-mapper.service`, configured as `enabled` so it starts on boot.
4. **Start & verify** — Brings the service up on port `8003` and confirms health.

### Service Configuration (from `profile_infra.yaml`)

The `raphael-mapper` entry in `profile_infra.yaml` declares:

- **Port:** `8003`
- **Unit:** `raphael-mapper.service`
- **State:** `enabled` (starts automatically on boot)
- **Detected runtime state:** `running`

### Data Flow

```
Raphael (Scout & Surgeon)
  │
  ├─► tarball POST ──► raphael-mapper:8003
  │                        │
  │                        ├─ py_parser ──► AST Map
  │                        ├─ web_parser ──► Web Contract Map
  │                        └─ config_parser ──► Config Key Map
  │                        │
  ◄── JSON response ◄──────┘
```

Raphael sends a repo tarball to the mapper, receives compact structured maps, and uses those maps to plan surgical code edits—dramatically reducing token consumption compared to reading raw files.

### Recent Development Activity

Recent commits show active hardening and integration work:

- **4-phase state machine** (`PLAN→VALIDATE→EXECUTE→UPDATE_STATE`) extracted in the harness for safer code edits.
- **Tool safety invariant** synced with `harness_policy.MUTATING_TOOLS` to prevent unintended mutations.
- **RAG sync** now includes OtterWiki and sends deleted document paths during incremental sync, keeping the knowledge base current.
- **Watchdog hardening** with 2-stage stall abort, ticket dedup, and secret redaction.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure the mapper produces—structured code representation that lets Raphael understand code without reading every line. |
| **API** | Application Programming Interface | The HTTP interface the mapper exposes for Raphael to send tarballs and receive parsed maps. |
| **YAML** | YAML Ain't Markup Language | Config format used in `profile_infra.yaml` and parsed by `config_parser.py`. |
| **TOML** | Tom's Obvious, Minimal Language | Another config format parsed into the Config Key Map. |
| **INI** | Initialization file format | Legacy config format also supported by the config parser. |
| **JSON** | JavaScript Object Notation | The response format the mapper returns to Raphael. |
| **venv** | Virtual Environment | Python's isolated package environment ensuring mapper dependencies don't conflict with other services on `orin-nano`. |
| **IaC** | Infrastructure as Code | The Ansible-driven approach (`homelab-iac` repo) used to deploy and manage the mapper reproducibly. |
| **SOP** | Standard Operating Procedure | The documented bringup process the mapper deployment follows. |
| **RAG** | Retrieval-Augmented Generation | The mapper's output feeds into Raphael's RAG pipeline for context-aware code editing. |
| **KV** | Key-Value | The Config Key Map is essentially a KV store of all config entries across a project. |
| **FastAPI** | — | The async Python web framework powering the mapper's HTTP server. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:03 AM EST.*
