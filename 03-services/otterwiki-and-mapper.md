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

The `curate_wiki` tool orchestrates a multi-step loop:

1. **Commit detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git_head` against stored SHAs and collects changed files into a pending queue (capped at 50).
2. **Project discovery** — `_discover_project_repos` reads each `PROJECT.yaml` for page slugs, source files, and RAG queries, skipping archived projects.
3. **LLM synthesis** — `_wiki_planner` picks a healthy LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL`) via health-check, reads source files (up to 4,500 chars each, redacted), queries the RAG service for context, and generates Markdown.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & cross-links** — `_wiki_glossary` rebuilds a glossary page and linkifies terms across pages.

State is persisted in `~/.cache/raphael_wiki_state.json`. The curation loop respects a user-busy check (`is_user_busy`) and caps at `MAX_CYCLES_PER_COMMIT = 2` to avoid runaway generation.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Other parsers | Web Contract Map, Config Key Map |

The mapper is stateless—it receives a repo path or URL, parses it, and returns structured JSON. No database or persistent storage is required.

## Deployment & Wiring

### Ansible Playbooks

- **OtterWiki** is deployed via playbooks in `homelab-iac` (standard OtterWiki install + systemd unit `otterwiki.service`).
- **Raphael Mapper** is deployed via `~/homelab-iac/deploy_mapper.yml`, which creates the `raphael` system user, sets up the venv at `/opt/raphael-mapper`, and installs `raphael-mapper.service`.

### Systemd Units

Both services are `enabled` and `running`:

```
otterwiki.service      → port 8080
raphael-mapper.service → port 8003
```

### Network & Access

- **OtterWiki** is reachable at `http://wiki.home:8080` (or via reverse proxy on `wiki.home`).
- **Raphael Mapper** is reachable at `http://orin-nano:8003` internally. It is not exposed externally; only Raphael's tools query it.
- **SSH publishing** — `wiki_write` connects as `SSH_USER@WIKI_HOST` using `SSH_KEY_PATH` to write files and commit to the Git repo.

### Related Services on `orin-nano`

| Service | Port | Role |
|---------|------|------|
| `raphael-rag` | `8002` | RAG search (used by curation) |
| `raphael-router` | `8085` | Task routing |
| `raphael-tts` | `8880` | Text-to-speech |
| `qdrant` | `6333` | Vector DB backend |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM output |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **venv** | Python virtual environment — an isolated directory with its own Python packages |
| **SHA** | Secure Hash Algorithm — a Git commit identifier (short hex string) |
| **SSH** | Secure Shell — encrypted remote-login protocol used for file publishing |
| **systemd** | Linux init system that manages services (start/stop/enable) |
| **Ansible** | Declarative automation tool used to deploy and configure servers |
| **FastAPI** | Lightweight Python web framework used to build the mapper's REST API |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (analyze via mapper) then Surgeon (make targeted edits) |
| **Web Contract Map** | A structured summary of API endpoints, methods, and schemas extracted from source |
| **Config Key Map** | A structured summary of configuration keys and their values/defaults |
| **slug** | A URL-friendly identifier for a wiki page (e.g., `services/voice-stt-tts.md`) |
| **PROJECT.yaml** | A manifest file in a repo declaring its wiki pages, source files, and metadata |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:10 AM EST.*
