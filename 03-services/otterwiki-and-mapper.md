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

The `curate_wiki` tool is the brain behind OtterWiki's automated content lifecycle. It operates as a background daemon with the following key behaviors:

- **Commit scanning:** Tracks `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` (home directory and `~/projects`) that contains a `PROJECT.yaml`. It records each repo's HEAD SHA and diffs against the last known SHA to find changed files.
- **Pending queue:** Changed files accumulate in a `pending_files` list (capped at 50). A commit fingerprint (SHA-1 of all HEADs) resets the cycle counter, allowing up to `MAX_CYCLES_PER_COMMIT` (2) synthesis passes per commit batch.
- **LLM selection:** `_pick_llm_url()` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), picking the first responsive endpoint.
- **RAG enrichment:** `query_rag()` sends queries to the RAG service (`raphael-rag` on port `8002`) to pull relevant context before synthesizing a page.
- **User-awareness:** `is_user_busy()` checks active web tasks and a 20-second idle window to avoid competing with interactive sessions.
- **State persistence:** All state lives in `~/.cache/raphael_wiki_state.json`—pending files, last-curated timestamps, repo SHAs, and pause/resume flags.

### OtterWiki — Write Tool (`wiki_write`)

The `wiki_write` tool publishes Markdown pages to the remote wiki over SSH. Its workflow:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints the Markdown body via `lint_markdown` (minimum 10 characters).
3. Base64-encodes the content, then SSHes into `WIKI_HOST` as `SSH_USER` using `SSH_KEY_PATH`.
4. Creates the directory if needed, writes the file, stages it with `git add`, and commits with the message `Raphael: update <page>`.
5. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### Raphael Mapper — Parsers & Deployment

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin` shell). It supports multiple parsers:

- **Python parser** (`parsers/py_parser.py`): Uses the stdlib `ast` module to extract imports, classes, functions, and call relationships from `.py` files.
- **Web Contract Map** and **Config Key Map** parsers for web endpoints and configuration files respectively.

The service is deployed via the Ansible playbook `~/homelab-iac/deploy_mapper.yml`.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is reachable at `http://wiki.home` (resolved via local DNS). The mapper is accessed internally by Raphael's tooling on port `8003`.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — Manages the OtterWiki process. State: `enabled`, `running`.
- **`raphael-mapper.service`** — Manages the FastAPI mapper. State: `enabled`, `running`. Runs as the `raphael` system user from `/opt/raphael-mapper`.

### Ansible Playbooks

Deployment is managed from `homelab-iac`:

- **`deploy_mapper.yml`** — Provisions `/opt/raphael-mapper`, sets up the Python venv, installs the `raphael` system user, and configures the systemd unit.
- OtterWiki deployment follows the same Ansible-driven pattern from `homelab-iac`.

### SSH & Git Integration

The curation pipeline relies on SSH key-based authentication (`SSH_KEY_PATH`, `SSH_USER`) to `WIKI_HOST` for both reading remote page listings and writing new content. Every wiki edit produces a Git commit authored as `Raphael <raphael@homelab.local>`, ensuring full auditability.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for program analysis without executing it. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's parsing endpoints. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a knowledge base before generating a response, improving accuracy. |
| **venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **SHA** | Secure Hash Algorithm — here, a Git commit identifier (SHA-1 hash) used to track which commits have been processed. |
| **HEAD** | In Git, a pointer to the latest commit on the current branch. |
| **systemd** | The init system and service manager on Linux; manages starting, stopping, and monitoring services. |
| **Ansible** | An automation tool for configuring and deploying software across servers using YAML playbooks. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: the "Scout" phase uses the mapper to understand code structure cheaply, then the "Surgeon" phase makes targeted edits. |
| **Web Contract Map** | A structured summary of a web service's API endpoints, methods, and expected payloads. |
| **Config Key Map** | A structured summary of

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:10 PM EST.*
