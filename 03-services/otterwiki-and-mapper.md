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

The `curate_wiki` tool is the brain behind OtterWiki. It operates as a background daemon with the following workflow:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` (`~/`, `~/projects`) containing a `PROJECT.yaml`. It records each repo's `HEAD` SHA and diffs against the last known SHA to find changed files.
2. **Project Discovery** — `_discover_project_repos` reads `PROJECT.yaml` manifests to find page slugs, associated source files, and RAG queries. Archived projects are skipped.
3. **LLM Synthesis** — `_wiki_planner` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/health` on each. It reads source files (up to 4,500 chars each, redacted), queries the RAG service for context, and synthesizes a wiki page.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **State Management** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and pause/resume status. A fingerprint of all HEAD SHAs resets the cycle counter on new commits.

Key constraints: max 2 curation cycles per commit, pending queue capped at 50 files, and the daemon yields when the user is active (checked via `web.TASKS` and a 20-second idle window).

### Raphael Mapper — Parsers & Deployment

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin`). It supports:

- **Python parser** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call graphs.
- **Web Contract Map** — maps API endpoints and contracts.
- **Config Key Map** — indexes configuration keys across files.

The service is stateless: each request parses the target repo on-the-fly and returns structured JSON. No database or persistent cache is required.

## Deployment & Wiring

### Ansible & Systemd

| Item | Detail |
|------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` |
| Mapper system user | `raphael` (nologin) |
| Wiki unit | `otterwiki.service` |
| Mapper unit | `raphael-mapper.service` |

Both services are `enabled` in systemd and start on boot. The Ansible playbooks in `homelab-iac` handle initial provisioning, dependency installation, and unit file deployment.

### Port Map (orin-nano)

| Service | Port | Role |
|---------|------|------|
| OtterWiki | `8080` | Wiki UI & Git backend |
| Raphael Mapper | `8003` | AST & contract parsing |
| Raphael RAG | `8002` | Retrieval-augmented search |
| Raphael Router | `8085` | Request routing |

### SSH Publishing Path

`wiki_write` connects via SSH using `SSH_KEY_PATH` and `SSH_USER` to `WIKI_HOST`. The remote command creates directories, decodes the base64 payload, stages the file, and commits it—all in a single SSH session with a 15-second timeout. The `curate_wiki` daemon also uses SSH to list remote pages (`find . -name '*.md'`) for cross-linking and taxonomy optimization.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground answers |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit |
| **venv** | Python virtual environment — an isolated directory for Python dependencies |
| **systemd** | Linux init system that manages service lifecycle (start, stop, enable) |
| **Ansible** | Declarative automation tool used to provision and configure servers |
| **HEAD** | Git pointer to the latest commit on the current branch |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (analyze via mapper) then Surgeon (make targeted edits) |
| **Web Contract Map** | A structured index of API endpoints, methods, and expected request/response shapes |
| **Config Key Map** | An index of configuration keys across files, enabling quick lookup of settings |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **`SCAN_ROOTS`** | Directories (`~/`, `~/projects`) that `curate_wiki` scans for `PROJECT.yaml` manifests |
| **`PROJECT.yaml`** | A manifest file declaring a project's wiki pages, source files, and RAG queries |

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:25 PM EST.*
