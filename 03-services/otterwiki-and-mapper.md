# OtterWiki & AST Repo Mapper

## Purpose & Architecture

Two services power the homelab's knowledge and code-intelligence layers: **OtterWiki** serves as the human-readable documentation hub at `http://wiki.home`, while **`raphael-mapper`** is a stateless FastAPI microservice that parses source repositories into Abstract Syntax Trees (AST), Web Contract Maps, and Config Key Maps on the fly.

OtterWiki provides a version-controlled Markdown wiki that Raphael curates automatically. Pages are committed to a Git repository and served via OtterWiki's built-in web server. The `curate_wiki` tool discovers new subjects from Git diffs and RAG hits, synthesizes content using an LLM, and publishes pages via `wiki_write` over SSH.

`raphael-mapper` enables Raphael's **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files. It parses Python source via the stdlib `ast` module, producing structured representations of imports, classes, functions, and call graphs. This dramatically reduces context-window consumption during code analysis tasks.

Both services run on `orin-nano` and are managed via Ansible playbooks with systemd units for automatic restart and boot-time activation.

## Configuration & Components

### Service Inventory

| Service | Host & IP | Port | Unit |
|---------|-----------|------|------|
| OtterWiki | `orin-nano` (`192.168.1.116`) | `8080` | `otterwiki.service` |
| Raphael Mapper | `orin-nano` (`192.168.1.116`) | `8003` | `raphael-mapper.service` |

### OtterWiki Components

- **Web Interface:** Serves Markdown pages at `http://wiki.home`
- **Git Backend:** Pages stored in a Git repository (`WIKI_REPO`), committed with author `Raphael <raphael@homelab.local>`
- **SSH Access:** Pages written via SSH using `wiki_write.py`, which base64-encodes content and executes remote `git add`/`git commit`
- **Curation Pipeline:** `curate_wiki.py` tracks pending commits across `homelab-iac` and `lab-runner` repos, discovers new subjects via `_wiki_planner.py`, and queries RAG for context

### Raphael Mapper Components

- **Install Directory:** `/opt/raphael-mapper` with isolated Python `venv`
- **System User:** `raphael` (unprivileged, `nologin` shell)
- **Parsers:**
  - **Python** (`parsers/py_parser.py`): Uses stdlib `ast` to extract classes, functions, imports, and call relationships
  - **Web Contract Checks:** Validates API contracts and configuration key mappings
- **API Endpoint:** FastAPI service exposing parsing endpoints on port `8003`

### Infrastructure Profile

From `profile_infra.yaml`, both services are declared with `state: enabled` and detected as `running`:

```yaml
- name: raphael-mapper
  port: '8003'
  unit: raphael-mapper.service
  state: enabled
- name: otterwiki
  port: '8080'
  unit: otterwiki.service
  state: enabled
```

## Deployment & Wiring

### Ansible Playbooks

- **Mapper:** `~/homelab-iac/deploy_mapper.yml` provisions the service, creates the `raphael` system user, installs the Python venv, and enables the systemd unit
- **OtterWiki:** Deployed via standard Ansible roles; service enabled on boot

### Systemd Units

Both services run as systemd units with automatic restart on failure:

```bash
# Mapper
systemctl status raphael-mapper.service
# OtterWiki
systemctl status otterwiki.service
```

### Port Assignments

| Port | Service | Protocol |
|------|---------|----------|
| `8003` | `raphael-mapper` | HTTP (FastAPI) |
| `8080` | `otterwiki` | HTTP (Web UI) |

### Wiki Write Flow

1. `wiki_write.py` validates page path and Markdown content (min 10 chars)
2. Content base64-encoded and sent via SSH to `orin-nano`
3. Remote command: `mkdir -p` → decode → `git add` → `git commit`
4. Page published at `http://wiki.home/<path>`

### Curation State

`curate_wiki.py` maintains state in `~/.cache/raphael_wiki_state.json`, tracking:
- `pending_files`: Up to 50 files from recent Git commits
- `repo_shas`: Last processed commit SHA per repository
- `paused`: Boolean to halt curation during user activity

The planner scans `SCAN_ROOTS` (`~/` and `~/projects`) for `PROJECT.yaml` manifests to discover project repos and their associated wiki pages.

## Learning Corner: Acronyms (TLAs) & Key Concepts

**AST (Abstract Syntax Tree):** A tree representation of source code structure, where each node represents a construct (function, class, statement). Used by `raphael-mapper` to analyze code without executing it.

**FastAPI:** A modern Python web framework for building APIs. `raphael-mapper` uses it to expose parsing endpoints over HTTP.

**RAG (Retrieval-Augmented Generation):** A technique that retrieves relevant documents from a vector database before generating responses. The curation pipeline queries RAG for context when creating wiki pages.

**SSH (Secure Shell):** A protocol for secure remote command execution. Wiki pages are written to `orin-nano` via SSH.

**Systemd:** The init system and service manager on Linux. Both OtterWiki and `raphael-mapper` run as systemd services for automatic startup and restart.

**venv (Virtual Environment):** An isolated Python environment. `raphael-mapper` runs in its own venv at `/opt/raphael-mapper` to avoid dependency conflicts.

**Scout & Surgeon:** Raphael's code-editing pipeline where "Scout" inspects code structure (via mapper) and "Surgeon" makes targeted edits.

**Web Contract Map:** A structured representation of API endpoints, their methods, and expected request/response shapes.

**Config Key Map:** A mapping of configuration keys across files, showing where settings are defined and consumed.

**Ansible:** An automation tool for provisioning and configuration management. Playbooks like `deploy_mapper.yml` automate service deployment.

**Git SHA:** A unique hash identifying a specific commit in Git history. The curation state tracks SHAs to know which files have been processed.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:20 PM EST.*
