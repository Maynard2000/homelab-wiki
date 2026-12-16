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

- **Commit detection:** `_refresh_pending_commits` tracks HEAD SHAs for `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` containing a `PROJECT.yaml`. New commits queue changed files into a pending list (capped at 50).
- **LLM selection:** `_pick_llm_url` probes `ORIN_LLM_URL` (`agx-orin`) and `Z170N_LLM_URL` (`z170n`) health endpoints, choosing the first responsive instance.
- **RAG enrichment:** `query_rag` sends context queries to the RAG service (`raphael-rag`, port `8002`) to retrieve relevant knowledge hits before synthesis.
- **Publishing:** `wiki_write` base64-encodes Markdown content, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits as user `Raphael <raphael@homelab.local>`.
- **State persistence:** Curation state (pending files, last curated SHAs, cursor position) is cached at `~/.cache/raphael_wiki_state.json`.
- **User-aware scheduling:** `is_user_busy()` pauses curation when active web tasks are running or the user has been active within the last 20 seconds.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper supports Python parsing through the standard library `ast` module, extracting imports, classes, functions, and call graphs. It also produces Web Contract Maps and Config Key Maps for infrastructure-aware analysis.

## Deployment & Wiring

### Ansible Playbooks

- **Mapper:** Deployed via `~/homelab-iac/deploy_mapper.yml`, which provisions the `/opt/raphael-mapper` directory, creates the `raphael` system user, installs the Python venv, and enables `raphael-mapper.service`.
- **OtterWiki:** Managed through `homelab-iac` playbooks; the wiki repo is cloned to `WIKI_REPO` on `orin-nano` and served on port `8080`.

### Systemd Units

Both services run as systemd units on `orin-nano`:

```
otterwiki.service      → port 8080, enabled, running
raphael-mapper.service → port 8003, enabled, running
```

### Network & SSH Wiring

- `wiki_write` connects via SSH using `SSH_KEY_PATH`, `SSH_USER`, and `WIKI_HOST` (configured in `config.py`).
- `curate_wiki` lists remote pages by SSHing into `orin-nano` and running `find` against `WIKI_REPO`.
- The mapper is accessed locally on `orin-nano` at `localhost:8003` by Raphael's tool layer.

### Port Map (orin-nano)

| Service | Port | Role |
|---------|------|------|
| OtterWiki | `8080` | Wiki UI & Git backend |
| Raphael Mapper | `8003` | AST & contract parsing |
| Raphael RAG | `8002` | Knowledge retrieval |
| Raphael Router | `8085` | Request routing |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before generating a response, grounding LLM output in real data. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **SHA** | Secure Hash Algorithm — here, a Git commit identifier (hex string) used to detect new changes. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer. |
| **systemd** | Linux init system and service manager; handles starting, stopping, and enabling services at boot. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for the mapper's async, lightweight HTTP interface. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (mapper queries for structure) then Surgeon (targeted edits). |
| **Web Contract Map** | A structured summary of API endpoints, routes, and their signatures extracted from source code. |
| **Config Key Map** | A structured summary of configuration keys and their values/defaults extracted from source code. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages. |
| **`PROJECT.yaml`** | A manifest file in a project repo declaring pages, files, and metadata for automated wiki curation. |
| **`SCAN_ROOTS`** | Directory paths (`~/`, `~/projects`) that `curate_wiki` scans for `PROJECT.yaml` manifests. |
| **base64** | A binary-to-text encoding scheme used to safely transmit Markdown content over SSH without shell-escaping issues. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:05 PM EST.*
