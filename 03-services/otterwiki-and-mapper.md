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

The `curate_wiki` tool orchestrates a multi-step pipeline:

1. **Commit detection** — `_refresh_pending_commits()` scans `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` (`~/`, `~/projects/`) that contains a `PROJECT.yaml`. It compares `git_head` against stored SHAs and collects changed files into a pending queue (capped at 50).
2. **LLM synthesis** — `_wiki_planner.py` selects an available LLM endpoint (preferring `ORIN_LLM_URL` on `agx-orin`, falling back to `Z170N_LLM_URL` on `z170n`), reads source files (up to 4 500 chars each, redacted), queries the RAG service for context, and generates Markdown.
3. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
4. **Glossary & cross-links** — `_wiki_glossary.py` rebuilds a glossary and linkifies terms across pages.

State is persisted to `~/.cache/raphael_wiki_state.json`. The curation loop respects a user-busy check (`is_user_busy()`) and caps at `MAX_CYCLES_PER_COMMIT = 2` to avoid runaway generation.

### Raphael Mapper — Parsers & Endpoints

| Parser | Source File | Extracts |
|--------|-------------|----------|
| Python | `parsers/py_parser.py` | AST via stdlib `ast` |
| Web Contract | (contract checks) | API routes, schemas |
| Config Key Map | (config parser) | Key-value structures |

The mapper runs under a dedicated unprivileged system user `raphael` (`nologin` shell), installed in `/opt/raphael-mapper` with an isolated Python `venv`.

## Deployment & Wiring

### Ansible Playbooks

| Service | Playbook | Target |
|---------|----------|--------|
| Raphael Mapper | `~/homelab-iac/deploy_mapper.yml` | `orin-nano` |
| OtterWiki | (managed in `homelab-iac`) | `orin-nano` |

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` so they start on boot. The mapper runs as the `raphael` system user for security isolation.

### Network & Ports

- **OtterWiki** listens on `8080` and is reachable at `http://wiki.home`.
- **Raphael Mapper** listens on `8003` and is queried internally by Raphael's tool chain.
- Both are on `orin-nano` (`192.168.1.116`), alongside other services: `raphael-router` (`8085`), `raphael-tts` (`8880`), `raphael-stt` (`8001`), `raphael-rag` (`8002`), `qdrant` (`6333`), and `nfs-server` (`2049`).

### SSH Publishing Path

`wiki_write` uses `run_wiki_ssh()` with a 15-second timeout. The remote command creates directories, decodes base64 content, stages the file, and commits only if the diff is non-empty—avoiding spurious commits.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the mapper's HTTP endpoints. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; `.service` units define how daemons start, stop, and restart. |
| **Ansible** | An automation tool that provisions and configures servers using YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store before asking an LLM to generate an answer, improving accuracy. |
| **LLM** | Large Language Model — the AI model (e.g., running on `agx-orin` or `z170n`) that synthesizes wiki content from source code and RAG context. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: the "Scout" phase uses the mapper to gather compact structural summaries; the "Surgeon" phase applies targeted edits based on those summaries. |
| **Web Contract Map** | A structured summary of an API's routes, methods, and schemas, extracted automatically from source code. |
| **Config Key Map** | A structured extraction of configuration key-value pairs from config files, enabling quick reference without reading raw files. |
| **`PROJECT.yaml`** | A manifest file in a repository that declares project metadata, wiki page slugs, and source files to scan for documentation. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages. |
| **`nologin`** | A shell that denies interactive login, used for service accounts that should never be accessed directly. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:00 AM EST.*
