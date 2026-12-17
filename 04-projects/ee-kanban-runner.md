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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS via Caddy.

## Configuration & Components

### Key Features & API Endpoints

The runner exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to `sandbox.home` |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides full lifecycle control. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls them back into the active workspace. Deletion is permanent.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` via `POST /api/project/deploy-sandbox` and restarts the detached preview HTTP server on `:8095`.

### Persistent Storage Layout

All mutable state lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

- `.board_state.json` — Kanban board task positions and metadata
- `config.json` — Runner configuration (LLM endpoint, project settings)
- `archive/` — Timestamped project snapshots
- `projects/<PROJECT_ID>/` — Per-project Git repositories

### Hardware Telemetry Integration

The `metrics_ring.py` module collects GPU utilization, power draw (via INA3221 I²C sensors), and thermal zone temperatures from the host. It reads from `/sys/devices/gpu.0/load`, `/sys/class/drm/card*/gt_cur_freq_mhz`, and `/sys/class/thermal/thermal_zone*/temp`, emitting structured metrics for dashboard consumption.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and runner code are baked into the overlay archive `infra-pi-01.apkovl.tar.gz`, which is served by `pihole.home` at boot time. This ensures the Kanban runner survives every reboot without local persistent storage for the OS itself.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban API & UI | `8088` | HTTP |
| Sandbox Preview | `8095` | HTTP |
| Caddy TLS Ingress | `443` | HTTPS |

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the overlay archive reflects any structural changes.

### Sandbox Artifact Flow

1. Developer triggers `POST /api/project/deploy-sandbox` from the Kanban UI.
2. Runner tars the project directory (excluding `.git`) and transfers it over SSH to `sandbox.home`.
3. Artifacts land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. A detached HTTP server restarts on port `8095`, serving the live prototype.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design intent |
| **DVT** | Design Validation Test — mid-phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **LLM** | Large Language Model — AI model powering the Architect and Dev stages |
| **API** | Application Programming Interface — REST endpoints for project control |
| **REST** | Representational State Transfer — HTTP-based API style used by the runner |
| **Git** | Distributed version control system for tracking code changes |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **IaC** | Infrastructure as Code — managing servers via declarative configs (Ansible) |
| **SSD** | Solid State Drive — persistent storage medium for board state and repos |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and commands |
| **GPU** | Graphics Processing Unit — hardware monitored for utilization metrics |
| **I²C** | Inter-Integrated Circuit — low-speed bus for sensor communication (INA3221) |
| **QA** | Quality Assurance — behavioral sandbox testing layer for code correctness |
| **Caddy** | Web server handling TLS termination and reverse proxy duties |
| **Overlay** | Alpine's `apkovl.tar.gz` — compressed archive applied at boot for persistence |

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:36 PM EST.*
