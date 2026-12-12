# Service Deep-Dive: OtterWiki & AST Repo Mapper

## Overview

Two services power the homelab's knowledge and code-intelligence layers. **OtterWiki** is the living documentation hub at `http://wiki.home` — a Dockerized Markdown wiki backed by Git. **`raphael-mapper`** is a stateless FastAPI microservice that parses source repositories into an Abstract Syntax Tree (AST), Web Contract Map, and Config Key Map, enabling token-efficient code inspection (~1.5k–3k tokens instead of full-file reads).

---

## Node Inventory

| Node (`IP`) | Role |
| :--- | :--- |
| `wiki host` (`WIKI_HOST`) | OtterWiki container |
| `agx-orin` (`192.168.1.116`) | LLM inference, mapper host |
| `z170n` (`192.168.1.103`) | Embedding model serving |
| `sandbox` (`192.168.1.99`) | Vector store & indexer |

---

## OtterWiki (`http://wiki.home`)

### What It Is

A Dockerized Markdown wiki serving as the homelab's documentation layer. Content lives as `.md` files in a Git-backed repository at `/opt/otterwiki/app-data/repository` on the host, with a SQLite database for metadata.

### Deployment Details

| Aspect | Detail |
| :--- | :--- |
| **Ansible Playbook** | `~/homelab-iac/playbooks/otterwiki.yml` |
| **Compose file** | `/opt/otterwiki/docker-compose.yml` |
| **Data directory** | `/opt/otterwiki/app-data/` (bind-mounted) |
| **Git repo path** | `/opt/otterwiki/app-data/repository` |
| **Permissions** | Group `2775` (setgid) on app-data |

### Service Registration

OtterWiki runs as a systemd-managed service on port **8080**:

- **Unit:** `otterwiki.service`
- **Port:** `8080`
- **State:** `enabled`

Other co-located services on the same host:

- **`raphael-mapper.service`** — port `8003`, enabled
- **`raphael-router.service`** — port `8085`, enabled
- **`raphael-tts.service`** — port `8880`, enabled

### How Content Gets Written

Raphael writes wiki pages via the **`wiki_write`** tool, which:

1. Validates the page path and Markdown content (minimum 10 chars).
2. Base64-encodes the body and SSHes into the wiki host.
3. Creates directories, writes the file, then runs `git add` + `git commit` as user `Raphael <raphael@homelab.local>`.
4. Returns the published URL (e.g., `http://wiki.home/services/otterwiki`).

### Automated Curation (`curate_wiki`)

The **`curate_wiki`** tool continuously discovers new subjects by:

- Tracking Git HEAD SHAs of `homelab-iac` and `lab-runner` repos.
- Diffing recent commits to find changed files that warrant documentation.
- Querying the RAG service (`raphael-rag`, port `8002`) for context.
- Using an LLM (via `agx-orin` or `z170n`) to synthesize page content.
- Maintaining state in `~/.cache/raphael_wiki_state.json` (pending files, last curated subjects, cursor position).

The curator respects a user-busy check — if active tasks are running or the user interacted within the last 20 seconds, curation pauses to avoid resource contention.

---

## `raphael-mapper` — AST Repo Mapper

### What It Is

A stateless FastAPI microservice that parses source code repositories on the fly into structured representations:

- **Abstract Syntax Tree (AST)** — Python source parsed via stdlib `ast` module.
- **Web Contract Map** — API endpoint and route mappings.
- **Config Key Map** — Configuration variable locations and values.

This enables Raphael's **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files.

### Deployment Details

| Aspect | Detail |
| :--- | :--- |
| **Target Host** | `agx-orin` (`192.168.1.116`) |
| **Port** | `8003` |
| **Install Directory** | `/opt/raphael-mapper` (isolated Python venv) |
| **System User** | `raphael` (unprivileged, `nologin`) |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |

### Supported Parsers

1. **Python** (`parsers/py_parser.py` via stdlib `ast`) — extracts functions, classes, imports, and module structure.
2. **Web Contract checks** — maps API routes and endpoint signatures.
3. **Config Key Map** — locates configuration variables across files.

### Data Flow

```
Source repo → raphael-mapper (port 8003) → AST/Contract/Config JSON
                                                    ↓
                              Raphael Scout & Surgeon pipeline
                                                    ↓
                              Token-efficient code inspection (~1.5k–3k tokens)
```

---

## How They Wire Together

1. **OtterWiki** stores documentation as Markdown in a Git repo, served on port `8080`.
2. **`curate_wiki`** tool writes new pages via SSH + Git commits to the wiki host.
3. **`raphael-mapper`** provides structured code intelligence on port `8003`, consumed by Raphael's editing pipeline.
4. Both services are registered in `profile_infra.yaml` with systemd units, ports, and enabled states.
5. The RAG pipeline (`sync_rag`) indexes OtterWiki content into Qdrant (port `6333`) on every commit, making wiki pages searchable alongside other knowledge sources.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
| :--- | :--- | :--- |
| **AST** | Abstract Syntax Tree | `raphael-mapper` parses code into ASTs, enabling token-efficient inspection without reading full files. |
| **RAG** | Retrieval-Augmented Generation | Wiki content is synced into Qdrant via RAG, making documentation searchable for LLM context. |
| **TTS** | Text-to-Speech | `raphael-tts.service` (port `8880`) provides voice output, co-located with wiki and mapper. |
| **STT** | Speech-to-Text | `raphael-stt.service` (port `8001`) handles voice input, part of the same service family. |
| **KV-cache** | Key-Value Cache | Caching mechanism in LLM inference; relevant to how `agx-orin` serves models efficiently. |
| **MoE** | Mixture of Experts | Architecture pattern used in some LLMs served on `agx-orin`/`z170n`. |
| **IaC** | Infrastructure as Code | The `homelab-iac` repo contains Ansible playbooks that deploy both services. |
| **PXE** | Preboot Execution Environment | Network boot protocol; not directly used here but part of homelab infrastructure knowledge. |
| **OOM** | Out of Memory | Critical error state; the curator's user-busy check helps prevent OOM by pausing during active tasks. |
| **TTL** | Time to Live | Cache expiration concept; relevant to RAG sync freshness and state management. |
| **SQLite** | — | Embedded database used by OtterWiki

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:42 PM EST.*
