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

Both units are set to `enabled` (start on boot) and confirmed `running` in the `profile_infra.yaml` detected-services list.

### OtterWiki — Curation Pipeline

The `curate_wiki` tool orchestrates a multi-step loop:

1. **Commit detection** — `_refresh_pending_commits` compares `git_head` SHAs across `homelab-iac`, `lab-runner`, and any project directory containing a `PROJECT.yaml` under `SCAN_ROOTS` (`~/` and `~/projects`). Changed files are queued (up to 50).
2. **RAG enrichment** — `query_rag` sends a topic query to the RAG service (`raphael-rag`, port `8002`) and retrieves relevant source snippets.
3. **LLM synthesis** — `_wiki_planner` picks a healthy LLM endpoint (`ORIN_LLM_URL` on `agx-orin` or `Z170N_LLM_URL` on `z170n`) by health-checking `/health`, then generates Markdown.
4. **Publishing** — `wiki_write` base64-encodes the page, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & cross-links** — `_wiki_glossary` rebuilds a glossary page and linkifies terms across pages.

State is persisted in `~/.cache/raphael_wiki_state.json` (pending files, last curated SHAs, pause flag). A threading lock (`_WORK_LOCK`) and `is_user_busy()` guard prevent curation from competing with active user sessions.

### Raphael Mapper — Parsers & Endpoints

The mapper runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin`). Key parsers:

- **Python** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call graphs.
- **Web Contract Map** — discovers API routes and HTTP contracts.
- **Config Key Map** — indexes configuration keys across files.

All parsing is stateless: each request supplies a repo path or file list, and the mapper returns structured JSON summaries.

## Deployment & Wiring

### Ansible & Systemd

| Item | Detail |
|------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Install dir | `/opt/raphael-mapper` |
| System user | `raphael` (unprivileged, `nologin`) |
| Wiki unit | `otterwiki.service` (enabled) |
| Mapper unit | `raphael-mapper.service` (enabled) |

The Ansible playbook handles venv creation, file copy, and systemd unit registration. Both services auto-start on boot.

### Network & Ports

- **OtterWiki** listens on `8080`; the reverse proxy maps `wiki.home` to this port.
- **Raphael Mapper** listens on `8003`; Raphael's tool layer calls it internally.
- **RAG service** (`raphael-rag`) on `8002` is queried by the curation pipeline for context retrieval.

### Wiki Write Flow (SSH)

`wiki_write` constructs a remote shell command that:

1. `mkdir -p` the target directory inside `WIKI_REPO`.
2. Decodes base64 content and writes the `.md` file.
3. Runs `git add` and `git commit` (skipping if no diff).
4. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

The SSH connection uses `SSH_KEY_PATH`, `SSH_USER`, and `WIKI_HOST` from `config.py`, with a 15-second timeout.

### Curation Cycle Limits

`MAX_CYCLES_PER_COMMIT = 2` caps LLM synthesis rounds per detected commit to avoid runaway token usage. The commit fingerprint (SHA-1 of all repo HEADs) resets the cycle counter when new commits land.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents/snippets before prompting an LLM, grounding its output in real data. |
| **LLM** | Large Language Model — the AI model (e.g., running on `agx-orin` or `z170n`) that generates wiki page content. |
| **venv** | Python virtual environment — an isolated directory containing a Python interpreter and packages, preventing dependency conflicts. |
| **SHA** | Secure Hash Algorithm — here, a Git commit identifier (short hash) used to detect new changes. |
| **SSH** | Secure Shell — encrypted remote-login protocol used by `wiki_write` to push files to `orin-nano`. |
| **systemd** | Linux init/service manager — handles starting, stopping, and enabling services at boot. |
| **Ansible** | Declarative automation tool — used to deploy and configure services via YAML playbooks. |
| **Scout & Surgeon** | Raphael's code-editing pattern: "Scout" queries the mapper for a compact structural summary, then "Surgeon" makes targeted edits without loading full files. |
| **Web Contract Map** | A structured index of API routes, methods, and expected payloads discovered by the mapper. |
| **Config Key Map** | An index of configuration keys and their locations across a project, generated by the mapper. |
| **PROJECT.yaml** | A manifest file in a project directory that declares wiki page slugs, source files, and RAG queries for automated curation. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 03:50 AM EST.*
