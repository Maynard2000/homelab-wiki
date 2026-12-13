# OtterWiki & AST Repo Mapper

## Purpose & Architecture

Two services power the homelab's knowledge and code-intelligence layers: **OtterWiki** serves as the human-readable documentation hub at `http://wiki.home`, while **`raphael-mapper`** is a stateless FastAPI microservice that parses source repositories into Abstract Syntax Trees (AST), Web Contract Maps, and Config Key Maps on the fly.

OtterWiki provides a version-controlled Markdown wiki that Raphael curates automatically. Pages are committed to a Git repository and served via OtterWiki's built-in web server. The `curate_wiki` tool discovers new subjects from Git diffs and RAG hits, synthesizes content using an LLM, and publishes pages via `wiki_write` over SSH.

`raphael-mapper` enables Raphael's **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files. It parses Python source via the stdlib `ast` module, producing structured representations of imports, classes, functions, and call graphs. This dramatically reduces context-window consumption during code analysis tasks.

Both services run on `orin-nano` and are managed via Ansible playbooks with systemd units for automatic restart and boot-time activation.

## Configuration & Components

### Service Inventory

| Service | Host (`IP`) | Port | Unit |
|---------|-------------|------|------|
| OtterWiki | `orin-nano` (`192.168.1.116`) | `8080` | `otterwiki.service` |
| Raphael Mapper | `orin-nano` (`192.168.1.116`) | `8003` | `raphael-mapper.service` |

### OtterWiki Components

- **Web Interface:** Serves Markdown pages at `http://wiki.home` on port `8080`
- **Git Backend:** Pages stored in a Git repository (`WIKI_REPO`), committed with author `Raphael <raphael@homelab.local>`
- **SSH Access:** Pages are written via `wiki_write`, which SSHes into `orin-nano`, base64-encodes the Markdown content, writes it to the correct path under `WIKI_REPO`, and commits with the message `Raphael: update <page>`. The SSH key is configured via `SSH_KEY_PATH` and user via `SSH_USER` in `config.py`.
- **Linting:** Before publishing, `lint_wiki_path` validates the page slug (no spaces allowed) and `lint_markdown` enforces a minimum of 10 characters.

### Raphael Mapper Components

- **Install Directory:** `/opt/raphael-mapper` with an isolated Python `venv`
- **System User:** `raphael` — an unprivileged system account with `nologin` shell
- **Python Parser:** `parsers/py_parser.py` uses the stdlib `ast` module to extract imports, classes, functions, and call graphs from `.py` files
- **Web Contract Map:** Parses web API contracts for cross-service dependency awareness
- **Config Key Map:** Extracts configuration key references across files

### Curation Pipeline (`curate_wiki`)

The `curate_wiki` tool orchestrates automated wiki maintenance:

1. **Discovery:** Scans `homelab-iac` and `lab-runner` repos (plus any project with a `PROJECT.yaml` under `SCAN_ROOTS`) for changed files since the last recorded SHA
2. **RAG Enrichment:** Queries the RAG service (`raphael-rag` on port `8002`) for relevant context hits per subject
3. **LLM Synthesis:** Picks an available LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL`) and generates page content
4. **Publishing:** Calls `wiki_write` to commit the synthesized page to the OtterWiki Git repo
5. **State Tracking:** Persists curation state (pending files, repo SHAs, last curated timestamps) to `~/.cache/raphael_wiki_state.json`

The curation daemon respects user activity — it pauses when the user has active tasks or was recently active (within 20 seconds).

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |

Both services are registered in `profile_infra.yaml` with `state: enabled`, ensuring they start on boot.

### Systemd Units

- **`otterwiki.service`:** Manages the OtterWiki web server process. Enabled and running on `orin-nano`.
- **`raphael-mapper.service`:** Manages the FastAPI microservice. Enabled and running on `orin-nano`.

### Ansible Playbooks

- **Mapper Deployment:** `~/homelab-iac/deploy_mapper.yml` provisions `/opt/raphael-mapper`, sets up the isolated `venv`, creates the `raphael` system user, and installs the systemd unit.
- **Infrastructure Profile:** `profile_infra.yaml` declares both services with their ports, unit names, and desired state (`enabled`).

### Wiki Write Flow

```
Raphael (lab-runner)
  → wiki_write.py
    → SSH to orin-nano
      → base64 decode → write .md file
        → git add + commit
          → OtterWiki serves updated page
```

The `wiki_write` tool uses `run_wiki_ssh` with a 15-second timeout. Content is base64-encoded to avoid shell escaping issues. The remote command creates parent directories as needed (`mkdir -p`), writes the file, configures git identity, and commits only if there are staged changes (`git diff --cached --quiet` guard).

### Wiki Read & Manage

- **`wiki_read`:** Reads existing pages from the remote Git repo for context during curation
- **`wiki_manage`:** Provides page listing and management operations
- **`_list_remote_pages`:** SSHes to `orin-nano` and runs `find` to enumerate all `.md` files up to 4 levels deep in `WIKI_REPO`

### Related Services on `orin-nano`

| Service | Port | Role |
|---------|------|------|
| `raphael-rag` | `8002` | RAG search for curation |
| `raphael-stt` | `8001` | Speech-to-text |
| `raphael-router` | `8085` | Request routing |
| `raphael-tts` | `8880` | Text-to-speech |
| `qdrant` | `6333` | Vector database |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure, used to analyze code without reading it line-by-line |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before generating an LLM response |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **venv** | Python Virtual Environment — an isolated directory with its own Python packages |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit (e.g., `a1b2c3d`) |
| **TLA** | Three-Letter Acronym — shorthand abbreviations like AST, RAG, SSH |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **systemd** | Linux init system that manages services (start, stop, restart, boot-time activation) |
| **Ansible** | Infrastructure-as-code tool for automating server configuration and deployments |
| **Scout & Surgeon** | Raphael's code-editing pipeline: Scout inspects code cheaply via AST maps, Surgeon makes targeted edits |
| **Web Contract Map** | A structured representation of API endpoints and their request/response shapes across services |
| **Config Key Map

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:01 PM EST.*
