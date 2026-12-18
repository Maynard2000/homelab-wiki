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

The `curate_wiki` tool is the brain behind OtterWiki. It operates as a background daemon with these key behaviors:

- **Commit tracking:** Maintains a fingerprint of HEAD SHAs across `homelab-iac`, `lab-runner`, and any discovered project repos (via `PROJECT.yaml` manifests under `SCAN_ROOTS`). When a new fingerprint is detected, changed files are queued (up to 50 pending).
- **LLM selection:** `_pick_llm_url()` probes `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) health endpoints, choosing whichever is reachable.
- **RAG enrichment:** `query_rag()` hits the RAG service (`raphael-rag`, port `8002`) to pull relevant context for each page synthesis.
- **State persistence:** All curation state (pending files, last curated timestamps, repo SHAs) is stored in `~/.cache/raphael_wiki_state.json`.
- **User-awareness:** `is_user_busy()` pauses curation when Raphael has active tasks or the user has been active within the last 20 seconds.
- **Cycle limit:** `MAX_CYCLES_PER_COMMIT = 2` prevents runaway regeneration.

### wiki_write — Publishing Mechanism

The `wiki_write` tool publishes pages over SSH:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints Markdown content (minimum 10 characters).
3. Base64-encodes the content, SSHes into `WIKI_HOST`, writes the file, stages it, and commits with author `Raphael <raphael@homelab.local>`.
4. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### raphael-mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports Python AST parsing and is designed to be stateless—each request parses the target repo fresh and returns structured output.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is reachable at `http://wiki.home` (DNS-resolved). The mapper is accessed internally by Raphael's tooling on port `8003`.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — state: `enabled`, confirmed running.
- **`raphael-mapper.service`** — state: `enabled`, confirmed running. Runs as the `raphael` system user from `/opt/raphael-mapper`.

### Ansible Playbooks

Deployment is managed from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, and installs the systemd unit.
- OtterWiki is similarly managed through `homelab-iac` playbooks (referenced in `profile_infra.yaml`).

### Curation Flow (End-to-End)

1. Developer pushes commits to `homelab-iac` or `lab-runner`.
2. `curate_wiki` daemon detects new HEAD SHAs, queues changed files.
3. For each file, the planner reads source (up to 4500 chars), queries RAG for context, and synthesizes a wiki page via LLM.
4. `wiki_write` publishes the page to OtterWiki over SSH and commits it to Git.
5. The wiki home page is updated with cross-links and glossary anchors.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to enrich LLM prompts |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **FastAPI** | A modern Python web framework for building APIs (used by raphael-mapper) |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **systemd** | Linux init system that manages services (start/stop/enable on boot) |
| **Ansible** | Infrastructure-as-code tool for automating server provisioning and configuration |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **HEAD** | The latest commit on a Git branch |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit |
| **Scout & Surgeon** | Raphael's code-editing pattern: Scout (mapper) gathers structure cheaply, Surgeon makes targeted edits |
| **Web Contract Map** | A structured summary of API endpoints, methods, and schemas extracted from source |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **slug** | A URL-friendly identifier for a wiki page (e.g., `services/voice-stt-tts`) |
| **PROJECT.yaml** | A manifest file in a repo that declares which files to scan and what wiki pages to generate |

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:12 AM EST.*
