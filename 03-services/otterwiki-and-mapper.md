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

- **Commit detection:** Tracks `git_head` SHAs for `homelab-iac`, `lab-runner`, and any repo discovered via `PROJECT.yaml` manifests under `SCAN_ROOTS` (`~/` and `~/projects`). Changed files are queued in a pending list (capped at 50).
- **Cycle limit:** At most `MAX_CYCLES_PER_COMMIT = 2` curation passes run per new commit fingerprint, preventing runaway loops.
- **User-awareness:** The `is_user_busy()` check pauses curation when Raphael has active web tasks or the user has been active within the last 20 seconds.
- **State persistence:** All progress is stored in `~/.cache/raphael_wiki_state.json`, including paused status, pending files, last-curated timestamps, and repo SHAs.
- **LLM selection:** `_pick_llm_url()` probes `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) via `/health` endpoints, choosing whichever is reachable.
- **RAG enrichment:** `query_rag()` hits the RAG service at `RAG_URL/search` to pull relevant context before synthesizing pages.

### OtterWiki — Write Tool (`wiki_write`)

The `wiki_write` tool publishes pages over SSH:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints the Markdown body via `lint_markdown` (minimum 10 characters).
3. Base64-encodes the content, SSHes into the wiki host, writes the file under `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
4. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### Raphael Mapper — Parsers & Deployment

The mapper runs under an isolated Python `venv` at `/opt/raphael-mapper`, owned by the unprivileged `raphael` system user (`nologin` shell). Supported parsers include:

| Parser | Module | Extracts |
|--------|--------|----------|
| Python | `parsers/py_parser.py` | AST via stdlib `ast` |
| Web contracts | Built-in | Route maps, API surfaces |
| Config keys | Built-in | Key-value config maps |

The mapper is stateless—each request parses the target repo on the fly and returns structured output. No database or persistent storage is required.

## Deployment & Wiring

### Ansible Playbooks

| Component | Playbook | Target |
|-----------|----------|--------|
| Raphael Mapper | `deploy_mapper.yml` | `orin-nano` |
| OtterWiki | Managed via `homelab-iac` | `orin-nano` |

The mapper playbook installs the venv, copies source to `/opt/raphael-mapper`, creates the `raphael` system user, and enables the systemd unit.

### Systemd Units

Both services use standard systemd units:

- **`otterwiki.service`** — runs on port `8080`, state `enabled`, confirmed `running`.
- **`raphael-mapper.service`** — runs on port `8003`, state `enabled`, confirmed `running`.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

OtterWiki is accessible at `http://wiki.home` (resolved via local DNS). The mapper is queried internally by Raphael's tool layer—no external DNS entry is needed.

### SSH Wiring for Wiki Writes

The `wiki_write` tool connects via SSH using `SSH_KEY_PATH` and `SSH_USER` from config, targeting `WIKI_HOST`. All remote commands are executed with `run_wiki_ssh` (15-second timeout). The `curate_wiki` tool also uses SSH to list remote pages (`find . -maxdepth 4 -name '*.md'`) for cross-linking and taxonomy management.

### Related Services on `orin-nano`

For context, `orin-nano` also hosts these Raphael-adjacent services:

| Service | Port | Unit |
|---------|------|------|
| Raphael RAG | `8002` | `raphael-rag` |
| Raphael Router | `8085` | `raphael-router.service` |
| Raphael TTS | `8880` | `raphael-tts.service` |

The RAG service (`raphael-rag`) is directly consumed by `curate_wiki` for context retrieval during page synthesis.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` to expose parsing endpoints. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An automation tool for configuring and deploying software; playbooks are YAML files describing desired system state. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a knowledge base before generating an LLM response. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" inspects code structure via the mapper, "Surgeon" makes targeted edits. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:27 PM EST.*
