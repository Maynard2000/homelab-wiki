# OtterWiki & AST Repo Mapper

## Purpose & Architecture

OtterWiki and `raphael-mapper` are two complementary services on `orin-nano` that power the homelab's documentation pipeline and code-intelligence layer.

**OtterWiki** is a self-hosted, Git-backed Markdown wiki accessible at `http://wiki.home` on port `8080`. It serves as the single source of truth for homelab documentation. Pages live in a Git repository (`WIKI_REPO`) on the server, giving every edit a full version history. Raphael curates content automatically: the `curate_wiki` tool watches `homelab-iac` and `lab-runner` (plus any project with a `PROJECT.yaml`) for new commits, discovers changed files, synthesizes wiki pages via an LLM, and publishes them through `wiki_write` over SSH.

**`raphael-mapper`** is a stateless FastAPI microservice on port `8003` that parses source repositories on-the-fly into Abstract Syntax Trees (AST), Web Contract Maps, and Config Key Maps. It exists to support Raphael's **Scout & Surgeon** code-editing pipeline—instead of reading entire files into context, Raphael queries the mapper and receives structured summaries of imports, classes, functions, and call graphs in roughly 1.5k–3k tokens. This dramatically reduces context-window consumption during multi-file code analysis.

Both services run on `orin-nano` (`192.168.1.116`), are managed by systemd, and are deployed via Ansible playbooks from `homelab-iac`.

## Configuration & Components

### Service Inventory

| Service | Host (`IP`) | Port | Unit |
|---------|-------------|------|------|
| OtterWiki | `orin-nano` (`192.168.1.116`) | `8080` | `otterwiki.service` |
| Raphael Mapper | `orin-nano` (`192.168.1.116`) | `8003` | `raphael-mapper.service` |

Both units are set to `enabled` (start on boot) and confirmed `running` in the `profile_infra.yaml` detected-services list.

### OtterWiki — Curation Pipeline

The `curate_wiki` tool orchestrates an automated documentation loop:

1. **Commit detection** — `_refresh_pending_commits` compares `git_head` SHAs for `homelab-iac`, `lab-runner`, and any project under `SCAN_ROOTS` with a `PROJECT.yaml`. Changed files are queued (max 50 pending).
2. **LLM synthesis** — `_wiki_planner` picks a healthy LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL` via health-check), reads source files (capped at 4 500 chars), and queries the RAG service (`raphael-rag` on port `8002`) for contextual hits.
3. **Publishing** — `wiki_write` base64-encodes the Markdown body, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits as `Raphael <raphael@homelab.local>`.
4. **State tracking** — A JSON state file at `~/.cache/raphael_wiki_state.json` persists pending files, last-curated timestamps, and a commit fingerprint. A user-busy guard (`is_user_busy`) pauses curation when active tasks exist.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper is stateless: each request supplies a repo path, and the service returns structured JSON summaries. No database or persistent storage is required.

## Deployment & Wiring

### Ansible & Systemd

Both services are deployed from `homelab-iac`:

- **`otterwiki.service`** — managed by systemd, listens on `8080`, enabled at boot.
- **`raphael-mapper.service`** — deployed via `~/homelab-iac/deploy_mapper.yml`, runs under the `raphael` system user, listens on `8003`.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is reachable at `http://wiki.home` (DNS-resolved). The mapper is internal-only, consumed by Raphael's tool layer.

### Wiki Write Flow

The `wiki_write` tool accepts `page` (relative path) and `content` (Markdown). It validates the path (`lint_wiki_path`), lints the body (`lint_markdown`, min 10 chars), then executes a remote SSH command that creates directories, decodes the base64 payload, stages the file, and commits with a descriptive message. The tool returns a confirmation string with the published URL.

### Curation Cycle Limits

`MAX_CYCLES_PER_COMMIT = 2` prevents runaway LLM calls. A threading lock (`_WORK_LOCK`) serializes curation runs. The daemon flag (`_DAEMON_STARTED`) ensures only one background loop runs at a time.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before an LLM generates a response, improving accuracy. |
| **LLM** | Large Language Model — the AI model (e.g., running on `orin-nano` or `z170n`) that synthesizes wiki content from source files. |
| **SSH** | Secure Shell — encrypted remote-login protocol used by `wiki_write` to push files to `orin-nano`. |
| **systemd** | The init/system/service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for configuration management; playbooks like `deploy_mapper.yml` provision services repeatably. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: *Scout* (map/understand via AST) then *Surgeon* (make targeted edits). |
| **Web Contract Map** | A structured summary of HTTP endpoints, methods, and expected payloads extracted from source code. |
| **Config Key Map** | A structured summary of configuration keys and their values/defaults extracted from source code. |
| **`PROJECT.yaml`** | A manifest file in a repo that declares wiki page slugs, source files, and RAG queries for automated curation. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages. |
| **`nologin`** | A shell that denies interactive login, used for service accounts like `raphael` that only run processes. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:02 PM EST.*
