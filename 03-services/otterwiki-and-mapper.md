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

The `curate_wiki` tool is the brain behind wiki content. It operates as a background daemon with these key behaviors:

- **Commit tracking:** Maintains a fingerprint of HEAD SHAs across all watched repos (`homelab-iac`, `lab-runner`, and any `PROJECT.yaml`-bearing project under `SCAN_ROOTS`). When a new fingerprint is detected, changed files are queued.
- **State persistence:** All state (pending files, last-curated timestamps, cursor position) is stored in `~/.cache/raphael_wiki_state.json`.
- **User-aware scheduling:** The `is_user_busy()` check pauses curation when the user has active tasks or was active within the last 20 seconds, preventing resource contention.
- **Cycle limit:** `MAX_CYCLES_PER_COMMIT = 2` caps how many LLM synthesis passes run per commit batch.
- **Project discovery:** `_discover_project_repos()` scans `SCAN_ROOTS` for `PROJECT.yaml` manifests, skipping archived projects, and extracts page slugs, RAG queries, and source file lists.

### Wiki Write Tool (`wiki_write`)

The `wiki_write` tool publishes pages via SSH:

1. Validates the page path (`lint_wiki_path`, no spaces allowed).
2. Lints Markdown content (minimum 10 characters).
3. Base64-encodes the content and pipes it over SSH to `WIKI_REPO`.
4. Auto-commits with author `Raphael <raphael@homelab.local>`.
5. Returns the live URL: `http://wiki.home/<page-slug>`.

### Raphael Mapper — Parsers & Deployment

The mapper supports multiple parsers, including a **Python parser** (`parsers/py_parser.py`) built on the stdlib `ast` module. It extracts imports, classes, functions, and call relationships. The service runs under an unprivileged `raphael` system user (`nologin` shell) with an isolated Python virtualenv at `/opt/raphael-mapper`.

## Deployment & Wiring

### Ansible & Systemd

| Component | Detail |
|-----------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Install dir | `/opt/raphael-mapper` (isolated venv) |
| System user | `raphael` (unprivileged, `nologin`) |
| OtterWiki unit | `otterwiki.service` (enabled) |
| Mapper unit | `raphael-mapper.service` (enabled) |

### Network & Ports

Both services bind to `orin-nano` (`192.168.1.116`). OtterWiki listens on `8080` and is reachable at `http://wiki.home`. The mapper listens on `8003` and is consumed internally by Raphael's tool chain—no external DNS entry is needed.

### LLM & RAG Integration

The `_wiki_planner` module selects an LLM endpoint by health-checking `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) in priority order, falling back to `ORIN_LLM_URL`. It also queries the RAG service (`RAG_URL`, port `8002`) via `/search` to pull relevant context for page synthesis.

### SSH Wiring

Wiki writes use SSH key authentication (`SSH_KEY_PATH`) to the `WIKI_HOST` as `SSH_USER`. The remote command creates directories, writes the file, and commits—all in a single SSH session with a 15-second timeout.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis |
| **FastAPI** | A modern Python web framework for building APIs, used here for the mapper's HTTP interface |
| **venv** | Python virtual environment — an isolated directory with its own Python packages |
| **RAG** | Retrieval-Augmented Generation — querying a vector database for relevant context before LLM generation |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content from source files |
| **SSH** | Secure Shell — encrypted remote command execution protocol used for wiki writes |
| **systemd** | Linux init system that manages service lifecycle (start, stop, enable on boot) |
| **Ansible** | Declarative IT automation tool; playbooks define how services are deployed |
| **Scout & Surgeon** | Raphael's code-editing pattern: "scout" with the mapper for structure, then "surgery" with targeted edits |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads extracted by the mapper |
| **Config Key Map** | A structured summary of configuration keys and their values extracted from config files |
| **`PROJECT.yaml`** | A manifest file in a repo that declares wiki page slugs, source files, and RAG queries for auto-curation |
| **`SCAN_ROOTS`** | Directory paths the curation daemon scans for `PROJECT.yaml` manifests |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **`nologin`** | A shell that denies interactive login, used for service accounts that shouldn't have shell access |

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:19 PM EST.*
