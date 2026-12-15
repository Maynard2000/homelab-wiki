# OtterWiki & AST Repo Mapper

## Purpose & Architecture

OtterWiki and `raphael-mapper` are two complementary services on `orin-nano` that power the homelab's documentation pipeline and code-intelligence layer.

**OtterWiki** is a self-hosted, Git-backed Markdown wiki accessible at `http://wiki.home` on port `8080`. It serves as the single source of truth for homelab documentation. Pages live in a Git repository (`WIKI_REPO`) on the server, giving every edit a full version history. Raphael curates content automatically: the `curate_wiki` tool watches `homelab-iac` and `lab-runner` (plus any project with a `PROJECT.yaml`) for new commits, discovers changed files, synthesizes wiki pages via an LLM, and publishes them through `wiki_write` over SSH.

**`raphael-mapper`** is a stateless FastAPI microservice on port `8003` that parses source repositories on-the-fly into Abstract Syntax Trees (AST), Web Contract Maps, and Config Key Maps. It exists to support Raphael's **Scout & Surgeon** code-editing pipeline—instead of reading entire files into context, Raphael queries the mapper and receives structured summaries of imports, classes, functions, and call graphs in roughly 1.5k–3k tokens. This dramatically reduces context-window consumption during multi-file code analysis.

Both services run on `orin-nano` (`192.168.1.116`), are managed by systemd, and are deployed via Ansible playbooks from `homelab-iac`.

## Configuration & Components

### Service Inventory

| Service | Host (`IP`) | Port | Unit |
|---------|-------------|------|------|
| OtterWiki | `orin-nano` (`192.168.1.116`) | `8080` | `otterwiki.service` |
| Raphael Mapper | `orin-nano` (`192.168.1.116`) | `8003` | `raphael-mapper.service` |

Both units are set to `enabled` (start on boot) and confirmed `running` in the infrastructure profile (`profile_infra.yaml`).

### OtterWiki — Curation Pipeline

The `curate_wiki` tool orchestrates automated wiki maintenance:

- **Commit detection:** `_refresh_pending_commits` tracks HEAD SHAs for `homelab-iac`, `lab-runner`, and any project directory containing a `PROJECT.yaml`. Changed files are queued in a state file at `~/.cache/raphael_wiki_state.json`.
- **LLM synthesis:** `_wiki_planner.py` selects an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) and queries RAG for context before generating page content.
- **Publishing:** `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
- **Safety:** A work lock and user-busy check prevent curation from running while the user is actively interacting with Raphael.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `homelab-iac/deploy_mapper.yml` |

The mapper exposes a FastAPI endpoint. Raphael sends it a file path or repo root; it returns a compact structural summary (imports, classes, functions, call edges) rather than raw source.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both are reachable on the LAN at `192.168.1.116`. OtterWiki is fronted by the `wiki.home` DNS entry (resolved via the homelab's local DNS).

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app on port `8003`, running under the unprivileged `raphael` system user.

Both are `enabled` at boot and confirmed `running`.

### Ansible Playbooks

Deployment is fully automated from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the isolated Python venv, installs the `raphael` system user, and enables `raphael-mapper.service`.
- OtterWiki deployment follows the same Ansible-driven pattern from the same repository.

### Wiki Write Flow (SSH)

When Raphael publishes a page, the `wiki_write` tool executes this remote sequence over SSH:

1. `mkdir -p` the target directory inside `WIKI_REPO`.
2. Decode base64 content and write the `.md` file.
3. `git add` + `git commit` with message `Raphael: update <page>`.

The SSH connection uses a dedicated key (`SSH_KEY_PATH`) and the configured `SSH_USER` on `WIKI_HOST`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **AST** | Abstract Syntax Tree — a structured tree representation of source code that captures imports, classes, functions, and their relationships without needing to read raw text. |
| **FastAPI** | A modern Python web framework for building HTTP APIs, used here to serve the mapper's endpoints. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; units define how programs start, stop, and restart. |
| **Ansible** | An automation tool that provisions and configures servers using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents (retrieved from a vector store) before generating an answer, improving accuracy. |
| **Scout & Surgeon** | Raphael's two-phase code-editing strategy: *Scout* uses the mapper to cheaply survey code structure; *Surgeon* then makes targeted edits with full context. |
| **WIKI_REPO** | The Git repository on `orin-nano` that stores all OtterWiki Markdown pages, providing version history for every edit. |
| **PROJECT.yaml** | A manifest file in a project directory that declares which files and wiki pages belong to that project, enabling automated curation. |
| **HEAD** | In Git, the pointer to the latest commit on the current branch; used here to detect new changes since the last curation cycle. |
| **base64** | A binary-to-text encoding scheme; used to safely transfer file content over SSH without shell-escaping issues. |
| **SSH** | Secure Shell — an encrypted protocol for remote command execution and file transfer. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:26 AM EST.*
