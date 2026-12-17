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
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

### Multi-Project & Archive Manager (`📁 Projects & Archives`)

Archives are timestamped snapshots stored in `archive/<ID>_<TS>/`. They capture the full project state—tasks, artifacts, and the Git repo—enabling point-in-time rollback. Restoring an archive overwrites the active workspace with the snapshot contents.

### Real-Time Live Preview (`🖥️ Live Preview`)

A docked split-pane drawer provides live local browser `srcdoc` rendering with a `</> Code` toggle. The preview auto-refreshes on `AI-Dev` file writes and patches, giving immediate visual feedback during the atomic development loop.

### Sandbox Deployment (`🚀 Sandbox`)

The `POST /api/project/deploy-sandbox` endpoint syncs project files to `sandbox.home` via SSH and restarts the detached preview HTTP server on `:8095`. This enables remote staging and validation of prototypes outside the control plane.

### Hardware Telemetry Integration

The runner integrates with hardware monitoring via `metrics_ring.py`, which reads GPU load from `/sys/devices/gpu.0/load` or Intel DRM sysfs paths (`/sys/class/drm/card*/gt_cur_freq_mhz`), power draw from INA3221 I2C sensors (`/sys/bus/i2c/drivers/ina3221/*/hwmon/hwmon*/power*_input`), and thermal data from `/sys/class/thermal/thermal_zone*/temp`. This telemetry feeds into the Kanban board's hardware-aware task scheduling.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. It is configured to start automatically and persists across PXE reboots via the `apkovl` overlay archive mechanism. The service binary and runtime live at `/opt/ee-kanban-runner`, with all mutable state directed to the persistent SSD mount at `/mnt/telemetry-data/kanban`.

### Port & Network Map

| Service | Port | Protocol |
|---|---|---|
| Kanban API & UI | `8088` | HTTP/HTTPS |
| Sandbox Preview | `8095` | HTTP |
| Caddy TLS Proxy | `443` | HTTPS |

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles file synchronization, service restarts, and any configuration changes required for the new version.

### Storage Layout

| Path | Purpose |
|---|---|
| `/opt/ee-kanban-runner` | Service binary & runtime |
| `/mnt/telemetry-data/kanban` | Board state, config, archives |
| `/mnt/ssd/ee-sandbox/` | Sandbox project artifacts |
| `projects/<PROJECT_ID>` | Per-project Git repos |

### Persistence Strategy

Because `infra-pi-01` boots diskless via PXE, all persistent state is stored on the USB mSATA SSD. The `apkovl` overlay (`infra-pi-01.apkovl.tar.gz`) is served by `pihole.home` and contains the OpenRC service configuration and any boot-time customizations. This ensures the Kanban runner survives reboots without local storage.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design intent |
| **DVT** | Design Validation Test — mid-phase confirming design meets specs under real conditions |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **LLM** | Large Language Model — AI model used for task decomposition and code generation |
| **API** | Application Programming Interface — REST endpoints for programmatic control |
| **REST** | Representational State Transfer — architectural style for web-based APIs |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts network traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — boots a machine over the network |
| **OpenRC** | Dependency-based init system used by Alpine Linux |
| **IaC** | Infrastructure as Code — managing infrastructure via declarative configs |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **SSD** | Solid-State Drive — persistent flash storage |
| **GPU** | Graphics Processing Unit — parallel compute hardware monitored via sysfs |
| **I2C** | Inter-Integrated Circuit — low-speed serial bus for sensor communication |
| **INA3221** | Texas Instruments power monitor IC on I2C bus |
| **DRM** | Direct Rendering Manager — Linux kernel subsystem for graphics |
| **Caddy** | Web server providing automatic HTTPS with Cloudflare DNS-01 |
| **Ansible** | Automation tool for configuration management and deployment |
| **srcdoc** | HTML iframe attribute for inline document rendering |
| **QA**

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:02 PM EST.*
