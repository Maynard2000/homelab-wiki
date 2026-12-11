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

### Why It Matters

Without `raphael-mapper`, Raphael would need to read entire source files into context to understand a codebase—burning through tokens rapidly. The mapper compresses structural understanding into a compact JSON payload, letting the Scout & Surgeon pipeline plan and execute multi-file edits surgically.

## How It Is Deployed & Wired Together

### Deployment Pipeline

The service is deployed via an **Ansible playbook** at `~/homelab-iac/deploy_mapper.yml`. The playbook follows the standard bringup SOP:

1. **Prepare directory** — Creates `/opt/raphael-mapper` on `orin-nano`.
2. **Set up venv** — Installs an isolated Python virtual environment with FastAPI and dependencies.
3. **Deploy systemd unit** — Installs `raphael-mapper.service`, configured as `enabled` so it starts on boot.
4. **Start & verify** — Ensures the service is running and healthy on port `8003`.

### Service Configuration

From `profile_infra.yaml`, the service is tracked with these properties:

- **Unit:** `raphael-mapper.service`
- **Port:** `8003`
- **State:** `enabled` (starts automatically on boot)
- **Detected status:** `running`

### Data Flow

```
Raphael (Scout & Surgeon)
  │
  ├─► tarball upload ──► raphael-mapper:8003
  │                         │
  │                         ├─ py_parser ──► AST map
  │                         ├─ web_parser ──► Web Contract Map
  │                         └─ config_parser ──► Config Key Map
  │                         │
  ◄── compact JSON ◄────────┘
```

Raphael sends a repo tarball to `raphael-mapper` on port `8003`. The mapper parses it, caches the result by content hash, and returns a compact structural summary. This summary feeds directly into the Scout & Surgeon pipeline's planning phase.

### Neighboring Services on `orin-nano`

`raphael-mapper` coexists with several other services on the same node:

| Service | Port | Unit |
|---|---|---|
| `raphael-stt` | `8001` | `raphael-stt.service` |
| `raphael-rag` | `8002` | `raphael-rag.service` |
| `raphael-mapper` | `8003` | `raphael-mapper.service` |
| `raphael-router` | `8085` | `raphael-router.service` |

All run as systemd units on `orin-nano` (`192.168.1.116`), each in its own isolated environment.

### Recent Development Activity

Recent commits show active hardening and integration work:

- **Tool safety invariant sync** — The harness policy's `MUTATING_TOOLS` list is kept in sync with the prompt's tool safety rules.
- **Watchdog & ticket hardening** — 2-stage stall abort, ticket deduplication, max-sequence IDs, and secret redaction were added.
- **Harness refactor** — Extracted a 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) for cleaner orchestration.
- **RAG sync improvements** — `sync_rag` now sends deleted document paths during incremental syncs, includes OtterWiki, and syncs Qdrant on every commit.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core output of `raphael-mapper`—a structured tree representation of source code that lets Raphael understand code structure without reading full files. |
| **API** | Application Programming Interface | The HTTP interface `raphael-mapper` exposes so other Raphael components can send repos and receive parsed results. |
| **YAML** | YAML Ain't Markup Language | Human-readable config format used in `profile_infra.yaml` and Ansible playbooks to define service properties. |
| **INI** | INI (configuration file format) | One of the config file types `config_parser.py` can parse into a Config Key Map. |
| **venv** | Virtual Environment | Python's isolated package environment—keeps `raphael-mapper` dependencies separate from other services on the same node. |
| **JSON** | JavaScript Object Notation | The lightweight data format used for the mapper's structured output (AST maps, contract maps). |
| **SOP** | Standard Operating Procedure | The documented bringup process (`service-bringup-sop.md`) that `raphael-mapper` deployment follows. |
| **IaC** | Infrastructure as Code | The `homelab-iac` repo pattern—Ansible playbooks and YAML profiles that define all service deployments declaratively. |
| **RAG** | Retrieval-Augmented Generation | The knowledge retrieval system that `raphael-mapper`'s recent commits improved (incremental sync, deleted path tracking). |
| **KV** | Key-Value | The content-hash-keyed cache inside `raphael-mapper` that stores up to 16 parsed repo results to avoid redundant work. |
| **TOML** | Tom's Obvious Minimal Language | Another config format supported by `config_parser.py` for building Config Key Maps. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:48 AM EST.*
