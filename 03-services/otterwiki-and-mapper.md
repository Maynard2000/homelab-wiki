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

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with these key behaviors:

- **Commit tracking:** Maintains a fingerprint of HEAD SHAs across all watched repos (`homelab-iac`, `lab-runner`, plus any `PROJECT.yaml`-bearing project under `SCAN_ROOTS`). When a new fingerprint is detected, it resets the cycle counter and queues changed files.
- **Pending file queue:** Up to 50 files are tracked in `~/.cache/raphael_wiki_state.json`. Each commit triggers at most 2 curation cycles (`MAX_CYCLES_PER_COMMIT`).
- **User-awareness:** The daemon pauses curation when the user is active (checked via `web.TASKS` or a 20-second idle window) to avoid resource contention.
- **LLM selection:** `_wiki_planner.py` probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints, picking whichever is reachable first.
- **RAG enrichment:** Before synthesis, `query_rag()` hits the RAG service (`raphael-rag` on port `8002`) for top-k context hits relevant to the changed files.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports Python AST extraction (imports, classes, functions, call graphs) and is designed to be stateless—each request parses the requested file or repo segment fresh, with no persistent cache.

### Wiki Write Tool

The `wiki_write` tool publishes pages by:

1. Validating the page path (`lint_wiki_path`) and content (`lint_markdown`, minimum 10 chars).
2. Base64-encoding the Markdown body.
3. SSH-ing into `WIKI_HOST` as `SSH_USER` with `SSH_KEY_PATH`.
4. Creating directories, writing the file, then `git add` + `git commit` with author `Raphael <raphael@homelab.local>`.
5. Returning the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is exposed at `http://wiki.home` (resolved via local DNS/reverse proxy). The mapper is internal-only, consumed by Raphael's tool layer.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app from `/opt/raphael-mapper` under the `raphael` system user on port `8003`.

Both are `enabled` at boot and confirmed `running` in the infrastructure profile.

### Ansible Playbooks

Deployment is driven from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, installs the FastAPI app, and enables `raphael-mapper.service`.
- OtterWiki deployment follows the same Ansible pattern from `homelab-iac`, ensuring reproducible infrastructure.

### Curation Flow (End-to-End)

1. Developer pushes a commit to `homelab-iac` or `lab-runner`.
2. `curate_wiki` daemon detects the new HEAD SHA, queues changed files.
3. For each file, the planner reads source (up to 4500 chars), queries RAG for context, and synthesizes a wiki page via the available LLM.
4. The synthesized Markdown is published via `wiki_write` over SSH to `orin-nano`.
5. OtterWiki serves the updated page at `http://wiki.home/<slug>`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for program analysis without executing it. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a knowledge base and injects them into an LLM prompt to ground responses in real data. |
| **LLM** | Large Language Model — the AI model (e.g., running on `orin-nano` or `z170n`) that synthesizes wiki content from source code and context. |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` to serve AST parsing endpoints. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An automation tool for configuration management and application deployment, driven by YAML playbooks. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" uses the mapper to understand code structure cheaply, "Surgeon" makes targeted edits based on that intelligence. |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected request/response shapes extracted from source code. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:01 PM EST.*
