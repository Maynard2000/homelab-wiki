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
| Control & Repo | `infra-pi-01` (`:8088`) | Kanban board, API, Git repos |
| Staging & Runtime | `sandbox.home` (`:8095`) | Live prototype serving |
| Ingress & DNS | `pihole.home` | Split-DNS redirect, TLS |

**Control Plane & Repo Host** (`infra-pi-01.home:8088`) runs as an OpenRC service (`ee-kanban`) from `/opt/ee-kanban-runner`. It persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Board state (`.board_state.json`), config (`config.json`), archives (`archive/`), and per-project Git repos (`projects/<PROJECT_ID>`) all live on the persistent USB mSATA SSD at `/mnt/telemetry-data/kanban`.

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home`, issuing a `302` redirect to `https://maynard-homelab.dev` using Cloudflare DNS-01 wildcard TLS managed by Caddy.

## Configuration & Components

### Key Features & API Endpoints

The platform exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle control. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls those artifacts back into the active workspace. Deletion is permanent—no trash bin.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition loop.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` via SSH and restarts the detached preview HTTP server on `:8095`. This isolates runtime execution from the control plane, preventing resource contention on `infra-pi-01`.

### Persistent Storage Layout

All stateful data lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runtime configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and all application code are baked into the overlay archive `infra-pi-01.apkovl.tar.gz`, which is served by `pihole.home` at boot time. This ensures the Kanban runner survives every reboot without manual intervention.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| DNS & TLS ingress | `53`, `443` | UDP/TCP |

External access flows through `pihole.home` → Caddy (Cloudflare DNS-01 wildcard TLS) → `maynard-homelab.dev`, which proxies to the control plane.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest application code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the overlay archive reflects any configuration changes.

### Sandbox SSH Sync

Sandbox deployment uses SSH with `tar --exclude=.git` to transfer project artifacts to `sandbox.home` at `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. The `--exclude=.git` flag keeps the sandbox lean—only runtime files are transferred, not repository history.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets specs |
| **PVT** | *Production Validation Test* — Final phase validating manufacturing readiness |
| **LLM** | *Large Language Model* — AI model powering the Architect and decomposition stages |
| **API** | *Application Programming Interface* — REST endpoints for project management |
| **REST** | *Representational State Transfer* — Architectural style for the HTTP API |
| **DNS** | *Domain Name System* — Resolves hostnames like `kanban.home` to IPs |
| **TLS** | *Transport Layer Security* — Encryption protocol for HTTPS connections |
| **PXE** | *Preboot Execution Environment* — Network boot protocol used by `infra-pi-01` |
| **SSD** | *Solid-State Drive* — The USB mSATA persistent storage device |
| **SSH** | *Secure Shell* — Encrypted protocol for remote file transfer to sandbox |
| **IaC** | *Infrastructure as Code* — Ansible-managed declarative server configuration |
| **OpenRC** | Dependency-based init system used by Alpine Linux |
| **QA** | *Quality Assurance* — Behavioral sandbox testing layer for decomposed tasks |
| **Git** | Distributed version control system for per-project source tracking |
| **Caddy** | Web server handling TLS termination and reverse proxying |
| **HTTP** | *HyperText Transfer Protocol* — Protocol for board UI and API traffic |
| **srcdoc** | HTML attribute for embedding inline HTML in an iframe for live preview |

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:45 PM EST.*
