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

The `curate_wiki` tool orchestrates a multi-stage pipeline:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git_head` SHAs against stored state and collects changed files into a pending queue (capped at 50).
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests, extracting page slugs, titles, RAG queries, and associated source files. Archived projects are skipped.
3. **LLM Synthesis** — `_wiki_planner` picks an available LLM endpoint (preferring `agx-orin`, falling back to `z170n`) via a `/health` probe, then generates page content grounded in RAG hits and source file reads (capped at 4,500 chars per file).
4. **Publishing** — `wiki_write` base64-encodes the Markdown, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **Glossary & Cross-Links** — `_wiki_glossary` rebuilds a glossary and linkifies markdown after each curation cycle.

State persists in `~/.cache/raphael_wiki_state.json`. A work lock (`_WORK_LOCK`) and user-busy check (`is_user_busy`) prevent curation from competing with active user tasks.

### Raphael Mapper — Parsers & Deployment

| Component | Detail |
|-----------|--------|
| Install dir | `/opt/raphael-mapper` (isolated `venv`) |
| System user | `raphael` (unprivileged, `nologin`) |
| Python parser | `parsers/py_parser.py` via stdlib `ast` |
| Ansible playbook | `~/homelab-iac/deploy_mapper.yml` |

The mapper exposes a FastAPI app. It supports Python AST extraction (classes, functions, imports, call graphs) and is designed to return compact structured summaries rather than raw file contents.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---------|------|----------|
| OtterWiki | `8080` | HTTP |
| Raphael Mapper | `8003` | HTTP (FastAPI) |

Both bind on `orin-nano` (`192.168.1.116`). OtterWiki is reachable at `http://wiki.home` via DNS/reverse-proxy. The mapper is consumed internally by Raphael's tool layer.

### Systemd Units

Both services use dedicated systemd units:

- **`otterwiki.service`** — enabled, running
- **`raphael-mapper.service`** — enabled, running

The mapper runs under the unprivileged `raphael` system account with a `nologin` shell, ensuring minimal attack surface.

### Ansible & Playbooks

Deployment is managed from `homelab-iac`:

- **`deploy_mapper.yml`** — provisions `/opt/raphael-mapper`, creates the `venv`, installs the systemd unit, and starts the service.
- OtterWiki is similarly managed through `homelab-iac` playbooks.
- `profile_infra.yaml` declares both services with their ports, unit names, and desired state (`enabled`), serving as the infra manifest that Ansible reconciles against.

### Wiki Write Flow (SSH)

`wiki_write` executes a remote command over SSH using a dedicated key (`SSH_KEY_PATH`):

```
mkdir -p $WIKI_REPO/$(dirname <page>) &&
echo <base64> | base64 -d > $WIKI_REPO/<page> &&
cd $WIKI_REPO &&
git add <page> && git commit -m "Raphael: update <page>"
```

This ensures every wiki edit is version-controlled and attributable.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis without executing the code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for the mapper's async, type-safe HTTP interface. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; units define how daemons start, stop, and restart. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and deploy services across hosts. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents (retrieved from a vector store) before generating a response, grounding output in real data. |
| **Scout & Surgeon** | Raphael's code-editing pattern: "Scout" queries the mapper for a compact structural summary, then "Surgeon" makes targeted edits—avoiding full-file context loads. |
| **WIKI_REPO** | The Git repository on `orin-nano` that stores all OtterWiki Markdown pages, providing version history. |
| **PROJECT.yaml** | A manifest file in a project directory declaring its wiki pages, source files, and metadata for automated curation. |
| **systemd unit** | A configuration file telling systemd how to manage a service (start command, dependencies, restart policy). |
| **SSH** | Secure Shell — encrypted remote-login protocol used here for secure file writes and git commits. |
| **base64** | A binary-to-text encoding scheme; used to safely transport Markdown content over SSH without shell-escaping issues. |
| **Web Contract Map** | A structured summary of an application's HTTP endpoints, methods

---
*Curated by Raphael from Git + RAG on 2026-12-13 11:26 PM EST.*
