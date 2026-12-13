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
- **SSH Access:** Pages are written over SSH using a dedicated key (`SSH_KEY_PATH`). The `wiki_write` tool base64-encodes Markdown content, pipes it to the remote host, and commits it with a message like `Raphael: update <page>`.
- **Linting:** Before publishing, `lint_wiki_path` validates the page slug (no spaces allowed) and `lint_markdown` enforces a minimum content length of 10 characters.

### Raphael Mapper Components

- **Install Directory:** `/opt/raphael-mapper` with an isolated Python `venv`
- **System User:** `raphael` — an unprivileged system account with `nologin` shell
- **Python Parser:** `parsers/py_parser.py` uses the stdlib `ast` module to extract imports, classes, functions, and call graphs from `.py` files
- **Web Contract Map:** Parses web API contracts for cross-service dependency analysis
- **Config Key Map:** Extracts configuration key references across source files

### Curation Pipeline (`curate_wiki`)

The `curate_wiki` tool orchestrates automated wiki maintenance:

1. **Discovery:** Scans `homelab-iac` and `lab-runner` repos for changed files since the last recorded SHA, plus discovers project repos via `PROJECT.yaml` manifests under `SCAN_ROOTS`
2. **RAG Enrichment:** Queries the RAG service (`raphael-rag` on port `8002`) for relevant context hits
3. **LLM Synthesis:** Picks an available LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL`) by health-checking `/health`, then synthesizes page content
4. **Publishing:** Calls `wiki_write` to commit the finished Markdown page
5. **State Tracking:** Persists state to `~/.cache/raphael_wiki_state.json` (paused flag, repo SHAs, pending files, last curated timestamps)

The curation daemon respects user activity — it pauses when the user has active tasks or was recently active (within 20 seconds).

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |

Both services are registered in `profile_infra.yaml` with `state: enabled`, ensuring they start on boot.

### Systemd Units

- **`otterwiki.service`** — Manages the OtterWiki web server process
- **`raphael-mapper.service`** — Manages the FastAPI mapper process

Both units are set to `enabled` state, meaning they activate at boot and restart on failure.

### Ansible Playbooks

- **Mapper:** Deployed via `~/homelab-iac/deploy_mapper.yml`, which sets up the `/opt/raphael-mapper` directory, creates the `raphael` system user, installs the Python venv, and configures the systemd unit.
- **OtterWiki:** Managed through the same `homelab-iac` repository's Ansible structure.

### Wiki Write Flow

The `wiki_write` tool executes a remote SSH command sequence:

1. `mkdir -p` ensures the target directory exists under `WIKI_REPO`
2. Base64-decoded content is written to the page file
3. Git config is set to `Raphael <raphael@homelab.local>`
4. `git add` stages the file; `git commit` runs only if there are staged changes (`git diff --cached --quiet` guard)
5. The tool returns a confirmation URL: `http://wiki.home/<page-path>`

### Key Environment Variables

| Variable | Purpose |
|----------|---------|
| `WIKI_REPO` | Remote path to the Git-backed wiki |
| `SSH_KEY_PATH` | SSH key for wiki host access |
| `SSH_USER` | SSH user for wiki host |
| `WIKI_HOST` | Hostname/IP of the wiki server |
| `MAPPER_PORT` | `8003` — mapper listen port |
| `ORIN_NANO_HOST` | `192.168.1.116` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure, used to analyze code without executing it |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before generating an LLM response |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **venv** | Python Virtual Environment — an isolated Python installation to avoid dependency conflicts |
| **SHA** | Secure Hash Algorithm — a unique identifier for a Git commit (e.g., `a1b2c3d`) |
| **TLA** | Three-Letter Acronym — shorthand abbreviations like AST, RAG, SSH |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: Scout inspects code cheaply via AST maps, Surgeon makes targeted edits |
| **Web Contract Map** | A structured representation of API endpoints and their request/response shapes across services |
| **Config Key Map** | An index of configuration keys referenced across source files, useful for auditing |
| **systemd** | Linux init system that manages service lifecycle (start, stop, restart, boot-time activation) |
| **Ansible** | Infrastructure-as-code tool for automating server configuration and deployment |
| **`nologin`** | A shell that denies interactive login, used for service accounts that shouldn't be accessed directly |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:34 AM EST.*
