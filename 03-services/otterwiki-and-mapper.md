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

The `curate_wiki` tool is the brain behind OtterWiki's automated content lifecycle. It operates as a background daemon with these key behaviors:

- **Commit detection:** Tracks `git_head` SHAs for `homelab-iac`, `lab-runner`, and any project under `SCAN_ROOTS` (home directory and `~/projects`) that contains a `PROJECT.yaml`. A fingerprint of all HEADs is compared each cycle; a mismatch resets the cycle counter.
- **Pending file queue:** Changed files are merged into a `pending_files` list (capped at 50). State persists in `~/.cache/raphael_wiki_state.json`.
- **LLM selection:** `_pick_llm_url()` probes `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) via `/health` endpoints, choosing whichever responds first.
- **RAG enrichment:** `query_rag()` hits the RAG service (`raphael-rag` on port `8002`) to pull relevant context chunks before synthesis.
- **User-awareness:** `is_user_busy()` checks active web tasks and a 20-second idle window to avoid competing with interactive sessions.
- **Cycle limit:** `MAX_CYCLES_PER_COMMIT = 2` prevents runaway regeneration.

### wiki_write — Publishing Mechanism

The `wiki_write` tool publishes pages over SSH:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints Markdown content (minimum 10 characters) via `lint_markdown`.
3. Base64-encodes the content, then SSHes into `WIKI_HOST` as `SSH_USER` using `SSH_KEY_PATH`.
4. Creates directories, writes the file, stages it, and commits with the message `Raphael: update <page>`.
5. Returns the public URL: `http://wiki.home/<slug>`.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `deploy_mapper.yml` |

The mapper supports Python AST parsing (extracting classes, functions, imports, and call graphs) and is designed to be extended with additional parsers for web contracts and config key maps.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |

Both are reachable on `orin-nano`'s LAN address `192.168.1.116`. OtterWiki is fronted by `wiki.home` (DNS/reverse-proxy). The mapper is consumed internally by Raphael's tool chain—no external DNS entry is needed.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` so they start on boot. The mapper runs under the unprivileged `raphael` system account for security isolation.

### Ansible Playbooks

- **Mapper:** `~/homelab-iac/deploy_mapper.yml` handles installation to `/opt/raphael-mapper`, venv creation, systemd unit setup, and service enablement.
- **OtterWiki:** Deployed via the standard `homelab-iac` playbook infrastructure.

### Curation Wiring

The `curate_wiki` daemon connects to:

- **RAG service** (`raphael-rag`, port `8002`) for context retrieval.
- **LLM endpoints** on `orin-nano` or `z170n` for page synthesis.
- **OtterWiki** via SSH for remote page listing (`_list_remote_pages`) and writing (`wiki_write`).

The `_wiki_planner` module discovers project repos by scanning for `PROJECT.yaml` manifests, reading their `pages` definitions (slug, title, files, rag_query), and feeding them into the synthesis pipeline. Archived projects (`status: archived`) are excluded.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant context chunks before LLM generation |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted remote command execution protocol |
| **venv** | Python virtual environment — an isolated Python installation directory |
| **systemd** | Linux init system responsible for starting/managing services |
| **FastAPI** | A modern Python web framework used to build the mapper's REST API |
| **Scout & Surgeon** | Raphael's code-editing pipeline: Scout (mapper) inspects code cheaply, Surgeon makes targeted edits |
| **WIKI_REPO** | The Git repository path on the server where OtterWiki stores Markdown pages |
| **PROJECT.yaml** | A manifest file in a project repo declaring wiki pages, source files, and metadata for curation |
| **slug** | A URL-friendly page identifier (e.g., `services/voice-stt-tts.md`) |
| **fingerprint** | A SHA-1 hash of all tracked repo HEADs, used to detect when new commits arrive |

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:33 AM EST.*
