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

The `curate_wiki` tool runs as a background daemon with the following workflow:

1. **Commit Detection** — `_refresh_pending_commits()` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git_head` against stored SHAs and collects changed files into a pending queue (capped at 50).
2. **LLM Selection** — `_pick_llm_url()` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), picking the first responsive endpoint.
3. **RAG Enrichment** — `query_rag()` sends the subject to the RAG service (`raphael-rag`, port `8002`) for contextual retrieval.
4. **Page Synthesis** — Source files are read (up to 4,500 chars, redacted), combined with RAG hits, and sent to the LLM for Markdown generation.
5. **Publishing** — `wiki_write` base64-encodes the content, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
6. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds the glossary page and linkifies terms across all pages.

State is persisted in `~/.cache/raphael_wiki_state.json`. The daemon respects a user-busy lock (`is_user_busy()`) and pauses curation when active tasks exist.

### Raphael Mapper — Parsers & Endpoints

| Parser | File | Extracts |
|--------|------|----------|
| Python | `parsers/py_parser.py` | AST via stdlib `ast` |
| Web Contracts | (contract map) | Routes, endpoints |
| Config Keys | (key map) | Config key/value pairs |

The service runs under an unprivileged `raphael` system user (`nologin`) with an isolated Python venv at `/opt/raphael-mapper`.

## Deployment & Wiring

### Ansible & Systemd

| Item | Detail |
|------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Install dir | `/opt/raphael-mapper` |
| System user | `raphael` (nologin) |
| OtterWiki unit | `otterwiki.service` |
| Mapper unit | `raphael-mapper.service` |

Both services are declared in `profile_infra.yaml` with `state: enabled`, ensuring they start on boot. The Ansible playbooks in `homelab-iac` handle initial provisioning, dependency installation, and systemd unit registration.

### Wiki Write Path

The `wiki_write` tool communicates over SSH using `SSH_KEY_PATH` and `SSH_USER` from config. The remote command sequence is:

1. `mkdir -p` the target directory inside `WIKI_REPO`
2. Decode base64 content and write to the `.md` file
3. `git add` and `git commit` (skipped if no diff)

The tool enforces path validation via `lint_wiki_path` (no spaces) and content linting via `lint_markdown` (minimum 10 characters).

### Network Ports on `orin-nano`

| Service | Port | Role |
|---------|------|------|
| OtterWiki | `8080` | Wiki UI & Git backend |
| Raphael Mapper | `8003` | AST / contract API |
| Raphael RAG | `8002` | Retrieval-augmented search |
| Raphael Router | `8085` | Request routing |
| Raphael TTS | `8880` | Text-to-speech |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground answers |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content from source material |
| **FastAPI** | A modern Python web framework used to build `raphael-mapper`'s REST API |
| **SSH** | Secure Shell — encrypted protocol used by `wiki_write` to remotely commit pages |
| **systemd** | Linux init system that manages service lifecycle (start, stop, enable on boot) |
| **Ansible** | Declarative automation tool used to deploy and configure services via playbooks |
| **venv** | Python virtual environment — an isolated directory for Python dependencies |
| **Scout & Surgeon** | Raphael's code-editing pattern: scout (mapper) gathers structure, surgeon (LLM) makes targeted edits |
| **Web Contract Map** | A structured summary of HTTP routes and endpoints extracted from source code |
| **Config Key Map** | A structured extraction of configuration keys and values from project files |
| **`PROJECT.yaml`** | A manifest file that declares a project's wiki pages, source files, and domain for curation |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores all Markdown pages |
| **`curate_wiki`** | The background tool that detects commits, synthesizes pages, and publishes them to OtterWiki |
| **`wiki_write`** | The tool that creates or updates a single Markdown page via SSH and Git commit |
| **`profile_infra.yaml`** | Inventory file declaring all services, ports, units, and their expected states |

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:06 AM EST.*
