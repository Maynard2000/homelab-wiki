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

### OtterWiki — Curation Pipeline

The `curate_wiki` tool is the brain behind OtterWiki. It operates as a background daemon with these key behaviors:

- **Commit tracking:** Maintains a fingerprint of HEAD SHAs across all watched repos (`homelab-iac`, `lab-runner`, and any `PROJECT.yaml`-bearing project under `SCAN_ROOTS`). When a new fingerprint is detected, it resets the cycle counter and queues changed files.
- **Pending file queue:** Up to 50 files are tracked in `~/.cache/raphael_wiki_state.json`. Each file is mapped to a wiki slug via `PROJECT.yaml` page definitions or auto-discovered from repo structure.
- **LLM synthesis:** The planner (`_wiki_planner.py`) picks an available LLM endpoint—preferring `agx-orin` (`ORIN_LLM_URL`), falling back to `z170n` (`Z170N_LLM_URL`)—and queries the RAG service (`RAG_URL`) for contextual hits before generating page content.
- **User-awareness:** The daemon pauses curation when the user is actively interacting with Raphael (checked via `web.TASKS` and a 20-second idle window) to avoid resource contention.
- **Publishing:** The `wiki_write` tool base64-encodes Markdown content, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits it with author `Raphael <raphael@homelab.local>`.

### Raphael Mapper — Deployment Details

| Setting | Value |
|---------|-------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (nologin) |
| Ansible playbook | `deploy_mapper.yml` |
| Parser (Python) | `parsers/py_parser.py` via stdlib `ast` |

The mapper is fully stateless—it receives a repo path or file content, parses it, and returns structured JSON. No database, no persistence.

## Deployment & Wiring

### Ansible Playbooks

- **OtterWiki:** Deployed via the standard `homelab-iac` playbook suite. The `otterwiki.service` unit is enabled and managed by systemd.
- **Raphael Mapper:** Deployed via `~/homelab-iac/deploy_mapper.yml`. This playbook creates the `raphael` system user, sets up the isolated venv at `/opt/raphael-mapper`, and installs the `raphael-mapper.service` systemd unit.

### Port Map (orin-nano)

| Service | Port | State |
|---------|------|-------|
| OtterWiki | `8080` | running |
| Raphael Mapper | `8003` | running |
| Raphael RAG | `8002` | running |
| Raphael Router | `8085` | running |

### SSH & Wiki Write Flow

The `wiki_write` tool connects to `orin-nano` using `SSH_KEY_PATH` and `SSH_USER` from config. It executes a remote command that:

1. Creates the page directory (`mkdir -p`)
2. Decodes base64 content into the target `.md` file
3. Stages and commits with message `Raphael: update <page>`

The `curate_wiki` daemon also uses SSH to list remote pages (`find . -name '*.md'`) for cross-linking and taxonomy optimization via `_wiki_architect`.

### Systemd Management

Both services use standard systemd units:

```bash
systemctl status otterwiki.service
systemctl status raphael-mapper.service
```

Both are `enabled` at boot. The `profile_infra.yaml` inventory confirms both are detected as `running` alongside other Raphael services (RAG on `8002`, STT on `8001`, TTS on `8880`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground responses |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **venv** | Python virtual environment — an isolated directory with its own Python packages |
| **SSH** | Secure Shell — encrypted remote terminal protocol used for wiki publishing |
| **systemd** | Linux init system that manages services (start/stop/enable on boot) |
| **Ansible** | Declarative automation tool used to deploy and configure servers |
| **FastAPI** | Lightweight Python web framework used to build the mapper's REST API |
| **Scout & Surgeon** | Raphael's code-editing pattern: scout (mapper) inspects code cheaply, surgeon (LLM) makes targeted edits |
| **Web Contract Map** | A structured summary of HTTP endpoints, methods, and schemas extracted from source |
| **Config Key Map** | A structured summary of configuration keys and their values extracted from source |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **SCAN_ROOTS** | Directories the curation daemon scans for `PROJECT.yaml` manifests to discover repos |
| **PROJECT.yaml** | A manifest file declaring a project's wiki pages, source files, and metadata |
| **fingerprint** | A SHA-1 hash of all repo HEAD SHAs, used to detect when new commits arrive |

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:17 AM EST.*
