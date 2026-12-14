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

Both units are set to `enabled` (start on boot) and confirmed `running` in the `profile_infra.yaml` detected-services list.

### OtterWiki — Curation Pipeline

The `curate_wiki` tool orchestrates a multi-stage pipeline:

1. **Commit Detection** — `_wiki_planner.py` tracks `git_head` SHAs for `homelab-iac` (`IAC_DIR`) and `lab-runner` (`RUNNER_DIR`), plus any repo under `SCAN_ROOTS` containing a `PROJECT.yaml`. Changed files are collected via `git_changed_files` (last 15 commits since the stored SHA).
2. **Project Discovery** — `_discover_project_repos()` scans `~/` and `~/projects/` for `PROJECT.yaml` manifests, skipping archived projects. Each manifest declares `pages` with slugs, titles, source files, and RAG queries.
3. **LLM Synthesis** — `_pick_llm_url()` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), selecting whichever responds. RAG context is fetched from `RAG_URL/search` (top-k hits) to ground generated content.
4. **Publishing** — `wiki_write` base64-encodes the Markdown body, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **State Management** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and a commit fingerprint. A `MAX_CYCLES_PER_COMMIT` cap of 2 prevents runaway loops. The tool respects a user-busy check (`is_user_busy`) to avoid competing with active Raphael sessions.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports Python AST extraction (classes, functions, imports, call graphs) and is designed to be extended with additional parsers for other languages and contract types.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both are reachable on the `192.168.1.0/24` LAN. OtterWiki is fronted at `http://wiki.home` via DNS/reverse-proxy.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) with `state: enabled` in `profile_infra.yaml`. The mapper runs under the unprivileged `raphael` system account.

### Ansible & Playbooks

- **Mapper deployment:** `~/homelab-iac/deploy_mapper.yml` provisions `/opt/raphael-mapper`, creates the venv, installs dependencies, and enables the systemd unit.
- **Wiki curation:** Not Ansible-managed; runs as a Raphael tool invoked on-demand or via periodic review cycles. The `curate_wiki` tool supports actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, `prune`.

### SSH Wiring for Wiki Writes

`wiki_write` uses `run_wiki_ssh` with a dedicated SSH key (`SSH_KEY_PATH`), connecting as `SSH_USER@WIKI_HOST`. The remote command creates directories, decodes base64 content, stages the file, and commits—only if `git diff --cached` shows changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used for analysis without executing it. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM output in real data. |
| **LLM** | Large Language Model — the AI model (e.g., running on agx-orin or z170n) that synthesizes wiki content. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **SHA** | Secure Hash Algorithm — a unique commit identifier in Git (e.g., `a1b2c3d`). |
| **FastAPI** | A modern Python web framework used to build the mapper's REST API. |
| **systemd** | The init system on Linux that manages services (start, stop, enable-on-boot). |
| **Ansible** | An automation tool that provisions and configures servers via YAML playbooks. |
| **Scout & Surgeon** | Raphael's code-editing pattern: "Scout" uses the mapper for lightweight code summaries; "Surgeon" applies targeted edits. |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads extracted from source code. |
| **Config Key Map** | A structured extraction of configuration keys and their values/defaults from config files. |
| **`PROJECT.yaml`** | A manifest file in a repo declaring its wiki pages, source files, and RAG queries for automated curation. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores all Markdown pages. |
| **`curate_wiki`** | The Raphael tool that detects new commits, synthesizes wiki pages via LLM + RAG, and publishes them. |
| **`wiki_write`** | The Raphael tool that writes a single Markdown page to

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:18 PM EST.*
