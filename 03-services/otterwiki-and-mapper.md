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

The `curate_wiki` tool is the brain behind wiki maintenance. It operates as a background daemon with the following workflow:

1. **Commit Detection** — `_refresh_pending_commits` scans `homelab-iac`, `lab-runner`, and any directory under `SCAN_ROOTS` containing a `PROJECT.yaml`. It compares `git HEAD` SHAs against stored state and collects changed file paths.
2. **Project Discovery** — `_discover_project_repos` walks `SCAN_ROOTS` for `PROJECT.yaml` manifests, skipping archived projects. Each manifest can declare page slugs, source files, and RAG queries.
3. **LLM Synthesis** — `_pick_llm_url` health-checks available LLM endpoints (`ORIN_LLM_URL` on `agx-orin`, `Z170N_LLM_URL` on `z170n`) and selects the first responsive one. Source files are read via `read_safe` (capped at 4,500 chars, redacted), and RAG context is fetched from the `raphael-rag` service.
4. **Publishing** — `wiki_write` base64-encodes the Markdown body, SSHes into `orin-nano`, writes the file into `WIKI_REPO`, and commits with author `Raphael <raphael@homelab.local>`.
5. **State Tracking** — A JSON state file at `~/.cache/raphael_wiki_state.json` tracks pending files, last-curated timestamps, repo SHAs, and pause/resume flags. A fingerprint of all HEAD SHAs resets the cycle counter on new commits.

The tool supports actions: `curate`, `status`, `step`, `glossary`, `reorganize`, `pause`, `resume`, and `prune`. It respects a user-busy check (`is_user_busy`) to avoid competing with active Raphael sessions.

### Raphael Mapper — Parsers & Deployment

`raphael-mapper` runs from `/opt/raphael-mapper` in an isolated Python `venv` under the unprivileged `raphael` system user (`nologin` shell). It exposes a FastAPI endpoint on port `8003`.

**Supported parsers:**

| Parser | Module | Technique |
|--------|--------|-----------|
| Python | `parsers/py_parser.py` | stdlib `ast` module |
| Web Contracts | built-in | route/endpoint mapping |
| Config Keys | built-in | key-value extraction |

The Python parser leverages the standard library's `ast` module to produce structured summaries—no external parsing dependencies. The mapper is entirely stateless: each request parses the target repository on the fly and returns results.

## Deployment & Wiring

### Ansible & Systemd

| Component | Detail |
|-----------|--------|
| Mapper playbook | `~/homelab-iac/deploy_mapper.yml` |
| Mapper install dir | `/opt/raphael-mapper` |
| Mapper systemd unit | `raphael-mapper.service` |
| Wiki systemd unit | `otterwiki.service` |
| Service user (mapper) | `raphael` (nologin) |
| Wiki repo path | `WIKI_REPO` (on `orin-nano`) |

Both services are declared in `profile_infra.yaml` with `state: enabled`, ensuring they start on boot. The Ansible playbook `deploy_mapper.yml` handles venv creation, file sync, and systemd unit registration for the mapper. OtterWiki is managed via its own systemd unit.

### Network & Access

- **OtterWiki** is reachable at `http://wiki.home:8080` (DNS-resolved on the homelab network).
- **Raphael Mapper** is reachable at `orin-nano:8003` for internal API calls from Raphael's tool suite.
- The `wiki_write` tool connects via SSH using `SSH_KEY_PATH` and `SSH_USER` credentials configured in `config.py`, targeting `WIKI_HOST`.
- The `curate_wiki` tool queries `raphael-rag` at `RAG_URL` for semantic search context during page synthesis.

### Git Integration

OtterWiki's Git-backed storage means every published page is version-controlled. The `wiki_write` tool stages and commits changes automatically. The `curate_wiki` daemon reads remote page listings via SSH (`find . -maxdepth 4 -name '*.md'`) to maintain an accurate index of published content and detect pages needing updates or pruning.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure, used for program analysis without executing code. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for `raphael-mapper` due to its async support and automatic docs. |
| **venv** | Python virtual environment — an isolated directory with its own Python packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An automation tool for configuration management and application deployment, used here via playbooks in `homelab-iac`. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store to provide context to an LLM. |
| **Scout & Surgeon** | Raphael's code-editing pipeline: "Scout" gathers structured code summaries via the mapper; "Surgeon" applies targeted edits. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution, used by `wiki_write` to publish pages. |
| **HEAD** | A Git pointer to the latest commit on the current branch, used for change detection. |
| **SHA** | Secure Hash Algorithm — a cryptographic hash used in Git to uniquely identify commits (e.g.,

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:08 PM EST.*
