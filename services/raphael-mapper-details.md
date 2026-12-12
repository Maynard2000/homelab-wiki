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
- **`parsers/config_parser.py`** — Parses configuration files (YAML, JSON, `.env`, INI) to produce a **Config Key Map**: a flat inventory of every key, its file path, and its value type. This lets Raphael answer "where is this setting defined?" without scanning the entire repo.

### Contract Checks

Beyond raw parsing, the mapper performs **contract validation**—cross-referencing what the web layer expects (e.g., an API route called in JavaScript) against what the backend actually exposes. Mismatches surface as **contract warnings** in the response, giving Raphael's Surgeon phase early visibility into broken integrations before any code edit is attempted.

## How It Is Deployed & Wired Together

### Deployment Pipeline

The service is deployed via the Ansible playbook `~/homelab-iac/deploy_mapper.yml`. The playbook follows the homelab's standard bringup SOP:

1. **Prepare directory** — Creates `/opt/raphael-mapper` on `orin-nano`.
2. **Provision venv** — Sets up an isolated Python virtual environment to avoid dependency conflicts with other services on the node.
3. **Copy source** — Syncs the application code and parser modules into the install directory.
4. **Enable systemd unit** — Registers and enables `raphael-mapper.service` so it starts on boot and restarts on failure.

### Service Configuration

The port and unit name are declared in `profile_infra.yaml`, which acts as the homelab's service inventory:

```yaml
- name: raphael-mapper
  port: '8003'
  unit: raphael-mapper.service
  state: enabled
```

The profile also tracks **detected** runtime state, confirming the service is actively running on port `8003`.

### Data Flow in the Pipeline

Here is how `raphael-mapper` fits into the broader Raphael architecture:

- **Scout phase** packages a repo tarball and POSTs it to `orin-nano:8003`.
- The mapper parses, caches, and returns a compact JSON summary (AST + web contracts + config keys).
- **Surgeon phase** consumes this summary to plan targeted, multi-file edits without loading full source files into the LLM context window.
- The mapper is **stateless by design**—each request is self-contained. The in-process cache is a performance optimization, not a persistence layer.

### Neighboring Services on `orin-nano`

| Service | Port | Unit |
|---|---|---|
| `raphael-mapper` | `8003` | `raphael-mapper.service` |
| `raphael-router` | `8085` | `raphael-router.service` |
| `otterwiki` | `8080` | `otterwiki.service` |
| `raphael-tts` | `8880` | `raphael-tts.service` |

The mapper communicates directly with the Scout/Surgeon pipeline rather than through the router, since it is an internal tool invoked programmatically during code-editing sessions.

### Recent Development Activity

Recent commits show active hardening and integration work:

- **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) was extracted into the harness, improving reliability of automated code edits that consume mapper output.
- **RAG sync** now includes OtterWiki and sends deleted document paths during incremental sync, keeping the knowledge base current.
- **Watchdog hardening** added 2-stage stall abort and ticket deduplication, ensuring the mapper's parent pipeline doesn't hang on malformed repos.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **AST** | Abstract Syntax Tree | The core data structure the mapper produces—a tree representation of source code that lets Raphael understand code structure without reading every line. |
| **API** | Application Programming Interface | The web contract layer checks that frontend API calls match backend routes; mismatches are flagged as contract warnings. |
| **YAML** | YAML Ain't Markup Language | Human-readable config format used in `profile_infra.yaml` and many parsed config files. |
| **JSON** | JavaScript Object Notation | The mapper's response format; also a parsed config file type. |
| **INI** | Initialization file format | A legacy config format the config parser supports alongside YAML and JSON. |
| **venv** | Virtual Environment | Python's built-in isolation mechanism; keeps `raphael-mapper`'s dependencies separate from other services on `orin-nano`. |
| **LLM** | Large Language Model | The AI model in the Scout/Surgeon pipeline that benefits from the mapper's token-efficient summaries. |
| **RAG** | Retrieval-Augmented Generation | The mapper's output feeds into RAG pipelines; recent commits sync mapper-related docs into Qdrant for retrieval. |
| **SOP** | Standard Operating Procedure | The homelab's documented bringup process that `deploy_mapper.yml` follows. |
| **FastAPI** | — | The Python web framework used to build the mapper's HTTP interface; chosen for async support and automatic docs. |
| **systemd** | — | Linux's init system; manages `raphael-mapper.service` lifecycle (start, restart, enable on boot). |
| **Ansible** | — | The IaC tool that automates deployment of the mapper via `deploy_mapper.yml`. |
| **IaC** | Infrastructure as Code | The practice of declaring infrastructure in version-controlled files (like `profile_infra.yaml`) rather than manual setup. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:59 PM EST.*
