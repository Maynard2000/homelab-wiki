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

The `curate_wiki` tool runs as a background daemon with a work lock and user-busy detection. Its pipeline:

1. **Scan** — `_refresh_pending_commits` checks `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` (`~/`, `~/projects`) containing a `PROJECT.yaml`. It diffs each repo's HEAD against the last-seen SHA and queues changed files (capped at 50).
2. **Plan** — `_wiki_planner` synthesizes a subject from changed files, queries the RAG service (`raphael-rag`, port `8002`) for context, and reads source files (truncated at 4,500 chars) via `read_safe`.
3. **Generate** — An LLM (picked from `ORIN_LLM_URL` or `Z170N_LLM_URL` based on health) produces Markdown.
4. **Publish** — `wiki_write` base64-encodes the content, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits as `Raphael <raphael@homelab.local>`.
5. **Post-process** — `linkify_markdown` adds cross-links; `rebuild_glossary` regenerates the glossary page.

State is persisted in `~/.cache/raphael_wiki_state.json`. The daemon respects a `MAX_CYCLES_PER_COMMIT` limit of 2 and pauses when the user is active (detected via in-flight web tasks or a 20-second idle window).

### Raphael Mapper — Parsers & Endpoints

| Parser | Source File | Extracts |
|--------|-------------|----------|
| Python | `parsers/py_parser.py` | AST via stdlib `ast` |
| Web Contract | (contract map) | Routes, endpoints |
| Config Key Map | (config map) | Key-value pairs |

The mapper runs under a dedicated unprivileged system user `raphael` (`nologin` shell) with an isolated Python `venv` at `/opt/raphael-mapper`.

## Deployment & Wiring

### Ansible & Systemd

| Item | Detail |
|------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` |
| Mapper systemd unit | `raphael-mapper.service` |
| Wiki systemd unit | `otterwiki.service` |
| Wiki access URL | `http://wiki.home:8080` |
| Mapper API URL | `http://orin-nano:8003` |

Both services are declared in `profile_infra.yaml` with `state: enabled` and confirmed `running` in the detected section.

### Wiki Write Flow (SSH)

`wiki_write.py` constructs a remote command that:

- Creates the target directory (`mkdir -p`)
- Decodes base64 content into the file
- Stages and commits with message `Raphael: update <page>`
- Returns the public URL (e.g., `http://wiki.home/services/voice-stt-tts`)

The SSH connection uses `SSH_KEY_PATH`, `SSH_USER`, and `WIKI_HOST` from `config.py`, with a 15-second timeout.

### Port Map (orin-nano)

| Service | Port | Role |
|---------|------|------|
| `raphael-stt` | `8001` | Speech-to-text |
| `raphael-rag` | `8002` | RAG search API |
| `raphael-mapper` | `8003` | AST / contract mapper |
| `raphael-router` | `8085` | Request router |
| `otterwiki` | `8080` | Git-backed wiki |
| `raphael-tts` | `8880` | Text-to-speech |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis |
| **API** | Application Programming Interface — a way for programs to communicate over HTTP |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before asking an LLM to answer |
| **LLM** | Large Language Model — the AI model (e.g., on `orin-nano` or `z170n`) that generates text |
| **SSH** | Secure Shell — encrypted remote-login protocol used to write files on `orin-nano` |
| **venv** | Python Virtual Environment — an isolated directory with its own Python packages |
| **SHA** | Secure Hash Algorithm — a unique commit identifier in Git (e.g., `a1b2c3d`) |
| **YAML** | Yet Another Markup Language — a human-readable config format used in `PROJECT.yaml` |
| **systemd** | Linux service manager that starts/stops daemons and enables them on boot |
| **Ansible** | Automation tool that deploys configs and services across hosts via playbooks |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (mapper queries) then Surgeon (targeted edits) |
| **base64** | A binary-to-text encoding scheme used to safely transfer file content over SSH |
| **daemon** | A background process that runs continuously without user interaction |

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:42 AM EST.*
