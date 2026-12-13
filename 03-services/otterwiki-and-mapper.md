# OtterWiki & AST Repo Mapper

## Purpose & Architecture

Two services power the homelab's knowledge and code-intelligence layers: **OtterWiki** serves as the human-readable documentation hub at `http://wiki.home`, while **`raphael-mapper`** is a stateless FastAPI microservice that parses source repositories into Abstract Syntax Trees (AST), Web Contract Maps, and Config Key Maps on the fly.

OtterWiki provides a version-controlled Markdown wiki that Raphael curates automatically. Pages are committed to a Git repository and served via OtterWiki's built-in web server. The `curate_wiki` tool discovers new subjects from Git diffs and RAG hits, synthesizes content using an LLM, and publishes pages via `wiki_write` over SSH.

`raphael-mapper` enables Raphael's **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files. It parses Python source via the stdlib `ast` module, producing structured representations of imports, classes, functions, and call graphs. This dramatically reduces context-window consumption during code analysis tasks.

Both services run on `orin-nano` and are managed via Ansible playbooks with systemd units for automatic restart and boot-time activation.

## Configuration & Components

### Service Inventory

| Service | Host (`IP`) | Port | Unit |
|---------|-------------|------|------|
| OtterWiki | `orin-nano` (`192.168.1.116`) | `8080` | `otterwiki.service` |
| Raphael Mapper | `orin-nano` (`192.168.1.116`) | `8003` | `raphael-mapper.service` |

### OtterWiki Components

- **Web Interface:** Serves Markdown pages at `http://wiki.home` on port `8080`
- **Git Backend:** Pages stored in a Git repository (`WIKI_REPO`), committed with author `Raphael <raphael@homelab.local>`
- **SSH Access:** Pages written via `wiki_write` tool over SSH using `SSH_KEY_PATH`, `SSH_USER`, and `WIKI_HOST` from config
- **State Tracking:** Curation state persisted at `~/.cache/raphael_wiki_state.json`, tracking repo SHAs, pending files, and last-curated timestamps

### Raphael Mapper Components

- **Install Directory:** `/opt/raphael-mapper` with an isolated Python `venv`
- **System User:** `raphael` — an unprivileged system account with `nologin` shell
- **Python Parser:** `parsers/py_parser.py` using the stdlib `ast` module for Python source analysis
- **Output Types:** AST (imports, classes, functions, call graphs), Web Contract Map, Config Key Map
- **Port:** `8003` (configured via `MAPPER_PORT` environment variable)

### Curation Pipeline (`curate_wiki`)

The `curate_wiki` tool orchestrates automated wiki maintenance:

1. **Discovery:** Scans `homelab-iac` and `lab-runner` repos for changed files since last known SHA, plus discovers project repos via `PROJECT.yaml` manifests under `SCAN_ROOTS`
2. **Synthesis:** Calls an LLM (preferring `agx-orin`, falling back to `z170n`) with file content and RAG context to generate Markdown
3. **Publishing:** Writes pages via `wiki_write`, which base64-encodes content, transfers over SSH, and commits to the Git repo
4. **State Management:** Tracks `iac_sha`, `runner_sha`, `pending_files` (capped at 50), and `last_curated` timestamps per subject

The tool supports actions: `curate`, `status`, `step`, `reorganize`, `pause`, `resume`, and `prune`. It respects user activity — pausing curation when active tasks are detected or the user has been active within the last 20 seconds.

## Deployment & Wiring

### Ansible & Systemd

Both services are declared in `profile_infra.yaml` with `state: enabled`, ensuring systemd activates them at boot.

| Item | OtterWiki | Raphael Mapper |
|------|-----------|----------------|
| Playbook | Managed via IaC | `deploy_mapper.yml` |
| Unit file | `otterwiki.service` | `raphael-mapper.service` |
| State | `enabled` + `running` | `enabled` + `running` |

### Network & Ports

- **OtterWiki** listens on port `8080` on `orin-nano` (`192.168.1.116`), accessible at `http://wiki.home`
- **Raphael Mapper** listens on port `8003` on the same host, consumed internally by Raphael's code-analysis tools

### Wiki Write Flow

The `wiki_write` tool executes a remote SSH command that:

1. Creates the page directory (`mkdir -p`)
2. Decodes base64 content into the target `.md` file
3. Configures git user as `Raphael <raphael@homelab.local>`
4. Stages and commits with message `Raphael: update <page>`
5. Returns the published URL (e.g., `http://wiki.home/services/otterwiki`)

### Related Services on `orin-nano`

| Service | Port | Role |
|---------|------|------|
| `raphael-rag` | `8002` | Vector search backend |
| `raphael-router` | `8085` | Request routing |
| `qdrant` | `6333` | Vector database |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure, used to analyze code without reading raw text |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before prompting an LLM, improving accuracy |
| **TLA** | Three-Letter Acronym — shorthand abbreviations like AST, RAG, SSH |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **venv** | Python Virtual Environment — an isolated directory with its own Python packages, preventing dependency conflicts |
| **IaC** | Infrastructure as Code — managing servers and services through declarative config files (e.g., Ansible YAML) |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit (short hex string) |
| **systemd** | Linux init system that manages services, ensuring they start at boot and restart on failure |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: Scout inspects code cheaply via AST maps, Surgeon makes targeted edits |
| **Web Contract Map** | A structured summary of HTTP endpoints, methods, and expected payloads in a codebase |
| **Config Key Map** | A structured summary of configuration variables and their locations across a project |
| **`nologin`** | A shell that denies interactive login, used for service accounts that should never be accessed directly |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:40 PM EST.*
