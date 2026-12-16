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

The `curate_wiki` tool is the brain behind OtterWiki. It operates as a background daemon with the following key behaviors:

- **Commit tracking:** Maintains a fingerprint of `git HEAD` SHAs across all watched repos. When a new fingerprint is detected, it resets the cycle counter and queues changed files.
- **Repo discovery:** Scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` (home and `~/projects`) containing a `PROJECT.yaml`. Archived projects are skipped.
- **LLM selection:** Probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints, picking whichever is reachable first.
- **RAG enrichment:** Queries the RAG service (`raphael-rag` on port `8002`) for contextual hits before synthesizing a page.
- **User-awareness:** Pauses curation when the user is actively interacting with Raphael (checks `web.TASKS` and a 20-second idle window).
- **State persistence:** All state lives in `~/.cache/raphael_wiki_state.json`—tracks pending files, last-curated timestamps, repo SHAs, and pause/resume flags.
- **Cycle limit:** Caps at `MAX_CYCLES_PER_COMMIT = 2` to avoid runaway LLM usage.

### `wiki_write` — Publishing Mechanism

The `wiki_write` tool handles page creation and updates:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints the Markdown body via `lint_markdown` (minimum 10 characters).
3. Base64-encodes the content and SSHes into `orin-nano` to write the file into `WIKI_REPO`.
4. Commits with author `Raphael <raphael@homelab.local>` and message `Raphael: update <page>`.
5. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (`nologin`) |
| Python parser | `parsers/py_parser.py` (stdlib `ast`) |
| Ansible playbook | `deploy_mapper.yml` |

The mapper supports Python parsing via the standard library `ast` module, extracting imports, classes, functions, and call relationships. It also produces Web Contract Maps and Config Key Maps for broader project intelligence.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |
| Raphael RAG | `8002` | HTTP |

All services bind on `orin-nano` (`192.168.1.116`). OtterWiki is reachable at `http://wiki.home` via DNS/reverse-proxy. The mapper is consumed internally by Raphael's tool chain—no external exposure needed.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process, enabled on boot.
- **`raphael-mapper.service`** — manages the FastAPI app in its isolated venv, running as the unprivileged `raphael` system user.

### Ansible Playbooks

Deployment is fully automated from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the venv, installs dependencies, configures the systemd unit, and starts the service.
- OtterWiki deployment follows the same Ansible-driven pattern from the `homelab-iac` repository.

### SSH & Git Integration

The curation pipeline communicates with `orin-nano` over SSH using a dedicated key (`SSH_KEY_PATH`) and user (`SSH_USER`). The `wiki_write` tool uses `run_wiki_ssh` with a 15-second timeout. Remote page listing uses `find` over SSH with `BatchMode=yes` and a 5-second connect timeout.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **FastAPI** | A modern Python web framework for building APIs, used here for the mapper's HTTP interface |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM synthesis to improve accuracy |
| **LLM** | Large Language Model — the AI model used to synthesize wiki page content |
| **venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts |
| **systemd** | Linux init system responsible for starting, stopping, and managing background services |
| **Ansible** | An automation tool for configuring and deploying software across servers using YAML playbooks |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit (e.g., `a1b2c3d`) |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" gathers structured context, "Surgeon" makes targeted edits |
| **Web Contract Map** | A structured summary of API endpoints, routes, and their expected inputs/outputs |
| **Config Key Map** | A structured summary of configuration keys and their values across a project |
| **`PROJECT.yaml`** | A manifest file in a repo declaring its wiki pages, source files, and metadata for curation |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:34 AM EST.*
