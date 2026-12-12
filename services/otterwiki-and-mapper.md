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
3. Creates directories, writes the file, and runs `git add` + `git commit` as user `Raphael <raphael@homelab.local>`.
4. Returns the published URL (e.g., `http://wiki.home/services/otterwiki`).

### Automated Curation Pipeline

The **`curate_wiki`** tool orchestrates continuous wiki maintenance:

- **Discovery:** Tracks Git HEAD SHAs for `homelab-iac` and `lab-runner` repos, collecting changed files into a pending queue (max 50).
- **Planning:** `_wiki_planner.py` synthesizes subjects from playbook directories, tool signatures (via AST parsing), and RAG queries.
- **LLM Selection:** Probes `agx-orin` and `z170n` health endpoints; picks the first responsive LLM for synthesis.
- **State:** Persists to `~/.cache/raphael_wiki_state.json` (tracks, cursor, paused flag, last curated map).
- **User-Aware:** Pauses curation when the user has active tasks or was active within the last 20 seconds.

---

## `raphael-mapper` (AST Repo Mapper)

### What It Is

A stateless FastAPI microservice on `agx-orin` (`192.168.1.116`) that parses source repositories on the fly into structured maps. It enables Raphael's **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files.

### Deployment Details

| Aspect | Detail |
| :--- | :--- |
| **Target Host** | `agx-orin` (`192.168.1.116`) |
| **Port** | `8003` |
| **Install Directory** | `/opt/raphael-mapper` (isolated Python venv) |
| **System User** | `raphael` (unprivileged, `nologin`) |
| **Systemd Unit** | `raphael-mapper.service` |
| **Ansible Playbook** | `~/homelab-iac/deploy_mapper.yml` |

### Supported Parsers & Outputs

1. **Python** (`parsers/py_parser.py` via stdlib `ast`): Extracts classes, functions, imports, and decorators into a compact AST summary.
2. **Web Contract Map:** Identifies API endpoints, HTTP methods, and request/response shapes.
3. **Config Key Map:** Extracts configuration keys and their default values from source.

### Data Flow

```
Source Repo → raphael-mapper (port 8003) → Compact AST/Contract JSON
                                              ↓
                              Raphael Scout & Surgeon pipeline
                              (~1.5k–3k tokens per inspection)
```

---

## Co-Located Service Map (`agx-orin`)

| Service | Port | Unit |
| :--- | :--- | :--- |
| raphael-mapper | `8003` | `raphael-mapper.service` |
| otterwiki | `8080` | `otterwiki.service` |
| raphael-router | `8085` | `raphael-router.service` |
| raphael-tts | `8880` | `raphael-tts.service` |

Additional detected services on the same host:

- **nfs-server** — port `2049`
- **qdrant** — port `6333`
- **raphael-stt** — port `8001`
- **raphael-rag** — port `8002`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
| :--- | :--- | :--- |
| **AST** | Abstract Syntax Tree | `raphael-mapper` parses code into ASTs, giving Raphael structured code understanding without reading full files. |
| **API** | Application Programming Interface | The mapper exposes a FastAPI REST interface; OtterWiki serves HTTP pages. |
| **CLI** | Command-Line Interface | `wiki_write` and `curate_wiki` are invoked as tool functions, not interactive CLIs. |
| **Docker** | — | OtterWiki runs containerized via Docker Compose for isolation and reproducibility. |
| **FastAPI** | — | The Python web framework powering `raphael-mapper`'s REST endpoints. |
| **Git** | — | Both services are Git-backed: OtterWiki commits wiki pages; the curation pipeline tracks IaC/runner repo diffs. |
| **HTTP** | HyperText Transfer Protocol | OtterWiki serves content over HTTP on port 8080. |
| **IaC** | Infrastructure as Code | The `homelab-iac` repo contains Ansible playbooks that deploy and configure both services. |
| **JSON** | JavaScript Object Notation | Mapper outputs structured JSON; RAG queries use JSON payloads. |
| **LLM** | Large Language Model | The curation pipeline queries LLMs on `agx-orin` or `z170n` to synthesize wiki content. |
| **RAG** | Retrieval-Augmented Generation | `_wiki_planner.py` queries the RAG service (`raph

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:51 PM EST.*
