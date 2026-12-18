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

The `curate_wiki` tool orchestrates automated wiki maintenance:

- **Commit scanning:** `_wiki_planner.py` tracks `homelab-iac` and `lab-runner` via `git_head()` and `git_changed_files()`, plus any repo under `SCAN_ROOTS` (`~/`, `~/projects`) that contains a `PROJECT.yaml`.
- **LLM selection:** `_pick_llm_url()` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), falling back to agx-orin.
- **RAG enrichment:** `query_rag()` hits the RAG service (`raphael-rag` on port `8002`) for contextual hits.
- **State tracking:** A JSON state file at `~/.cache/raphael_wiki_state.json` stores pending files, last-curated timestamps, repo SHAs, and a commit fingerprint.
- **Publishing:** `wiki_write.py` base64-encodes Markdown content, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits as `Raphael <raphael@homelab.local>`.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `homelab-iac/deploy_mapper.yml` |

The mapper supports Python AST parsing and is designed to extend to additional languages. It exposes its API on port `8003` and is entirely stateless—no database, no persistent storage.

## Deployment & Wiring

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — runs the OtterWiki application on port `8080`.
- **`raphael-mapper.service`** — runs the FastAPI app from `/opt/raphael-mapper` under the `raphael` system user on port `8003`.

Both are `enabled` at boot.

### Ansible Playbooks

Deployment is managed from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, and installs the systemd unit.
- OtterWiki is similarly managed through Ansible from the same IaC repository.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |

OtterWiki is reachable at `http://wiki.home`. The mapper is accessed internally by Raphael's tooling via `localhost:8003` or `192.168.1.116:8003`.

### Wiki Write Flow

1. `curate_wiki` detects changed files via git diff.
2. `_wiki_planner.py` synthesizes page content using an LLM + RAG context.
3. `wiki_write.py` validates the page path (`lint_wiki_path`) and Markdown content (`lint_markdown`, min 10 chars).
4. Content is base64-encoded, sent over SSH, decoded on `orin-nano`, and committed to `WIKI_REPO`.
5. The page is immediately live at `http://wiki.home/<slug>`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative config files (here, Ansible playbooks in `homelab-iac`). |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM prompts with relevant documents retrieved from a vector store (`raphael-rag` on port `8002`). |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content and analyze code. |
| **venv** | Python virtual environment — an isolated Python installation to avoid dependency conflicts. |
| **SSH** | Secure Shell — encrypted remote-access protocol used to write wiki pages to `orin-nano`. |
| **systemd** | Linux init system and service manager responsible for starting/stopping daemons at boot. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" queries the mapper for structured code summaries; "Surgeon" applies targeted edits. |
| **Web Contract Map** | A structured summary of API endpoints, methods, and schemas extracted by the mapper. |
| **Config Key Map** | A structured summary of configuration keys and their values extracted by the mapper. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages. |
| **`PROJECT.yaml`** | A manifest file in a project repo that declares wiki page slugs, source files, and RAG queries for automated curation. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:01 AM EST.*
