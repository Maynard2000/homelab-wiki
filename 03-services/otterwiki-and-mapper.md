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

The `curate_wiki` tool is the brain behind OtterWiki. It operates as a background daemon with these key behaviors:

- **Commit scanning:** Tracks `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` (`~/`, `~/projects/`) that contains a `PROJECT.yaml`. It records the HEAD SHA per repo and diffs against the last known SHA to find changed files.
- **Pending queue:** Up to 50 files are queued in `pending_files`. A fingerprint (SHA-1 of all HEADs) resets the cycle counter when new commits land.
- **LLM synthesis:** The planner (`_wiki_planner.py`) picks an available LLM endpoint—preferring `ORIN_LLM_URL` (agx-orin), falling back to `Z170N_LLM_URL` (z170n)—and queries RAG (`raphael-rag` on port `8002`) for context before generating page content.
- **Publishing:** `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
- **State persistence:** All curation state lives in `~/.cache/raphael_wiki_state.json` (paused flag, pending files, last curated map, cursor, repo SHAs).
- **User-awareness:** The daemon pauses curation when the user is actively chatting (`is_user_busy()` checks for in-flight web tasks or recent activity within 20 seconds).

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper is fully stateless—it receives a repo path or file content, parses it, and returns structured JSON. No database, no persistence.

## Deployment & Wiring

### Ansible Playbooks

| Service | Playbook | Role |
|---------|----------|------|
| Raphael Mapper | `homelab-iac/deploy_mapper.yml` | Installs venv, copies code, enables unit |
| OtterWiki | Managed via `homelab-iac` | Provisions service, configures Git repo |

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — runs on port `8080`, state `enabled`.
- **`raphael-mapper.service`** — runs on port `8003`, state `enabled`.

### Network & Ports

OtterWiki is reachable at `http://wiki.home:8080` (typically fronted by a reverse proxy mapping `wiki.home` to port 8080). The mapper is accessed internally at `http://orin-nano:8003` by Raphael's tool chain during code analysis sessions.

### Wiki Write Flow (SSH)

The `wiki_write` tool executes a remote command sequence over SSH:

1. `mkdir -p` the target directory inside `WIKI_REPO`
2. Decode base64 content and write the `.md` file
3. `git add` the file
4. `git commit` with message `Raphael: update <page>` (skipped if no diff)

This keeps the wiki repo clean and atomic—every page edit is a single Git commit.

### Curation Cycle Limits

The `curate_wiki` daemon enforces `MAX_CYCLES_PER_COMMIT = 2`, meaning it will process at most two synthesis passes per new commit fingerprint before waiting for the next batch of changes. This prevents runaway LLM usage during large multi-file pushes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM responses |
| **LLM** | Large Language Model — the AI model used to synthesize wiki page content |
| **SSH** | Secure Shell — encrypted remote login protocol used to write files to `orin-nano` |
| **venv** | Python virtual environment — an isolated directory with its own Python packages |
| **HEAD** | Git pointer to the latest commit on the current branch |
| **SHA** | Secure Hash Algorithm — a cryptographic hash used here as a Git commit identifier |
| **systemd** | Linux init system that manages services (start, stop, enable on boot) |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (mapper queries for structure) then Surgeon (targeted edits) |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads in a web service |
| **Config Key Map** | A structured summary of configuration keys and their values across config files |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores all Markdown pages |
| **`PROJECT.yaml`** | A manifest file in a repo that declares which wiki pages should be auto-curated |
| **Fingerprint** | A SHA-1 hash of all tracked repo HEADs, used to detect when new commits arrive |

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:16 PM EST.*
