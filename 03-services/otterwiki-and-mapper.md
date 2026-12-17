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

The `curate_wiki` tool orchestrates an automated documentation loop:

1. **Commit Detection** — `_wiki_planner.py` tracks HEAD SHAs for `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` (home dir + `~/projects`) that contains a `PROJECT.yaml`. Changed files are collected via `git log --name-only` between the last known SHA and HEAD.
2. **LLM Synthesis** — The planner picks an available LLM endpoint (preferring `ORIN_LLM_URL` on `agx-orin`, falling back to `Z170N_LLM_URL` on `z170n`) by health-checking `/health`. It queries the RAG service (`raphael-rag` on port `8002`) for contextual hits, reads source files (capped at 4,500 chars), and generates Markdown.
3. **Publishing** — `wiki_write` base64-encodes the content, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
4. **State Management** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and a commit fingerprint. The tool respects a user-busy check (`is_user_busy`) and caps at 2 curation cycles per commit to avoid runaway loops.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper is stateless—it parses repos on request and returns structured JSON. No database or persistent storage is required.

## Deployment & Wiring

### Ansible Playbooks

| Service | Playbook | Target |
|---------|----------|--------|
| Raphael Mapper | `~/homelab-iac/deploy_mapper.yml` | `orin-nano` |
| OtterWiki | Managed via `homelab-iac` | `orin-nano` |

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is reachable at `http://wiki.home` (DNS resolves to `orin-nano`). The mapper is accessed internally by Raphael's tool chain—no external DNS entry is needed.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` so they survive reboots. The mapper runs under the unprivileged `raphael` system account with a `nologin` shell, following least-privilege principles.

### SSH Publishing Path

`wiki_write` connects to `orin-nano` using the key at `SSH_KEY_PATH` as `SSH_USER`. The remote command creates directories, decodes base64 content, stages the file, and commits—only if `git diff --cached` shows changes. This idempotent approach prevents empty commits.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store before asking an LLM to generate an answer, grounding output in real data. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for the mapper due to its async support and automatic OpenAPI docs. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; units define how daemons start, stop, and restart. |
| **SHA** | Secure Hash Algorithm — here refers to a Git commit hash (e.g., `a1b2c3d`) uniquely identifying a repository state. |
| **HEAD** | A Git pointer to the latest commit on the current branch. |
| **SSH** | Secure Shell — a protocol for encrypted remote command execution, used by `wiki_write` to publish pages. |
| **Scout & Surgeon** | Raphael's two-phase code-editing strategy: "Scout" uses the mapper to understand code cheaply; "Surgeon" makes targeted edits. |
| **Web Contract Map** | A structured summary of HTTP endpoints, methods, and expected payloads extracted from source code. |
| **Config Key Map** | A structured summary of configuration keys and their locations across a project's files. |
| **`PROJECT.yaml`** | A manifest file in a repo root that declares project metadata, wiki page slugs, and source files to scan for documentation. |
| **Idempotent** | An operation that produces the same result whether run once or multiple times—here, `wiki_write` skips the commit if content hasn't changed. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:11 PM EST.*
