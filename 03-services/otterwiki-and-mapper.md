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
- **SSH Access:** Pages are written via `wiki_write`, which SSHes into `orin-nano`, base64-encodes the Markdown content, writes it to the correct path under `WIKI_REPO`, stages it with `git add`, and commits with the message `Raphael: update <page>`. The SSH key is configured via `SSH_KEY_PATH` and the user via `SSH_USER` in `config.py`.
- **Linting:** Before publishing, `wiki_write` runs `lint_wiki_path` (validates the page slug, disallows spaces) and `lint_markdown` (enforces a minimum of 10 characters).

### Raphael Mapper Components

- **Install Directory:** `/opt/raphael-mapper` with an isolated Python `venv`
- **System User:** `raphael` — an unprivileged system account with `nologin` shell
- **Python Parser:** `parsers/py_parser.py` uses the stdlib `ast` module to extract imports, classes, functions, and call graphs from `.py` files
- **Web Contract Map & Config Key Map:** Additional parsers extract web API contracts and configuration key references from source repositories
- **API:** FastAPI application listening on port `8003`, serving structured AST/contract data on demand

### Curation Pipeline (`curate_wiki`)

The `curate_wiki` tool orchestrates automatic wiki maintenance:

1. **Discovery:** Scans `homelab-iac` and `lab-runner` repos (plus any project with a `PROJECT.yaml` under `SCAN_ROOTS`) for changed files since the last recorded SHA
2. **RAG Enrichment:** Queries the RAG service (`raphael-rag` on port `8002`) for relevant context hits per subject
3. **LLM Synthesis:** Picks a healthy LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL`) and generates page content
4. **Publishing:** Calls `wiki_write` to commit the synthesized page to the OtterWiki Git repo
5. **State Tracking:** Persists curation state (pending files, last curated timestamps, repo SHAs) to `~/.cache/raphael_wiki_state.json`

The curation daemon respects a user-busy check — it pauses LLM work when active web tasks are running or the user has been active within the last 20 seconds.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_mapper.yml` | `orin-nano` | Installs `raphael-mapper` to `/opt/raphael-mapper` |
| `profile_infra.yaml` | `orin-nano` | Declares both services with port, unit, and state |

Both services are declared in `profile_infra.yaml` with `state: enabled`, ensuring they start on boot.

### Systemd Units

- **`otterwiki.service`:** Manages the OtterWiki web server on port `8080`
- **`raphael-mapper.service`:** Manages the FastAPI mapper on port `8003`

Both units are set to `enabled` state, meaning they activate automatically at boot and restart on failure.

### Network & Ports

```
User Browser ──► wiki.home:8080 ──► otterwiki.service
Raphael Agent ──► orin-nano:8003 ──► raphael-mapper.service
Raphael Agent ──► SSH ──► orin-nano:22 ──► WIKI_REPO (git)
```

The `wiki_write` tool connects via SSH using the configured key (`SSH_KEY_PATH`) and user (`SSH_USER`) to `WIKI_HOST`. All writes are atomic: the file is base64-decoded on the remote side, staged, and committed in a single shell command with a 15-second timeout.

### Related Services on `orin-nano`

| Service | Port | Role |
|---------|------|------|
| `raphael-rag` | `8002` | RAG search for curation context |
| `raphael-router` | `8085` | Request routing |
| `raphael-stt` | `8001` | Speech-to-text |
| `raphael-tts` | `8880` | Text-to-speech |
| `qdrant` | `6333` | Vector database |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure, used to analyze code without reading raw text |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before asking an LLM to generate an answer |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **venv** | Python Virtual Environment — an isolated directory with its own Python packages, preventing dependency conflicts |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart |
| **Ansible** | An automation tool for configuring servers via YAML playbooks |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit, used to track which changes have been processed |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" inspects code via AST maps, "Surgeon" makes targeted edits |
| **Web Contract Map** | A structured summary of API endpoints and their signatures extracted from source code |
| **Config Key Map** | A structured summary of configuration keys and their usage extracted from source code |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores all Markdown pages |
| **`nologin`** | A shell that denies interactive login, used for service

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:14 AM EST.*
