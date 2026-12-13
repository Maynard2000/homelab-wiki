# OtterWiki & AST Repo Mapper

## Purpose & Architecture

Two services power the homelab's knowledge and code-intelligence layers: **OtterWiki** serves as the human-readable documentation hub at `http://wiki.home`, while **`raphael-mapper`** is a stateless FastAPI microservice that parses source repositories into Abstract Syntax Trees (AST), Web Contract Maps, and Config Key Maps on the fly.

OtterWiki provides a version-controlled Markdown wiki that Raphael curates automatically. Pages are committed to a Git repository and served via OtterWiki's built-in web server. The `curate_wiki` tool discovers new subjects from Git diffs and RAG hits, synthesizes content using an LLM, and publishes pages via `wiki_write` over SSH.

`raphael-mapper` enables Raphael's **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files. It parses Python source via the stdlib `ast` module, producing structured representations of imports, classes, functions, and call graphs. This dramatically reduces context-window consumption during code analysis tasks.

Both services run on `orin-nano` and are managed via Ansible playbooks with systemd units for automatic restart and boot-time activation.

## Configuration & Components

### Service Inventory

| Service | Host (`IP`) | Port | Unit |
|---------|-------------|------|------|
| OtterWiki | `orin-nano` (`192.168.1.116`) | `8080` | `otterwiki.service` |
| Raphael Mapper | `orin-nano` (`192.168.1.116`) | `8003` | `raphael-mapper.service` |

### OtterWiki Components

- **Web Interface:** Serves Markdown pages at `http://wiki.home` on port `8080`
- **Git Backend:** Pages stored in a Git repository (`WIKI_REPO`), committed with author `Raphael <raphael@homelab.local>`
- **SSH Access:** Pages are written via `wiki_write`, which SSHes into `orin-nano`, base64-encodes the Markdown content, writes it to the correct path under `WIKI_REPO`, stages it, and commits with the message `Raphael: update <page>`. The SSH key is configured via `SSH_KEY_PATH` and user via `SSH_USER` in `config.py`.
- **Linting:** Before publishing, `lint_wiki_path` validates the page slug (no spaces allowed) and `lint_markdown` enforces a minimum of 10 characters in the body.

### Raphael Mapper Components

- **Install Directory:** `/opt/raphael-mapper` with an isolated Python `venv`
- **System User:** `raphael` — an unprivileged system account with `nologin` shell
- **Python Parser:** `parsers/py_parser.py` uses the stdlib `ast` module to extract imports, classes, functions, and call graphs from `.py` files
- **Web Contract Map:** Parses web API contracts (routes, methods, payloads)
- **Config Key Map:** Extracts configuration key references from source
- **API:** FastAPI application served on port `8003`

### Curation Pipeline (`curate_wiki`)

The `curate_wiki` tool orchestrates automated wiki maintenance:

1. **Discovery:** Scans `homelab-iac` and `lab-runner` repos (plus any `PROJECT.yaml` manifests under `SCAN_ROOTS`) for changed files since the last recorded SHA
2. **RAG Enrichment:** Queries the RAG service (`raphael-rag` on port `8002`) for contextual hits related to each subject
3. **LLM Synthesis:** Picks an available LLM endpoint (`agx-orin` or `z170n`) via health check, then synthesizes page content
4. **Publishing:** Calls `wiki_write` to commit the finished Markdown page
5. **State Tracking:** Persists curation state (pending files, repo SHAs, last curated timestamps) to `~/.cache/raphael_wiki_state.json`
6. **User-Aware Scheduling:** Pauses curation when the user is actively interacting with Raphael (checks `web.TASKS` and a 20-second idle window)

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |
| Raphael RAG | `8002` | HTTP |
| Raphael Router | `8085` | HTTP |

All services bind to `orin-nano` (`192.168.1.116`). The wiki is accessible at `http://wiki.home` (resolved via local DNS or reverse proxy).

### Systemd Units

Both services are configured as `enabled` systemd units, ensuring they start on boot and restart on failure:

- **`otterwiki.service`** — Runs the OtterWiki web server on port `8080`
- **`raphael-mapper.service`** — Runs the FastAPI app from `/opt/raphael-mapper` under the `raphael` system user on port `8003`

### Ansible Playbooks

- **Mapper deployment:** `~/homelab-iac/deploy_mapper.yml` provisions the `/opt/raphael-mapper` directory, creates the `raphael` system user, sets up the Python `venv`, installs dependencies, and configures the systemd unit.
- **Profile infrastructure:** `profile_infra.yaml` declares both services with their ports, unit names, and `state: enabled`, serving as the source of truth for service inventory.

### Wiki Write Flow

```
Raphael (LLM) → wiki_write tool
  → lint_wiki_path (validate slug)
  → lint_markdown (min 10 chars)
  → base64 encode content
  → SSH to orin-nano
  → mkdir -p + write file
  → git add + git commit
  → OtterWiki serves updated page
```

The `wiki_write` tool accepts `page` (relative path like `services/otterwiki.md`) and `content` (Markdown text). It returns a confirmation string with the published URL.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code produced by parsing. Each node represents a construct (function, class, import). |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store before asking an LLM to generate an answer, grounding responses in real data. |
| **LLM** | Large Language Model — the AI model (e.g., running on `agx-orin` or `z170n`) that synthesizes wiki content from source material. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution; used here to write wiki pages to `orin-nano`. |
| **SHA** | Secure Hash Algorithm — a git commit identifier (hex string) used to track which changes have already been curated. |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper` to expose parsing endpoints. |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An automation tool that provisions and configures servers using YAML playbooks. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" inspects code via AST maps, "Surgeon" makes targeted edits. |
| **Web Contract Map** | A structured summary of API routes, methods, and expected payloads extracted from source code. |
| **Config Key Map** | A structured extraction of configuration variable

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:20 PM EST.*
