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

The `curate_wiki` tool orchestrates a multi-step pipeline:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It records the HEAD SHA per repo and diffs against the last known SHA to find changed files.
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` (`~/` and `~/projects/`), reads each `PROJECT.yaml`, and extracts page slugs, titles, RAG queries, and source file lists. Archived projects are skipped.
3. **LLM Synthesis** — `_wiki_planner` picks a healthy LLM endpoint (preferring `ORIN_LLM_URL` on `agx-orin`, falling back to `Z170N_LLM_URL` on `z170n`), queries the RAG service at `RAG_URL/search` for context, and generates Markdown.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds a glossary page and linkifies terms across all pages.

State is persisted to `~/.cache/raphael_wiki_state.json`, tracking pending files, last-curated timestamps, and a commit fingerprint. A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from competing with active user tasks.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper is stateless—each request parses the target repo on the fly and returns structured JSON. No database or persistent cache is required.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_mapper.yml` | `orin-nano` | Installs `raphael-mapper` to `/opt/raphael-mapper`, creates venv, configures systemd unit |
| (OtterWiki playbook) | `orin-nano` | Provisions OtterWiki, sets up `otterwiki.service` |

Both playbooks live in `~/homelab-iac/`.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app on port `8003`, running as the `raphael` system user.

Both are `enabled` at boot and verified `running` via `profile_infra.yaml` detection.

### Network & Ports

OtterWiki is reachable at `http://wiki.home:8080` (typically fronted by a reverse proxy on port 80/443). The mapper is accessed internally at `http://orin-nano:8003` by Raphael's tool layer during code-analysis sessions. The `wiki_write` tool communicates over SSH (key-based auth via `SSH_KEY_PATH`) rather than HTTP, writing directly to the Git-backed `WIKI_REPO` directory.

### Key Environment Variables

| Variable | Role |
|----------|------|
| `WIKI_REPO` | Server-side path to the Git-backed wiki root |
| `SSH_KEY_PATH` | Private key for SSH access to `orin-nano` |
| `SSH_USER` | SSH user for wiki writes |
| `WIKI_HOST` | Hostname/IP of the wiki server |
| `ORIN_NANO_HOST` | `192.168.1.116` — target for mapper deploy |
| `MAPPER_PORT` | `8003` — FastAPI listen port |
| `RAG_URL` | RAG service endpoint for context retrieval |
| `ORIN_LLM_URL` | Primary LLM endpoint (`agx-orin`) |
| `Z170N_LLM_URL` | Fallback LLM endpoint (`z170n`) |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **AST** | Abstract Syntax Tree — a structured, tree-shaped representation of source code that captures imports, classes, functions, and their relationships without needing to read raw text. |
| **FastAPI** | A modern Python web framework for building APIs; used here to expose the mapper's parsing endpoints over HTTP. |
| **venv** | Python virtual environment — an isolated directory containing a specific Python interpreter and packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; handles starting, stopping, and enabling services at boot. |
| **Ansible** | An automation tool that uses YAML "playbooks" to configure and deploy software across servers. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a search index and fed to an LLM as context before generating a response. |
| **LLM** | Large Language Model — an AI model (e.g., GPT, Llama) capable of generating text; used here to synthesize wiki pages from source code and RAG context. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: "Scout" uses the mapper to cheaply survey a codebase, then "Surgeon"

---
*Curated by Raphael from Git + RAG on 2026-12-20 10:25 AM EST.*
