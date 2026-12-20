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

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares current `HEAD` SHAs against stored state and collects changed files.
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests, skipping archived projects. Each manifest declares `pages` with slugs, titles, RAG queries, and source files.
3. **LLM Synthesis** — `_pick_llm_url` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), selecting the first responsive endpoint. The planner reads source files (up to 4,500 chars), queries the RAG service (`raphael-rag` on port `8002`), and synthesizes a wiki page.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **State Tracking** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and pause/resume flags. A fingerprint of all repo HEADs resets the cycle counter on new commits.

The tool supports actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, and `prune`.

### Raphael Mapper — Parsers & Deployment

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin`). It exposes a FastAPI app on port `8003` with the following parsers:

- **Python** (`parsers/py_parser.py` via stdlib `ast`) — extracts imports, classes, functions, and call graphs.
- **Web Contract Map** — parses route definitions and API contracts.
- **Config Key Map** — extracts configuration keys and their usage.

The mapper is stateless: each request parses the target repository on-the-fly and returns structured JSON. No database or persistent cache is required.

## Deployment & Wiring

### Ansible & Systemd

| Component | Detail |
|-----------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` (isolated `venv`) |
| Mapper system user | `raphael` (unprivileged, `nologin`) |
| OtterWiki unit | `otterwiki.service` (systemd, enabled) |
| Mapper unit | `raphael-mapper.service` (systemd, enabled) |

Both services are declared in `profile_infra.yaml` with `state: enabled` and confirmed `running` in the detected-services section.

### Port Map (orin-nano)

| Service | Port | Role |
|---------|------|------|
| OtterWiki | `8080` | Wiki UI & Git backend |
| Raphael Mapper | `8003` | AST / contract parsing |
| Raphael RAG | `8002` | Vector search (used by curation) |
| Raphael Router | `8085` | Request routing |

### Wiki Write Flow

The `wiki_write` tool accepts `page` (relative path) and `content` (Markdown). It validates the path via `lint_wiki_path`, lints the Markdown (minimum 10 chars), base64-encodes the body, and executes a remote SSH command that creates directories, writes the file, stages it, and commits if the diff is non-empty. The SSH connection uses `SSH_KEY_PATH`, `SSH_USER`, and `WIKI_HOST` from `config.py`.

### Curation Guardrails

- **User-busy check** — `is_user_busy()` pauses curation if any active web tasks exist or the user was active within the last 20 seconds.
- **Cycle cap** — `MAX_CYCLES_PER_COMMIT = 2` prevents runaway synthesis loops.
- **Pending file limit** — The pending queue is capped at 50 files.
- **Remote page listing** — `_list_remote_pages` SSHes into `orin-nano` and runs `find` on `WIKI_REPO` to enumerate existing `.md` files up to 4 levels deep.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before prompting an LLM, improving factual grounding. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **SHA** | Secure Hash Algorithm — a unique identifier (hex string) for a specific Git commit. |
| **HEAD** | A Git pointer to the latest commit on the current branch. |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An automation tool that provisions and configures servers using YAML playbooks. |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper`. |
| **Scout & Surgeon** | Raphael's two-phase code-editing strategy: Scout (lightweight AST inspection) then Surgeon (targeted edits). |
| **WIKI_REPO** | The Git repository on `orin-nano

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:58 PM EST.*
