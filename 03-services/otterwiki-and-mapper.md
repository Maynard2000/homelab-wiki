# OtterWiki & AST Repo Mapper

## Purpose & Architecture

OtterWiki and `raphael-mapper` are two complementary services on `orin-nano` that power the homelab's documentation pipeline and code-intelligence layer.

**OtterWiki** is a self-hosted, Git-backed Markdown wiki accessible at `http://wiki.home` on port `8080`. It serves as the single source of truth for homelab documentation. Pages live in a Git repository (`WIKI_REPO`) on the server, giving every edit a full version history. Raphael curates content automatically: the `curate_wiki` tool watches `homelab-iac` and `lab-runner` (plus any project with a `PROJECT.yaml`) for new commits, discovers changed files, synthesizes wiki pages via an LLM, and publishes them through `wiki_write` over SSH.

**`raphael-mapper`** is a stateless FastAPI microservice on port `8003` that parses source repositories on-the-fly into Abstract Syntax Trees (AST), Web Contract Maps, and Config Key Maps. It exists to support Raphael's **Scout & Surgeon** code-editing pipeline—instead of reading entire files into context, Raphael queries the mapper and receives structured summaries of imports, classes, functions, and call graphs in roughly 1.5k–3k tokens. This dramatically reduces context-window consumption during multi-file code analysis.

Both services run on `orin-nano` (`192.168.1.116`), are managed by systemd, and are deployed via Ansible playbooks from `homelab-iac`.

## Configuration & Components

### Service Inventory

| Service | Host (`IP`) | Port | Unit |
|---------|-------------|------|------|
| OtterWiki | `orin-nano` (`192.168.1.116`) | `8080` | `otterwiki.service` |
| Raphael Mapper | `orin-nano` (`192.168.1.116`) | `8003` | `raphael-mapper.service` |

Both units are set to `enabled` (start on boot) and confirmed `running` in the infrastructure profile (`profile_infra.yaml`).

### OtterWiki — Curation Pipeline

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with the following workflow:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any project directory containing a `PROJECT.yaml` under `SCAN_ROOTS` (`~/` and `~/projects/`). It compares each repo's current `HEAD` SHA against the last-known SHA stored in `~/.cache/raphael_wiki_state.json`.
2. **File Discovery** — `git_changed_files` extracts changed filenames from the last 15 commits since the stored SHA.
3. **LLM Synthesis** — `_wiki_planner.py` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/health` on each. It reads source files (up to 4,500 chars each, redacted), queries the RAG service for context, and synthesizes a wiki page.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits as `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary.py` rebuilds a glossary and linkifies terms across pages. `_wiki_architect.py` can optimize taxonomy.

State is persisted in `~/.cache/raphael_wiki_state.json` with fields: `paused`, `pending_files`, `last_curated`, `cursor`, `tracks`, and `repo_shas`. The daemon respects a user-busy check (`is_user_busy`) and caps at `MAX_CYCLES_PER_COMMIT = 2` to avoid runaway loops.

### Raphael Mapper — Parsers & Endpoints

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin`). It exposes a FastAPI app with parsers including:

- **Python** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call graphs.
- **Web Contract Map** — maps API endpoints and contracts.
- **Config Key Map** — extracts configuration keys and their usage.

The service is stateless: each request parses the target repo on-the-fly and returns structured JSON summaries.

## Deployment & Wiring

### Ansible & Systemd

| Component | Detail |
|-----------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` |
| Mapper systemd unit | `raphael-mapper.service` |
| Wiki systemd unit | `otterwiki.service` |
| Wiki repo path | `WIKI_REPO` (on `orin-nano`) |
| Wiki access URL | `http://wiki.home:8080` |
| Mapper API URL | `http://orin-nano:8003` |

Both services are declared in `profile_infra.yaml` with `state: enabled`, ensuring they start on boot. The Ansible playbooks handle initial provisioning, dependency installation, and systemd unit registration.

### Wiki Write Path

The `wiki_write` tool performs these steps over SSH:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints Markdown content (minimum 10 characters).
3. Base64-encodes the content.
4. SSHes to `orin-nano` using `SSH_KEY_PATH` and `SSH_USER`.
5. Creates directories, writes the file, stages it, and commits with message `Raphael: update <page>`.
6. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### Port Map (orin-nano)

| Service | Port |
|---------|------|
| OtterWiki | `8080` |
| Raphael Mapper | `8003` |
| Raphael RAG | `8002` |
| Raphael Router | `8085` |
| Raphael TTS | `8880` |
| Raphael STT | `8001` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **SHA** | Secure Hash Algorithm — here, a Git commit hash (e.g., `a1b2c3d`) used to detect new changes since the last scan. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into an LLM prompt for better answers. |
| **LLM** | Large Language Model — the AI model (hosted on `agx-orin` or `z170n`) used to synthesize wiki content from source code. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool used to provision and configure servers declaratively via YAML playbooks. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" queries the mapper for a compact structural summary, then "Surgeon" makes targeted edits—minimizing token usage. |
| **Web Contract Map** | A structured

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:27 PM EST.*
