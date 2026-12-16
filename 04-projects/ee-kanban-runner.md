# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE Kanban + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **EVT**, **DVT**, and **PVT** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the LLM reasons about system structure.
2. **Gate** — A validation checkpoint that must pass before implementation begins.
3. **Atomic Dev Decomposition** — Breaks approved work into isolated, individually testable units.

Each decomposed task undergoes **per-function unit tests** and a **behavioral sandbox QA** layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is LLM-agnostic, accepting any OpenAI-compatible endpoint for portability across cloud and local inference backends.

### Homelab Architecture (Split Control vs. Execution)

The platform separates responsibilities across two planes with DNS-level ingress:

| Plane | Host | Role |
|---|---|---|
| Control & Repo | `infra-pi-01.home` (`:8088`) | Kanban board, API, Git repos |
| Staging & Runtime | `sandbox.home` (`:8095`) | Live prototype serving |
| Ingress & DNS | `pihole.home` | Split-DNS redirect, TLS |

**Control Plane & Repo Host** (`infra-pi-01.home:8088`) runs as an OpenRC service (`ee-kanban`) from `/opt/ee-kanban-runner`. It persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Board state (`.board_state.json`), config (`config.json`), archives (`archive/`), and per-project Git repos (`projects/<PROJECT_ID>`) all live on the persistent USB mSATA SSD at `/mnt/telemetry-data/kanban`.

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home`, issuing a `302` redirect to `https://maynard-homelab.dev` (Cloudflare DNS-01 wildcard TLS in Caddy).

---

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Action |
|---|---|---|
| Multi-Project Manager | `GET /api/projects` | Lists active projects & archives |
| Archive Snapshot | `POST /api/project/archive` | Snapshots tasks, artifacts, Git |
| Archive Restore | `POST /api/project/restore` | Restores into active workspace |
| Archive Delete | `POST /api/project/archive/delete` | Permanently removes snapshot |
| Sandbox Deploy | `POST /api/project/deploy-sandbox` | Syncs files, restarts `:8095` |

### Real-Time Live Preview

A docked split-pane drawer provides live local browser `srcdoc` rendering with a `</> Code` toggle and auto-refresh on `AI-Dev` file writes/patches. This gives immediate visual feedback during the atomic dev decomposition phase without leaving the Kanban interface.

### Persistent Storage Layout

All mutable state lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

- `.board_state.json` — Current Kanban board state
- `config.json` — Runner configuration (LLM endpoint, project settings)
- `archive/` — Timestamped archive snapshots (`<ID>_<TS>/`)
- `projects/<PROJECT_ID>` — Per-project Git repositories

### LLM Agnosticism

The runner accepts any **OpenAI-compatible endpoint**, making it portable across cloud providers (OpenAI, Anthropic via proxy) and local inference backends (Ollama, vLLM). This avoids vendor lock-in and allows the homelab owner to swap inference backends without code changes.

---

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| Kanban API & UI | `8088` | HTTP/HTTPS |
| Sandbox Preview | `8095` | HTTP |
| DNS/Redirect | `53`/`80` | DNS/HTTP |

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on the Alpine-based `infra-pi-01`. Because the host boots diskless via PXE, the service definition and all runtime dependencies are baked into the `apkovl` overlay archive (`infra-pi-01.apkovl.tar.gz`) hosted on `pihole.home`. This ensures the service survives every reboot without manual intervention.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the persistent data directory at `/mnt/telemetry-data/kanban` remains untouched.

### Sandbox Deployment Flow

When triggered via `POST /api/project/deploy-sandbox`, the runner:

1. Archives project files (excluding `.git`) via `tar`
2. Transfers the archive to `sandbox.home` over SSH
3. Extracts into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`
4. Restarts the detached preview HTTP server on port `8095`

This gives a live, externally accessible prototype URL for stakeholder review without exposing the control plane.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design intent |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **API** | Application Programming Interface — HTTP endpoints for programmatic control |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — boots a machine over the network |
| **OpenRC** | Dependency-based init system used by Alpine Linux |
| **apkovl** | Alpine Package Overlay — tarball preserving packages/config across boots |
| **IaC** | Infrastructure as Code — managing servers via declarative configs (Ansible) |
| **SSH** | Secure Shell — encrypted remote command/file transfer protocol |
| **SSD** | Solid State Drive — persistent flash storage |
| **QA** | Quality Assurance — automated testing/validation layer |
| **Kanban** | Visual workflow board tracking tasks through stages |
| **Git** | Distributed version control system for source code history |
| **Caddy** | Web server handling automatic TLS certificate management |
| **srcdoc** | HTML attribute embedding inline document content in an iframe |

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:46 PM EST.*
