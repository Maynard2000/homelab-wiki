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

The `curate_wiki` tool orchestrates an automated documentation loop:

1. **Commit detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git_head` against stored SHAs and collects changed files into a pending queue (capped at 50).
2. **LLM synthesis** — `_wiki_planner` picks a healthy LLM endpoint (`ORIN_LLM_URL` or `Z170N_LLM_URL` via health-check), reads source files (redacted, max 4 500 chars), queries the RAG service for context, and generates Markdown.
3. **Publishing** — `wiki_write` base64-encodes the page, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
4. **State tracking** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and a commit fingerprint to avoid redundant cycles (max 2 per commit).

The tool supports actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, and `prune`.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper exposes its parsers over HTTP. The Python parser extracts imports, classes, functions, and call relationships. Web Contract Maps and Config Key Maps provide structured views of API surfaces and configuration schemas respectively.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP |

Both are reachable on the `192.168.1.0/24` LAN. OtterWiki is fronted by the `wiki.home` DNS entry.

### Systemd Units

Both services use dedicated systemd units (`otterwiki.service`, `raphael-mapper.service`) configured as `enabled` so they start on boot. The mapper runs under the unprivileged `raphael` system account.

### Ansible Playbooks

Deployment is managed from `homelab-iac`:

- **`deploy_mapper.yml`** — Provisions `/opt/raphael-mapper`, creates the `venv`, installs the `raphael` system user, and enables `raphael-mapper.service`.
- OtterWiki is similarly managed through `homelab-iac` playbooks (unit `otterwiki.service`).

### Wiki Write Flow (SSH)

`wiki_write.py` performs the following remote sequence over SSH:

```
mkdir -p $WIKI_REPO/$(dirname <page>)
echo <base64> | base64 -d > $WIKI_REPO/<page>
cd $WIKI_REPO
git config user.name 'Raphael'
git config user.email 'raphael@homelab.local'
git add <page>
git commit -m 'Raphael: update <page>'
```

The SSH connection uses `SSH_KEY_PATH`, `SSH_USER`, and `WIKI_HOST` from `config.py`. A 15-second timeout guards the operation.

### Project Discovery via PROJECT.yaml

`_wiki_planner` scans `SCAN_ROOTS` (`~/` and `~/projects`) for `*/PROJECT.yaml` manifests. Each manifest can declare:

- `project` — repository name
- `domain` — default wiki path prefix (e.g., `04-projects`)
- `pages` — list of `{slug, title, files, rag_query}` entries
- `status` — set to `archived` to exclude from curation

This allows any project to self-declare its wiki presence without manual configuration.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for program analysis |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before LLM generation to ground answers |
| **LLM** | Large Language Model — the AI model used to synthesize wiki content |
| **SSH** | Secure Shell — encrypted remote-login protocol used to write files to `orin-nano` |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **systemd** | Linux init system that manages services (start/stop/enable) |
| **SHA** | Secure Hash Algorithm — Git commit identifier (short hex string) |
| **FastAPI** | Lightweight Python web framework used to build the mapper's HTTP API |
| **Scout & Surgeon** | Raphael's two-phase code-editing pattern: Scout (analyze via mapper) then Surgeon (apply targeted edits) |
| **WIKI_REPO** | The Git repository path on `orin-nano` where OtterWiki stores Markdown pages |
| **PROJECT.yaml** | A manifest file in a repo that declares wiki pages, domain, and source files for curation |
| **commit fingerprint** | A hash of all repo HEADs used to detect when new commits warrant a curation cycle |

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:26 PM EST.*
