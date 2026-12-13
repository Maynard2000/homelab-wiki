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
- **SSH Access:** Pages are written via `wiki_write`, which SSHes into `orin-nano`, base64-encodes the Markdown content, writes it to the correct path under `WIKI_REPO`, stages it with `git add`, and commits with a message like `Raphael: update <page>`. The SSH key is configured via `SSH_KEY_PATH` and user via `SSH_USER` in `config.py`.
- **Linting:** Before publishing, `lint_wiki_path` validates the page slug (no spaces allowed) and `lint_markdown` enforces a minimum of 10 characters.

### Raphael Mapper Components

- **Install Directory:** `/opt/raphael-mapper` with an isolated Python `venv`
- **System User:** `raphael` — an unprivileged system account with `nologin` shell
- **Python Parser:** `parsers/py_parser.py` using the stdlib `ast` module to extract imports, classes, functions, and call graphs from Python source files
- **Web Contract Map:** Parses web API contracts for cross-service dependency awareness
- **Config Key Map:** Extracts configuration key references across the codebase

### Curation Pipeline (`curate_wiki`)

The `curate_wiki` tool orchestrates automated wiki maintenance:

1. **Discovery:** Scans `homelab-iac` and `lab-runner` repos (plus any `PROJECT.yaml` manifests under `~/` and `~/projects/`) for changed files since the last recorded SHA
2. **RAG Enrichment:** Queries the RAG service (`raphael-rag` on port `8002`) for relevant context hits
3. **LLM Synthesis:** Picks a healthy LLM endpoint (`agx-orin` or `z170n`) via health-check, then synthesizes wiki content
4. **Publishing:** Calls `wiki_write` to commit pages over SSH
5. **State Tracking:** Persists curation state to `~/.cache/raphael_wiki_state.json`, including paused status, repo SHAs, pending files, and last-curated timestamps

The tool supports actions: `curate`, `status`, `step`, `reorganize`, `pause`, `resume`, and `prune`. It respects a user-busy check — if the user has active tasks or was active within the last 20 seconds, curation yields.

## Deployment & Wiring

### Ansible & Systemd

Both services are declared in `profile_infra.yaml` and deployed via Ansible:

| Item | OtterWiki | Raphael Mapper |
|------|-----------|----------------|
| Playbook | (infra profile) | `deploy_mapper.yml` |
| Unit state | `enabled` | `enabled` |
| Detected state | `running` | `running` |

The `raphael-mapper` playbook lives at `~/homelab-iac/deploy_mapper.yml` and provisions the `/opt/raphael-mapper` directory, creates the `raphael` system user, sets up the Python venv, and installs the `raphael-mapper.service` systemd unit.

### Port Map (orin-nano)

| Port | Service | Role |
|------|---------|------|
| `8001` | `raphael-stt` | Speech-to-text |
| `8002` | `raphael-rag` | RAG search |
| `8003` | `raphael-mapper` | AST/code mapping |
| `8080` | `otterwiki` | Wiki web UI |
| `8085` | `raphael-router` | Request routing |
| `8880` | `raphael-tts` | Text-to-speech |

### Wiki Write Flow

1. `wiki_write` receives `page` (relative path) and `content` (Markdown)
2. Path is linted via `lint_wiki_path`; content via `lint_markdown`
3. Content is base64-encoded, sent over SSH to `orin-nano`
4. Remote command: `mkdir -p` → decode → write → `git add` → `git commit`
5. Returns confirmation: `Published <page> -> http://wiki.home/<slug>`

### Key Config Variables

- `WIKI_REPO` — absolute path to the Git-backed wiki root on `orin-nano`
- `SSH_KEY_PATH` / `SSH_USER` / `WIKI_HOST` — SSH credentials for remote writes
- `ORIN_LLM_URL` / `Z170N_LLM_URL` — LLM endpoints used by the curation pipeline
- `RAG_URL` — RAG service endpoint for knowledge retrieval
- `MAPPER_PORT` — set to `8003` for the mapper service
- `ORIN_NANO_HOST` — set to `192.168.1.116`

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code produced by parsing. Used here to extract functions, classes, and imports without reading full files. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into an LLM prompt to ground responses in real data. |
| **TLA** | Three-Letter Acronym — shorthand terms like AST, RAG, SSH used as compact labels for concepts. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution; used by `wiki_write` to commit pages on `orin-nano`. |
| **venv** | Python Virtual Environment — an isolated Python installation directory preventing dependency conflicts between projects. |
| **systemd** | Linux init and service manager; handles starting, stopping, and auto-restarting services at boot. |
| **Ansible** | Declarative IT automation tool; playbooks (YAML) describe desired server state and enforce it idempotently. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" inspects code via AST maps (low token

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:00 AM EST.*
