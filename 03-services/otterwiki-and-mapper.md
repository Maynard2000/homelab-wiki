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

Both units are set to `enabled` (start on boot) and confirmed `running` in `profile_infra.yaml`.

### OtterWiki — Curation Pipeline

The `curate_wiki` tool orchestrates an automated documentation loop:

1. **Commit detection** — `_refresh_pending_commits` tracks HEAD SHAs for `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` containing a `PROJECT.yaml`. Changed files are queued (up to 50 pending).
2. **LLM selection** — `_pick_llm_url` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), picking the first responsive endpoint.
3. **RAG enrichment** — `query_rag` hits the RAG service (`raphael-rag`, port `8002`) for contextual hits before synthesis.
4. **Publishing** — `wiki_write` base64-encodes the Markdown body, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **State** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, and a commit fingerprint to avoid redundant cycles (max 2 per commit).

The tool supports actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, and `prune`.

### Raphael Mapper — Deployment Details

| Setting | Value |
|---------|-------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (`nologin`) |
| Ansible playbook | `deploy_mapper.yml` |

The mapper includes a Python parser (`parsers/py_parser.py`) using the stdlib `ast` module to extract imports, classes, functions, and call relationships. It also produces Web Contract Maps and Config Key Maps for non-Python artifacts.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |

Both are reachable on the LAN at `192.168.1.116`. OtterWiki is fronted by `http://wiki.home` via DNS.

### Systemd Units

- **`otterwiki.service`** — enabled, running. Serves the wiki on port `8080`.
- **`raphael-mapper.service`** — enabled, running. FastAPI app on port `8003`, running as the unprivileged `raphael` system user.

### Ansible Playbooks

- **Mapper:** `~/homelab-iac/deploy_mapper.yml` provisions `/opt/raphael-mapper`, creates the venv, installs dependencies, and enables the systemd unit.
- **OtterWiki:** Deployed via the standard `homelab-iac` playbook set; the service is declared in `profile_infra.yaml` with state `enabled`.

### Wiki Write Flow (SSH)

`wiki_write` constructs a remote command that:
1. `mkdir -p` the target directory inside `WIKI_REPO`
2. Decodes base64 content into the `.md` file
3. `git add` + `git commit` with message `Raphael: update <path>`

All operations run over SSH with a 15-second timeout using the configured `SSH_KEY_PATH` and `SSH_USER`.

### Curation Watch Roots

`SCAN_ROOTS` includes `~/` and `~/projects/`. Any subdirectory containing a `PROJECT.yaml` with `status: active` is auto-discovered and monitored for changes. Archived projects are skipped.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM responses in real data. |
| **LLM** | Large Language Model — the AI model (e.g., running on agx-orin or z170n) used to synthesize wiki content. |
| **FastAPI** | A modern Python web framework for building APIs; used by `raphael-mapper` to expose parsing endpoints. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit lifecycle (start, stop, enable on boot). |
| **Ansible** | An automation tool for provisioning and configuration management; playbooks in `homelab-iac` deploy services. |
| **Scout & Surgeon** | Raphael's two-phase code-editing strategy: Scout (mapper queries for structure) then Surgeon (targeted edits). |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads extracted by the mapper. |
| **Config Key Map** | A structured extraction of configuration keys and their values from config files. |
| **HEAD** | In Git, the pointer to the latest commit on the current branch; used to detect new changes. |
| **SHA** | Secure Hash Algorithm — here referring to a Git commit hash (unique identifier for a commit). |
| **base64** | A binary-to-text encoding scheme used to safely transfer file content over SSH without shell-escaping issues. |
| **PROJECT.yaml** | A manifest file in a repo that declares wiki page slugs, source files, and RAG queries for automated curation. |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:34 AM EST.*
