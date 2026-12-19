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

The platform exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

### Multi-Project & Archive Manager (`📁 Projects & Archives`)

The archive system captures timestamped snapshots of tasks, artifacts, and the full Git repo into `archive/<ID>_<TS>/`. Restoring an archive rehydrates the workspace to that exact state. Archives can be permanently deleted via the API.

### Real-Time Live Preview (`🖥️ Live Preview`)

A docked split-pane drawer provides live local browser `srcdoc` rendering with a `</> Code` toggle. It auto-refreshes on `AI-Dev` file writes and patches, giving immediate visual feedback during atomic development cycles.

### Sandbox Deployment (`🚀 Sandbox`)

Triggering `POST /api/project/deploy-sandbox` syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This enables remote staging and stakeholder review without touching the control plane.

### Metrics & Hardware Telemetry

The `lab-runner/metrics_ring.py` script collects GPU utilization, power draw (via INA3221 I²C sensors), and thermal zone temperatures from `/sys/class/thermal/thermal_zone*/temp`. It supports both Intel GPU (`/sys/devices/gpu.0/load`) and DRM-based frequency scaling (`gt_cur_freq_mhz` / `gt_max_freq_mhz`) for diverse hardware targets.

## Deployment & Wiring

### Ports & Services

| Service | Port | Host | Protocol |
|---|---|---|---|
| Kanban API & UI | `8088` | `infra-pi-01` | HTTP/HTTPS |
| Sandbox Preview | `8095` | `sandbox.home` | HTTP |
| DNS & TLS | `53`, `443` | `pihole.home` | DNS/TLS |

### Service Management

The EE Kanban runner operates as an **OpenRC** service named `ee-kanban` on Alpine Linux. The service binary resides at `/opt/ee-kanban-runner` and is persisted across PXE reboots via the `apkovl` overlay archive hosted on `pihole.home`.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles file synchronization, service restarts, and configuration validation across the control plane.

### Storage Layout

| Path | Purpose |
|---|---|
| `/mnt/telemetry-data/kanban` | Persistent SSD root for board state, config, archives, Git repos |
| `/opt/ee-kanban-runner` | Service binary and runtime code |
| `/mnt/ssd/ee-sandbox/<PROJECT_ID>` | Staging area on sandbox for live prototypes |

### Hardware Context

The homelab includes edge devices such as the **AGX Orin** (identified in `homelab-iac/hardware/agx-orin.yaml`) with Realtek RTL8822CE Wi-Fi and multiple USB/network interfaces. These devices serve as potential sandbox targets or telemetry sources for hardware-in-the-loop testing during DVT/PVT phases.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability and reliability |
| **PVT** | Production Validation Test — final phase validating production-line readiness |
| **LLM** | Large Language Model — AI model powering the Architect and decomposition stages |
| **API** | Application Programming Interface — REST endpoints for project and archive management |
| **REST** | Representational State Transfer — architectural style for the HTTP API |
| **DNS** | Domain Name System — resolves hostnames like `kanban.home` to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTPS traffic via wildcard certificates |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux for service management |
| **IaC** | Infrastructure as Code — declarative configuration managed via Ansible |
| **SSD** | Solid State Drive — persistent USB mSATA storage for board state and repos |
| **SSH** | Secure Shell — encrypted protocol for file transfer to the sandbox plane |
| **QA** | Quality Assurance — behavioral sandbox testing layer for code correctness |
| **GPU** | Graphics Processing Unit — hardware monitored for utilization metrics |
| **I²C** | Inter-Integrated Circuit — bus protocol used to read INA3221 power sensors |
| **AGX Orin** | NVIDIA Jetson AGX Orin — edge AI computing module in the homelab |
| **Caddy** | Web server handling automatic TLS via Cloudflare DNS-01 challenges |
| **APKOVl** | Alpine Package Keep-Out Volume — overlay archive persisting packages across reboots |
| **Git** | Distributed version control system for per-project source code management

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:16 AM EST.*
