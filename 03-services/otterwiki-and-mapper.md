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

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with the following workflow:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares each repo's current `HEAD` SHA against the last-known SHA stored in `~/.cache/raphael_wiki_state.json`. New commits produce a list of changed files.
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests. Each manifest declares pages (with slugs, titles, and source files), a RAG query, and a domain prefix (default `04-projects`). Archived projects are skipped.
3. **LLM Synthesis** — `_wiki_planner` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/health` on each. It reads source files (up to 4,500 chars each, redacted), queries the RAG service for context, and synthesizes a wiki page.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — After publishing, `linkify_markdown` and `rebuild_glossary` add internal cross-references and maintain a glossary page.

State is persisted in `~/.cache/raphael_wiki_state.json` and tracks: paused status, pending files, last-curated timestamps, repo SHAs, and a commit fingerprint. The daemon respects a user-busy check (`is_user_busy`) to avoid competing with active Raphael sessions.

### Raphael Mapper — Parsers & Endpoints

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin`). It exposes a FastAPI application with these parser modules:

- **Python** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call graphs.
- **Web Contract Map** — parses route definitions and API contracts.
- **Config Key Map** — extracts configuration keys and their usage.

The service is stateless: each request parses the target repository on the fly and returns structured JSON. No database or persistent cache is involved.

## Deployment & Wiring

### Ansible Playbooks

| Component | Playbook | Target |
|-----------|----------|--------|
| Raphael Mapper | `deploy_mapper.yml` | `orin-nano` |
| OtterWiki | Managed via `homelab-iac` | `orin-nano` |

The mapper playbook installs the application to `/opt/raphael-mapper`, creates the `raphael` system user, and configures the systemd unit.

### Systemd Units

Both services use standard systemd units:

- **`raphael-mapper.service`** — runs the FastAPI app on port `8003`, state `enabled`.
- **`otterwiki.service`** — runs OtterWiki on port `8080`, state `enabled`.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |

OtterWiki is reachable at `http://wiki.home` (DNS-resolved). The mapper is accessed internally by Raphael's tooling at `192.168.1.116:8003`.

### SSH & Wiki Write Path

The `wiki_write` tool connects via SSH using `SSH_KEY_PATH` and `SSH_USER` from config. It executes a remote command that:

1. Creates the target directory (`mkdir -p`).
2. Decodes base64 content and writes the `.md` file.
3. Stages and commits changes with a descriptive message (`Raphael: update <page>`).

The `curate_wiki` tool also uses SSH to list remote pages (`find . -name '*.md'`) for reconciliation against local state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's parsing endpoints. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store and feeds them to an LLM for grounded answers. |
| **LLM** | Large Language Model — the AI model (hosted on `agx-orin` or `z170n`) used to synthesize wiki content from source files. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" gathers structured context via the mapper, "Surgeon" applies targeted edits. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit lifecycle (start, stop, enable at boot). |
| **SHA** | Secure Hash Algorithm — here, a Git commit hash (e.g., `a1b2c3d`) used to detect new commits since last scan. |
| **base64** | A binary-to-text encoding scheme used to safely transfer file content over SSH without shell-escaping issues. |
| **PROJECT.yaml** | A manifest file declaring a project's wiki pages, source files, RAG queries, and domain for auto-curation. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:34 AM EST.*
