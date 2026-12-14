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

Both units are set to `enabled` (start on boot) and confirmed `running` in `profile_infra.yaml`.

### OtterWiki — Curation Pipeline

The `curate_wiki` tool orchestrates a multi-step pipeline:

1. **Commit detection** — `_refresh_pending_commits` compares `git_head` against stored SHAs for `homelab-iac`, `lab-runner`, and any discovered project repo (via `PROJECT.yaml` manifests under `SCAN_ROOTS`).
2. **File discovery** — `git_changed_files` lists files touched in the last 15 commits since the last known SHA.
3. **LLM synthesis** — `_wiki_planner` picks an available LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL` via health-check), reads source files (capped at 4 500 chars), queries the RAG service (`RAG_URL/search`) for context, and generates Markdown.
4. **Publishing** — `wiki_write` base64-encodes the content, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & cross-links** — `_wiki_glossary` rebuilds a glossary page; `_wiki_architect` optimizes taxonomy.

State is persisted to `~/.cache/raphael_wiki_state.json` (pending files, last curated SHAs, cursor position). A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from competing with active user sessions.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper is stateless: each request supplies a repo path or URL, and the service returns structured JSON summaries. It supports Python parsing today, with the architecture designed for additional language parsers.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_mapper.yml` | `orin-nano` | Installs venv, copies source, enables `raphael-mapper.service` |
| (OtterWiki playbook) | `orin-nano` | Provisions OtterWiki, enables `otterwiki.service` |

### Systemd Units

Both services use standard systemd units:

- **`otterwiki.service`** — listens on `8080`, state `enabled`/`running`.
- **`raphael-mapper.service`** — listens on `8003`, state `enabled`/`running`. Runs as the `raphael` system user for least-privilege isolation.

### Network & Ports

```
http://wiki.home:8080   →  OtterWiki (Markdown wiki UI)
orin-nano:8003          →  Raphael Mapper (FastAPI, JSON API)
```

The wiki is reachable via the `wiki.home` hostname (resolved through the homelab's DNS). The mapper is accessed internally by Raphael's tool layer—no external hostname is assigned.

### SSH Publishing Path

`wiki_write` connects to `orin-nano` using a dedicated SSH key (`SSH_KEY_PATH`) and user (`SSH_USER`). The remote command creates directories, decodes base64 content, and runs `git add` + `git commit` inside `WIKI_REPO`. This means OtterWiki's Git history is updated atomically on each publish, and the wiki UI reflects changes immediately.

### LLM & RAG Dependencies

The curation pipeline depends on:

- **LLM endpoint** — health-checked at `/health`; falls back to `ORIN_LLM_URL` (`agx-orin`) if `Z170N_LLM_URL` is unreachable.
- **RAG service** — queried at `RAG_URL/search` (port `6333`, Qdrant-backed) for relevant context chunks (top-k = 5, each chunk capped at 1 200 chars).

If both LLM endpoints are down, the pipeline defaults to `agx-orin` and will retry on the next cycle.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs; used here for the mapper's HTTP interface. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit lifecycle (start, stop, enable on boot). |
| **Ansible** | An automation tool for configuring and deploying software across servers using YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store before asking an LLM to generate a response. |
| **Qdrant** | An open-source vector database used as the backend for the RAG service (port `6333`). |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" gathers structured context via the mapper; "Surgeon" applies targeted edits. |
| **Web Contract Map** | A structured summary of HTTP endpoints, methods, and expected payloads extracted from source code. |
| **Config Key Map** | A structured summary of configuration keys and their values/defaults extracted from source code. |
| **`WIKI_REPO`** | The Git repository directory on `orin-nano` that stores all OtterWiki Markdown pages. |
| **`PROJECT.yaml`** | A manifest file

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:36 PM EST.*
