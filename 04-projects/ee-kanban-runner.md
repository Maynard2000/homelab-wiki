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

The platform exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

### Multi-Project & Archive Manager (`📁 Projects & Archives`)

Archives are timestamped snapshots stored under `archive/<ID>_<TS>/`. They capture the full task state, project artifacts, and the per-project Git repository. Restoration replays these into the active workspace, enabling rollback to any prior checkpoint.

### Real-Time Live Preview (`🖥️ Live Preview`)

A docked split-pane drawer provides live local browser `srcdoc` rendering with a `</> Code` toggle. It auto-refreshes on `AI-Dev` file writes and patches, giving immediate visual feedback during the atomic development loop.

### Sandbox Deployment (`🚀 Sandbox`)

The `POST /api/project/deploy-sandbox` endpoint syncs project files to `sandbox.home` via SSH and restarts the detached preview HTTP server on `:8095`. This provides a remote, isolated runtime for prototype validation separate from the control plane.

### Metrics & Hardware Telemetry

The `lab-runner/metrics_ring.py` module collects GPU utilization, power draw, and thermal data from hardware sensors. It reads from:

- `/sys/devices/gpu.0/load` for GPU load percentage
- `/sys/bus/i2c/drivers/ina3221/` for INA3221 power monitor rails
- `/sys/class/drm/card*/gt_cur_freq_mhz` for Intel GPU frequency scaling
- `/sys/class/thermal/thermal_zone*/temp` for thermal zone temperatures

This telemetry feeds into the homelab monitoring stack, providing visibility into runner resource consumption during AI task execution.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and all persistent state are baked into the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. On each boot, the overlay is fetched, and the service starts automatically from `/opt/ee-kanban-runner`.

### Port Map

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP/HTTPS |
| Sandbox preview | `8095` | HTTP |

### Deploying Updates

Updates are pushed via Ansible from the `homelab-iac` repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Sandbox SSH Wiring

Sandbox deployment uses SSH to transfer tarballs (`tar --exclude=.git`) to `sandbox.home`, extracting into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. The preview HTTP server runs detached on port `8095`, serving the latest prototype without requiring a full redeploy of the control plane.

### TLS & DNS

All external access routes through `pihole.home`'s split-DNS configuration. `http://kanban.home` issues a `302` redirect to `https://maynard-homelab.dev`, where Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate. This keeps certificate management automated and avoids exposing raw ports.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **LLM** | Large Language Model — AI model used for code generation and design reasoning |
| **API** | Application Programming Interface — REST endpoints for programmatic control |
| **REST** | Representational State Transfer — architectural style for web-based APIs |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts network traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **GPU** | Graphics Processing Unit — parallel compute hardware used for AI inference |
| **INA3221** | Texas Instruments power monitor IC for measuring voltage/current rails |
| **Caddy** | Web server with automatic HTTPS and reverse proxy capabilities |
| **Ansible** | Automation tool for configuration management and deployment |
| **QA** | Quality Assurance — testing layer validating behavioral correctness |
| **Git** | Distributed version control system for tracking code changes |
| **SSD** | Solid State Drive — persistent flash storage |
| **mSATA** | Mini-SATA form factor for compact SSD storage |
| **TDD** | Test-Driven Development — methodology requiring tests before code |
| **srcdoc** | HTML iframe attribute for embedding inline HTML content |

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:50 AM EST.*
