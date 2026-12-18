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

The `curate_wiki` tool orchestrates a multi-step pipeline:

1. **Commit Detection** — `_refresh_pending_commits()` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` (`~/`, `~/projects`) containing a `PROJECT.yaml`. It compares `git_head()` against stored SHAs and collects changed files into a pending queue (capped at 50).
2. **LLM Synthesis** — `_wiki_planner.py` selects an available LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL`) by health-checking `/health`, reads source files (up to 4,500 chars each, redacted), queries the RAG service for context, and generates Markdown.
3. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
4. **Cross-Linking & Glossary** — `_wiki_glossary.py` linkifies Markdown and rebuilds a glossary page; `_wiki_architect.py` optimizes taxonomy.

State is persisted in `~/.cache/raphael_wiki_state.json` (pending files, repo SHAs, cursor position, pause flag). A work lock and user-busy check prevent curation from competing with active user tasks.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract checks | Web Contract Map, Config Key Map |

The mapper is stateless—it receives a repo path or URL, parses it, and returns structured JSON. No database or persistent storage is required.

## Deployment & Wiring

### Ansible Playbooks

- **Mapper:** `~/homelab-iac/deploy_mapper.yml` provisions `/opt/raphael-mapper`, creates the `raphael` system user, installs the Python venv, and enables `raphael-mapper.service`.
- **OtterWiki:** Deployed via its own Ansible role in `homelab-iac`; the `otterwiki.service` unit is enabled and running.

### Systemd Units

Both services use standard systemd units configured as `enabled` on boot:

```
otterwiki.service       → port 8080
raphael-mapper.service  → port 8003
```

### Port Map (orin-nano)

| Service | Port | State |
|---------|------|-------|
| OtterWiki | `8080` | running |
| Raphael Mapper | `8003` | running |
| Raphael RAG | `8002` | running |
| Raphael Router | `8085` | running |

### SSH Publishing Path

`wiki_write` connects via SSH using `SSH_KEY_PATH` and `SSH_USER` to `WIKI_HOST`. The remote command creates directories, decodes base64 content, and runs `git add` + `git commit`. The `curate_wiki` tool also uses SSH to list remote pages (`find . -name '*.md'`) for reconciliation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An automation tool that provisions and configures servers using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store before asking an LLM to generate an answer, improving accuracy. |
| **LLM** | Large Language Model — the AI model (e.g., running on `orin-nano` or `z170n`) used to synthesize wiki content from source code. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: "Scout" uses the mapper to understand code structure cheaply, "Surgeon" makes targeted edits. |
| **Web Contract Map** | A structured summary of HTTP endpoints, methods, and expected payloads extracted from source code. |
| **Config Key Map** | A structured summary of configuration keys and their values/defaults extracted from source code. |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages. |
| **SCAN_ROOTS** | Directories (`~/`, `~/projects`) that `curate_wiki` scans for `PROJECT.yaml` manifests to discover new repos. |
| **PROJECT.yaml** | A manifest file in a repo that declares which files to scan, what wiki slug to generate, and a RAG query for context. |
| **base64** | A binary-to-text encoding scheme used to safely transfer Markdown content over SSH without shell-escaping issues. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:16 AM EST.*
