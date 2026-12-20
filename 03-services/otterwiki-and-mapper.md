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

The `curate_wiki` tool is the brain behind OtterWiki's content lifecycle. It operates as a background daemon with the following key behaviors:

- **Commit tracking:** Maintains a fingerprint of HEAD SHAs across all watched repos (`homelab-iac`, `lab-runner`, plus any `PROJECT.yaml`-bearing project under `SCAN_ROOTS`). When the fingerprint changes, it resets the cycle counter and queues changed files.
- **Pending file queue:** Up to 50 files are tracked in `~/.cache/raphael_wiki_state.json`. Each file is processed through at most 2 cycles per commit to avoid runaway loops.
- **User-awareness:** The daemon checks `is_user_busy()`—if Raphael has active web tasks or was recently active (within 20 seconds), curation pauses to avoid resource contention.
- **Remote page listing:** Before curating, the tool SSHes into `WIKI_HOST` and enumerates existing `.md` files (up to 4 levels deep) to avoid duplicates.
- **LLM selection:** `_wiki_planner.py` probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints, picking whichever is reachable first (preferring `agx-orin`).
- **RAG enrichment:** The planner queries the RAG service (`RAG_URL/search`) with top-k results to ground synthesized content in existing knowledge.

### `wiki_write` — Publishing Mechanism

The `wiki_write` tool handles page creation and updates:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints Markdown content (minimum 10 characters).
3. Base64-encodes the content and SSHes into the wiki host.
4. Creates directories, writes the file, stages it, and commits with author `Raphael <raphael@homelab.local>`.
5. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### Raphael Mapper — Deployment Details

| Setting | Value |
|---------|-------|
| Install directory | `/opt/raphael-mapper` |
| Python environment | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |
| Parser (Python) | `parsers/py_parser.py` via stdlib `ast` |

The mapper supports Python AST parsing and is designed to extend to additional languages. It exposes its analysis endpoints via FastAPI on port `8003`.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |

Both are accessible on the `192.168.1.116` LAN address. OtterWiki is fronted at `wiki.home` via DNS/reverse-proxy configuration elsewhere in the homelab.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — state: `enabled`, confirmed `running`
- **`raphael-mapper.service`** — state: `enabled`, confirmed `running`

These are declared in `profile_infra.yaml` under the `orin-nano` host profile, which serves as the authoritative service manifest for the node.

### Ansible Playbooks

- **Mapper deployment:** `~/homelab-iac/deploy_mapper.yml` provisions `/opt/raphael-mapper`, sets up the `venv`, configures the `raphael` system user, and installs the systemd unit.
- **Wiki deployment:** Managed through the same `homelab-iac` repository; the `WIKI_REPO` path is referenced in `wiki_write.py` and `wiki_manage.py` for Git operations.

### Curation Wiring

The `curate_wiki` daemon ties together multiple services:

1. **Git repos** → `_wiki_planner.py` detects changed files
2. **RAG service** (`raphael-rag`, port `8002`) → provides context hits
3. **LLM** (orin or z170n) → synthesizes page content
4. **SSH** → `wiki_write` publishes to OtterWiki's Git repo
5. **OtterWiki** (port `8080`) → serves the final Markdown

The `_wiki_glossary` module rebuilds cross-links and glossary anchors after each curation cycle, and `_wiki_architect` can optimize taxonomy when pages grow unwieldy.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **RAG** | Retrieval-Augmented Generation — querying a vector store for relevant context before LLM generation |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted remote command protocol used to write files to the wiki host |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **systemd** | Linux init system that manages service lifecycle (start, stop, enable on boot) |
| **Ansible** | Declarative automation tool used to deploy and configure services |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: Scout (analyze via mapper) then Surgeon (make targeted edits) |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **WIKI_REPO** | The Git repository path on the wiki host where Markdown pages are stored |
| **SCAN_ROOTS** | Directories the

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:25 PM EST.*
