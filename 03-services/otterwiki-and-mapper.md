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

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background loop with these key behaviors:

- **Commit tracking:** Maintains a fingerprint of HEAD SHAs across all watched repos (`homelab-iac`, `lab-runner`, and any `PROJECT.yaml`-bearing project under `SCAN_ROOTS`). When a new fingerprint is detected, it resets the cycle counter.
- **Pending file queue:** Up to 50 changed files are queued in `~/.cache/raphael_wiki_state.json`. Each commit triggers at most 2 curation cycles (`MAX_CYCLES_PER_COMMIT = 2`).
- **User-aware scheduling:** The `is_user_busy()` check pauses curation if Raphael has active web tasks or the user was active within the last 20 seconds.
- **LLM selection:** `_pick_llm_url()` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), picking whichever responds first.
- **RAG enrichment:** `query_rag()` hits the RAG service (`raphael-rag` on port `8002`) for contextual retrieval before synthesis.
- **Remote page listing:** `_list_remote_pages()` SSHes into `WIKI_HOST` and enumerates all `.md` files up to 4 levels deep.

### OtterWiki — Write Tool (`wiki_write`)

The `wiki_write` tool publishes pages via SSH:

1. Validates the page path (`lint_wiki_path`, no spaces allowed).
2. Lints Markdown content (minimum 10 characters).
3. Base64-encodes the body, SSHes into the wiki host, writes the file, stages it, and commits with author `Raphael <raphael@homelab.local>`.
4. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports Python AST parsing and is designed to extend to additional languages. It exposes its API on port `8003` and is entirely stateless—no database, no persistent storage.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

All services bind on `orin-nano` (`192.168.1.116`). The wiki is accessible at `http://wiki.home` via DNS/reverse-proxy on port `8080`.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — state: `enabled`, confirmed `running`
- **`raphael-mapper.service`** — state: `enabled`, confirmed `running`

The mapper runs under the unprivileged `raphael` system account with `nologin` shell, installed in an isolated Python virtual environment at `/opt/raphael-mapper`.

### Ansible Playbooks

Deployment is managed from `homelab-iac`:

- **Mapper:** `deploy_mapper.yml` provisions the venv, copies source, configures the systemd unit, and starts the service.
- **OtterWiki:** Managed via the same `homelab-iac` repo; service state is tracked in `profile_infra.yaml`.

### Curation Wiring

The `curate_wiki` tool connects the dots:

1. **Watches** `homelab-iac` and `lab-runner` via `git log` diffing.
2. **Discovers** additional repos by scanning `SCAN_ROOTS` (`~/` and `~/projects`) for `PROJECT.yaml` manifests.
3. **Synthesizes** pages using LLM + RAG context.
4. **Publishes** via `wiki_write` over SSH to `orin-nano`.
5. **Updates** the home page with timestamps and cross-links.

State persists in `~/.cache/raphael_wiki_state.json`, tracking pending files, last curated timestamps, repo SHAs, and pause/resume status.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground answers |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted remote login protocol used for wiki writes |
| **venv** | Python virtual environment — an isolated directory with its own Python packages |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **systemd** | Linux init system that manages service lifecycle (start, stop, enable on boot) |
| **Ansible** | Infrastructure-as-code tool for automating server provisioning and configuration |
| **Scout & Surgeon** | Raphael's code-editing pattern: scout (mapper) gathers structure, surgeon (LLM) makes targeted edits |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **`PROJECT.yaml`** | A manifest file

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:44 AM EST.*
