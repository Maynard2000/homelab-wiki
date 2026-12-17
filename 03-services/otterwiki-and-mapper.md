# OtterWiki & AST Repo Mapper

## Purpose & Architecture

OtterWiki and `raphael-mapper` are two complementary services on `orin-nano` that power the homelab's documentation pipeline and code-intelligence layer.

**OtterWiki** is a self-hosted, Git-backed Markdown wiki accessible at `http://wiki.home` on port `8080`. It serves as the single source of truth for homelab documentation. Pages live in a Git repository (`WIKI_REPO`) on the server, giving every edit a full version history. Raphael curates content automatically: the `curate_wiki` tool watches `homelab-iac`, `lab-runner`, and any project with a `PROJECT.yaml` for new commits, discovers changed files, synthesizes wiki pages via an LLM, and publishes them through `wiki_write` over SSH.

**`raphael-mapper`** is a stateless FastAPI microservice on port `8003` that parses source repositories on-the-fly into Abstract Syntax Trees (AST), Web Contract Maps, and Config Key Maps. It exists to support Raphael's **Scout & Surgeon** code-editing pipeline—instead of reading entire files into context, Raphael queries the mapper and receives structured summaries of imports, classes, functions, and call graphs in roughly 1.5k–3k tokens. This dramatically reduces context-window consumption during multi-file code analysis.

Both services run on `orin-nano` (`192.168.1.116`), are managed by systemd, and are deployed via Ansible playbooks from `homelab-iac`.

## Configuration & Components

### Service Inventory

| Service | Host (`IP`) | Port | Unit |
|---------|-------------|------|------|
| OtterWiki | `orin-nano` (`192.168.1.116`) | `8080` | `otterwiki.service` |
| Raphael Mapper | `orin-nano` (`192.168.1.116`) | `8003` | `raphael-mapper.service` |

Both units are set to `enabled` (start on boot) and confirmed `running` in `profile_infra.yaml`.

### OtterWiki — Curation Pipeline

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with the following workflow:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares the current `HEAD` SHA against stored state and collects changed files.
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` (`~/` and `~/projects/`), reads each `PROJECT.yaml`, and extracts page slugs, titles, RAG queries, and source file lists. Archived projects are skipped.
3. **LLM Synthesis** — `_pick_llm_url` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), selecting the first responsive endpoint. Source files are read via `read_safe` (capped at 4,500 chars, redacted), and RAG context is pulled from `raphael-rag` (`/search`, top-k 5).
4. **Publishing** — `wiki_write` base64-encodes the Markdown body, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **State Management** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and pause/resume flags. A work lock (`_WORK_LOCK`) prevents concurrent curation threads. The daemon yields when the user is active (`is_user_busy` checks for in-flight web tasks or recent activity within 20 seconds).

### Raphael Mapper — Parsers & Deployment

The mapper runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin` shell). It exposes a FastAPI application with the following parser modules:

| Parser | Module | Technique |
|--------|--------|-----------|
| Python | `parsers/py_parser.py` | stdlib `ast` module |
| Web Contracts | (contract map) | route/endpoint extraction |
| Config Keys | (config map) | key-value discovery |

The Python parser leverages the built-in `ast` library to produce structured representations of imports, classes, functions, and call graphs without executing any code.

## Deployment & Wiring

### Ansible & Systemd

| Item | Detail |
|------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Wiki deploy | Managed via `homelab-iac` playbooks |
| Mapper install dir | `/opt/raphael-mapper` |
| Mapper system user | `raphael` (unprivileged, `nologin`) |
| Wiki SSH access | Key-based auth via `SSH_KEY_PATH` |

Both services are declared in `profile_infra.yaml` with `state: enabled`, ensuring systemd starts them on boot. The `detected` section in the same file confirms both are `running` at their respective ports.

### Network & Ports

- **OtterWiki** listens on port `8080` and is reachable at `http://wiki.home` (DNS-resolved within the homelab).
- **Raphael Mapper** listens on port `8003` and is consumed internally by Raphael's tool chain—typically via `localhost` or direct IP on `orin-nano`.
- The curation pipeline communicates with `raphael-rag` on port `8002` for semantic search context and with LLM endpoints on `orin-nano` or `z170n` for page synthesis.

### Wiki Write Flow (SSH)

The `wiki_write` tool constructs a remote command that:
1. Creates the target directory (`mkdir -p`).
2. Decodes base64 content and writes the `.md` file.
3. Stages and commits changes with a descriptive message (`Raphael: update <page>`).
4. Returns a confirmation URL (`http://wiki.home/<slug>`).

All SSH operations use `BatchMode=yes` and a `ConnectTimeout` of 5 seconds to avoid hanging on unreachable hosts.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code produced by parsing, used to analyze code without executing it. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An automation tool for configuration management and application deployment, used here via playbooks in `homelab-iac`. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store before sending them to an LLM, improving answer accuracy. |
| **LLM** | Large Language Model — the AI model (hosted on `orin-nano` or `z170n`) used to synthesize wiki content from source files and RAG context. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" gathers structured code intelligence via the mapper; "Surgeon" applies targeted edits based on that intelligence. |
| **Web Contract Map** | A structured summary of API routes, methods, and expected payloads extracted from a web application's source code. |
| **Config Key Map** | A structured inventory of configuration keys and values discovered across a project's config files

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:41 PM EST.*
