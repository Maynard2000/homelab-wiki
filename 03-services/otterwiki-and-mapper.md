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

The `curate_wiki` tool orchestrates an automated documentation loop:

1. **Commit detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git_head` against stored SHAs and collects changed files into a pending queue (capped at 50).
2. **LLM selection** — `_pick_llm_url` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), picking the first responsive endpoint.
3. **RAG enrichment** — `query_rag` hits the RAG service (`raphael-rag`, port `8002`) for contextual hits before synthesis.
4. **Page synthesis** — Changed files are read (truncated at 4,500 chars), redacted, and passed to the LLM with a RAG context window.
5. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
6. **Glossary & cross-links** — `_wiki_glossary` rebuilds a glossary page; `_wiki_architect` optimizes taxonomy via `load_manifest`.

State persists in `~/.cache/raphael_wiki_state.json`. A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from competing with active user sessions.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |

The mapper exposes a FastAPI endpoint on port `8003`. It supports Python AST parsing (extracting classes, functions, imports, and call graphs) and is designed to be stateless—each request parses the target repository fresh.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both are reachable on the LAN at `192.168.1.116`. OtterWiki is also accessible via the `wiki.home` hostname (DNS/reverse-proxy configured elsewhere in `homelab-iac`).

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app from `/opt/raphael-mapper` under the `raphael` system user.

Both are declared `state: enabled` in `profile_infra.yaml`, ensuring they start on boot.

### Ansible Playbooks

Deployment is driven from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, and installs/enables `raphael-mapper.service`.
- OtterWiki deployment follows the same Ansible pattern from `homelab-iac`, targeting `orin-nano`.

### SSH & Wiki Write Path

`wiki_write` connects to `orin-nano` via SSH using `SSH_KEY_PATH` and `SSH_USER` (configured in `config.py`). The remote command creates directories, decodes base64 content, and runs `git add` + `git commit` inside `WIKI_REPO`. The `run_wiki_ssh` helper enforces a 15-second timeout.

### Curation Cycle Limits

`MAX_CYCLES_PER_COMMIT = 2` caps how many synthesis passes run per commit fingerprint, preventing runaway LLM usage. The commit fingerprint is a SHA-1 hash of all repo HEADs, so any new push resets the counter.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before prompting an LLM, improving answer accuracy |
| **LLM** | Large Language Model — the AI model (e.g., on agx-orin or z170n) used to synthesize wiki content |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **venv** | Python virtual environment — an isolated directory for Python packages, keeping dependencies separate |
| **systemd** | The init system on Linux that manages services (start, stop, enable on boot) |
| **Ansible** | An automation tool that provisions and configures servers using YAML playbooks |
| **SSH** | Secure Shell — encrypted remote terminal protocol used to write files to `orin-nano` |
| **Git** | Version control system — tracks every change to wiki pages and source code |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" inspects code via the mapper, "Surgeon" makes targeted edits |
| **Web Contract Map** | A structured summary of API endpoints, routes, and expected request/response shapes |
| **Config Key Map** | A structured summary of configuration keys and their values across a project |
| **SHA** | Secure Hash Algorithm — a fingerprint of a Git commit, used to detect new changes

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:37 PM EST.*
