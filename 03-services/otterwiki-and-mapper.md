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

The `curate_wiki` tool is the brain behind OtterWiki's content lifecycle. It operates as a background daemon with these key behaviors:

- **Commit tracking:** Maintains a fingerprint of HEAD SHAs across all watched repos (`homelab-iac`, `lab-runner`, plus any `PROJECT.yaml`-bearing project under `SCAN_ROOTS`). When a new fingerprint is detected, it resets the cycle counter.
- **Pending file queue:** Up to 50 changed files are queued in `~/.cache/raphael_wiki_state.json`. Each commit triggers at most 2 curation cycles (`MAX_CYCLES_PER_COMMIT`).
- **User-awareness:** The daemon pauses curation when the user is active (detected via in-flight web tasks or a 20-second activity window) to avoid resource contention.
- **LLM selection:** `_wiki_planner.py` probes `ORIN_LLM_URL` and `Z170N_LLM_URL` health endpoints, picking whichever is available.
- **RAG enrichment:** Before synthesizing a page, the planner queries the RAG service (`raphael-rag` on port `8002`) for relevant context hits.

### `wiki_write` — Publishing Mechanism

The `wiki_write` tool handles all page creation and updates:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints the Markdown body (minimum 10 characters).
3. Base64-encodes the content and SSHes into `orin-nano` to write the file into `WIKI_REPO`.
4. Commits with author `Raphael <raphael@homelab.local>` and message `Raphael: update <page>`.
5. Returns the published URL (e.g., `http://wiki.home/services/voice-stt-tts`).

### `raphael-mapper` — Deployment Details

| Setting | Value |
|---------|-------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Ansible playbook | `homelab-iac/deploy_mapper.yml` |

The mapper supports Python parsing via `parsers/py_parser.py` (stdlib `ast` module), extracting classes, functions, imports, and call relationships. It also produces Web Contract Maps and Config Key Maps for infrastructure repositories.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both are reachable on the LAN at `192.168.1.116`. OtterWiki is fronted by `wiki.home` (DNS/reverse-proxy). The mapper is consumed internally by Raphael's tool chain—no external DNS needed.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — manages the OtterWiki process on port `8080`.
- **`raphael-mapper.service`** — manages the FastAPI app on port `8003`, running as the `raphael` system user.

Both are `enabled` at boot and confirmed `running` in the infrastructure profile.

### Ansible Playbooks

Deployment is fully automated from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `raphael` system user, sets up the Python venv, installs dependencies, and enables/starts `raphael-mapper.service`.
- OtterWiki is similarly managed through Ansible roles in `homelab-iac`.

### Curation Flow (End-to-End)

```
Git commit → curate_wiki detects change
  → _wiki_planner synthesizes subject
  → RAG query for context
  → LLM generates Markdown
  → wiki_write publishes via SSH
  → OtterWiki serves at wiki.home
```

The planner discovers project repos by scanning for `PROJECT.yaml` manifests under `SCAN_ROOTS` (`~/` and `~/projects/`). Each manifest declares pages with slugs, source files, and RAG queries—giving Raphael a declarative way to define what documentation should exist.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground answers |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **FastAPI** | A modern Python web framework for building APIs (used by `raphael-mapper`) |
| **systemd** | Linux init system that manages service lifecycle (start/stop/enable) |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **SSH** | Secure Shell — encrypted remote login protocol used to write files to `orin-nano` |
| **SHA** | Secure Hash Algorithm — Git commit identifier (short hex string) |
| **HEAD** | The latest commit on the current branch in a Git repository |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (read/analyze via mapper) then Surgeon (make targeted edits) |
| **Web Contract Map** | A structured summary of API endpoints, methods, and expected payloads |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **`SCAN_ROOTS`** | Directories (`~/`, `~/projects/`) scanned for `PROJECT.yaml

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:15 AM EST.*
