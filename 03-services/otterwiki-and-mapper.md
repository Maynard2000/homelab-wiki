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

### Raphael Mapper Details

| Setting | Value |
|---------|-------|
| Install directory | `/opt/raphael-mapper` |
| Python environment | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Ansible playbook | `homelab-iac/deploy_mapper.yml` |

The mapper supports multiple parsers. The Python parser (`parsers/py_parser.py`) uses the stdlib `ast` module to extract classes, functions, imports, and call relationships from `.py` files. Additional parsers handle web contracts and config key maps.

### OtterWiki Curation Pipeline

The `curate_wiki` tool is the automation engine behind the wiki. Its key components:

| Module | Role |
|--------|------|
| `_wiki_planner.py` | Discovers repos, diffs commits, queries RAG |
| `_wiki_architect.py` | Loads manifest, optimizes page taxonomy |
| `_wiki_glossary.py` | Linkifies markdown, rebuilds glossary |
| `wiki_write.py` | Publishes pages over SSH to `WIKI_REPO` |

**Discovery:** `_wiki_planner.py` scans `SCAN_ROOTS` (`~/` and `~/projects`) for directories containing a `PROJECT.yaml` with a `.git` folder. It records each repo's `HEAD` SHA and diffs against the last known SHA to find changed files.

**LLM Selection:** `_pick_llm_url()` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) at their `/health` endpoints, selecting whichever responds first. This provides automatic failover between two LLM backends.

**RAG Integration:** `query_rag()` sends a POST to `RAG_URL/search` with a query and `top_k`, returning relevant document chunks to ground wiki synthesis in existing knowledge.

**State Management:** `curate_wiki` persists state to `~/.cache/raphael_wiki_state.json`, tracking `pending_files`, `repo_shas`, `commit_fingerprint`, and a `cycles_this_commit` counter (capped at `MAX_CYCLES_PER_COMMIT = 2`). A `commit_fingerprint` (SHA-1 of all repo HEADs) resets the cycle counter when new commits arrive.

**User-Awareness:** `is_user_busy()` checks whether Raphael has active web tasks or was recently active (within 20 seconds), pausing curation to avoid competing for resources during interactive sessions.

### wiki_write Tool

`wiki_write` accepts a `page` path and `content` string. It:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints the markdown body via `lint_markdown` (minimum 10 characters).
3. Base64-encodes the content and SSHes into the wiki host.
4. Creates directories, writes the file, stages it, and commits as `"Raphael: update <page>"`.
5. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both bind on `orin-nano` (`192.168.1.116`). OtterWiki is reachable at `http://wiki.home` via DNS. The mapper is consumed internally by Raphael's tool chain.

### Systemd Units

Both services run as systemd units on `orin-nano`:

- **`otterwiki.service`** — state: `enabled`, confirmed `running`.
- **`raphael-mapper.service`** — state: `enabled`, confirmed `running`. Runs under the unprivileged `raphael` system user with `nologin` shell.

### Ansible Playbooks

Deployment is managed from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, sets up the isolated Python venv, installs the systemd unit, and starts the service.
- OtterWiki deployment follows the same Ansible pattern from `homelab-iac`.

### Curation Workflow

The full automated documentation flow:

1. A commit lands in a tracked repo (detected via `PROJECT.yaml` + `.git`).
2. `_wiki_planner.py` diffs `HEAD` against the stored SHA, collecting changed files.
3. For each changed file, the planner reads content (redacted, max 4500 chars), queries RAG for context, and synthesizes a wiki page via the selected LLM.
4. `_wiki_architect.py` optimizes the page taxonomy (slug placement).
5. `_wiki_glossary.py` adds cross-links and rebuilds the glossary.
6. `wiki_write` publishes the page to `WIKI_REPO` over SSH and commits it to Git.
7. The home page is updated with a timestamp and links to changed pages.

The `curate_wiki` tool supports actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, and `prune`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before asking an LLM to generate a response, grounding output in real data. |
| **SHA** | Secure Hash Algorithm — here, a Git commit identifier (hex string) used to detect new changes since the last scan. |
| **venv** | Python Virtual Environment — an isolated directory containing a Python installation and packages, preventing

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:29 AM EST.*
