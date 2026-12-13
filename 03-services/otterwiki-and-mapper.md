# OtterWiki & AST Repo Mapper

## Purpose & Architecture

Two services power the homelab's knowledge and code-intelligence layers: **OtterWiki** serves as the human-readable documentation hub at `http://wiki.home`, while **`raphael-mapper`** is a stateless FastAPI microservice that parses source repositories into Abstract Syntax Trees (AST), Web Contract Maps, and Config Key Maps on the fly.

OtterWiki provides a version-controlled Markdown wiki that Raphael curates automatically. Pages are committed to a Git repository and served via OtterWiki's built-in web server. The `curate_wiki` tool discovers new subjects from Git diffs and RAG hits, synthesizes content using an LLM, and publishes pages via `wiki_write` over SSH.

`raphael-mapper` enables Raphael's **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files. It parses Python source via the stdlib `ast` module, producing structured representations of imports, classes, functions, and call graphs. This dramatically reduces context-window consumption during code analysis tasks.

Both services run on `orin-nano` and are managed via Ansible playbooks with systemd units for automatic restart and boot-time activation.

## Configuration & Components

### Service Inventory

| Service | Host & IP | Port | Unit |
|---------|-----------|------|------|
| OtterWiki | `orin-nano` (`192.168.1.116`) | `8080` | `otterwiki.service` |
| Raphael Mapper | `orin-nano` (`192.168.1.116`) | `8003` | `raphael-mapper.service` |

### OtterWiki Components

- **Web Interface:** Serves Markdown pages at `http://wiki.home`
- **Git Backend:** Pages stored in a Git repository (`WIKI_REPO`), committed with author `Raphael <raphael@homelab.local>`
- **SSH Access:** Pages written via SSH using `wiki_write.py`, which base64-encodes content, transfers it to the remote host, and commits changes atomically
- **Curation Engine:** `curate_wiki.py` orchestrates automated page creation by scanning Git diffs, querying RAG, and synthesizing content via LLM

### Raphael Mapper Components

- **Install Directory:** `/opt/raphael-mapper` (isolated Python `venv`)
- **System User:** `raphael` (unprivileged system account, `nologin`)
- **Python Parser:** `parsers/py_parser.py` using stdlib `ast` module
- **Supported Outputs:** AST structure, Web Contract Map, Config Key Map
- **API Endpoint:** FastAPI service on port `8003`

## Deployment & Wiring

### Ansible Playbook

Deploy `raphael-mapper` via:
```bash
ansible-playbook ~/homelab-iac/deploy_mapper.yml
```

This playbook:
1. Creates the `/opt/raphael-mapper` directory
2. Sets up an isolated Python virtual environment
3. Installs the `raphael` system user with `nologin` shell
4. Deploys the FastAPI application code
5. Configures and enables `raphael-mapper.service`

### Systemd Units

Both services run as systemd units on `orin-nano`:

- **`otterwiki.service`:** Manages the OtterWiki web server on port `8080`
- **`raphael-mapper.service`:** Manages the FastAPI mapper on port `8003`

Both units are configured with `state: enabled` in `profile_infra.yaml`, ensuring automatic startup on boot and automatic restart on failure.

### Network Configuration

| Service | Port | Protocol | Purpose |
|---------|------|----------|---------|
| OtterWiki | `8080` | HTTP | Wiki web interface |
| Raphael Mapper | `8003` | HTTP | AST parsing API |

### Wiki Curation Workflow

The `curate_wiki` tool operates as a background daemon that:

1. **Discovers subjects** by scanning Git repositories (`homelab-iac`, `lab-runner`, and project manifests)
2. **Queries RAG** for relevant context using `query_rag()`
3. **Synthesizes content** via LLM (prefers `agx-orin`, falls back to `z170n`)
4. **Publishes pages** using `wiki_write` over SSH

State is persisted to `~/.cache/raphael_wiki_state.json`, tracking:
- Last processed Git SHAs per repository
- Pending files awaiting curation
- Paused/resumed status
- Curated page history

The daemon respects user activity via `is_user_busy()`, pausing curation when active tasks are running or the user has been active within the last 20 seconds.

### Git Integration

Wiki pages are committed with:
- **Author:** `Raphael <raphael@homelab.local>`
- **Commit message:** `Raphael: update <page_path>`
- **Atomic writes:** Content is base64-encoded, transferred via SSH, decoded, and committed in a single transaction

The `wiki_write` tool validates page paths and Markdown content (minimum 10 characters) before publishing.

## Learning Corner: Acronyms (TLAs) & Key Concepts

**AST (Abstract Syntax Tree):** A tree representation of the syntactic structure of source code. Each node represents a construct (function, class, statement), enabling programmatic analysis without executing the code.

**RAG (Retrieval-Augmented Generation):** A technique that combines information retrieval with text generation. The system queries a vector database for relevant documents, then uses an LLM to synthesize answers grounded in those documents.

**FastAPI:** A modern, fast web framework for building APIs with Python 3.7+ based on standard Python type hints. Used by `raphael-mapper` to expose AST parsing endpoints.

**Systemd:** A system and service manager for Linux operating systems. Manages system startup, process control, and service lifecycle (restart on failure, enable on boot).

**Ansible:** An open-source automation tool for configuration management, application deployment, and task automation. Playbooks define infrastructure as code.

**venv (Virtual Environment):** An isolated Python environment that allows different projects to have their own dependencies without conflicts.

**SSH (Secure Shell):** A cryptographic network protocol for operating network services securely over an unsecured network. Used to write wiki pages remotely.

**Git SHA (Secure Hash Algorithm):** A unique identifier for a Git commit, represented as a 40-character hexadecimal string. Used to track which commits have been processed.

**Scout & Surgeon:** Raphael's code-editing pipeline where "Scout" inspects code structure via AST analysis, and "Surgeon" makes precise edits based on that understanding.

**Web Contract Map:** A structured representation of HTTP endpoints, methods, request/response schemas, and authentication requirements in a web application.

**Config Key Map:** An extracted inventory of configuration keys, their types, default values, and usage locations across a codebase.

**Daemon:** A background process that runs continuously, independent of user interaction. The `curate_wiki` daemon periodically scans for new content to document.

**LLM (Large Language Model):** A machine learning model trained on vast text data to understand and generate human-like text. Used to synthesize wiki content from source material.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:59 PM EST.*
