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

The `curate_wiki` tool is the brain behind OtterWiki's automated content lifecycle. It operates as a background daemon with the following workflow:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares the current `HEAD` SHA against a stored fingerprint; new commits queue changed files into a pending list (capped at 50).
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests, skipping archived projects. Each manifest can declare pages with slugs, titles, RAG queries, and source files.
3. **LLM Synthesis** — `_pick_llm_url` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), selecting whichever is reachable. The planner reads source files (up to 4,500 chars, redacted), queries the RAG service for context, and generates Markdown.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds a glossary page and linkifies terms across all pages. `_wiki_architect` can optimize taxonomy via `reorganize`.

State is persisted to `~/.cache/raphael_wiki_state.json`, tracking paused status, pending files, last-curated timestamps, and repo SHAs. A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from competing with active user tasks.

### Raphael Mapper — Parsers & Deployment

The mapper runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin`). It supports:

- **Python parser** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call relationships.
- **Web Contract Map** — identifies API endpoints and contracts.
- **Config Key Map** — surfaces configuration keys across files.

The service is stateless: each request parses the target repo on-the-fly and returns structured JSON. No database or persistent cache is required.

## Deployment & Wiring

### Ansible & Systemd

| Item | Detail |
|------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` |
| Mapper system user | `raphael` (nologin) |
| Wiki repo path | `WIKI_REPO` (on `orin-nano`) |
| Wiki SSH access | Key-based via `SSH_KEY_PATH` |

Both services are declared in `profile_infra.yaml` with `state: enabled`, ensuring systemd starts them on boot. The Ansible playbooks handle initial provisioning, dependency installation, and unit file creation.

### Port Map (orin-nano)

| Service | Port |
|---------|------|
| Raphael STT | `8001` |
| Raphael RAG | `8002` |
| Raphael Mapper | `8003` |
| Raphael Router | `8085` |
| OtterWiki | `8080` |
| Raphael TTS | `8880` |

### Wiki Write Flow

The `wiki_write` tool accepts `page` (relative path) and `content` (Markdown). It validates the path via `lint_wiki_path`, lints the Markdown for minimum length, base64-encodes the body, and executes a remote SSH command that creates directories, writes the file, stages it, and commits if the diff is non-empty. The tool returns a confirmation with the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store and injects them into an LLM prompt to ground responses in real data. |
| **LLM** | Large Language Model — the AI model (e.g., running on agx-orin or z170n) used to synthesize wiki content from source files and RAG hits. |
| **FastAPI** | A modern Python web framework for building APIs; used by `raphael-mapper` to expose parsing endpoints. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An automation tool for provisioning and configuration management; playbooks (`.yml`) describe desired server state declaratively. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" queries the mapper for a compact structural summary, then "Surgeon" makes targeted edits—avoiding full-file reads. |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected request/response shapes extracted from source code. |
| **Config Key Map** | A structured inventory of configuration keys found across source files, useful for auditing and refactoring. |
| **SHA** | Secure Hash Algorithm — here, a Git commit hash (e.g., `a1b2c3d`) uniquely identifying a repository state. |
| **HEAD** | A Git pointer

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:11 AM EST.*
