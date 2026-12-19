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

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` (`~/`, `~/projects`) containing a `PROJECT.yaml`. It records each repo's `HEAD` SHA and diffs against the last known SHA to find changed files. A fingerprint hash resets the cycle counter on new commits.
2. **Project Discovery** — `_discover_project_repos` reads `PROJECT.yaml` manifests for active projects, extracting page slugs, titles, RAG queries, and source file lists. Archived projects are skipped.
3. **LLM Synthesis** — `_wiki_planner` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/health` on each. Source files are read via `read_safe` (capped at 4,500 chars, redacted), and RAG context is fetched from the `raphael-rag` service at `RAG_URL`.
4. **Publishing** — `wiki_write` base64-encodes the Markdown body, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds a glossary and linkifies markdown; `_wiki_architect` optimizes taxonomy via `load_manifest`.

State persists in `~/.cache/raphael_wiki_state.json` (pending files, last curated SHAs, cursor position). A work lock and user-busy check (`is_user_busy`) prevent curation from competing with active Raphael sessions.

### Raphael Mapper — Parsers & Endpoints

The mapper installs to `/opt/raphael-mapper` inside an isolated Python `venv`, running under the unprivileged `raphael` system user (`nologin` shell).

| Parser | Module | Extracts |
|--------|--------|----------|
| Python | `parsers/py_parser.py` (stdlib `ast`) | Imports, classes, functions, call graphs |
| Web Contract | Built-in | Route definitions, request/response shapes |
| Config Key Map | Built-in | Config keys and their usage sites |

The service exposes a FastAPI REST interface on port `8003`. Raphael's Scout phase queries the mapper for structured summaries; the Surgeon phase uses those summaries to make targeted, multi-file edits without loading full file contents into the LLM context window.

## Deployment & Wiring

### Ansible & Systemd

| Item | Detail |
|------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` (isolated `venv`) |
| Mapper systemd unit | `raphael-mapper.service` |
| Wiki systemd unit | `otterwiki.service` |
| System user (mapper) | `raphael` (unprivileged, `nologin`) |
| Target host var | `ORIN_NANO_HOST="192.168.1.116"` |
| Mapper port var | `MAPPER_PORT="8003"` |

Both services are declared in `profile_infra.yaml` with `state: enabled`, ensuring they survive reboots. The Ansible playbooks in `homelab-iac` handle initial provisioning, dependency installation, and systemd unit registration.

### SSH & Wiki Publishing

`wiki_write` connects to `orin-nano` via SSH using `SSH_KEY_PATH` and `SSH_USER` from `config.py`. The remote command creates parent directories, decodes the base64 payload into the target `.md` file, stages it, and commits only if the diff is non-empty (`git diff --cached --quiet`). The timeout is 15 seconds.

### Port Map (orin-nano)

| Service | Port | Role |
|---------|------|------|
| OtterWiki | `8080` | Markdown wiki UI |
| Raphael Mapper | `8003` | AST & contract API |
| Raphael RAG | `8002` | Retrieval-augmented search |
| Raphael Router | `8085` | Request routing |
| Raphael TTS | `8880` | Text-to-speech |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building REST APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for provisioning and configuration management; playbooks (`.yml`) describe desired server state. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM responses in real data. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout gathers structured context via the mapper; Surgeon applies targeted edits. |
| **Web Contract Map** | A structured summary of API routes, methods, and request/response shapes extracted from source code. |
| **Config Key Map** | A structured index of configuration keys and where they are referenced across a codebase. |
| **HEAD** | A Git pointer to the latest commit on the current branch; used to detect new changes. |
| **SHA** | Secure Hash Algorithm — a unique identifier (hex string

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:38 PM EST.*
