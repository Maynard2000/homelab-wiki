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

The `curate_wiki` tool is the brain behind OtterWiki's automated content lifecycle. It operates as a background daemon with the following workflow:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` (`~/`, `~/projects`) containing a `PROJECT.yaml`. It compares each repo's current `HEAD` SHA against the last-known SHA stored in `~/.cache/raphael_wiki_state.json`. New commits produce a list of changed files.
2. **Subject Synthesis** — `_wiki_planner` reads changed files (up to 4,500 chars each, redacted via `_exec.redact_text`), queries the RAG service for context, and selects an LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL`) by health-checking `/health` on each.
3. **Page Generation** — The LLM synthesizes a Markdown page. The tool then applies cross-links via `_wiki_glossary.linkify_markdown` and rebuilds the glossary.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.

Key state variables in `raphael_wiki_state.json`:

| Key | Purpose |
|-----|---------|
| `paused` | Halts curation when `true` |
| `pending_files` | Queue of files awaiting curation (max 50) |
| `last_curated` | Map of slug → timestamp |
| `repo_shas` | Last-seen HEAD per repo |
| `cycles_this_commit` | Caps at 2 cycles per commit |

The daemon respects user activity: `is_user_busy()` checks if any Raphael web tasks are in-flight or if the user was active within the last 20 seconds, deferring curation during interactive sessions.

### Raphael Mapper — Parsers & Deployment

`raphael-mapper` installs to `/opt/raphael-mapper` inside an isolated Python `venv`. It runs under the unprivileged `raphael` system user (shell: `nologin`). The service exposes a FastAPI app with these parser modules:

- **Python parser** (`parsers/py_parser.py`) — uses the stdlib `ast` module to extract imports, classes, functions, and call graphs.
- **Web Contract Map** — parses route definitions and API contracts.
- **Config Key Map** — extracts configuration keys and their usage sites.

The Ansible playbook `~/homelab-iac/deploy_mapper.yml` handles full deployment: directory creation, venv setup, systemd unit installation, and service enablement.

## Deployment & Wiring

### Systemd Units

Both services use dedicated systemd units on `orin-nano`:

| Unit | User | Start |
|------|------|-------|
| `otterwiki.service` | (OtterWiki default) | `enabled` |
| `raphael-mapper.service` | `raphael` (`nologin`) | `enabled` |

### Ansible Playbooks

- **Mapper:** `~/homelab-iac/deploy_mapper.yml` — provisions `/opt/raphael-mapper`, creates the `raphael` system user, installs the venv, and enables `raphael-mapper.service`.
- **OtterWiki:** Deployed via the broader `homelab-iac` playbook set. The wiki repo (`WIKI_REPO`) is initialized as a Git repository on `orin-nano`.

### Network & Access

- **OtterWiki** is reachable at `http://wiki.home:8080`. Raphael writes to it via SSH using `SSH_KEY_PATH` and `SSH_USER` credentials configured in `config.py`.
- **Raphael Mapper** listens on port `8003`. Raphael queries it internally during code-analysis tasks; it is not exposed to the general network.

### Wiki Write Flow (SSH)

The `wiki_write` tool executes a remote command chain over SSH:

```
mkdir -p $WIKI_REPO/$(dirname <page>)
echo <base64> | base64 -d > $WIKI_REPO/<page>
cd $WIKI_REPO
git config user.name 'Raphael'
git config user.email 'raphael@homelab.local'
git add <page>
git commit -m 'Raphael: update <page>'
```

This ensures every wiki edit is atomic, version-controlled, and attributable.

### Project Discovery via `PROJECT.yaml`

Any repository under `SCAN_ROOTS` that contains a `PROJECT.yaml` is automatically discovered by `curate_wiki`. The manifest supports:

- `project` / `title` — display name
- `domain` — default slug prefix (e.g., `04-projects`)
- `status` — set to `archived` to exclude from scanning
- `pages[]` — array of `{slug, title, files[], rag_query}` defining which wiki pages to generate and which source files to read

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's parsing endpoints. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An automation tool for configuring and deploying software across servers using YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:43 AM EST.*
