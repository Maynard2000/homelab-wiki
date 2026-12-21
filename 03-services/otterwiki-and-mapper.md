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

1. **Commit Detection** — `_refresh_pending_commits` tracks HEAD SHAs for `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` containing a `PROJECT.yaml`. Changed files are queued (up to 50 pending).
2. **LLM Synthesis** — `_wiki_planner.py` picks an available LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL`), reads source files (up to 4,500 chars each), queries the RAG service for context, and generates structured Markdown.
3. **Publishing** — `wiki_write` base64-encodes the page, SSHes to `orin-nano`, writes it into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
4. **Cross-Linking & Glossary** — `_wiki_glossary.py` rebuilds glossary anchors and linkifies pages; `_wiki_architect.py` optimizes taxonomy.

State persists in `~/.cache/raphael_wiki_state.json`. A work lock and user-busy check prevent curation from competing with active user sessions.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper is stateless—each request parses the target repo fresh and returns a structured summary. No database or persistent cache is required.

## Deployment & Wiring

### Ansible Playbooks

| Service | Playbook |
|---------|----------|
| Raphael Mapper | `~/homelab-iac/deploy_mapper.yml` |
| OtterWiki | Managed via `homelab-iac` role |

### Ports & Network

- **OtterWiki** listens on `8080`; reverse-proxied to `wiki.home`.
- **Raphael Mapper** listens on `8003`; consumed internally by Raphael's tool chain.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` so they survive reboots. The mapper runs under the unprivileged `raphael` system account for security isolation.

### Wiki Write Flow (SSH)

`wiki_write.py` executes a remote command chain over SSH:

```
mkdir -p $WIKI_REPO/$(dirname page)
echo <base64> | base64 -d > $WIKI_REPO/page
cd $WIKI_REPO && git add page && git commit -m "Raphael: update page"
```

This ensures every wiki edit is version-controlled and attributable.

### Curation Triggers

The `curate_wiki` tool supports actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, `prune`. It runs as a daemon (`_DAEMON_STARTED` flag) and respects a `MAX_CYCLES_PER_COMMIT` limit of 2 to avoid runaway generation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground answers |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted remote command execution protocol |
| **venv** | Python virtual environment — an isolated directory with its own Python packages |
| **systemd** | Linux init system that manages service lifecycle (start, stop, restart, enable) |
| **Ansible** | Declarative IT automation tool used for server provisioning and config management |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (map/understand) then Surgeon (targeted edit) |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads in a codebase |
| **Config Key Map** | A structured summary of configuration keys, their locations, and default values |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **slug** | A URL-friendly identifier for a wiki page (e.g., `services/voice-stt-tts.md`) |
| **HEAD** | The latest commit in a Git branch |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit |

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:25 PM EST.*
