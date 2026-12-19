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

The `curate_wiki` tool orchestrates a multi-stage pipeline:

1. **Commit Detection** — `_refresh_pending_commits()` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares the current `HEAD` SHA against the last-known SHA and collects changed file paths.
2. **Project Discovery** — `_discover_project_repos()` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests, skipping archived projects. Each manifest declares `pages` with slugs, titles, source files, and RAG queries.
3. **LLM Synthesis** — `_wiki_planner.py` picks an available LLM endpoint (trying `ORIN_LLM_URL` first, then `Z170N_LLM_URL`), reads source files (truncated to 4,500 chars), queries the RAG service for context, and generates Markdown.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds a glossary page and linkifies terms across pages. `_wiki_architect` optimizes taxonomy when pages grow unwieldy.

State is persisted in `~/.cache/raphael_wiki_state.json`, tracking pending files, last-curated timestamps, and a commit fingerprint. The daemon respects a user-busy check (`is_user_busy()`) to avoid competing with active Raphael sessions.

### Raphael Mapper — Parsers & Endpoints

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin` shell). It exposes a FastAPI app with these parser modules:

| Parser | Module | Extracts |
|--------|--------|----------|
| Python | `parsers/py_parser.py` | AST: imports, classes, functions, call graphs |
| Web Contracts | (contract map) | API routes, request/response shapes |
| Config Keys | (config map) | Key-value config structures |

The service is stateless—each request parses the target repository on the fly and returns a structured summary.

## Deployment & Wiring

### Ansible Playbooks

| Component | Playbook | Target |
|-----------|----------|--------|
| Raphael Mapper | `deploy_mapper.yml` | `orin-nano` |
| OtterWiki | (managed in `homelab-iac`) | `orin-nano` |

The mapper playbook installs the venv, copies source, and enables the systemd unit.

### Systemd Units

Both services use standard systemd units (`otterwiki.service`, `raphael-mapper.service`) set to `enabled` state. The mapper runs as the `raphael` user for security isolation.

### Network & Ports

- **OtterWiki**: `8080` — accessible at `http://wiki.home`
- **Raphael Mapper**: `8003` — internal API, consumed by Raphael's tool chain
- **SSH**: `wiki_write` and `curate_wiki` connect to `orin-nano` via SSH key (`SSH_KEY_PATH`) as `SSH_USER`

### Related Services on `orin-nano`

| Service | Port | Role |
|---------|------|------|
| `raphael-rag` | `8002` | RAG search (used by curation) |
| `raphael-router` | `8085` | Request routing |
| `raphael-tts` | `8880` | Text-to-speech |
| `qdrant` | `6333` | Vector database |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM output |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted remote-login protocol used to write files to `orin-nano` |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit |
| **HEAD** | The latest commit on the current branch in a Git repository |
| **FastAPI** | A modern Python web framework for building APIs |
| **systemd** | The init system and service manager on Linux; manages unit lifecycle |
| **Ansible** | An automation tool for configuring and deploying software across servers |
| **Scout & Surgeon** | Raphael's code-editing pattern: "Scout" (mapper) inspects code cheaply, "Surgeon" makes targeted edits |
| **Web Contract Map** | A structured summary of API endpoints, their methods, and request/response shapes |
| **Config Key Map** | A structured extraction of configuration key-value pairs from source files |
| **Glossary** | An auto-generated wiki page defining all acronyms and key terms across the documentation |
| **Slug** | A URL-friendly identifier for a wiki page (e.g., `services/voice-stt-tts.md`) |

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:41 AM EST.*
