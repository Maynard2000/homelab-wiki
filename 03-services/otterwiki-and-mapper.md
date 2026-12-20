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

The `curate_wiki` tool is the brain behind OtterWiki's automated content lifecycle. It operates in several stages:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` (`~/` and `~/projects/`) containing a `PROJECT.yaml`. It records each repo's `HEAD` SHA and diffs against the last known SHA to find changed files. A fingerprint hash detects when a new commit batch arrives, resetting the cycle counter.

2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests. Each manifest declares a `slug`, `title`, `rag_query`, and list of source `files`. Archived projects (`status: archived`) are skipped. Slugs are auto-namespaced under the project's `domain` (default `04-projects`).

3. **LLM Synthesis** — `_wiki_planner.py` picks an available LLM endpoint by health-checking `ORIN_LLM_URL` (agx-orin) then `Z170N_LLM_URL` (z170n). It reads source files (up to 4,500 chars each, redacted via `_exec.redact_text`), queries the RAG service for context, and synthesizes a wiki page.

4. **Publishing** — `wiki_write` base64-encodes the Markdown body, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits it as `Raphael: update <page>`. The tool enforces linting (`lint_markdown`, `lint_wiki_path`) before publishing.

5. **State Management** — Curation state persists in `~/.cache/raphael_wiki_state.json`, tracking `pending_files` (capped at 50), `last_curated` timestamps, `repo_shas`, and a `cycles_this_commit` counter (max 2 per commit). A `_WORK_LOCK` prevents concurrent runs, and `is_user_busy()` pauses curation when the user has active web tasks.

### Raphael Mapper — Parsers & Deployment

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin` shell). It currently supports:

- **Python parser** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call relationships from `.py` files.
- **Web Contract Map** — parses route definitions and API contracts.
- **Config Key Map** — extracts configuration key/value pairs from config files.

The service is stateless: each request sends a repo path or file list, and the mapper returns structured JSON summaries. No database or persistent storage is required.

## Deployment & Wiring

### Ansible & Systemd

| Item | Detail |
|------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` |
| Mapper systemd user | `raphael` (system, `nologin`) |
| Wiki systemd unit | `otterwiki.service` |
| Mapper systemd unit | `raphael-mapper.service` |

Both services are declared in `profile_infra.yaml` with `state: enabled`, ensuring they start on boot. The Ansible playbooks in `homelab-iac` handle initial provisioning, dependency installation, and systemd unit registration.

### Port Map (orin-nano)

| Service | Port |
|---------|------|
| OtterWiki | `8080` |
| Raphael Mapper | `8003` |
| Raphael RAG | `8002` |
| Raphael Router | `8085` |

### SSH & Wiki Write Path

`wiki_write` connects to `orin-nano` via SSH using `SSH_KEY_PATH` and `SSH_USER` from `config.py`. The remote command sequence is:

```
mkdir -p $WIKI_REPO/$(dirname <page>)
echo <base64> | base64 -d > $WIKI_REPO/<page>
cd $WIKI_REPO
git add <page> && git commit -m "Raphael: update <page>"
```

This ensures every wiki edit is atomically written and version-controlled in a single SSH session with a 15-second timeout.

### LLM Failover

The curation pipeline health-checks LLM endpoints before synthesis. It tries `ORIN_LLM_URL` first, then `Z170N_LLM_URL`, falling back to `ORIN_LLM_URL` if neither responds. This keeps wiki curation running even during partial infrastructure outages.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store and feeds them as context to an LLM, improving answer accuracy. |
| **SHA** | Secure Hash Algorithm — here, a Git commit hash (e.g., `a1b2c3d`) uniquely identifying a repository state. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool that provisions and configures servers using declarative YAML playbooks. |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` for its HTTP endpoints. |
| **Scout & Surgeon** | Raphael's two-phase code-editing strategy: *Scout

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:05 AM EST.*
