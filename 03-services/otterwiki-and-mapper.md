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
- **SSH Access:** Pages are written over SSH using a dedicated key (`SSH_KEY_PATH`). The `wiki_write` tool base64-encodes Markdown content, pipes it to the remote host, and commits changes with a message like `Raphael: update <page>`.
- **Curation Engine:** The `curate_wiki` tool runs as a background daemon. It tracks Git HEAD SHAs for `homelab-iac` and `lab-runner` repos, diffs recent commits, queries the RAG service (`raphael-rag` on port `8002`) for context, and synthesizes wiki pages via an LLM (preferring `agx-orin`, falling back to `z170n`). State is persisted to `~/.cache/raphael_wiki_state.json`.

### Raphael Mapper Components

- **Install Directory:** `/opt/raphael-mapper` with an isolated Python `venv`
- **System User:** `raphael` — an unprivileged system account with `nologin` shell
- **Python Parser:** `parsers/py_parser.py` uses the stdlib `ast` module to extract imports, classes, functions, and call graphs from `.py` files
- **Web Contract Map:** Parses web API contracts (routes, methods, payloads)
- **Config Key Map:** Extracts configuration keys and their usage across files
- **API:** FastAPI app exposed on port `8003`, stateless — no database or persistent storage required

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_mapper.yml` | `orin-nano` | Installs venv, copies code, enables systemd unit |
| `profile_infra.yaml` | `orin-nano` | Declares service inventory (ports, units, state) |

Both services are declared in `profile_infra.yaml` with `state: enabled`, ensuring they start on boot. The Ansible inventory confirms both are detected as `running` at their respective ports.

### Systemd Units

- **`otterwiki.service`:** Manages the OtterWiki process on port `8080`. Configured with automatic restart on failure.
- **`raphael-mapper.service`:** Manages the FastAPI app on port `8003`. Runs as the `raphael` system user from `/opt/raphael-mapper`.

### Port Map (orin-nano)

| Service | Port | Role |
|---------|------|------|
| OtterWiki | `8080` | Wiki web UI |
| Raphael Mapper | `8003` | AST/contract API |
| Raphael RAG | `8002` | Vector search (feeds curation) |
| Raphael Router | `8085` | Request routing |

### Wiki Curation Pipeline

1. `curate_wiki` daemon wakes periodically, checks `is_user_busy()` to avoid conflicting with active tasks.
2. `_refresh_pending_commits()` diffs the last 15 commits across `homelab-iac`, `lab-runner`, and any project repos with `PROJECT.yaml` manifests.
3. For each changed file, `synthesize_subject()` reads the file (up to 4500 chars, redacted), queries RAG for context, and calls the LLM to generate a wiki page.
4. `wiki_write` publishes the page over SSH, commits to Git, and the page is immediately live at `http://wiki.home/<slug>`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure, used for programmatic analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store and feeds them to an LLM as context. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An automation tool for configuration management and deployment, using YAML playbooks to provision and manage servers. |
| **SSH** | Secure Shell — a protocol for encrypted remote access; used here to write wiki pages and manage services on `orin-nano`. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" inspects code via AST maps (low token cost), "Surgeon" makes targeted edits. |
| **Web Contract Map** | A structured summary of API routes, HTTP methods, and expected payloads extracted from source code. |
| **Config Key Map** | An index of configuration keys (env vars, settings) and where they're referenced across a codebase. |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages. |
| **PROJECT.yaml** | A manifest file in project repos declaring wiki page slugs, source files, and RAG queries for automated curation. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:33 AM EST.*
