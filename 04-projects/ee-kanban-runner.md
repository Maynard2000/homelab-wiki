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

**Multi-Project & Archive Manager** (`📁 Projects & Archives`):

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | Lists active projects & archives |
| `/api/project/archive` | `POST` | Snapshots tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restores from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently removes archive |

**Real-Time Live Preview** (`🖥️ Live Preview`):
Docked split-pane drawer with live local browser `srcdoc` rendering, `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches.

**Sandbox Deployment** (`🚀 Sandbox`):
`POST /api/project/deploy-sandbox` syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`.

### Persistent Storage Layout

All stateful data resides on the USB mSATA SSD at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

### Metrics & Hardware Telemetry

The `metrics_ring.py` module collects GPU utilization, power draw, and thermal data from the execution plane. It reads from:

- **GPU load**: `/sys/devices/gpu.0/load` (Intel) or `/sys/class/drm/card*/gt_cur_freq_mhz` (Intel discrete)
- **Power**: INA3221 I2C sensors via `/sys/bus/i2c/drivers/ina3221/*/*/hwmon/hwmon*/power*_input`
- **Thermal**: `/sys/class/thermal/thermal_zone*/temp`

This telemetry feeds back into the runner's awareness of resource constraints on the staging hardware.

## Deployment & Wiring

### Service Management

The control plane runs as an **OpenRC** service named `ee-kanban` on Alpine Linux. Because `infra-pi-01` is diskless (PXE-booted), the service definition and all runtime dependencies are baked into the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. This ensures the Kanban service survives every reboot without manual intervention.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Port & Network Summary

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| DNS ingress | `53` | UDP/TCP |
| TLS termination | `443` | HTTPS |

### Sandbox Artifact Flow

1. Developer triggers `POST /api/project/deploy-sandbox` from the Kanban UI.
2. Runner tars the project directory (excluding `.git`) and SCPs it to `sandbox.home`.
3. Artifacts land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. A detached HTTP server restarts on `:8095`, serving the live prototype.

### Hardware Target Notes

The staging hardware (AGX Orin) features a Realtek RTL8822CE 802.11ac PCIe wireless adapter (`wlP1p1s0`) and multiple USB interfaces. Network interfaces are inventoried in `homelab-iac/hardware/agx-orin.yaml` for automated provisioning.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability |
| **PVT** | Production Validation Test — final phase validating production-line readiness |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **LLM** | Large Language Model — AI model powering the autonomous task runner |
| **API** | Application Programming Interface — HTTP endpoints for programmatic access |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and commands |
| **SCP** | Secure Copy — file transfer over SSH |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **GPU** | Graphics Processing Unit — parallel compute hardware |
| **I2C** | Inter-Integrated Circuit — low-speed sensor bus protocol |
| **INA3221** | Texas Instruments power monitor IC on I2C bus |
| **OpenRC** | Dependency-based init system used by Alpine Linux |
| **APKOVl** | Alpine Package Overlay — persistent config archive for diskless boots |
| **SSD** | Solid-State Drive — persistent flash storage |
| **PCIe** | Peripheral Component Interconnect Express — high-speed expansion bus |
| **Caddy** | Web server handling automatic

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:38 PM EST.*
