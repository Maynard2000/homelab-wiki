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

The `curate_wiki` tool is the brain behind OtterWiki's automated content lifecycle. It operates as a background daemon with the following key behaviors:

- **Commit scanning:** Tracks `homelab-iac` and `lab-runner` by HEAD SHA, plus any repo under `SCAN_ROOTS` (home directory and `~/projects`) that contains a `PROJECT.yaml`. Changed files are collected via `git_changed_files()` and queued in a state file at `~/.cache/raphael_wiki_state.json`.
- **LLM selection:** `_pick_llm_url()` probes `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) health endpoints, picking whichever is reachable.
- **RAG enrichment:** `query_rag()` hits the RAG service at `RAG_URL/search` to pull relevant context chunks before synthesis.
- **Publishing:** `wiki_write` base64-encodes the Markdown body, SSHes into `WIKI_HOST`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
- **User-awareness:** `is_user_busy()` checks active web tasks and a 20-second idle window to avoid clobbering work during interactive sessions.
- **Cycle cap:** `MAX_CYCLES_PER_COMMIT = 2` prevents runaway re-curation loops.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper supports Python AST extraction and is designed to be extended with additional parsers. It runs as a stateless service—no database, no persistent cache—making it safe to restart at any time.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both are reachable on `orin-nano`'s LAN address `192.168.1.116`. OtterWiki is fronted by the `wiki.home` hostname.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` so they start on boot. The mapper runs under the unprivileged `raphael` system account.

### Ansible Playbooks

- **Mapper:** Deployed via `~/homelab-iac/deploy_mapper.yml`, which provisions `/opt/raphael-mapper`, sets up the Python venv, and installs the systemd unit.
- **OtterWiki:** Managed through the standard `homelab-iac` playbook set; the wiki repo (`WIKI_REPO`) is initialized on the target host.

### Wiki Write Flow

1. `curate_wiki` identifies changed files and synthesizes a page.
2. `wiki_write` validates the path (`lint_wiki_path`) and content (`lint_markdown`, min 10 chars).
3. Content is base64-encoded, SSHed to `orin-nano`, written to `WIKI_REPO/<slug>.md`.
4. Git commit is created with message `Raphael: update <page>`.
5. Page is live at `http://wiki.home/<slug>`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's HTTP endpoints. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for configuring and deploying software across servers using YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before an LLM generates a response, improving accuracy. |
| **LLM** | Large Language Model — the AI model used by Raphael to synthesize wiki content from source code and context. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" gathers structured code intelligence (via the mapper), "Surgeon" applies targeted edits. |
| **HEAD** | In Git, the pointer to the latest commit on the current branch; used here to detect new changes. |
| **slug** | A URL-friendly identifier for a wiki page (e.g., `services/otterwiki` maps to a `.md` file path). |
| **base64** | A binary-to-text encoding scheme used to safely transfer file content over SSH without escaping issues. |
| **PROJECT.yaml** | A manifest file in a repo that declares which files and wiki pages belong to a project, enabling automated curation. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:46 AM EST.*
