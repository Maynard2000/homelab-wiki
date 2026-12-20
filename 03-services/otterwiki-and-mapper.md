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

1. **Commit Detection** — `_refresh_pending_commits` tracks HEAD SHAs for `homelab-iac`, `lab-runner`, and any project discovered via `PROJECT.yaml` manifests under `SCAN_ROOTS` (`~/` and `~/projects`). Changed files are collected from `git log` diffs since the last known SHA.
2. **LLM Synthesis** — `_wiki_planner.py` selects an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) by health-checking `/v1/health`. It reads source files (up to 4,500 chars each), queries the RAG service for context, and generates structured Markdown.
3. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
4. **State Management** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, and a commit fingerprint. The tool respects a `MAX_CYCLES_PER_COMMIT` limit of 2 and pauses when the user is active (detected via `web.TASKS` or a 20-second idle window).

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper supports Python AST parsing through the standard library `ast` module. It produces structured output covering imports, classes, functions, and call graphs—enabling the Scout & Surgeon pipeline to reason about codebases without loading full file contents.

## Deployment & Wiring

### Ansible Playbooks

| Service | Playbook | Key Variables |
|---------|----------|---------------|
| Raphael Mapper | `deploy_mapper.yml` | `ORIN_NANO_HOST`, `MAPPER_PORT` |
| OtterWiki | Managed via `homelab-iac` | `WIKI_REPO`, `SSH_USER` |

The mapper playbook targets `orin-nano` (`192.168.1.116`), provisions `/opt/raphael-mapper` with an isolated Python virtual environment, creates the `raphael` system user, and installs `raphael-mapper.service` as a systemd unit.

### Systemd Units

Both services use standard systemd units configured as `enabled` so they start on boot. The `profile_infra.yaml` inventory confirms both are detected as `running` alongside other `orin-nano` services (RAG on `8002`, STT on `8001`, Router on `8085`, TTS on `8880`).

### Network Access

- **OtterWiki** is reachable at `http://wiki.home:8080` (typically reverse-proxied to `wiki.home` on port 80).
- **Raphael Mapper** is reachable at `orin-nano:8003` for internal API calls from the `lab-runner` process.
- SSH access to `orin-nano` uses key-based authentication (`SSH_KEY_PATH`) with `BatchMode=yes` for non-interactive operations.

### Wiki Write Flow (SSH)

The `wiki_write` tool executes a remote command chain over SSH:

```
mkdir -p → base64 decode → write file → git add → git commit
```

Each write is atomic: the file is base64-encoded locally, decoded on the remote, and committed with a message like `Raphael: update <page>`. The tool enforces a 15-second timeout and validates Markdown content (minimum 10 characters) before publishing.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM output |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content from source code |
| **venv** | Python virtual environment — an isolated directory with its own Python packages |
| **SHA** | Secure Hash Algorithm — a git commit identifier (short hex string) |
| **SSH** | Secure Shell — encrypted remote terminal protocol used for file publishing |
| **systemd** | Linux init system that manages service lifecycle (start, stop, enable on boot) |
| **Ansible** | Declarative IT automation tool used to deploy and configure services |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (map/analyze) then Surgeon (targeted edits) |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **PROJECT.yaml** | A manifest file in a project root declaring wiki page slugs, source files, and metadata for curation |
| **SCAN_ROOTS** | Directories (`~/`, `~/projects`) that `curate_wiki` scans for `PROJECT.yaml` manifests |
| **commit fingerprint** | A hash of all tracked repo HEAD SHAs, used to detect when new commits warrant re-curation |

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:39 AM EST.*
