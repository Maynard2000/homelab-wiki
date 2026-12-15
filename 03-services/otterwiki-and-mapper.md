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

Both units are set to `enabled` (start on boot) and confirmed `running` in the `profile_infra.yaml` detected-services list.

### OtterWiki — Curation Pipeline

The `curate_wiki` tool orchestrates a multi-stage pipeline:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It records the current `HEAD` SHA per repo and diffs against the last-seen SHA to find changed files. A fingerprint hash detects new commit batches and resets the cycle counter.
2. **Subject Synthesis** — `_wiki_planner.py` groups changed files into wiki subjects (slugs), reads source files (up to 4,500 chars each, redacted), and queries the RAG service (`raphael-rag` on port `8002`) for contextual hits.
3. **LLM Generation** — The planner picks an available LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL`) by health-checking `/health`, then synthesizes Markdown content.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary.py` rebuilds a glossary page and linkifies terms across pages.

State is persisted to `~/.cache/raphael_wiki_state.json` (pending files, last-curated map, cursor position, pause flag). A work lock and user-busy check prevent curation from competing with active user sessions.

### Raphael Mapper — Parsers & Contract Checks

The mapper runs under an isolated Python `venv` at `/opt/raphael-mapper`, owned by the unprivileged `raphael` system user (`nologin` shell). Supported parsers include:

- **Python** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call graphs.
- **Web Contract Map** — discovers API routes and their signatures.
- **Config Key Map** — catalogs configuration keys across files.

The service is stateless: each request parses the target repo on the fly and returns structured JSON. No database or persistent cache is required.

## Deployment & Wiring

### Ansible & Systemd

| Item | Detail |
|------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` |
| Mapper system user | `raphael` (nologin) |
| Wiki unit | `otterwiki.service` |
| Mapper unit | `raphael-mapper.service` |

Both services are declared in `profile_infra.yaml` with `state: enabled`, ensuring they start on boot. The Ansible playbooks in `homelab-iac` handle initial provisioning, dependency installation, and systemd unit registration.

### Port Map (orin-nano)

| Service | Port | Role |
|---------|------|------|
| OtterWiki | `8080` | Wiki UI & Git backend |
| Raphael Mapper | `8003` | AST / contract API |
| Raphael RAG | `8002` | Vector search (used by curation) |
| Raphael Router | `8085` | Request routing |

### SSH Publishing Path

`wiki_write` connects via SSH using `SSH_KEY_PATH` and `SSH_USER` from `config.py`, targeting `WIKI_HOST`. The remote command creates directories, decodes the base64 payload, stages the file, and commits—only if `git diff --cached` shows changes. A 15-second timeout guards against hung connections.

### Curation Triggers

The `curate_wiki` tool supports actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, and `prune`. It runs as a daemon (`_DAEMON_STARTED` flag) with a threading lock to serialize work. The `is_user_busy()` check inspects active web tasks and a 20-second idle window before allowing curation cycles to proceed.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store and feeds them to an LLM to ground its answers. |
| **LLM** | Large Language Model — the AI model (e.g., running on `orin-nano` or `z170n`) that synthesizes wiki content from source material. |
| **FastAPI** | A modern Python web framework used to build `raphael-mapper`'s REST API. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool used to provision and configure servers via YAML playbooks stored in `homelab-iac`. |
| **SHA** | Secure Hash Algorithm — here, a Git commit identifier (hex string) used to detect which files changed between revisions. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" queries the mapper for a compact structural summary; "Surgeon" applies targeted edits based on that summary. |
| **Web Contract Map** | A structured inventory of API endpoints (routes, methods, parameters) extracted from source code. |
| **Config Key Map** | A catalog of configuration keys and their locations across a project's files. |
| **WIKI_REPO**

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:23 PM EST.*
