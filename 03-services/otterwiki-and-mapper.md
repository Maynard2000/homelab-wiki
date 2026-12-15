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

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with the following workflow:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git HEAD` SHAs against stored state and collects changed files into a pending queue (capped at 50).
2. **LLM Synthesis** — `_wiki_planner.py` selects an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`), reads source files (up to 4,500 chars each, redacted), queries the RAG service for context, and generates structured Markdown.
3. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
4. **State Tracking** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and pause/resume flags. A fingerprint of all repo HEADs resets the cycle counter on new commits (max 2 cycles per commit).

The tool supports actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, and `prune`. It respects user activity—pausing curation when the user has active tasks or was recently active (within 20 seconds).

### Raphael Mapper — Parser Details

| Parser | Language | Module |
|--------|----------|--------|
| Python AST | Python | `parsers/py_parser.py` (stdlib `ast`) |
| Web Contract Map | HTTP/API | Built-in contract extraction |
| Config Key Map | YAML/ENV | Key-value extraction |

The mapper runs under an unprivileged system user `raphael` (with `nologin` shell) and is installed at `/opt/raphael-mapper` in an isolated Python virtual environment.

## Deployment & Wiring

### Ansible Playbooks

| Service | Playbook | Target |
|---------|----------|--------|
| Raphael Mapper | `deploy_mapper.yml` | `orin-nano` |
| OtterWiki | Managed via `homelab-iac` | `orin-nano` |

The mapper playbook (`~/homelab-iac/deploy_mapper.yml`) provisions the install directory, creates the `raphael` system user, sets up the venv, and installs the systemd unit.

### Systemd Units

Both services use standard systemd units:

- **`otterwiki.service`** — Port `8080`, state `enabled` and `running`.
- **`raphael-mapper.service`** — Port `8003`, state `enabled` and `running`. Runs as user `raphael` from `/opt/raphael-mapper`.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

OtterWiki is accessible at `http://wiki.home:8080`. The mapper is queried internally by Raphael's tooling—no external access required.

### SSH Publishing Path

`wiki_write` connects to `orin-nano` via SSH using a dedicated key (`SSH_KEY_PATH`) and user (`SSH_USER`). The remote command creates directories, decodes base64 content, writes the file, and commits to Git—all in a single SSH session with a 15-second timeout.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure, used for programmatic analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given retrieved context (from a vector store) before generating a response, improving accuracy. |
| **LLM** | Large Language Model — the AI model (e.g., running on `agx-orin` or `z170n`) used to synthesize wiki content from source files. |
| **venv** | Python Virtual Environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit lifecycle (start, stop, enable on boot). |
| **SSH** | Secure Shell — encrypted protocol for remote command execution; used by `wiki_write` to publish pages. |
| **Git-backed wiki** | A wiki where every page is a Markdown file in a Git repo, giving full version history and diff tracking. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" uses the mapper to understand code structure cheaply, "Surgeon" makes targeted edits. |
| **Web Contract Map** | A structured summary of HTTP endpoints, methods, and expected payloads extracted from source code. |
| **Config Key Map** | A structured extraction of configuration keys and values from YAML, ENV, or similar config files. |
| **`PROJECT.yaml`** | A manifest file in a repo directory that declares wiki page slugs, source files, and RAG queries for automated curation. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages. |
| **`SCAN_ROOTS`** | Directories (`~/`, `~/projects`) that `curate_wiki` scans for `PROJECT.yaml` manifests to discover cur

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:29 PM EST.*
