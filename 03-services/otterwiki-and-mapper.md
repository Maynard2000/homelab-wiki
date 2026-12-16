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

Both units are set to `enabled` (start on boot) and confirmed `running` in the `profile_infra.yaml` detected-services list.

### OtterWiki — Curation Pipeline

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with these key behaviors:

- **Commit tracking:** Maintains a fingerprint of HEAD SHAs across all watched repos (`homelab-iac`, `lab-runner`, and any `PROJECT.yaml`-bearing project under `SCAN_ROOTS`). When a new fingerprint is detected, it resets the cycle counter.
- **Pending file queue:** Up to 50 changed files are queued in `~/.cache/raphael_wiki_state.json`. Each file is mapped to a wiki slug via `PROJECT.yaml` page definitions or inferred from repo structure.
- **LLM synthesis:** The planner (`_wiki_planner.py`) selects an available LLM endpoint—preferring `agx-orin` (`ORIN_LLM_URL`), falling back to `z170n` (`Z170N_LLM_URL`)—and queries RAG (`RAG_URL`) for contextual hits before generating page content.
- **User-awareness:** The daemon pauses curation when the user is actively interacting with Raphael (checked via `web.TASKS` and a 20-second idle window) to avoid resource contention.
- **Publishing:** `wiki_write` accepts a page path and Markdown body, base64-encodes the content, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits it as `"Raphael: update <page>"`.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` (stdlib `ast`) |

The mapper supports Python source parsing via the standard library `ast` module, extracting imports, classes, functions, and call relationships. It also produces Web Contract Maps and Config Key Maps for broader project intelligence.

## Deployment & Wiring

### Ansible & Systemd

Both services are deployed from `homelab-iac`:

- **Raphael Mapper:** Deployed via `~/homelab-iac/deploy_mapper.yml`. The playbook provisions the `/opt/raphael-mapper` directory, sets up the isolated Python venv, configures the `raphael` system user, and installs `raphael-mapper.service` as a systemd unit on port `8003`.
- **OtterWiki:** Managed by `otterwiki.service` on port `8080`. The wiki's Git repository (`WIKI_REPO`) is initialized on the server, and SSH key-based access is configured so Raphael's tools can push commits remotely.

### Port Map (orin-nano)

| Service | Port | State |
|---------|------|-------|
| `raphael-stt` | `8001` | running |
| `raphael-rag` | `8002` | running |
| `raphael-mapper` | `8003` | running |
| `otterwiki` | `8080` | running |
| `raphael-router` | `8085` | running |
| `raphael-tts` | `8880` | enabled |

### Wiki Write Flow

1. `curate_wiki` identifies changed files and synthesizes Markdown content via LLM + RAG.
2. `wiki_write` is called with `{"page": "<slug>.md", "content": "<markdown>"}`.
3. Content is linted (`lint_markdown`, min 10 chars), base64-encoded, and sent over SSH.
4. On `orin-nano`: file is written to `WIKI_REPO/<slug>.md`, staged, and committed.
5. OtterWiki serves the updated page at `http://wiki.home/<slug>`.

### Key Paths & Config

- **Wiki state:** `~/.cache/raphael_wiki_state.json` (pending files, SHAs, pause flag)
- **IAC repo:** `~/homelab-iac`
- **Runner repo:** `~/lab-runner`
- **Scan roots:** `~/` and `~/projects` (for `PROJECT.yaml` discovery)
- **SSH config:** `SSH_KEY_PATH`, `SSH_USER`, `WIKI_HOST` from `config.py`

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree-structured representation of source code used for static analysis without executing the code. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into an LLM prompt to ground responses in real data. |
| **LLM** | Large Language Model — the AI model (e.g., running on `agx-orin` or `z170n`) that synthesizes wiki content from source files and RAG hits. |
| **FastAPI** | A modern Python web framework used to build `raphael-mapper`'s REST API. |
| **systemd** | Linux init system responsible for starting, stopping, and monitoring services (`otterwiki.service`, `raphael-mapper.service`). |
| **Ansible** | Declarative automation tool; playbooks like `deploy_mapper.yml` provision and configure services idempotently. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" queries the mapper for structured code summaries; "Surgeon" applies targeted edits based on those summaries. |
| **slug** | A URL-friendly identifier for a wiki page (e.g., `services/voice-stt-tts.md`). |

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:20 PM EST.*
