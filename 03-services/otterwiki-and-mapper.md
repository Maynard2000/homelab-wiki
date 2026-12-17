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

The `curate_wiki` tool is the automation engine behind the wiki. It operates in cycles:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares the current `HEAD` SHA against the last recorded SHA and collects changed file paths.
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests, skipping archived projects. Each manifest can declare `pages` with slugs, titles, RAG queries, and source file lists.
3. **LLM Synthesis** — `_wiki_planner` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/health` on each. It reads source files (up to 4,500 chars each, redacted), queries the RAG service for context, and synthesizes a wiki page.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **State Tracking** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and a commit fingerprint. A maximum of 2 curation cycles run per commit to prevent runaway loops.

The tool also supports actions like `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, and `prune`.

### Raphael Mapper — Parsers & Deployment

The mapper runs under an isolated Python `venv` at `/opt/raphael-mapper`, owned by the unprivileged `raphael` system user (`nologin` shell). It currently supports:

- **Python parser** (`parsers/py_parser.py`) — uses the stdlib `ast` module to extract imports, classes, functions, and call relationships.
- **Web Contract Map** — parses route definitions and HTTP contracts.
- **Config Key Map** — extracts configuration key references across files.

The service is deployed via the Ansible playbook `~/homelab-iac/deploy_mapper.yml`.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |

Both are reachable on the `192.168.1.0/24` LAN. OtterWiki is fronted by `http://wiki.home` via DNS.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` so they start automatically on boot. The mapper runs as the `raphael` user; OtterWiki runs under its own service account.

### Ansible Playbooks

- **Mapper:** `~/homelab-iac/deploy_mapper.yml` — provisions `/opt/raphael-mapper`, creates the venv, installs dependencies, and configures the systemd unit.
- **OtterWiki:** deployed via the standard `homelab-iac` playbook set.

### SSH & Wiki Write Path

`wiki_write` connects to `orin-nano` using the SSH key at `SSH_KEY_PATH` as `SSH_USER`. It creates parent directories as needed (`mkdir -p`), decodes the base64 payload, and runs `git add` + `git commit` inside `WIKI_REPO`. The commit message follows the pattern `Raphael: update <page>`. A 15-second timeout guards each SSH operation.

### Curation State & Throttling

The `curate_wiki` daemon respects user activity: `is_user_busy()` checks whether any active web tasks exist or whether the user has been active within the last 20 seconds, pausing background curation to avoid resource contention. The pending file queue is capped at 50 entries.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's HTTP endpoints. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit lifecycle (start, stop, enable on boot). |
| **Ansible** | An automation tool for configuring and deploying software across servers using YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store to give an LLM better context. |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content from source code and RAG context. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" gathers structured code intelligence (via the mapper), "Surgeon" applies targeted edits. |
| **Web Contract Map** | A structured summary of HTTP routes, methods, and expected request/response shapes in a codebase. |
| **Config Key Map** | An index of configuration keys referenced across source files, useful for auditing settings. |
| **SHA** | Secure Hash Algorithm — here, a Git commit hash (e.g., `a1b2c3d`) uniquely identifying a repository state. |
| **HEAD** | A Git pointer to the latest commit on the current branch. |
| **base64** | A binary-to-text encoding scheme used to safely transfer file content over SSH without escaping issues. |
| **PROJECT.yaml** | A manifest file

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:41 PM EST.*
