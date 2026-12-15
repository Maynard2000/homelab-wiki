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

The `curate_wiki` tool is the brain behind automated wiki maintenance. It operates as a background daemon with the following workflow:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any project directory containing a `PROJECT.yaml` under `SCAN_ROOTS` (`~/` and `~/projects`). It records each repo's `HEAD` SHA and diffs against the last known SHA to find changed files.
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests. Each manifest declares pages (slug, title, source files, RAG query). Archived projects are skipped.
3. **LLM Synthesis** — `_wiki_planner` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/health` on each. It reads source files (up to 4,500 chars, redacted), queries the RAG service for context, and synthesizes a wiki page.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **State Tracking** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and a commit fingerprint. A cap of `MAX_CYCLES_PER_COMMIT = 2` prevents runaway loops. The daemon respects user activity via `is_user_busy()`, pausing curation when active web tasks exist.

### Raphael Mapper — Parsers & Deployment

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin`). It supports:

- **Python parser** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call graphs.
- **Web Contract Map** — identifies API endpoints and contracts.
- **Config Key Map** — extracts configuration keys and their usage.

The service is stateless: each request parses the target repository on-the-fly and returns structured output. No database or persistent storage is required.

## Deployment & Wiring

### Ansible & Systemd

| Component | Detail |
|-----------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` |
| Mapper systemd unit | `raphael-mapper.service` |
| Wiki systemd unit | `otterwiki.service` |
| Mapper system user | `raphael` (nologin) |

Both services are declared in `profile_infra.yaml` with `state: enabled`, ensuring they start on boot. The Ansible playbooks in `homelab-iac` handle initial provisioning, dependency installation, and systemd unit registration.

### Port Map (orin-nano)

| Service | Port | Role |
|---------|------|------|
| OtterWiki | `8080` | Wiki UI & Git backend |
| Raphael Mapper | `8003` | AST / contract parsing |
| Raphael RAG | `8002` | Retrieval-augmented search |
| Raphael Router | `8085` | Request routing |

### Wiki Write Flow

The `wiki_write` tool accepts `{"page": "<path>.md", "content": "<markdown>"}`, validates the path and content (minimum 10 chars), base64-encodes the body, and executes a remote SSH command that:

1. Creates the directory structure (`mkdir -p`).
2. Decodes and writes the file.
3. Stages and commits with message `Raphael: update <page>`.
4. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### Curation Actions

The `curate_wiki` tool supports multiple actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, and `prune`. The glossary action rebuilds cross-links via `_wiki_glossary.linkify_markdown`, and `reorganize` invokes `_wiki_architect.optimize_taxonomy` to restructure page hierarchy.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a knowledge base and injects them into an LLM prompt to ground responses in real data. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic OpenAPI docs. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool that provisions and configures servers using YAML playbooks; `homelab-iac` stores all playbooks. |
| **SHA** | Secure Hash Algorithm — here, a Git commit hash (e.g., `a1b2c3d`) used to detect which files changed since the last scan. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" queries the mapper for a compact structural summary, then "Surgeon" makes targeted edits—avoiding full-file reads. |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected request/response shapes extracted

---
*Curated by Raphael from Git + RAG on 2026-12-15 03:03 PM EST.*
