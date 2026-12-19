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

The `curate_wiki` tool is the brain behind OtterWiki's automated content lifecycle. It operates as a background daemon with these key behaviors:

- **Commit detection:** Scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It records each repo's `HEAD` SHA and diffs against the last known SHA to find changed files.
- **Pending queue:** New files are merged into a `pending_files` list (capped at 50). A commit fingerprint (SHA-1 of all HEADs) resets the cycle counter, allowing up to `MAX_CYCLES_PER_COMMIT` (2) synthesis passes per commit batch.
- **LLM selection:** `_pick_llm_url()` probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints, falling back to `agx-orin` if neither responds.
- **RAG enrichment:** `query_rag()` hits the RAG service (`raphael-rag` on port `8002`) for contextual retrieval before synthesis.
- **User-awareness:** `is_user_busy()` checks active web tasks and a 20-second idle window to avoid competing with interactive sessions.
- **State persistence:** All state is stored in `~/.cache/raphael_wiki_state.json`.

The `wiki_write` tool publishes pages by SSH-ing into `orin-nano`, base64-encoding the Markdown content, writing it to `WIKI_REPO`, and committing with author `Raphael <raphael@homelab.local>`. Pages are linted (`lint_markdown`, `lint_wiki_path`) before publication.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `deploy_mapper.yml` in `homelab-iac` |

The mapper supports Python AST parsing (extracting imports, classes, functions, and call graphs) and is designed to be extended with additional parsers for other languages and contract types.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is reachable at `http://wiki.home` (DNS-resolved). The mapper is accessed internally by Raphael's tooling—no public-facing route is needed.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app from `/opt/raphael-mapper` under the `raphael` system user on port `8003`.

Both are `enabled` for boot persistence.

### Ansible Playbooks

Deployment is automated from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, and installs the systemd unit.
- OtterWiki deployment follows the same Ansible-driven pattern from `homelab-iac`.

### Wiki Curation Flow

```
Git commit detected → curate_wiki daemon
  → diff changed files
  → query RAG for context
  → synthesize via LLM
  → wiki_write (SSH → base64 → git commit)
  → page live at http://wiki.home/<slug>
```

The `PROJECT.yaml` manifest in each project repo declares which files feed which wiki pages, enabling structured, project-aware documentation generation. Archived projects (`status: archived`) are excluded from scanning.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant context from a vector store before LLM synthesis |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content from code and context |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **SHA** | Secure Hash Algorithm — here, a Git commit hash used to detect new changes |
| **SSH** | Secure Shell — encrypted remote login protocol used to write wiki pages |
| **systemd** | Linux init system responsible for starting and managing services |
| **Ansible** | Automation tool for provisioning and configuring servers via YAML playbooks |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" gathers structured code summaries, "Surgeon" applies targeted edits |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **`PROJECT.yaml`** | A manifest file declaring a project's wiki pages, source files, and metadata |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **Daemon** | A background process that runs continuously without user interaction |

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:11 PM EST.*
