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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS in Caddy.

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Action |
|---|---|---|
| List projects | `GET /api/projects` | Active + archive snapshots |
| Archive project | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore project | `POST /api/project/restore` | Restore to workspace |
| Delete archive | `POST /api/project/archive/delete` | Permanent removal |
| Deploy sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle management. Archiving snapshots tasks, artifacts, and the Git repo into a timestamped directory (`archive/<ID>_<TS>/`). Restoring pulls that snapshot back into the active workspace. Archives can be permanently deleted when no longer needed.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with:

- Live local browser `srcdoc` rendering for instant visual feedback.
- A `</> Code` toggle for switching between rendered output and source.
- Auto-refresh triggered on `AI-Dev` file writes and patches.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` via SSH and restarts the detached preview HTTP server on `:8095`. This gives stakeholders a live URL to interact with prototypes without touching the control plane.

### Metrics & Hardware Telemetry

The `lab-runner/metrics_ring.py` script collects GPU utilization, power draw, and thermal data from the hardware under test. It reads from:

- `/sys/devices/gpu.0/load` for GPU load percentage.
- `/sys/bus/i2c/drivers/ina3221/` for INA3221 power monitor rails.
- `/sys/class/drm/card*/gt_cur_freq_mhz` as a fallback GPU metric.
- `/sys/class/thermal/thermal_zone*/temp` for thermal zone temperatures.

This feeds the TDD runner's hardware validation loop, ensuring that generated code is tested against real sensor and power telemetry.

## Deployment & Wiring

### Ports & Services

| Service | Port | Host |
|---|---|---|
| Kanban board & API | `8088` | `infra-pi-01.home` |
| Sandbox preview | `8095` | `sandbox.home` |
| DNS & TLS ingress | `443` | `pihole.home` |

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on the Alpine Linux control plane host. Because `infra-pi-01` boots diskless via PXE, the service definition and all runtime state are persisted inside the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. On every boot, the overlay is fetched, and the service starts automatically from `/opt/ee-kanban-runner`.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the persistent data directory at `/mnt/telemetry-data/kanban` remains intact.

### Sandbox Sync Flow

1. Developer clicks **🚀 Sandbox** in the Kanban UI.
2. `POST /api/project/deploy-sandbox` fires.
3. Runner tars project files (excluding `.git`) and SCPs to `sandbox.home:/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. A detached HTTP server restarts on `:8095`, serving the prototype.
5. Stakeholders access the live preview at `sandbox.home:8095`.

### Persistence Layout

| Path | Purpose |
|---|---|
| `/mnt/telemetry-data/kanban` | Board state, config, archives |
| `/opt/ee-kanban-runner` | Runner code & service |
| `/mnt/ssd/ee-sandbox/` | Sandbox project artifacts |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — second phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **TDD** | Test-Driven Development — writing tests before (or alongside) implementation code |
| **LLM** | Large Language Model — AI model used for code generation and design reasoning |
| **API** | Application Programming Interface — HTTP endpoints for programmatic control |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — boots a machine over the network without a local disk |
| **OpenRC** | A service manager used by Alpine Linux (alternative to systemd) |
| **SCP** | Secure Copy Protocol — file transfer over SSH |
| **SSH** | Secure Shell — encrypted remote login and command execution |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **GPU** | Graphics Processing Unit — parallel compute hardware used for AI inference |
| **INA3221** | A power monitor IC that

---
*Curated by Raphael from Git + RAG on 2026-12-15 03:30 AM EST.*
