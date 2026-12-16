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

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Action |
|---|---|---|
| List Projects | `GET /api/projects` | Active + archive snapshots |
| Archive | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore | `POST /api/project/restore` | Restore into workspace |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel lists active projects and timestamped archive snapshots. Archiving captures tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls them back into the active workspace. Archives can be permanently deleted via the API.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to keep the staging environment clean of version control history.

## Deployment & Wiring

### Ports & Services

| Service | Port | Host |
|---|---|---|
| Kanban API & UI | `8088` | `infra-pi-01.home` |
| Sandbox Preview | `8095` | `sandbox.home` |
| DNS / Redirect | `80/443` | `pihole.home` |

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and all runtime state are persisted through the `apkovl` overlay archive (`infra-pi-01.apkovl.tar.gz`) hosted on `pihole.home`. On each boot, the overlay is fetched and applied, restoring the service configuration and mount points automatically.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring persistent storage paths remain intact.

### Persistent Storage Layout

All mutable state lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

- `.board_state.json` — Current Kanban board state
- `config.json` — Runner configuration (LLM endpoint, project settings)
- `archive/` — Timestamped project snapshots
- `projects/<PROJECT_ID>/` — Per-project Git repositories

The sandbox staging area on `sandbox.home` uses `/mnt/ssd/ee-sandbox/<PROJECT_ID>` for deployed artifacts.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design intent |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **LLM** | Large Language Model — AI model used for task decomposition and code generation |
| **API** | Application Programming Interface — HTTP endpoints for programmatic control |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux |
| **IaC** | Infrastructure as Code — managing servers via declarative config (Ansible) |
| **SSD** | Solid State Drive — persistent flash storage |
| **SSH** | Secure Shell — encrypted remote command and file transfer protocol |
| **QA** | Quality Assurance — automated testing and validation layer |
| **IaC** | Infrastructure as Code — managing servers via declarative config (Ansible) |
| **SSD** | Solid State Drive — persistent flash storage |
| **SSH** | Secure Shell — encrypted remote command and file transfer protocol |
| **QA** | Quality Assurance — automated testing and validation layer |

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:57 AM EST.*
