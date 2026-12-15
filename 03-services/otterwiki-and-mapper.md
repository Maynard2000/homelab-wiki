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

Both units are set to `enabled` (start on boot) and confirmed `running` in the `profile_infra.yaml` detected-services inventory.

### OtterWiki — Curation Pipeline

The `curate_wiki` tool orchestrates a multi-stage pipeline:

1. **Commit detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It records each repo's `HEAD` SHA and diffs against the last known SHA to find changed files.
2. **File queuing** — Changed files are merged into a `pending_files` list (capped at 50). A commit fingerprint (SHA-1 of all HEADs) resets a per-commit cycle counter (`MAX_CYCLES_PER_COMMIT = 2`).
3. **LLM synthesis** — `_wiki_planner` picks a healthy LLM endpoint (tries `ORIN_LLM_URL` first, falls back to `Z170N_LLM_URL`), reads source files via `read_safe` (redacted, truncated at 4500 chars), and queries the RAG service (`raphael-rag` on port `8002`) for contextual hits.
4. **Publishing** — `wiki_write` base64-encodes the Markdown body, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & cross-links** — `_wiki_glossary` rebuilds a glossary page and linkifies terms across all pages. `_wiki_architect` can optimize taxonomy via `optimize_taxonomy`.

State persists in `~/.cache/raphael_wiki_state.json` (pending files, last-curated map, cursor position, pause flag).

### Raphael Mapper — Parsers & Endpoints

| Parser | Source | Extracts |
|--------|--------|----------|
| Python | `parsers/py_parser.py` (stdlib `ast`) | Imports, classes, functions, call graphs |
| Web Contract | Built-in | Route definitions, request/response shapes |
| Config Key Map | Built-in | Configuration keys and their values |

The mapper runs under an unprivileged system user `raphael` (`nologin` shell) with an isolated Python `venv` at `/opt/raphael-mapper`.

## Deployment & Wiring

### Ansible Playbooks

| Component | Playbook | Target |
|-----------|----------|--------|
| Raphael Mapper | `deploy_mapper.yml` | `orin-nano` |
| OtterWiki | Managed via `homelab-iac` | `orin-nano` |

The mapper playbook installs the venv, copies source to `/opt/raphael-mapper`, creates the `raphael` system user, and enables the systemd unit.

### Systemd Units

Both services use standard systemd units:

- **`otterwiki.service`** — listens on `8080`, state `enabled` and `running`.
- **`raphael-mapper.service`** — listens on `8003`, state `enabled` and `running`.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |
| Raphael RAG | `8002` | HTTP (internal) |

OtterWiki is reachable at `http://wiki.home` (DNS-resolved). The mapper is internal-only, consumed by Raphael's tool layer. The RAG service (`raphael-rag`, port `8002`) is queried by the curation pipeline for contextual retrieval.

### SSH Publishing Flow

`wiki_write` uses `run_wiki_ssh` with a dedicated SSH key (`SSH_KEY_PATH`) and user (`SSH_USER`) to execute a remote command sequence: `mkdir -p` for the page directory, base64-decode the content into the target path, then `git add` and `git commit`. The timeout is 15 seconds. Page paths are validated by `lint_wiki_path` (no spaces allowed) and content by `lint_markdown` (minimum 10 characters).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis. |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper`. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages. |
| **SHA** | Secure Hash Algorithm — here used for Git commit identifiers (SHA-1 hashes). |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation. |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content. |
| **systemd** | The init system and service manager on Linux; manages `otterwiki.service` and `raphael-mapper.service`. |
| **Ansible** | An automation tool for configuration management and application deployment. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" inspects code via the mapper, "Surgeon" makes targeted edits. |
| **Web Contract Map** | A structured summary of API routes, methods, and request/response shapes. |
| **Config Key Map** | A structured summary of configuration keys and their current values. |
| **HEAD** | A Git pointer to the latest commit on the current branch. |
| **slug** | A URL-friendly identifier for a wiki page (e.g., `services/voice-stt-tts.md`). |
| **glossary** | An auto-generated page defining acronyms and terms used across the wiki. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:17 AM EST.*
