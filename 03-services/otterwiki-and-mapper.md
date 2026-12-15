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

- **Commit detection:** `_refresh_pending_commits` tracks HEAD SHAs for `homelab-iac`, `lab-runner`, and any project discovered via `PROJECT.yaml` manifests under `SCAN_ROOTS` (`~/` and `~/projects`). Changed files are queued (up to 50 pending).
- **LLM selection:** `_pick_llm_url` health-checks `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n), picking whichever responds first.
- **RAG enrichment:** `query_rag` hits the RAG service (`raphael-rag`, port `8002`) for contextual retrieval before synthesis.
- **Publishing:** `wiki_write` base64-encodes the Markdown body, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
- **State:** persisted at `~/.cache/raphael_wiki_state.json` (pending files, last curated map, cursor, pause flag).

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Contract maps | Web Contract Map, Config Key Map |

The mapper is stateless—it receives a repo path or URL, parses it, and returns structured JSON. No database or persistent storage is required.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_mapper.yml` | `orin-nano` | Installs venv, copies source, enables `raphael-mapper.service` |
| (OtterWiki) | `orin-nano` | Provisions `otterwiki.service` on port `8080` |

### Systemd Units

Both services use standard systemd units:

- **`otterwiki.service`** — runs the OtterWiki process on port `8080`, state `enabled`.
- **`raphael-mapper.service`** — runs the FastAPI app on port `8003`, state `enabled`.

### Network & Ports

```
http://wiki.home:8080  →  OtterWiki (Markdown rendering + Git backend)
orin-nano:8003         →  Raphael Mapper (AST/contract JSON API)
```

Raphael's tools reach the mapper internally; OtterWiki is user-facing via the `wiki.home` hostname.

### Wiki Write Flow (SSH)

1. `wiki_write` validates the page path (`lint_wiki_path`) and Markdown content (`lint_markdown`, min 10 chars).
2. Content is base64-encoded and sent via `run_wiki_ssh` (15s timeout).
3. Remote command: `mkdir -p` → decode → `git add` → `git commit` (skipped if no diff).
4. Returns published URL: `http://wiki.home/<slug>`.

### Curation Cycle Limits

`MAX_CYCLES_PER_COMMIT = 2` prevents runaway LLM calls. The tool respects user activity via `is_user_busy()`—if active web tasks exist or the user interacted within the last 20 seconds, curation pauses.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for programmatic analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM synthesis to ground answers |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content from source files |
| **FastAPI** | A modern Python web framework for building APIs (used by `raphael-mapper`) |
| **venv** | Python virtual environment — an isolated directory with its own packages, preventing dependency conflicts |
| **systemd** | The init/system manager on Linux; `enabled` means the service starts on boot |
| **SSH** | Secure Shell — encrypted remote-login protocol used to write files to `orin-nano` |
| **base64** | A binary-to-text encoding scheme; used here to safely transport Markdown over SSH commands |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (map/analyze) then Surgeon (targeted edits) |
| **Web Contract Map** | A structured summary of HTTP endpoints, methods, and expected payloads in a codebase |
| **Config Key Map** | A structured summary of configuration keys and their locations across files |
| **`PROJECT.yaml`** | A manifest file in a repo that declares wiki page slugs, source files, and RAG queries for automated curation |
| **`WIKI_REPO`** | The Git repository path on `orin-nano` where OtterWiki stores its Markdown pages |
| **HEAD** | The latest commit in a Git branch; tracked to detect new changes |
| **`nologin`** | A shell that denies interactive login; used for service accounts that only run daemons |

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:55 PM EST.*
