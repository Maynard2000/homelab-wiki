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

The `curate_wiki` tool is the brain behind wiki content. It operates as a background daemon with these key behaviors:

- **Commit tracking:** Maintains a fingerprint of HEAD SHAs across all watched repos (`homelab-iac`, `lab-runner`, plus any `PROJECT.yaml`-bearing project under `SCAN_ROOTS`). When a new fingerprint is detected, it resets the cycle counter.
- **Pending file queue:** Up to 50 changed files are queued in `~/.cache/raphael_wiki_state.json`. Each commit triggers at most 2 curation cycles (`MAX_CYCLES_PER_COMMIT`).
- **User-awareness:** The `is_user_busy()` check pauses curation if the web UI has active tasks or the user was active within the last 20 seconds, preventing resource contention.
- **LLM selection:** `_pick_llm_url()` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) with a 0.6s timeout, falling back to agx-orin.
- **RAG enrichment:** `query_rag()` hits the RAG service (`raphael-rag` on port `8002`) for contextual retrieval before synthesis.

### `wiki_write` Tool

Publishes pages via SSH to `orin-nano`. The workflow:

1. Validates the page path (`lint_wiki_path`) and content (`lint_markdown`, minimum 10 chars).
2. Base64-encodes the Markdown body.
3. Executes a remote command that creates directories, decodes the file, stages it in Git, and commits with the message `Raphael: update <page>`.
4. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

Git identity is set to `Raphael <raphael@homelab.local>` for all automated commits.

### `raphael-mapper` — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports Python AST extraction (classes, functions, imports, call graphs) and is designed to be stateless—each request parses the target repo fresh and returns structured JSON.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |
| Raphael RAG | `8002` | HTTP |

All services bind on `orin-nano` (`192.168.1.116`). OtterWiki is reachable at `http://wiki.home` via DNS/reverse-proxy.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — enabled, running. Serves the wiki on port 8080.
- **`raphael-mapper.service`** — enabled, running. FastAPI app on port 8003, running as the `raphael` system user.

### Ansible Playbooks

Deployment is managed from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, and installs the systemd unit.
- OtterWiki is similarly managed via Ansible (unit and repo provisioning).

### SSH & Remote Writes

The `wiki_write` and `curate_wiki` tools connect to `orin-nano` using:
- `SSH_KEY_PATH` for authentication
- `SSH_USER` for the remote account
- `WIKI_HOST` as the target hostname
- `BatchMode=yes` and `ConnectTimeout=5` for non-interactive, fail-fast connections

The `WIKI_REPO` path on the remote host is the Git working tree that OtterWiki serves.

### Data Flow Summary

```
Git commit → curate_wiki detects change
  → reads source files (read_safe, max 4500 chars)
  → queries RAG for context
  → synthesizes Markdown via LLM
  → wiki_write publishes via SSH + Git commit
  → OtterWiki serves updated page at http://wiki.home
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code used for static analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store before asking an LLM to generate an answer, improving accuracy. |
| **LLM** | Large Language Model — the AI model (e.g., running on agx-orin or z170n) used to synthesize wiki content. |
| **FastAPI** | A modern Python web framework for building APIs, used here for `raphael-mapper`. |
| **systemd** | The init system and service manager on Linux; manages startup, restart, and logging of daemons. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution; used by `wiki_write` to push pages. |
| **Git** | Distributed version control system; provides full history for both wiki pages and source repos. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" uses the mapper for lightweight structural analysis, "Surgeon

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:21 AM EST.*
