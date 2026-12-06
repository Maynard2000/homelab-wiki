# Service Deep-Dive: OtterWiki & AST Repo Mapper

## Overview

This page covers two distinct services that run on the homelab: **OtterWiki** (the knowledge-base web application at `http://wiki.home`) and **raphael-mapper** (a stateless AST/Web-Contract microservice on `orin-nano`). Both are deployed via Ansible from `~/homelab-iac` and serve complementary roles — OtterWiki is the human-readable documentation layer, while raphael-mapper is the code-inspection engine powering Raphael's editing pipeline.

---

## OtterWiki (`http://wiki.home`)

### What It Is

OtterWiki is a Dockerized Markdown wiki that serves as the homelab's living knowledge base. It stores all content as `.md` files in a Git-backed repository at `/opt/otterwiki/app-data/repository` on the host, with a SQLite database for metadata. The wiki is accessible at `http://wiki.home`.

### How It Is Deployed

| Aspect | Detail |
| :--- | :--- |
| **Host** | Configured via `~/homelab-iac/playbooks/otterwiki.yml` |
| **Compose file** | `/opt/otterwiki/docker-compose.yml` |
| **Data directory** | `/opt/otterwiki/app-data/` (bind-mounted into the container) |
| **Git repo path** | `/opt/otterwiki/app-data/repository` |
| **Permissions** | Group `2775` (setgid) on app-data |
| **DNS** | Upstream IP referenced in `~/homelab-iac/playbooks/pihole.yml` |

### Data Flow & Integration

Raphael interacts with OtterWiki through two primary tools:

1. **`wiki_write`** — Creates or updates a Markdown page by SSHing into the wiki host, writing the file into the Git repository, and committing it with author `Raphael <raphael@homelab.local>`. The page is immediately live at `http://wiki.home/<slug>`.

2. **`curate_wiki`** — A background daemon that watches Git commits in `homelab-iac` and `lab-runner`, diffs changed files against the last-known SHA, and incrementally regenerates wiki pages. It maintains state in `~/.cache/raphael_wiki_state.json`, tracks pending files (up to 50), and can prune stale pages. It respects a user-busy check (`is_user_busy()`) to avoid competing with active tasks.

The curation pipeline works as follows:

```
Git commits (homelab-iac / lab-runner)
  → _wiki_planner detects changed files
  → RAG query for context (raphael-rag on orin-nano)
  → LLM synthesis via ORIN_LLM_URL
  → wiki_write publishes updated .md pages
  → OtterWiki serves them at wiki.home
```

### Migration Procedure

Per the documented runbook, migrating OtterWiki between nodes requires:

1. Stop the container on the source (`docker-compose down`) to prevent SQLite/Git corruption.
2. `rsync -aHAX --numeric-ids` the `/opt/otterwiki/app-data/` directory, preserving UIDs and the `2775` setgid permission.
3. Update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`.
4. Verify with `ansible-playbook --check --diff` before applying.

---

## Raphael AST Repo & Web Contract Mapper (`raphael-mapper`)

### What It Is

`raphael-mapper` is a **stateless FastAPI microservice** that parses source code repositories on the fly into structured representations:

- **Abstract Syntax Tree (AST)** — for Python source
- **Web Contract Map** — for HTML, CSS, and JavaScript
- **Config Key Map** — for configuration files

Its purpose is to enable Raphael's **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using only ~1.5k–3k tokens instead of reading entire files verbatim.

### Deployment Details

| Aspect | Detail |
| :--- | :--- |
| **Target Host** | `orin-nano` (`192.168.1.116`) |
| **Port** | `8003` |
| **Install Directory** | `/opt/raphael-mapper` (isolated Python venv) |
| **System User** | `raphael` (unprivileged, `nologin`) |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |

### Parsers & Architecture

The service exposes a FastAPI app (`main.py`) with the following parser modules:

| Module | Language/Format | Method |
| :--- | :--- | :--- |
| `parsers/py_parser.py` | Python | stdlib `ast` module |
| `parsers/web_parser.py` | HTML, CSS, JS | Custom parsing |
| `parsers/config_parser.py` | Config files | Key extraction |

Key implementation details from `main.py`:

- **Input:** Accepts tarball uploads (`UploadFile`) containing repository archives.
- **Caching:** An LRU `OrderedDict` cache (max 16 entries) keyed by content hash avoids re-parsing identical repos.
- **Ignore rules:** Directories like `.git`, `__pycache__`, `venv`, `node_modules`, `.pytest_cache`, and `.mypy_cache` are skipped during traversal.
- **Output:** A contract report rendered as Markdown via `contract.py` (`build_contract_report`, `render_markdown`, `render_config_section`).

### How It Fits the Broader System

```
Raphael (lab-runner on agx-orin)
  │
  ├─ Needs to inspect/edit code in a repo
  │     → Uploads tarball to raphael-mapper:8003
  │     → Receives compact AST/contract summary (~1.5k–3k tokens)
  │     → Uses summary for targeted edits (Scout & Surgeon)
  │
  ├─ Queries raphael-rag (port on orin-nano) for knowledge context
  │     → FastAPI + Qdrant + fastembed (BAAI/bge-small-en-v1.5)
  │
  └─ Publishes results to OtterWiki (wiki.home)
        → wiki_write commits .md to Git repo
```

The mapper runs alongside `raphael-rag` on `orin-nano`, which provides vector search over the homelab knowledge base using Qdrant (collection `homelab_knowledge`, 384-dim cosine vectors). Together they form the inference and inspection layer that feeds Raphael's decision-making.

---

## Summary Table

| Service | Host | Port | Role | Deploy Method |
| :--- | :--- | :--- | :--- | :--- |
| OtterWiki | Configured in `otterwiki.yml` | 80 (via Caddy/Pi-hole DNS) | Human-readable wiki at `wiki.home` | Docker Compose + Ansible |
| raphael-mapper | `orin-nano` (192.168.1.116) | 8003 | AST/contract parsing for code inspection | systemd + Ansible (`deploy_mapper.yml`) |
| raphael-rag | `orin-nano` | (local Qdrant on 6333) | Vector search over homelab docs | systemd + Ansible |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:46 UTC.*
