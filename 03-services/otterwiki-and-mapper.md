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

The `curate_wiki` tool orchestrates a multi-step pipeline:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares each repo's `HEAD` SHA against the last-known SHA stored in `~/.cache/raphael_wiki_state.json`. New commits produce a fingerprint; if the fingerprint changes, the cycle counter resets.
2. **File Discovery** — `git_changed_files` runs `git log --name-only` (up to 15 commits) to collect changed file paths. These are merged into a pending queue capped at 50 files.
3. **LLM Synthesis** — `_wiki_planner` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/health`. It reads source files (truncated to 4,500 chars), queries the RAG service for context, and generates Markdown content.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds a glossary page and linkifies terms across pages. `_wiki_architect` can optimize taxonomy via `reorganize`.

The tool supports actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, and `prune`. A work lock and user-busy check (`is_user_busy`) prevent curation from competing with active Raphael sessions.

### Raphael Mapper — Parsers & Endpoints

`raphael-mapper` installs to `/opt/raphael-mapper` in an isolated Python `venv`, running under the unprivileged `raphael` system user (`nologin` shell). It exposes FastAPI endpoints for:

- **Python AST parsing** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call graphs.
- **Web Contract Maps** — maps API routes and contracts.
- **Config Key Maps** — extracts configuration key references.

Raphael queries the mapper during code analysis tasks, receiving structured JSON summaries instead of raw file contents.

## Deployment & Wiring

### Ansible & Systemd

| Item | Detail |
|------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` |
| Mapper system user | `raphael` (nologin) |
| Wiki systemd unit | `otterwiki.service` |
| Mapper systemd unit | `raphael-mapper.service` |

Both services are declared in `profile_infra.yaml` with `state: enabled`, ensuring they start on boot. The profile also tracks detected runtime state (`running`) for both services.

### Network & Ports

- **OtterWiki** listens on port `8080`, reachable at `http://wiki.home`.
- **Raphael Mapper** listens on port `8003`, queried internally by Raphael's tool chain.

### Wiki Write Flow

The `wiki_write` tool performs these steps over SSH:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints Markdown content (minimum 10 characters).
3. Base64-encodes the content, creates parent directories with `mkdir -p`.
4. Writes the file, stages it with `git add`, and commits if there are staged changes.
5. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### Curation State

State persists at `~/.cache/raphael_wiki_state.json`, tracking: `paused` flag, `pending_files` list, `last_curated` timestamps, `repo_shas` for commit detection, and `commit_fingerprint` for cycle management. The daemon respects a `MAX_CYCLES_PER_COMMIT` limit of 2 to avoid runaway processing.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before LLM generation to ground answers |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content from source code |
| **SSH** | Secure Shell — encrypted remote-login protocol used to write files to `orin-nano` |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit (e.g., `a1b2c3d`) |
| **venv** | Python Virtual Environment — an isolated directory for Python packages, preventing dependency conflicts |
| **FastAPI** | A modern Python web framework used to build the mapper's REST API |
| **systemd** | The init system and service manager on Linux; manages unit files like `otterwiki.service` |
| **Ansible** | An automation tool for configuring and deploying servers via YAML playbooks |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (analyze via mapper) then Surgeon (make targeted edits) |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **PROJECT.yaml** | A manifest file in a project directory that declares wiki pages, source files, and metadata for curation |
| **fingerprint** | A hash of all repo HEAD SHAs, used to detect when new commits warrant a fresh curation cycle |

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:36 AM EST.*
