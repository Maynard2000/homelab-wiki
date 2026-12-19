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

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with these key behaviors:

- **Commit tracking:** Maintains a fingerprint of HEAD SHAs across `homelab-iac`, `lab-runner`, and any discovered project repos. When the fingerprint changes, it resets the cycle counter and queues new files.
- **Repo discovery:** Scans `~/` and `~/projects/` for directories containing a `PROJECT.yaml` manifest. Archived projects are skipped. Each manifest can declare pages with slugs, titles, RAG queries, and source files.
- **LLM selection:** Probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints, picking whichever is reachable first.
- **RAG integration:** Queries the RAG service (`raphael-rag` on port `8002`) for contextual hits to ground synthesized pages.
- **State persistence:** Saves curation state to `~/.cache/raphael_wiki_state.json`, tracking pending files, last-curated timestamps, and pause/resume flags.
- **User-awareness:** Defers curation when the user is actively interacting with Raphael (checks active web tasks and a 20-second idle window).

### `wiki_write` — Publishing Tool

The `wiki_write` tool handles page creation and updates:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints the Markdown content (minimum 10 characters).
3. Base64-encodes the content and SSHes into `orin-nano`.
4. Creates directories, writes the file, stages it, and commits with author `Raphael <raphael@homelab.local>`.
5. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### `raphael-mapper` — Deployment Details

| Setting | Value |
|---------|-------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (nologin) |
| Ansible playbook | `deploy_mapper.yml` |
| Parser | Python via stdlib `ast` |

The mapper runs under an unprivileged `nologin` system account for security isolation. It is deployed entirely through the Ansible playbook `~/homelab-iac/deploy_mapper.yml`.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |
| Raphael RAG | `8002` | HTTP |

OtterWiki is reachable at `http://wiki.home` (resolved via local DNS). The mapper is accessed internally by Raphael's tool layer at `localhost:8003` on `orin-nano`.

### Systemd Units

Both services use systemd units configured as `enabled` in `profile_infra.yaml`:

- **`otterwiki.service`** — Starts on boot, serves the wiki on port `8080`.
- **`raphael-mapper.service`** — Starts on boot, serves the FastAPI app on port `8003`.

### Ansible Playbooks

- **Mapper:** `~/homelab-iac/deploy_mapper.yml` handles installation to `/opt/raphael-mapper`, venv creation, systemd unit setup, and service enablement.
- **Wiki curation:** Not Ansible-managed; runs as part of the `lab-runner` tool suite via `curate_wiki`.

### Data Flow

```
Git commits → curate_wiki detects changes
  → queries RAG (port 8002) for context
  → synthesizes page via LLM
  → wiki_write publishes via SSH to WIKI_REPO
  → OtterWiki serves at http://wiki.home
```

For code intelligence:

```
Raphael tool call → raphael-mapper (port 8003)
  → parses repo AST/contracts
  → returns structured summary (~1.5k–3k tokens)
  → Raphael uses summary for targeted edits
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground outputs |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **FastAPI** | A modern Python web framework for building APIs |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **systemd** | Linux init system that manages services (start/stop/enable) |
| **SSH** | Secure Shell — encrypted remote access protocol used to write wiki files |
| **Ansible** | Infrastructure-as-code tool for automating server configuration |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (map/understand) then Surgeon (targeted edit) |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores Markdown pages |
| **nologin** | A shell that prevents interactive login, used for service accounts |
| **HEAD** | The latest commit in a Git branch |
| **fingerprint** | A hash of all tracked repo HEADs, used to detect when new commits arrive |

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:26 PM EST.*
