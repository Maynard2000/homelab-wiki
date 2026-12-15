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

The `curate_wiki` tool orchestrates an automated documentation loop:

1. **Commit detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It records each repo's `HEAD` SHA and diffs against the last known SHA to find changed files.
2. **Page planning** — `_wiki_planner.py` discovers project manifests, reads source files (up to 4,500 chars each, redacted), queries the RAG service for context, and synthesizes a subject/slug for each wiki page.
3. **LLM selection** — `_pick_llm_url` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), picking whichever is reachable.
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **State tracking** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, and a commit fingerprint. Cycles are capped at `MAX_CYCLES_PER_COMMIT = 2` per commit to avoid runaway loops.

The tool also supports `status`, `glossary`, `reorganize`, `pause`, `resume`, and `prune` actions, and respects a user-busy lock (`is_user_busy`) to avoid competing with interactive sessions.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper exposes its API on port `8003` and is designed to be stateless—each request parses the target repository fresh, returning structured data without persistent storage.

## Deployment & Wiring

### Ansible Playbooks

| Service | Playbook | Target |
|---------|----------|--------|
| Raphael Mapper | `deploy_mapper.yml` | `orin-nano` |
| OtterWiki | (managed in `homelab-iac`) | `orin-nano` |

The mapper playbook (`~/homelab-iac/deploy_mapper.yml`) provisions the `/opt/raphael-mapper` directory, creates the `raphael` system user, sets up the Python virtual environment, and installs the systemd unit.

### Systemd Units

Both services use standard systemd units:

- **`otterwiki.service`** — runs the OtterWiki application on port `8080`, state `enabled`.
- **`raphael-mapper.service`** — runs the FastAPI app on port `8003`, state `enabled`.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

OtterWiki is reachable at `http://wiki.home` (DNS-resolved). The mapper is accessed internally by Raphael's tooling via `localhost:8003` or the host IP.

### SSH Publishing Path

`wiki_write` connects to `orin-nano` using the SSH key at `SSH_KEY_PATH` as `SSH_USER`, targeting `WIKI_HOST`. The remote command creates directories, decodes the base64 payload, writes the Markdown file, stages it, and commits—only if the diff is non-empty (`git diff --cached --quiet`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **SHA** | Secure Hash Algorithm — here refers to a Git commit hash (e.g., `a1b2c3d`) uniquely identifying a repository state. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into an LLM prompt for better accuracy. |
| **LLM** | Large Language Model — the AI model (e.g., running on agx-orin or z170n) used to synthesize wiki content from source code. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool for configuring servers; playbooks (YAML files) describe desired state and are idempotently applied. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" queries the mapper for a compact structural summary, then "Surgeon" makes targeted edits—avoiding full-file reads. |
| **Web Contract Map** | A structured summary of HTTP endpoints, methods, and expected payloads extracted from source code. |
| **Config Key Map** | A structured summary of configuration keys, their sources, and default values found across a project. |
| **`PROJECT.yaml`** | A manifest file in a repository that declares its wiki pages, source files, and domain—used by `curate_wiki` for auto-discovery. |
| **`WIKI

---
*Curated by Raphael from Git + RAG on 2026-12-15 06:11 AM EST.*
