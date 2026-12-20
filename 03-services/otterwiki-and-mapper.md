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

### Raphael Mapper Details

| Setting | Value |
|---------|-------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Framework | FastAPI |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports a **Python parser** (`parsers/py_parser.py` via stdlib `ast`) that extracts classes, functions, imports, and call relationships. It also produces **Web Contract Maps** and **Config Key Maps** for broader project introspection.

### OtterWiki Curation Pipeline

The `curate_wiki` tool operates as a background daemon with these key behaviors:

- **Commit tracking:** Maintains a fingerprint of HEAD SHAs across `homelab-iac`, `lab-runner`, and any discovered project repos (via `PROJECT.yaml` manifests). When the fingerprint changes, it resets the cycle counter.
- **Pending file queue:** Up to 50 files are queued from `git_changed_files` (last 15 commits since last known SHA).
- **LLM selection:** `_pick_llm_url()` health-checks `ORIN_LLM_URL` and `Z170N_LLM_URL` with a 0.6s timeout, falling back to `agx-orin`.
- **RAG enrichment:** `query_rag()` hits the RAG service (`raphael-rag` on port `8002`) for top-k context retrieval before synthesis.
- **User-awareness:** `is_user_busy()` pauses curation when active web tasks exist or the user was active within the last 20 seconds.
- **State persistence:** All state lives in `~/.cache/raphael_wiki_state.json`.

### Wiki Write Tool

The `wiki_write` tool publishes pages over SSH:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints Markdown content (minimum 10 characters).
3. Base64-encodes the body, SSHes into `WIKI_HOST`, writes the file, stages it, and commits with author `Raphael <raphael@homelab.local>`.
4. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |
| Raphael RAG | `8002` | HTTP |

All services bind on `orin-nano` (`192.168.1.116`). The wiki is reachable at `http://wiki.home` (DNS/proxy resolves to this host on port 8080).

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port 8080.
- **`raphael-mapper.service`** — manages the FastAPI app from `/opt/raphael-mapper` under the `raphael` system user.

Both are `enabled` at boot and confirmed `running` in infrastructure profiling.

### Ansible Playbooks

Deployment is driven from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the isolated venv, installs the `raphael` system user, and enables/starts `raphael-mapper.service`.
- OtterWiki deployment follows the same Ansible pattern from `homelab-iac`.

### Curation Flow (End-to-End)

1. A commit lands in `homelab-iac` or `lab-runner`.
2. `curate_wiki` detects the new SHA, queues changed files.
3. For each file, `_wiki_planner` reads source (max 4500 chars, redacted), queries RAG for context, and synthesizes a wiki page via LLM.
4. The page is published via `wiki_write` over SSH to `orin-nano`.
5. OtterWiki serves the updated page at `http://wiki.home/<slug>`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **SHA** | Secure Hash Algorithm — here refers to a Git commit hash (e.g., `a1b2c3d`) uniquely identifying a repository state. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into an LLM prompt for better accuracy. |
| **LLM** | Large Language Model — the AI model (hosted on `agx-orin` or `z170n`) used to synthesize wiki content from source code and RAG context. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" uses the mapper to understand code structure cheaply; "Surgeon" makes targeted edits based on that intelligence. |
| **Web Contract Map** | A structured summary of API endpoints, request/response shapes, and routing extracted by the mapper. |
| **Config Key Map** | A structured summary of configuration keys and their values/defaults extracted from config files. |
| **systemd** | The init system and service manager on Linux; units define how daemons start, stop, and restart. |
| **Ansible** | An automation

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:41 PM EST.*
