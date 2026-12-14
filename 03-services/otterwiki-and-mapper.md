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

Both units are set to `enabled` (start on boot) and confirmed `running` in `profile_infra.yaml`.

### OtterWiki — Curation Pipeline

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with the following workflow:

1. **Commit Detection:** `_refresh_pending_commits` tracks HEAD SHAs for `homelab-iac` (`IAC_DIR`) and `lab-runner` (`RUNNER_DIR`), plus any project discovered via `PROJECT.yaml` manifests under `SCAN_ROOTS` (`~/` and `~/projects`). Changed files are collected from the last 15 commits since the last known SHA.
2. **LLM Selection:** `_pick_llm_url` probes health endpoints on `agx-orin` and `z170n` LLM servers, selecting whichever is reachable (0.6s timeout).
3. **RAG Enrichment:** `query_rag` hits the RAG service (`raphael-rag`, port `8002`) to pull relevant context chunks for each page subject.
4. **Synthesis & Publish:** Pages are synthesized, cross-linked via `_wiki_glossary`, and written to the remote wiki repo using `wiki_write`.

State is persisted at `~/.cache/raphael_wiki_state.json`, tracking paused status, pending files, last-curated timestamps, and commit fingerprints. A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from competing with active user sessions.

### `wiki_write` Tool

The `wiki_write` tool publishes Markdown pages over SSH. It:

- Validates the page path via `lint_wiki_path` (no spaces allowed)
- Lints Markdown content (minimum 10 characters) via `lint_markdown`
- Base64-encodes the content, SSHes into the wiki host, writes the file under `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`
- Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`)

### Raphael Mapper — Parsers & Deployment

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin`). It supports:

- **Python parser** (`parsers/py_parser.py` via stdlib `ast`): extracts imports, classes, functions, and call graphs
- **Web Contract Map:** parses API route definitions
- **Config Key Map:** extracts configuration key references

The service is stateless—each request parses the target repo on-the-fly and returns structured JSON.

## Deployment & Wiring

### Ansible & Systemd

| Item | Detail |
|------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` |
| Mapper system user | `raphael` (nologin) |
| Wiki unit | `otterwiki.service` |
| Mapper unit | `raphael-mapper.service` |
| Both units state | `enabled` + `running` |

### Port Map (orin-nano)

| Service | Port | Role |
|---------|------|------|
| OtterWiki | `8080` | Wiki UI & Git backend |
| Raphael Mapper | `8003` | AST/contract parsing |
| Raphael RAG | `8002` | Retrieval-augmented search |
| Raphael Router | `8085` | Request routing |

### SSH Wiring for Wiki Writes

`wiki_write` connects via SSH using `SSH_KEY_PATH`, `SSH_USER`, and `WIKI_HOST` from config. The remote command creates directories, decodes base64 content, and runs `git add` + `git commit` inside `WIKI_REPO`. The `curate_wiki` daemon uses the same SSH credentials to list remote pages (`find . -name '*.md'`) for taxonomy reconciliation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant context chunks from a vector store before LLM generation |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SHA** | Secure Hash Algorithm — Git commit identifier (hex string) used to track repo state |
| **venv** | Python Virtual Environment — an isolated directory with its own Python packages |
| **SSH** | Secure Shell — encrypted remote-login protocol used to write files and run commands |
| **systemd** | Linux init system that manages service lifecycle (start, stop, enable on boot) |
| **Ansible** | Declarative automation tool used to deploy and configure services across hosts |
| **FastAPI** | Lightweight Python web framework used to build the mapper's REST API |
| **Scout & Surgeon** | Raphael's code-editing pattern: "scout" with mapper summaries, then "surgery" with targeted edits |
| **Web Contract Map** | Structured summary of API routes/endpoints extracted from source code |
| **Config Key Map** | Structured summary of configuration keys and their usage across a codebase |
| **PROJECT.yaml** | Manifest file declaring a project's wiki pages, source files, and metadata for auto-curation |
| **WIKI_REPO** | The Git repository path on the wiki server where Markdown pages are stored |
| **HEAD** | Git pointer to the latest commit on the current branch |

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:10 AM EST.*
