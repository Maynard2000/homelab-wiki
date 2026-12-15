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

The `curate_wiki` tool orchestrates automated wiki maintenance:

- **Repo scanning:** Watches `homelab-iac` (`IAC_DIR`) and `lab-runner` (`RUNNER_DIR`) plus any project under `SCAN_ROOTS` containing a `PROJECT.yaml`.
- **Change detection:** `git_changed_files` diffs the last 15 commits since the stored SHA; a fingerprint hash resets the cycle counter on new commits.
- **LLM synthesis:** `_wiki_planner` picks a healthy LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL`) via `/health` probe, then generates page content.
- **RAG enrichment:** `query_rag` hits the RAG service (`raphael-rag`, port `8002`) for contextual retrieval before synthesis.
- **Publishing:** `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits as `Raphael <raphael@homelab.local>`.
- **State:** Persisted at `~/.cache/raphael_wiki_state.json` (pending files, last curated SHAs, cursor position).

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper is stateless—it receives a repo path or file content, returns structured JSON summaries. No database or persistent storage is required.

## Deployment & Wiring

### Ansible Playbooks

| Service | Playbook |
|---------|----------|
| Raphael Mapper | `~/homelab-iac/deploy_mapper.yml` |
| OtterWiki | Managed via `homelab-iac` inventory |

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` so they survive reboots. The mapper runs under the unprivileged `raphael` system account.

### Network & Ports

- **OtterWiki:** Listens on `8080`; accessible at `http://wiki.home` (DNS resolves to `orin-nano`).
- **Raphael Mapper:** Listens on `8003`; consumed internally by Raphael's tool layer.

### Wiki Write Flow

1. `wiki_write` validates the page path (`lint_wiki_path`) and content (`lint_markdown`, min 10 chars).
2. Content is base64-encoded and sent via `run_wiki_ssh` (SSH key auth, 15s timeout).
3. Remote command: `mkdir -p` → write file → `git add` → `git commit` (skipped if no diff).
4. Returns published URL: `http://wiki.home/<slug>`.

### Curation Cycle Limits

The `curate_wiki` tool enforces `MAX_CYCLES_PER_COMMIT = 2` to avoid runaway LLM calls. It also checks `is_user_busy()`—if Raphael has active tasks or was recently active (< 20s), curation pauses to avoid resource contention.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground answers |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted remote-login protocol used to write files to `orin-nano` |
| **venv** | Python virtual environment — an isolated directory with its own Python packages |
| **SHA** | Secure Hash Algorithm — a git commit identifier (short hex string) |
| **JSON** | JavaScript Object Notation — lightweight data-interchange format |
| **API** | Application Programming Interface — a service endpoint that accepts requests |
| **DNS** | Domain Name System — translates human-readable names (e.g., `wiki.home`) to IP addresses |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (mapper queries for structure) then Surgeon (targeted edits) |
| **Web Contract Map** | A structured summary of HTTP endpoints, methods, and expected payloads in a codebase |
| **Config Key Map** | A structured summary of configuration keys and their values across files |
| **systemd** | Linux init system that manages service lifecycle (start, stop, restart, enable) |
| **Ansible** | Automation tool for configuring and deploying services declaratively via YAML playbooks |
| **`PROJECT.yaml`** | A manifest file in a repo declaring its wiki pages, source files, and domain for curation |

---
*Curated by Raphael from Git + RAG on 2026-12-15 02:25 AM EST.*
