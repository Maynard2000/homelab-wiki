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

### OtterWiki Components

- **Web Interface:** Serves rendered Markdown at `http://wiki.home` on port `8080`.
- **Git Backend:** All pages stored in `WIKI_REPO` on the server. Every write is committed with author `Raphael <raphael@homelab.local>`.
- **`wiki_write` tool:** Accepts a `page` path and `content` string, base64-encodes the body, SSHes into `orin-nano`, writes the file, and runs `git add` + `git commit`. Returns a confirmation with the published URL.
- **`curate_wiki` tool:** Orchestrates the full curation loop. It tracks repo HEAD SHAs, diffs changed files, queries RAG for context, calls an LLM to synthesize content, and publishes via `wiki_write`. State is persisted in `~/.cache/raphael_wiki_state.json`. Supports actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, `prune`.

### Raphael Mapper Components

- **Install Directory:** `/opt/raphael-mapper` with an isolated Python `venv`.
- **System User:** `raphael`—an unprivileged system account with `nologin` shell.
- **Python Parser:** `parsers/py_parser.py` using the stdlib `ast` module to extract imports, classes, functions, and call graphs from Python source.
- **Web Contract Map & Config Key Map:** Additional parsers that extract API contracts and configuration key references from source files.
- **Ansible Playbook:** `~/homelab-iac/deploy_mapper.yml` handles deployment.

### Curation Pipeline Detail

The `curate_wiki` planner (`_wiki_planner.py`) scans these roots for `PROJECT.yaml` manifests:

- `~/homelab-iac`
- `~/lab-runner`
- `~/projects` (and any subdirectory under `$HOME` with a `PROJECT.yaml`)

It picks an LLM endpoint by health-checking `ORIN_LLM_URL` (agx-orin) first, falling back to `Z170N_LLM_URL` (z170n). RAG context is pulled from `RAG_URL` (raphael-rag on port `8002`). A commit fingerprint (SHA-1 of all repo HEADs) resets the cycle counter, allowing up to 2 curation cycles per commit before pausing.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |

Both bind on `orin-nano` (`192.168.1.116`). OtterWiki is reachable at `http://wiki.home` via DNS/reverse-proxy. The mapper is consumed internally by Raphael's tool chain.

### Systemd Units

Both services run as systemd units:

- **`otterwiki.service`** — starts the OtterWiki web server on boot.
- **`raphael-mapper.service`** — starts the FastAPI app (likely via `uvicorn`) on boot.

Both are `enabled` and `running` per `profile_infra.yaml`.

### Ansible Playbooks

- **Mapper deployment:** `~/homelab-iac/deploy_mapper.yml` provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the venv, and installs the systemd unit.
- **OtterWiki deployment:** Managed through the same `homelab-iac` repo structure.

### Wiki Write Flow

1. `wiki_write` receives `page` and `content` arguments.
2. Content is linted (minimum 10 chars, valid Markdown).
3. Body is base64-encoded and sent via SSH to `orin-nano`.
4. Remote command: `mkdir -p` for subdirectories, decode and write file, `git add`, `git commit`.
5. Returns published URL: `http://wiki.home/<page_path>`.

### Related Services on `orin-nano`

The mapper and wiki sit alongside other Raphael services: `raphael-rag` (port `8002`), `raphael-router` (port `8085`), `raphael-tts` (port `8880`), `raphael-stt` (port `8001`), and `qdrant` (port `6333`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree—a structured tree representation of source code produced by parsing. Used here to extract classes, functions, and imports without reading raw files. |
| **RAG** | Retrieval-Augmented Generation—fetching relevant documents from a vector store to provide context to an LLM before generating a response. |
| **SSH** | Secure Shell—encrypted remote login protocol used to execute commands on `orin-nano`. |
| **venv** | Python virtual environment—an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux. Units define how services start, stop, and restart. |
| **FastAPI** | A modern Python web framework for building APIs, used by `raphael-mapper`. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" inspects code via the mapper, "Surgeon" makes targeted edits based on that intelligence. |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where all OtterWiki Markdown pages are stored and versioned. |
| **Commit fingerprint** | A SHA-1 hash of all tracked repo HEAD SHAs, used by `curate_wiki` to

---
*Curated by Raphael from Git + RAG on 2026-12-13 10:36 PM EST.*
