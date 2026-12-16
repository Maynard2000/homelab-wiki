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

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and all `SCAN_ROOTS` directories for `PROJECT.yaml` manifests. It compares `git_head` SHAs against stored state and collects changed files into a pending queue (capped at 50).
2. **LLM Selection** — `_pick_llm_url` probes `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) via `/health` endpoints, selecting whichever is reachable.
3. **RAG Enrichment** — `query_rag` sends a semantic query to the RAG service (`raphael-rag` on port `8002`) to retrieve relevant context chunks.
4. **Synthesis & Publish** — Generated Markdown is linted (`lint_markdown`, `lint_wiki_path`), base64-encoded, and written to `WIKI_REPO` over SSH via `wiki_write`. Each page is committed with author `Raphael <raphael@homelab.local>`.

State persists in `~/.cache/raphael_wiki_state.json`. The tool supports actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, and `prune`. A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from competing with active user sessions.

### Raphael Mapper — Parsers & Deployment

The mapper runs under a dedicated unprivileged system user `raphael` (nologin shell) in an isolated Python venv at `/opt/raphael-mapper`. Supported parsers include:

- **Python** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call graphs.
- **Web Contract Maps** — parses route definitions and API contracts.
- **Config Key Maps** — extracts configuration keys and their usage.

The service is stateless: each request supplies a repo path or file content, and the mapper returns structured JSON summaries.

## Deployment & Wiring

### Ansible & Systemd

| Component | Detail |
|-----------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` |
| Mapper venv user | `raphael` (system, nologin) |
| Wiki systemd unit | `otterwiki.service` |
| Mapper systemd unit | `raphael-mapper.service` |

Both services are declared in `profile_infra.yaml` with `state: enabled`, ensuring they start on boot. The Ansible playbooks handle package installation, venv creation, systemd unit file placement, and service enablement.

### Network & Ports

OtterWiki listens on port `8080` and is reachable at `http://wiki.home` (resolved via local DNS). The mapper listens on port `8003` and is consumed internally by Raphael's tool-calling layer—no external DNS entry is needed.

### SSH-Based Wiki Writes

The `wiki_write` tool connects to `WIKI_HOST` via SSH using `SSH_KEY_PATH` and `SSH_USER`. It creates directories as needed (`mkdir -p`), writes the Markdown file, stages it (`git add`), and commits only if there's a diff (`git diff --cached --quiet`). The entire operation has a 15-second timeout.

### Curation Cycle Limits

To prevent runaway loops, `MAX_CYCLES_PER_COMMIT` is set to `2`—each detected commit fingerprint triggers at most two curation cycles before the tool moves on. The commit fingerprint is a SHA-1 hash of all repo HEAD SHAs concatenated, so any new push resets the counter.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store before asking an LLM to generate an answer, grounding responses in real data. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for the mapper due to its async support and automatic OpenAPI docs. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An agentless automation tool for configuration management and application deployment using YAML playbooks. |
| **SSH** | Secure Shell — a protocol for encrypted remote command execution, used here to write wiki pages without exposing a write API. |
| **SHA** | Secure Hash Algorithm — a cryptographic hash function; here used to fingerprint commit states and detect changes. |
| **Scout & Surgeon** | Raphael's two-phase code-editing strategy: Scout (mapper) gathers structured context cheaply, Surgeon (LLM) makes targeted edits. |
| **Web Contract Map** | A structured summary of API routes, methods, and expected payloads extracted from source code. |
| **Config Key Map** | A structured inventory of configuration keys found in source files, useful for auditing and refactoring. |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages. |
| **PROJECT.yaml** | A manifest file in a project directory that declares wiki page slugs, source files, and RAG queries for automated curation. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:49 PM EST.*
