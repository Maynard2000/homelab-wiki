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

Both units are set to `enabled` (start on boot) and confirmed `running` in `profile_infra.yaml`.

### OtterWiki — Curation Pipeline

The `curate_wiki` tool orchestrates a multi-step pipeline:

1. **Commit detection** — `_wiki_planner.py` tracks HEAD SHAs for `homelab-iac` (`IAC_DIR`) and `lab-runner` (`RUNNER_DIR`), plus any repo under `SCAN_ROOTS` that contains a `PROJECT.yaml`. Changed files are collected via `git log --name-only` since the last known SHA.
2. **RAG enrichment** — `query_rag()` hits the RAG service (`raphael-rag`, port `8002`) to pull relevant context snippets for each changed file.
3. **LLM synthesis** — `_pick_llm_url()` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), selecting whichever is reachable. The LLM generates structured Markdown.
4. **Publishing** — `wiki_write` base64-encodes the content, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & cross-links** — `_wiki_glossary.py` rebuilds a glossary and linkifies terms across pages; `_wiki_architect.py` optimizes taxonomy.

State is persisted in `~/.cache/raphael_wiki_state.json` (pending files, last curated timestamps, commit fingerprints). A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy()`) prevent curation from competing with active user sessions.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper is **stateless**—it receives a repo path or file content, parses it, and returns structured JSON. No database or persistent storage is required.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is reachable at `http://wiki.home:8080` (or via reverse proxy on `wiki.home`). The mapper is internal-only, consumed by Raphael's tool layer.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app from `/opt/raphael-mapper` under the `raphael` system user on port `8003`.

Both are declared `state: enabled` in `profile_infra.yaml`, ensuring they start on boot.

### Ansible Playbooks

- **Mapper deployment:** `~/homelab-iac/deploy_mapper.yml` provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, and installs the systemd unit.
- **Wiki deployment:** OtterWiki is provisioned via the broader `homelab-iac` infrastructure playbooks. The `WIKI_REPO` Git directory is initialized and configured to accept SSH-based writes from Raphael's `wiki_write` tool.

### SSH Wiring for Wiki Writes

The `wiki_write` tool connects via SSH using `SSH_KEY_PATH`, `SSH_USER`, and `WIKI_HOST` (configured in `config.py`). It runs a remote command that:

1. Creates the page directory (`mkdir -p`).
2. Decodes base64 content into the target `.md` file.
3. Stages and commits with message `Raphael: update <page>`.

The `curate_wiki` tool also uses SSH to list remote pages (`find . -name '*.md'`) for reconciliation against local state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store and injects them into an LLM prompt to ground responses in real data. |
| **LLM** | Large Language Model — the AI model (e.g., running on agx-orin or z170n) that synthesizes wiki content from source material. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's parsing endpoints. |
| **venv** | Python virtual environment — an isolated directory for Python packages, keeping the mapper's dependencies separate from the system. |
| **systemd** | The init system and service manager on Linux; manages startup, restart, and logging for long-running services. |
| **Ansible** | An automation tool that provisions and configures servers using declarative YAML playbooks. |
| **SSH** | Secure Shell — the encrypted protocol used by Raphael to remotely write files and run commands on `orin-nano`. |
| **base64** | A binary-to-text encoding scheme used to safely transmit file content over SSH without shell-escaping issues. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" queries the mapper for structured code summaries; "Surgeon" applies targeted edits based on those summaries. |
| **Web Contract

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:53 AM EST.*
