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

The `curate_wiki` tool is the brain behind OtterWiki's content lifecycle. It operates as a background daemon with these key behaviors:

- **Commit tracking:** Maintains a fingerprint of HEAD SHAs across all watched repos (`homelab-iac`, `lab-runner`, plus any `PROJECT.yaml`-bearing project under `SCAN_ROOTS`). When a new fingerprint is detected, it resets the cycle counter and queues changed files.
- **Pending file queue:** Up to 50 files are tracked in `~/.cache/raphael_wiki_state.json`. Each file is processed through at most `MAX_CYCLES_PER_COMMIT` (2) synthesis cycles.
- **User-awareness:** The daemon checks `is_user_busy()`—if Raphael has active web tasks or was recently active (within 20 seconds), curation pauses to avoid resource contention.
- **LLM selection:** `_pick_llm_url()` probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints, choosing whichever is available.
- **RAG enrichment:** `query_rag()` hits the RAG service (`raphael-rag` on port `8002`) to pull relevant context before synthesizing a page.
- **Publishing:** `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install path | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Ansible playbook | `homelab-iac/deploy_mapper.yml` |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |

The mapper also supports **Web Contract Maps** (for API endpoint discovery) and **Config Key Maps** (for configuration auditing), though the Python AST parser is the primary workhorse for code analysis.

## Deployment & Wiring

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is reachable at `http://wiki.home:8080` (or via reverse proxy on `wiki.home`). The mapper is internal-only, consumed by Raphael's tool chain.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app on port `8003`, running as the `raphael` system user.

Both are `enabled` at boot.

### Ansible Playbooks

Deployment is fully automated from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, installs the systemd unit, and starts the service.
- OtterWiki is similarly managed through Ansible roles in `homelab-iac`.

### Wiki Write Flow

When Raphael publishes a page via `wiki_write`:

1. Input is validated (`lint_wiki_path`, `lint_markdown` with minimum 10 characters).
2. Content is base64-encoded and sent over SSH to `orin-nano`.
3. On the remote host: `mkdir -p` ensures the directory exists, the file is decoded and written, then `git add` + `git commit` records the change.
4. The tool returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### Curation Daemon Flow

1. `_refresh_pending_commits()` scans all repos for new commits since the last recorded SHA.
2. Changed files are queued (max 50).
3. For each file, `_wiki_planner` reads source code (up to 4500 chars), queries RAG for context, and synthesizes a wiki page via LLM.
4. The page is published via `wiki_write`.
5. State is persisted to `~/.cache/raphael_wiki_state.json`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure, used for programmatic analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's parsing endpoints. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before prompting an LLM, improving answer accuracy. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **SHA** | Secure Hash Algorithm — here refers to a Git commit hash (e.g., `a1b2c3d`) uniquely identifying a repository state. |
| **systemd** | The init system and service manager on Linux; manages startup, restart, and logging of daemons. |
| **Ansible** | An automation tool for configuring and deploying software across servers using YAML playbooks. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" uses the mapper to understand code structure cheaply, "Surgeon" makes targeted edits. |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads extracted from source code. |
| **Config Key Map** | A structured inventory of configuration keys and their values/defaults extracted from source code. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:31 PM EST.*
