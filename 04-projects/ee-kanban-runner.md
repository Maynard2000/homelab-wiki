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

The runner exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | Lists active projects & archives |
| `/api/project/archive` | `POST` | Snapshots tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restores from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently removes archive |
| `/api/project/deploy-sandbox` | `POST` | Syncs files to sandbox, restarts `:8095` |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides full snapshot-and-restore semantics. Archives are timestamped into `archive/<ID>_<TS>/` and include task state, artifacts, and the per-project Git repo.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes or patches.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`.

### Persistent Storage Layout

All stateful data lives on the USB mSATA SSD:

| Path | Contents |
|---|---|
| `/mnt/telemetry-data/kanban/.board_state.json` | Board column/task state |
| `/mnt/telemetry-data/kanban/config.json` | Runner config & LLM endpoint |
| `/mnt/telemetry-data/kanban/archive/` | Timestamped project snapshots |
| `/mnt/telemetry-data/kanban/projects/<ID>` | Per-project Git repos |

### Hardware Telemetry Integration

The runner's metrics ring (`lab-runner/metrics_ring.py`) collects GPU utilization, power draw, and thermal data from the homelab hardware. It reads from:

- **GPU load**: `/sys/devices/gpu.0/load` or Intel DRM `gt_cur_freq_mhz` / `gt_max_freq_mhz` ratio.
- **Power**: INA3221 I²C power monitors via `/sys/bus/i2c/drivers/ina3221/` hwmon paths.
- **Thermal**: `/sys/class/thermal/thermal_zone*/temp`.

This feeds real-time hardware health into the Kanban context, useful for TDD runs on edge devices like the AGX Orin (which carries an RTL8822CE Wi-Fi adapter and multiple downstream USB/network interfaces).

## Deployment & Wiring

### Service Management

The runner runs as an **OpenRC** service named `ee-kanban` on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and all runtime dependencies are baked into the overlay archive `infra-pi-01.apkovl.tar.gz`, which is served by `pihole.home` at boot time. This ensures the Kanban runner survives every reboot without manual intervention.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview server | `8095` | HTTP |
| Caddy reverse proxy | `443` | HTTPS (TLS) |

External access flows through `pihole.home` DNS → Caddy TLS termination → `infra-pi-01:8088`. Sandbox artifacts are served directly on `sandbox.home:8095`.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the overlay archive reflects any dependency changes.

### Sandbox Deployment Flow

1. Developer clicks **🚀 Sandbox** in the Kanban UI.
2. `POST /api/project/deploy-sandbox` triggers an SSH `tar` transfer (excluding `.git`) to `sandbox.home`.
3. Files land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. The detached preview HTTP server restarts on `:8095`, serving the live prototype.

This two-plane split keeps the control plane (Git, board state, AI orchestration) isolated from the execution plane (untrusted prototype code), reducing blast radius during hardware TDD cycles.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design intent |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **TDD** | Test-Driven Development — write tests before code; here applied to hardware workflows |
| **LLM** | Large Language Model — AI model powering the Architect and decomposition stages |
| **API** | Application Programming Interface — REST endpoints for project management |
| **DNS** | Domain Name System — resolves hostnames like `kanban.home` to IPs |
| **TLS** | Transport Layer Security — encrypts HTTPS traffic via Cloudflare wildcard certs |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **IaC** | Infrastructure as Code — declarative server config managed

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:17 AM EST.*
