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
- **SSH Access:** Pages are written via SSH using `run_wiki_ssh`. The `wiki_write` tool base64-encodes Markdown content, pipes it to the remote host, and commits changes with the message `Raphael: update <page>`.
- **Curation Pipeline:** The `curate_wiki` tool tracks Git HEAD SHAs across `homelab-iac` and `lab-runner` repos, discovers changed files, queries the RAG service for context, and synthesizes wiki pages via an LLM (preferring `agx-orin`, falling back to `z170n`). State is persisted in `~/.cache/raphael_wiki_state.json`.

### Raphael Mapper Components

- **Install Directory:** `/opt/raphael-mapper` with an isolated Python `venv`
- **System User:** `raphael` — an unprivileged system account with `nologin` shell
- **Python Parser:** `parsers/py_parser.py` using the stdlib `ast` module to extract imports, classes, functions, and call graphs
- **API Endpoint:** FastAPI app on port `8003`, stateless — no database or persistent storage required
- **Contract Outputs:** AST, Web Contract Map, and Config Key Map

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `~/homelab-iac/deploy_mapper.yml` | `orin-nano` | Installs venv, copies source, enables systemd unit |
| OtterWiki playbook | `orin-nano` | Provisions OtterWiki, configures Git backend |

Both services are declared in `profile_infra.yaml` with `state: enabled`, ensuring they start on boot.

### Systemd Units

- **`otterwiki.service`** — Manages the OtterWiki web server on port `8080`. State: `enabled` and `running`.
- **`raphael-mapper.service`** — Manages the FastAPI mapper on port `8003`. State: `enabled` and `running`.

### Port Map (orin-nano)

| Service | Port | State |
|---------|------|-------|
| OtterWiki | `8080` | Running |
| Raphael Mapper | `8003` | Running |
| Raphael Router | `8085` | Running |
| Raphael TTS | `8880` | Enabled |

### Wiki Write Flow

1. `curate_wiki` detects changed files via `git_changed_files()` across tracked repos
2. `_wiki_planner` queries RAG (`raphael-rag` on port `8002`) for context
3. An LLM synthesizes Markdown content
4. `wiki_write` base64-encodes the page, SSHes to `orin-nano`, writes to `WIKI_REPO`, and runs `git commit`
5. OtterWiki serves the updated page at `http://wiki.home/<slug>`

### Wiki Curation Actions

The `curate_wiki` tool supports these actions: `curate`, `status`, `step`, `reorganize`, `pause`, `resume`, `prune`. It respects a user-busy check (`is_user_busy()`) to avoid competing with active Raphael tasks, and caps pending files at 50.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis without executing the code |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store to ground LLM responses in factual context |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation like AST, RAG, or SSH |
| **SSH** | Secure Shell — a protocol for encrypted remote command execution and file transfer |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` for its HTTP endpoints |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart |
| **Ansible** | An automation tool for provisioning and configuring servers using YAML playbooks |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" inspects code via AST maps, "Surgeon" makes targeted edits |
| **Web Contract Map** | A structured representation of HTTP API endpoints, methods, and expected payloads extracted from source code |
| **Config Key Map** | A structured extraction of configuration keys and their values from config files in a repository |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **slug** | A URL-friendly identifier for a wiki page, e.g., `services/voice-stt-tts.md` |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:40 AM EST.*
