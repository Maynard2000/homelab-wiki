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

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with the following workflow:

1. **Commit Detection** — `_refresh_pending_commits()` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares current `git HEAD` SHAs against stored state and collects changed file paths.
2. **Project Discovery** — `_discover_project_repos()` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests, skipping archived projects. Each manifest can declare `pages` with slugs, titles, RAG queries, and source files.
3. **LLM Synthesis** — `_wiki_planner.py` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) via health-check probes. It queries the RAG service (`raphael-rag` on port `8002`) for context, reads source files (up to 4,500 chars each, redacted), and generates Markdown.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **State Management** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and pause/resume flags. The daemon respects a user-busy check (`is_user_busy()`) to avoid competing with interactive tasks.

Key constraints: `MAX_CYCLES_PER_COMMIT = 2` (limits LLM calls per commit batch), pending queue capped at 50 files, and a threading lock (`_WORK_LOCK`) prevents concurrent curation runs.

### Raphael Mapper — Parsers & Deployment

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin` shell). It exposes a FastAPI app on port `8003`.

**Supported parsers:**

| Parser | Module | Technique |
|--------|--------|-----------|
| Python | `parsers/py_parser.py` | stdlib `ast` module |
| Web Contracts | built-in | route/endpoint mapping |
| Config Keys | built-in | key-value extraction |

The Python parser leverages the standard library's `ast` module to extract imports, classes, functions, and call graphs without executing any code. The Web Contract Map and Config Key Map provide structured views of API surfaces and configuration files respectively.

## Deployment & Wiring

### Ansible & Systemd

| Item | Detail |
|------|--------|
| Playbook | `~/homelab-iac/deploy_mapper.yml` |
| Install dir | `/opt/raphael-mapper` |
| System user | `raphael` (nologin) |
| Systemd unit | `raphael-mapper.service` |
| Port | `8003` |

OtterWiki is similarly managed via `otterwiki.service` and deployed through Ansible from `homelab-iac`. Both services are declared in `profile_infra.yaml` with `state: enabled`.

### Network & Ports

- **OtterWiki:** `8080` — accessible at `http://wiki.home` (DNS resolves to `orin-nano`).
- **Raphael Mapper:** `8003` — internal API, consumed by Raphael's tool-calling layer.
- **RAG dependency:** The curation pipeline queries `raphael-rag` on port `8002` for semantic search context.
- **LLM endpoints:** `_wiki_planner.py` probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints before selecting one for synthesis.

### SSH Publishing Flow

`wiki_write` uses `run_wiki_ssh()` with a 15-second timeout. The remote command sequence is:

1. `mkdir -p` for the target directory
2. Base64-decode and write the Markdown file
3. `git add` and `git commit` (skipped if no diff)

The `curate_wiki` tool also uses SSH to list remote pages (`find . -name '*.md'`) for cross-linking and taxonomy optimization via `_wiki_architect`.

### Related Services on `orin-nano`

| Service | Port | Role |
|---------|------|------|
| `raphael-rag` | `8002` | Semantic search |
| `raphael-mapper` | `8003` | AST/code analysis |
| `raphael-router` | `8085` | Request routing |
| `otterwiki` | `8080` | Wiki frontend |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without execution. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store to ground LLM outputs in factual context. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An agentless automation tool for configuration management and application deployment using YAML playbooks. |
| **Scout & Surgeon** | Raphael's code-editing pattern: "Scout" queries the mapper for structured code summaries, "Surgeon" applies

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:49 PM EST.*
