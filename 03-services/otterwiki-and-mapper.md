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

- **Commit detection:** Tracks `git_head` SHAs for `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` containing a `PROJECT.yaml`. When a new fingerprint is detected, changed files are queued (up to 50 pending).
- **LLM selection:** `_pick_llm_url()` probes `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) via `/health` endpoints, choosing whichever is reachable first.
- **RAG enrichment:** `query_rag()` hits the RAG service (`raphael-rag` on port `8002`) to pull relevant context before synthesis.
- **State persistence:** All curation state lives in `~/.cache/raphael_wiki_state.json`—tracks pending files, last curated timestamps, cursor position, and pause/resume flags.
- **User-awareness:** `is_user_busy()` checks active web tasks and a 20-second idle window to avoid competing for resources during interactive sessions.
- **Cycle cap:** `MAX_CYCLES_PER_COMMIT = 2` prevents runaway regeneration on a single commit.

### `wiki_write` — Publishing Mechanism

The `wiki_write` tool publishes pages over SSH:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints Markdown content (minimum 10 characters).
3. Base64-encodes the body, then SSHes into `WIKI_HOST` to `mkdir -p`, decode, write, `git add`, and `git commit` with author `Raphael <raphael@homelab.local>`.
4. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### Raphael Mapper — Deployment Details

| Setting | Value |
|---------|-------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (nologin) |
| Playbook | `deploy_mapper.yml` |
| Parser | `parsers/py_parser.py` (stdlib `ast`) |

The mapper supports Python AST parsing via the standard library `ast` module. It produces structured output covering imports, classes, functions, and call relationships—enabling the Scout & Surgeon pipeline to surgically edit code without loading full file contents.

## Deployment & Wiring

### Ansible Playbooks

- **OtterWiki:** Deployed via the standard `homelab-iac` playbook suite. The systemd unit `otterwiki.service` is enabled and starts on boot.
- **Raphael Mapper:** Deployed via `~/homelab-iac/deploy_mapper.yml`. Creates the `raphael` system user, sets up `/opt/raphael-mapper` with its venv, and installs `raphael-mapper.service`.

### Port Map (orin-nano)

| Service | Port | Role |
|---------|------|------|
| OtterWiki | `8080` | Wiki UI & Git backend |
| Raphael Mapper | `8003` | AST/contract parsing |
| Raphael RAG | `8002` | Vector search (used by curation) |

### SSH & Git Integration

The curation pipeline connects to `orin-nano` via SSH using `SSH_KEY_PATH` and `SSH_USER` from `config.py`. All wiki writes are atomic Git commits—no force-pushes, no history rewrites. The `WIKI_REPO` path is the bare working tree that OtterWiki serves.

### Monitoring

Both services appear in `profile_infra.yaml` under `detected` with `state: running`, confirming they are active and reachable at their respective ports.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to enrich LLM prompts |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **venv** | Python virtual environment — an isolated directory with its own Python packages |
| **SSH** | Secure Shell — encrypted remote login protocol used for wiki writes |
| **systemd** | Linux init system that manages service lifecycle (start, stop, enable on boot) |
| **Ansible** | Declarative IT automation tool used to deploy and configure services |
| **Scout & Surgeon** | Raphael's code-editing pattern: scout (map code structure cheaply), then surgeon (make targeted edits) |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **Git-backed wiki** | A wiki where every page is a Markdown file in a Git repo, giving full version history |
| **fingerprint** | A SHA-1 hash of all repo HEAD SHAs, used to detect when new commits warrant curation |
| **slug** | A URL-friendly page identifier (e.g., `services/voice-stt-tts`) |

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:36 AM EST.*
