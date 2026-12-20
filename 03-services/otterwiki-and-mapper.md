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

The `curate_wiki` tool is the brain behind wiki content. It operates as a background daemon with the following flow:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares current `HEAD` SHAs against stored state and collects changed files into a pending queue (capped at 50).
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests. Each manifest declares pages with slugs, titles, RAG queries, and source files. Archived projects are skipped.
3. **LLM Synthesis** — `_wiki_planner` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/v1/health`. It reads source files (up to 4,500 chars each, redacted), queries the RAG service for context, and synthesizes Markdown.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **State Tracking** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and pause/resume status. A fingerprint of all repo HEADs resets the cycle counter on new commits (max 2 cycles per commit).

The tool also supports actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, and `prune`.

### Raphael Mapper — Parsers & Deployment

The mapper runs under an unprivileged `raphael` system user (`nologin`) with an isolated Python venv at `/opt/raphael-mapper`. Supported parsers include:

- **Python** (`parsers/py_parser.py` via stdlib `ast`) — extracts classes, functions, imports, and call graphs.
- **Web Contract Maps** — parses route definitions and API contracts.
- **Config Key Maps** — extracts configuration key hierarchies.

## Deployment & Wiring

### Ansible & Systemd

| Item | Detail |
|------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` |
| Mapper systemd unit | `raphael-mapper.service` |
| Wiki systemd unit | `otterwiki.service` |
| Wiki access URL | `http://wiki.home` (port `8080`) |
| Mapper API port | `8003` |

Both services are declared in `profile_infra.yaml` with `state: enabled`, ensuring they start on boot. The Ansible playbooks in `homelab-iac` handle provisioning, venv setup, and systemd unit registration.

### Wiki Write Path

The `wiki_write` tool communicates over SSH using a dedicated key (`SSH_KEY_PATH`) to user `SSH_USER` on `WIKI_HOST`. The remote command creates directories as needed, decodes the base64 payload into the target `.md` file, stages it, and commits only if the diff is non-empty. This idempotent approach prevents empty commits.

### Curation Wiring

The `curate_wiki` daemon uses a threading lock (`_WORK_LOCK`) to prevent concurrent runs and checks `is_user_busy()` to avoid competing with active user tasks. It queries the RAG service at `RAG_URL` for contextual retrieval during page synthesis, and the LLM at `ORIN_LLM_URL` or `Z170N_LLM_URL` for generation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's parsing endpoints. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for configuration management; playbooks (`.yml`) describe desired server state declaratively. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store before asking an LLM to generate an answer, improving accuracy. |
| **LLM** | Large Language Model — the AI model (e.g., running on `agx-orin` or `z170n`) used to synthesize wiki content. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: the "Scout" phase uses the mapper to gather structured code summaries cheaply; the "Surgeon" phase applies targeted edits. |
| **Web Contract Map** | A structured summary of an application's API routes, methods, and expected payloads. |
| **Config Key Map** | A structured extraction of configuration keys and their hierarchy from source files. |
| **`PROJECT.yaml`** | A manifest file in a project directory declaring its wiki pages, source files, RAG queries, and domain — used by `curate_wiki` for auto-discovery. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages. |
| **`profile_infra.yaml`** | An inventory file in `homelab-iac` that declares expected services, ports, units, and states for infrastructure validation. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:09 AM EST.*
