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

The `curate_wiki` tool orchestrates a multi-step pipeline:

1. **Commit detection** — `_wiki_planner.py` tracks `HEAD` SHAs for `homelab-iac` (`IAC_DIR`) and `lab-runner` (`RUNNER_DIR`), plus any project under `SCAN_ROOTS` that contains a `PROJECT.yaml`. Changed files are collected via `git log --name-only` since the last known SHA.
2. **Project discovery** — `_discover_project_repos()` walks `SCAN_ROOTS` (`~/` and `~/projects`), reads each `PROJECT.yaml`, and extracts page slugs, titles, RAG queries, and source file lists. Archived projects are skipped.
3. **LLM synthesis** — `_pick_llm_url()` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), selecting whichever is reachable. Source files are read via `read_safe()` (capped at 4,500 chars, redacted), and RAG context is fetched from `RAG_URL/search`.
4. **Publishing** — `wiki_write` base64-encodes the Markdown body, SSHes into `WIKI_HOST` as `SSH_USER`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **State management** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and a commit fingerprint. A `_WORK_LOCK` prevents concurrent runs, and `is_user_busy()` pauses curation when active tasks exist.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |
| Python parser | `parsers/py_parser.py` (stdlib `ast`) |

The mapper exposes its FastAPI endpoints on `MAPPER_PORT="8003"`. The Python parser leverages the standard library `ast` module to extract structured code summaries without executing any target code.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |

Both are reachable on `orin-nano`'s LAN address `192.168.1.116`. OtterWiki is fronted by the `wiki.home` hostname.

### Systemd Units

Both services run as systemd units declared in `profile_infra.yaml`:

- **`otterwiki.service`** — state `enabled`, detected `running`.
- **`raphael-mapper.service`** — state `enabled`, detected `running`. Runs under the unprivileged `raphael` system user.

### Ansible Playbooks

Deployment is managed from the `homelab-iac` repository:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the isolated Python venv, installs the `raphael` system user, and configures the systemd unit.
- OtterWiki deployment follows the same Ansible-driven pattern from `homelab-iac`.

### SSH & Wiki Write Path

The `wiki_write` tool connects via SSH using `SSH_KEY_PATH` and `SSH_USER` to `WIKI_HOST`. The remote command sequence is:

1. `mkdir -p` for the target directory inside `WIKI_REPO`.
2. Base64-decode and write the Markdown file.
3. `git add` and `git commit` (skipped if no diff).

The `curate_wiki` tool also uses SSH to list remote pages (`find . -name '*.md'`) for reconciliation against local state.

### LLM & RAG Dependencies

The curation pipeline depends on two external services:

- **LLM** — either `ORIN_LLM_URL` (agx-orin) or `Z170N_LLM_URL` (z170n), selected by health check.
- **RAG** — `RAG_URL` (port `8002`, `raphael-rag.service`) for semantic search context during page synthesis.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code used for static analysis without execution. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's endpoints. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **SHA** | Secure Hash Algorithm — here, a Git commit hash (e.g., `abc1234`) used to track which commits have been processed. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store to give an LLM factual context before generating text. |
| **LLM** | Large Language Model — the AI model (e.g., running on agx-orin or z170n) that synthesizes wiki page content. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool that provisions and configures servers declaratively via YAML playbooks. |
| **SSH** | Secure Shell — encrypted remote-login protocol used by `wiki_write` to push files to the wiki server. |
| **Scout &

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:40 PM EST.*
