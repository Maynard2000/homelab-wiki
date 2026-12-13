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
- **SSH Access:** Pages are written remotely via `wiki_write`, which base64-encodes content, pipes it over SSH, and commits changes with `git add` / `git commit`
- **Curation Engine:** The `curate_wiki` tool scans `homelab-iac` and `lab-runner` repos for changed files, queries the RAG service for context, synthesizes pages via an LLM (preferring `agx-orin`, falling back to `z170n`), and publishes through `wiki_write`

### Raphael Mapper Components

- **Install Directory:** `/opt/raphael-mapper` with an isolated Python `venv`
- **System User:** `raphael` — an unprivileged system account with `nologin` shell
- **Python Parser:** `parsers/py_parser.py` using the stdlib `ast` module to extract imports, classes, functions, and call graphs
- **Web Contract Map:** Parses web API contracts for cross-service dependency awareness
- **Config Key Map:** Extracts configuration keys from source for infrastructure auditing
- **API Endpoint:** FastAPI app on port `8003`, stateless — no persistent storage required

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_mapper.yml` | `orin-nano` | Installs venv, copies source, enables systemd unit |
| IaC inventory | `orin-nano` | Declares both services in `profile_infra.yaml` |

Both services are declared in `profile_infra.yaml` with `state: enabled`, ensuring they start on boot and are monitored by Ansible for drift.

### Systemd Units

- **`otterwiki.service`** — Manages the OtterWiki web server on port `8080`. State: `enabled` and `running`.
- **`raphael-mapper.service`** — Manages the FastAPI mapper on port `8003`. State: `enabled` and `running`.

### Wiki Curation Pipeline

The `curate_wiki` tool operates as a background daemon with these stages:

1. **Discovery:** Scans `homelab-iac` and `lab-runner` Git repos for changed files since the last recorded SHA. Also discovers project repos via `PROJECT.yaml` manifests under `SCAN_ROOTS`.
2. **Context Gathering:** Queries the RAG service (`raphael-rag` on port `8002`) for relevant knowledge hits. Reads source files safely with redaction and a 4500-character cap.
3. **Synthesis:** Sends gathered context to an LLM to produce structured Markdown with a Learning Corner section.
4. **Publishing:** Calls `wiki_write` which SSHes into `orin-nano`, writes the file, and commits to Git.

State is persisted at `~/.cache/raphael_wiki_state.json`, tracking repo SHAs, pending files, and curation history. The daemon respects a user-busy check — it pauses curation when active tasks are running or the user has been active within the last 20 seconds.

### Port Map (orin-nano Services)

| Service | Port | Role |
|---------|------|------|
| `raphael-stt` | `8001` | Speech-to-text |
| `raphael-rag` | `8002` | Retrieval-augmented generation |
| `raphael-mapper` | `8003` | AST & contract mapper |
| `otterwiki` | `8080` | Wiki web server |
| `raphael-router` | `8085` | Request routing |
| `raphael-tts` | `8880` | Text-to-speech |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before asking an LLM to answer, improving accuracy |
| **FastAPI** | A modern Python web framework for building APIs, used here for the stateless mapper service |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts |
| **SSH** | Secure Shell — encrypted protocol for remote command execution, used by `wiki_write` to publish pages |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit, used to track which changes have been processed |
| **systemd** | Linux init system that manages services, ensuring they start on boot and restart on failure |
| **Ansible** | Infrastructure-as-code tool for automating server configuration and deployment |
| **TLA** | Three-Letter Acronym — shorthand terms like AST, RAG, and SSH that compress technical concepts |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" inspects code via the mapper, "Surgeon" makes targeted edits |
| **Web Contract Map** | A structured representation of API endpoints and their request/response shapes across services |
| **Config Key Map** | An extracted inventory of configuration keys from source code, useful for auditing and migration |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:19 AM EST.*
