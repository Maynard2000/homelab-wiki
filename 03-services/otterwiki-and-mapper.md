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

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with these key behaviors:

- **Commit tracking:** Maintains a fingerprint of HEAD SHAs across all watched repos. When a new fingerprint is detected, it resets the cycle counter (max 2 curation cycles per commit).
- **Repo discovery:** Scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. Archived projects are skipped.
- **State persistence:** All progress is stored in `~/.cache/raphael_wiki_state.json`, including pending files, last-curated timestamps, and repo SHAs.
- **User-aware scheduling:** The `is_user_busy()` check pauses curation when Raphael has active tasks or the user has interacted within the last 20 seconds.
- **Remote page listing:** Queries the wiki server via SSH to enumerate existing `.md` files, enabling diff-based updates.

The `wiki_write` tool handles publishing: it base64-encodes Markdown content, SSHes into the wiki host, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`. Content is linted (minimum 10 characters, valid path) before writing.

### Raphael Mapper — Parsers & Deployment

The mapper runs under an unprivileged `raphael` system user (`nologin` shell) with an isolated Python venv at `/opt/raphael-mapper`. Supported parsers include:

1. **Python** (`parsers/py_parser.py` via stdlib `ast`) — extracts classes, functions, imports, and call graphs.
2. **Web Contract Map** — discovers API endpoints and their signatures.
3. **Config Key Map** — extracts configuration keys and their usage sites.

The mapper is stateless: each request parses the target repository fresh, returning structured JSON summaries optimized for LLM consumption.

## Deployment & Wiring

### Systemd & Ansible

| Component | Detail |
|-----------|--------|
| Mapper install path | `/opt/raphael-mapper` |
| Mapper deploy playbook | `~/homelab-iac/deploy_mapper.yml` |
| Wiki systemd unit | `otterwiki.service` |
| Mapper systemd unit | `raphael-mapper.service` |
| Wiki access URL | `http://wiki.home` (port `8080`) |
| Mapper API URL | `http://orin-nano:8003` |

Both services are declared in `profile_infra.yaml` with `state: enabled`, ensuring they survive reboots. The Ansible playbooks in `homelab-iac` handle initial provisioning, dependency installation, and systemd unit registration.

### Wiki Write Flow

```
Raphael (lab-runner)
  → wiki_write tool
    → lint path + content
    → base64 encode Markdown
    → SSH to orin-nano
    → write to WIKI_REPO/<page>.md
    → git add + commit
    → OtterWiki serves updated page
```

### Curation Flow

```
Git commit detected in homelab-iac / lab-runner / project repos
  → curate_wiki refreshes pending file list
  → _wiki_planner synthesizes subject via LLM
  → RAG query pulls relevant context
  → wiki_write publishes page
  → glossary rebuilt, cross-links inserted
```

The planner selects an LLM endpoint by health-checking `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), falling back to agx-orin if neither responds.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **AST** | Abstract Syntax Tree — a structured tree representation of source code that preserves syntax (classes, functions, imports) without needing to read raw text. |
| **FastAPI** | A modern Python web framework for building APIs; used here to expose the mapper as a lightweight HTTP service. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; handles starting, stopping, and enabling services at boot. |
| **Ansible** | An automation tool that provisions and configures servers using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into an LLM prompt for better accuracy. |
| **Scout & Surgeon** | Raphael's two-phase code-editing strategy: *Scout* (map the codebase cheaply via the mapper) then *Surgeon* (make targeted edits with full context). |
| **Web Contract Map** | A structured summary of all HTTP API endpoints in a project—routes, methods, parameters—without reading full source. |
| **Config Key Map** | An index of configuration keys (env vars, YAML fields) and where they're referenced in code. |
| **WIKI_REPO** | The Git repository on `orin-nano` that stores all OtterWiki Markdown pages; every write is a Git commit. |
| **PROJECT.yaml** | A manifest file in a project directory that declares wiki page slugs, source files, and RAG queries for automated curation. |
| **HEAD SHA** | The Git commit hash of the latest commit on a branch; used to detect new changes since last scan. |
| **nologin** | A shell that denies interactive login; used for service accounts that should never be accessed directly. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:35 PM EST.*
