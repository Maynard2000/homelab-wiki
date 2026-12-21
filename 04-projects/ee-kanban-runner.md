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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home`, issuing a `302` redirect to `https://maynard-homelab.dev` (Cloudflare DNS-01 wildcard TLS in Caddy).

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Purpose |
|---|---|---|
| List projects | `GET /api/projects` | Active + archived snapshots |
| Archive project | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore project | `POST /api/project/restore` | Restore from archive |
| Delete archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides full lifecycle management. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls them back into the active workspace. Archives can be permanently deleted when no longer needed.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` via `POST /api/project/deploy-sandbox` and restarts the detached preview HTTP server on `:8095`. This enables remote staging and validation of prototypes outside the control plane.

### Persistent Storage Layout

All stateful data resides on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

The `apkovl` overlay (`infra-pi-01.apkovl.tar.gz`) ensures the OpenRC service definition and `/opt/ee-kanban-runner` code survive diskless Alpine PXE reboots.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy (TLS ingress) | `443` | HTTPS |

The control plane listens on `:8088` and is exposed externally only through Caddy's TLS termination at `pihole.home`. The sandbox runtime on `:8095` serves live prototypes and is reachable via `sandbox.home`.

### Service Management

The EE Kanban runner operates as an **OpenRC** service named `ee-kanban` on Alpine Linux. It is not managed by systemd. The service starts from `/opt/ee-kanban-runner` and reads its configuration from the persistent SSD mount.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles code synchronization, service restarts, and any configuration changes required for the new release.

### Sandbox Sync Mechanism

Project deployment to the staging plane uses SSH with `tar --exclude=.git` to transfer artifacts into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. The detached preview HTTP server is then restarted on `:8095` to serve the updated prototype.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design functionality |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **LLM** | Large Language Model — AI model used for architectural reasoning and code generation |
| **Kanban** | Visual workflow management board tracking tasks through stages |
| **OpenRC** | Init system used by Alpine Linux for service management |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **apkovl** | Alpine Package Keeper Overlay — persistent config archive for diskless Alpine |
| **mSATA** | Mini-SATA — compact SSD form factor used for persistent storage |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **IaC** | Infrastructure as Code — managing infrastructure via declarative configs |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and commands |
| **API** | Application Programming Interface — HTTP endpoints for programmatic control |
| **QA** | Quality Assurance — automated testing and validation layer |
| **Git** | Distributed version control system for tracking code changes |

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:35 PM EST.*
