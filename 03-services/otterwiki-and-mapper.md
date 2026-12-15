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

Both units are set to `enabled` (start on boot) and confirmed `running` in the infrastructure profile (`profile_infra.yaml`).

### OtterWiki — Curation Pipeline

The `curate_wiki` tool orchestrates an automated documentation loop:

1. **Commit detection** — `_refresh_pending_commits` tracks HEAD SHAs for `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` containing a `PROJECT.yaml`. Changed files are queued (up to 50 pending).
2. **LLM synthesis** — `_wiki_planner` picks a healthy LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL` via health-check), reads source files (redacted, max 4500 chars), queries the RAG service (`raphael-rag` on port `8002`) for context, and generates Markdown.
3. **Publishing** — `wiki_write` base64-encodes the page, SSHes into `orin-nano`, writes it into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
4. **State management** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks paused/resumed status, pending files, last-curated timestamps, and commit fingerprints. A lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from competing with active user sessions.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper exposes a FastAPI interface. It supports Python AST parsing (extracting classes, functions, imports, and call graphs) and is designed to be extended with additional parsers for other languages and contract types (Web Contract Maps, Config Key Maps).

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is reachable at `http://wiki.home` (DNS-resolved). The mapper is accessed internally by Raphael's tool layer—no public-facing route is needed.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app from `/opt/raphael-mapper` under the `raphael` system user on port `8003`.

Both are declared in `profile_infra.yaml` with `state: enabled`, ensuring they start on boot.

### Ansible Playbooks

- **Mapper deployment:** `~/homelab-iac/deploy_mapper.yml` provisions `/opt/raphael-mapper`, creates the isolated venv, sets up the `raphael` system user, and installs the systemd unit.
- **Wiki infrastructure:** OtterWiki is managed through the standard `homelab-iac` playbook suite. The `WIKI_REPO` path is referenced by `wiki_write.py` and `wiki_manage.py` for all Git operations.

### SSH & Wiki Write Flow

`wiki_write` connects via SSH using `SSH_KEY_PATH`, `SSH_USER`, and `WIKI_HOST` from config. The remote command sequence is:

1. `mkdir -p` for the page's directory
2. Base64-decode and write the Markdown file
3. `git add` + `git commit` (skipped if no diff)

This ensures every wiki edit is version-controlled and auditable.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **AST** | Abstract Syntax Tree — a structured, tree-shaped representation of source code that tools can query without reading raw text. |
| **FastAPI** | A modern Python web framework for building APIs; used here to serve the mapper's endpoints. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system on Linux that starts, stops, and monitors services; units are config files describing how to run a program. |
| **Ansible** | An automation tool that provisions and configures servers using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents (retrieved from a vector store) before answering, improving accuracy. |
| **Scout & Surgeon** | Raphael's code-editing pattern: "Scout" queries the mapper for a compact structural summary, then "Surgeon" makes targeted edits without loading entire files. |
| **WIKI_REPO** | The Git repository on `orin-nano` that stores all OtterWiki Markdown pages; every write is committed. |
| **PROJECT.yaml** | A manifest file in a repo that declares wiki page slugs, source files, and metadata for automated curation. |
| **commit fingerprint** | A SHA-1 hash of all tracked repo HEADs; when it changes, `curate_wiki` knows new commits exist and resets its cycle counter. |
| **Web Contract Map** | A structured summary of HTTP API endpoints (routes, methods, params) extracted from source code. |
| **Config Key Map** | A structured summary of configuration keys and their values/defaults extracted from source code. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:47 AM EST.*
