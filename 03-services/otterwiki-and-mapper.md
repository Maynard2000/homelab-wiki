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

- **Commit scanning:** Tracks `homelab-iac`, `lab-runner`, and any repo under `SCAN_ROOTS` (home dir and `~/projects`) that contains a `PROJECT.yaml`. It records each repo's HEAD SHA and diffs against the last known SHA to find changed files.
- **Pending queue:** Changed files accumulate in a `pending_files` list (capped at 50). A fingerprint of all repo HEADs resets the cycle counter on each new commit batch.
- **User-awareness:** The `is_user_busy()` check pauses curation when Raphael has active tasks or the user has interacted within the last 20 seconds, preventing resource contention.
- **State persistence:** All state lives in `~/.cache/raphael_wiki_state.json`—tracks paused/resumed status, pending files, last-curated timestamps, and repo SHAs.
- **LLM selection:** `_pick_llm_url()` probes `ORIN_LLM_URL` (agx-orin) and `Z170N_LLM_URL` (z170n) health endpoints, choosing whichever is reachable.
- **RAG enrichment:** `query_rag()` hits the RAG service (`raphael-rag` on port `8002`) to pull relevant context for page synthesis.

### wiki_write — Publishing Mechanism

The `wiki_write` tool publishes pages over SSH:

1. Validates the page path via `lint_wiki_path` (no spaces allowed).
2. Lints Markdown content (minimum 10 characters).
3. Base64-encodes the content and sends it via `run_wiki_ssh` to `orin-nano`.
4. On the remote host: creates directories, writes the file, stages it, and commits with author `Raphael <raphael@homelab.local>`.
5. Returns the published URL (e.g., `http://wiki.home/services/otterwiki`).

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` |
| Python env | Isolated `venv` |
| System user | `raphael` (unprivileged, `nologin`) |
| Ansible playbook | `homelab-iac/deploy_mapper.yml` |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |

The mapper supports Python parsing through the standard library `ast` module, extracting imports, classes, functions, and call relationships. It also produces Web Contract Maps and Config Key Maps for broader project intelligence.

## Deployment & Wiring

### Systemd & Ports

Both services are systemd-managed on `orin-nano`:

- **`otterwiki.service`** — listens on port `8080`, state `enabled` and `running`.
- **`raphael-mapper.service`** — listens on port `8003`, state `enabled` and `running`.

### Ansible Playbooks

- **Mapper:** Deployed via `~/homelab-iac/deploy_mapper.yml`, which sets up the `/opt/raphael-mapper` directory, creates the isolated venv, configures the `raphael` system user, and installs the systemd unit.
- **OtterWiki:** Managed through `homelab-iac` playbooks; the wiki Git repo (`WIKI_REPO`) is initialized on the target host.

### Network & Access

| Endpoint | URL | Purpose |
|----------|-----|---------|
| OtterWiki | `http://wiki.home:8080` | Browse/edit wiki pages |
| Raphael Mapper | `http://orin-nano:8003` | AST & contract queries |
| RAG (dependency) | `raphael-rag:8002` | Context retrieval for curation |

The `curate_wiki` daemon runs on the lab-runner side and SSHes into `orin-nano` using `SSH_KEY_PATH` and `SSH_USER` credentials to read remote wiki pages and push new content.

### Data Flow Summary

```
Git commits → curate_wiki detects changes
  → reads source files (read_safe, max 4500 chars)
  → queries RAG for context
  → synthesizes page via LLM
  → wiki_write publishes over SSH
  → OtterWiki serves at wiki.home
```

For code analysis:

```
Raphael needs code context
  → queries raphael-mapper (port 8003)
  → receives AST summary (~1.5k–3k tokens)
  → uses structured data for edits
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, used here for `raphael-mapper`'s HTTP interface. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before generating a response, improving accuracy. |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content from source material. |
| **venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages starting, stopping, and monitoring services. |
| **Ansible** | An automation tool for configuring and deploying software across servers using YAML playbooks. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution, used by `wiki_write` to publish pages. |
| **Scout & Surgeon** | Raphael's two-phase code-editing pipeline: Scout gathers structured context, Surgeon applies targeted edits. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:26 PM EST.*
