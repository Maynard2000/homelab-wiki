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

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with these key behaviors:

- **Commit tracking:** Maintains a fingerprint of HEAD SHAs across all watched repos (`homelab-iac`, `lab-runner`, plus any `PROJECT.yaml`-bearing project under `SCAN_ROOTS`). When a new fingerprint is detected, it resets the cycle counter and queues changed files.
- **Pending queue:** Up to 50 files are queued in `pending_files`, persisted to `~/.cache/raphael_wiki_state.json`.
- **User-awareness:** The `is_user_busy()` guard checks whether Raphael has active web tasks or was recently interacted with (within 20 seconds). Curation pauses during user activity to avoid resource contention.
- **Cycle limit:** `MAX_CYCLES_PER_COMMIT = 2` prevents runaway regeneration loops.
- **LLM selection:** `_pick_llm_url()` probes `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) via `/health` endpoints, picking whichever is responsive.
- **RAG enrichment:** `query_rag()` hits the RAG service (`raphael-rag` on port `8002`) for contextual retrieval before synthesis.

### `wiki_write` — Publishing Mechanism

The `wiki_write` tool handles page creation and updates:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints Markdown content (minimum 10 characters).
3. Base64-encodes the content and SSHes into `orin-nano`.
4. Creates directories, writes the file, stages it, and commits with author `Raphael <raphael@homelab.local>`.
5. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### `raphael-mapper` — Deployment Details

| Setting | Value |
|---------|-------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (nologin) |
| Ansible playbook | `deploy_mapper.yml` |

The mapper supports Python parsing via `parsers/py_parser.py` using the stdlib `ast` module, extracting imports, classes, functions, and call relationships.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |
| Raphael RAG | `8002` | HTTP |

All services bind on `orin-nano` (`192.168.1.116`). OtterWiki is reachable at `http://wiki.home` via DNS/reverse-proxy. The mapper is consumed internally by Raphael's tool chain—no external access needed.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — state: `enabled`, confirmed `running`
- **`raphael-mapper.service`** — state: `enabled`, confirmed `running`

The mapper runs under the unprivileged `raphael` system account with `nologin` shell, ensuring minimal attack surface.

### Ansible Playbooks

Deployment is managed from `homelab-iac`:

- **`deploy_mapper.yml`** — installs `raphael-mapper` to `/opt/raphael-mapper`, sets up the venv, configures the systemd unit, and enables the service.
- OtterWiki deployment follows a similar pattern within the same IaC repository.

### Curation Flow (End-to-End)

1. Developer pushes to `homelab-iac` or `lab-runner`.
2. `curate_wiki` daemon detects new HEAD via `git_changed_files()`.
3. Changed files are queued; `_wiki_planner` synthesizes page content using LLM + RAG context.
4. `wiki_write` publishes via SSH to `orin-nano`, commits to `WIKI_REPO`.
5. OtterWiki serves the updated page at `http://wiki.home/<slug>`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **RAG** | Retrieval-Augmented Generation — combining document retrieval with LLM generation for grounded answers |
| **LLM** | Large Language Model — AI model used for text synthesis and code understanding |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative configuration files |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **venv** | Python virtual environment — isolated Python package installation directory |
| **HEAD** | Git pointer to the latest commit on the current branch |
| **SHA** | Secure Hash Algorithm — unique identifier for a Git commit (hex string) |
| **systemd** | Linux init system that manages services, their startup, and lifecycle |
| **FastAPI** | Modern Python web framework for building APIs with async support |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (analyze via mapper) then Surgeon (make targeted edits) |
| **slug** | URL-friendly page identifier, e.g., `services/voice-stt-tts` maps to a `.md` file |
| **daemon** | Background process that runs continuously without user interaction |

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:11 AM EST.*
