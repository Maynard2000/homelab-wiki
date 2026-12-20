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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS in Caddy.

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Purpose |
|---|---|---|
| List Projects | `GET /api/projects` | Active projects & archives |
| Archive | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore | `POST /api/project/restore` | Restore from snapshot |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle management. Archiving snapshots tasks, artifacts, and the Git repo into a timestamped directory (`archive/<ID>_<TS>/`). Restoring pulls those artifacts back into the active workspace. Archives can be permanently deleted when no longer needed.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This enables remote staging and stakeholder review without touching the control plane.

### Hardware Telemetry Integration

The `metrics_ring.py` runner collects GPU load, power draw (via INA3221 I²C sensors), and thermal zone temperatures from `/sys/class/thermal/thermal_zone*/temp`, feeding real-time hardware health data into the workflow. This is critical for TDD cycles on embedded targets like the AGX Orin platform.

## Deployment & Wiring

### Ports & Services

| Service | Port | Host |
|---|---|---|
| Kanban board & API | `8088` | `infra-pi-01` |
| Sandbox preview | `8095` | `sandbox.home` |
| DNS & TLS ingress | `53`, `443` | `pihole.home` |

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and all runtime state are persisted through the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. This ensures the Kanban runner survives reboots and re-imaging without manual intervention.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and validating the API is responsive.

### Storage Layout

| Path | Purpose |
|---|---|
| `/opt/ee-kanban-runner` | Runner code & service |
| `/mnt/telemetry-data/kanban` | Persistent board state |
| `/mnt/ssd/ee-sandbox/` | Sandbox project artifacts |

The persistent USB mSATA SSD at `/mnt/telemetry-data/kanban` holds `.board_state.json`, `config.json`, the `archive/` directory, and all per-project Git repos under `projects/<PROJECT_ID>`. Sandbox artifacts on `sandbox.home` live at `/mnt/ssd/ee-sandbox/<PROJECT_ID>`, transferred via SSH with `.git` directories excluded to keep payloads lean.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability |
| **PVT** | Production Validation Test — final phase validating production-line readiness |
| **TDD** | Test-Driven Development — writing tests before code to enforce correctness |
| **LLM** | Large Language Model — AI model powering the Architect and decomposition stages |
| **API** | Application Programming Interface — HTTP endpoints for board and project control |
| **DNS** | Domain Name System — resolves hostnames like `kanban.home` to IP addresses |
| **TLS** | Transport Layer Security — encrypts traffic; here via Cloudflare DNS-01 certs |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Init system used by Alpine Linux for service management |
| **IaC** | Infrastructure as Code — managing servers via declarative configs (Ansible) |
| **SSD** | Solid-State Drive — fast persistent storage for board state and repos |
| **GPU** | Graphics Processing Unit — monitored for load during compute-heavy tasks |
| **I²C** | Inter-Integrated Circuit — low-speed bus for sensor data like INA3221 power |
| **QA** | Quality Assurance — behavioral sandbox testing before task promotion |
| **SSH** | Secure Shell — encrypted protocol for file transfer to sandbox host |
| **Caddy** | Web server handling TLS termination and reverse proxying |

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:05 PM EST.*
