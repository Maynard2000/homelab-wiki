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

The `curate_wiki` tool orchestrates a multi-stage pipeline:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` (`~/`, `~/projects`) containing a `PROJECT.yaml`. It compares the current `HEAD` SHA against the last recorded SHA per repo and collects changed file paths. A fingerprint hash resets the cycle counter when new commits land.
2. **Project Discovery** — `_discover_project_repos` reads each `PROJECT.yaml` manifest for slug, title, RAG query, and file list. Archived projects are skipped.
3. **LLM Synthesis** — `_wiki_planner` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/health`. Source files are read via `read_safe` (capped at 4,500 chars, redacted), and RAG context is pulled from the `raphael-rag` service at `RAG_URL`.
4. **Publishing** — `wiki_write` base64-encodes the Markdown body, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`. The tool enforces a minimum of 10 characters and validates page paths via `lint_wiki_path`.
5. **State Management** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and pause/resume flags. The pipeline respects a user-busy check (`is_user_busy`) to avoid competing with active Raphael sessions.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper is stateless: each request parses the target repo on the fly and returns structured output. No database or persistent cache is required.

## Deployment & Wiring

### Ansible Playbooks

| Service | Playbook |
|---------|----------|
| Raphael Mapper | `~/homelab-iac/deploy_mapper.yml` |
| OtterWiki | Managed via `homelab-iac` playbooks |

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` so they start automatically on boot. The mapper runs under the unprivileged `raphael` system account.

### Network & Ports

- **OtterWiki** listens on `8080`; accessible at `http://wiki.home`.
- **Raphael Mapper** listens on `8003`; queried internally by Raphael's tool layer.
- **Raphael RAG** (port `8002`) provides the vector-search context that feeds the wiki curation pipeline.
- SSH key-based auth (`SSH_KEY_PATH`, `SSH_USER`) connects the curation tools to `orin-nano` for wiki writes and remote page listing.

### Related Services on `orin-nano`

| Service | Port | Role |
|---------|------|------|
| `raphael-rag` | `8002` | Vector search / RAG |
| `raphael-router` | `8085` | Request routing |
| `raphael-tts` | `8880` | Text-to-speech |
| `raphael-stt` | `8001` | Speech-to-text |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **AST** | Abstract Syntax Tree — a structured, tree-shaped representation of source code that tools can query without reading raw text. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into an LLM prompt to ground its answers. |
| **venv** | Python virtual environment — an isolated directory containing a specific Python interpreter and packages, preventing dependency conflicts. |
| **SHA** | Secure Hash Algorithm — a unique identifier (hex string) for a specific Git commit. |
| **HEAD** | The latest commit on the current branch in a Git repository. |
| **systemd** | The init system and service manager on most Linux distributions; controls which services start at boot and how they run. |
| **Ansible** | An automation tool that uses YAML "playbooks" to configure and deploy software across servers. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for the mapper's lightweight HTTP interface. |
| **Scout & Surgeon** | Raphael's two-phase code-editing strategy: "Scout" gathers structured context (via the mapper), then "Surgeon" makes targeted edits. |
| **slug** | A URL-friendly identifier for a wiki page, e.g., `services/voice-stt-tts.md`. |
| **SSH** | Secure Shell — an encrypted protocol for remote command execution and file transfer. |
| **base64** | A binary-to-text encoding scheme used here to safely transmit Markdown content over SSH without escaping issues. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:13 AM EST.*
