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

The `curate_wiki` tool is the brain behind OtterWiki's content lifecycle. It operates as a background daemon with the following key behaviors:

- **Commit watching:** `_refresh_pending_commits()` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares the current `HEAD` SHA against a stored fingerprint and queues changed files into a `pending_files` list (capped at 50).
- **LLM selection:** `_pick_llm_url()` probes `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) via their `/health` endpoints, choosing whichever is reachable.
- **RAG enrichment:** `query_rag()` sends queries to the RAG service (`raphael-rag` on port `8002`) to retrieve relevant context chunks before synthesizing a page.
- **User-aware scheduling:** `is_user_busy()` checks active web tasks and a 20-second idle window to avoid competing for resources during interactive sessions.
- **State persistence:** All progress is stored in `~/.cache/raphael_wiki_state.json`, tracking paused state, pending files, last-curated timestamps, and per-repo SHAs.

### OtterWiki — Write Tool (`wiki_write`)

The `wiki_write` tool accepts a `page` path and `content` string. It validates the path via `lint_wiki_path`, lints the Markdown body via `lint_markdown` (minimum 10 characters), base64-encodes the content, and executes a remote SSH command that:

1. Creates the directory structure under `WIKI_REPO`.
2. Decodes and writes the file.
3. Stages and commits with author `Raphael <raphael@homelab.local>`.

The commit message follows the pattern `Raphael: update <page_path>`.

### Raphael Mapper — Parsers & Deployment

The mapper supports multiple parsers, including a Python parser (`parsers/py_parser.py`) built on the stdlib `ast` module. It is installed at `/opt/raphael-mapper` inside an isolated Python virtual environment and runs under the unprivileged `raphael` system user (configured with `nologin` shell).

## Deployment & Wiring

### Ansible & Systemd

| Component | Detail |
|-----------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` (isolated venv) |
| Mapper system user | `raphael` (unprivileged, `nologin`) |
| Wiki systemd unit | `otterwiki.service` |
| Mapper systemd unit | `raphael-mapper.service` |

Both services are declared in `profile_infra.yaml` with `state: enabled`, ensuring they start on boot. The `detected` section of the same file confirms both are `running` at their respective ports.

### Network & Ports

OtterWiki listens on port `8080` and is reachable at `http://wiki.home`. The Raphael Mapper listens on port `8003` and is consumed internally by Raphael's tool chain—typically via `localhost` or direct IP on `orin-nano`. Neither service is exposed externally; they operate within the homelab LAN.

### SSH & Git Integration

The `curate_wiki` daemon connects to `orin-nano` via SSH using `SSH_KEY_PATH` and `SSH_USER` from the lab-runner config. The `wiki_write` tool uses `run_wiki_ssh()` with a 15-second timeout. All wiki commits are authored as `Raphael` and pushed directly to the `WIKI_REPO` working tree on the server—OtterWiki picks up changes from the filesystem.

### Data Flow Summary

1. A commit lands in `homelab-iac` or `lab-runner`.
2. `curate_wiki` detects the new SHA, queues changed files.
3. The planner reads source files (up to 4,500 chars each), queries RAG for context, and synthesizes a Markdown page via LLM.
4. `wiki_write` publishes the page to `WIKI_REPO` over SSH and commits it to Git.
5. OtterWiki serves the updated page at `http://wiki.home`.

For code analysis, Raphael calls `raphael-mapper` on port `8003`, which parses target files into structured AST/contract summaries returned in ~1.5k–3k tokens.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before generating an LLM response, improving accuracy. |
| **LLM** | Large Language Model — the AI model (e.g., running on agx-orin or z170n) used to synthesize wiki content. |
| **FastAPI** | A modern Python web framework used to build `raphael-mapper`'s REST API. |
| **venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit files like `otterwiki.service`. |
| **Ansible** | An automation tool used to deploy and configure services via YAML playbooks. |
| **SSH** | Secure Shell — the protocol used to remotely execute commands on `orin-nano` for wiki writes. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: Scout (mapper) gathers structure, Surgeon applies targeted edits. |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads extracted by the mapper. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:42 PM EST.*
