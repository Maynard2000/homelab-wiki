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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS via Caddy.

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Purpose |
|---|---|---|
| List Projects | `GET /api/projects` | Active projects + archives |
| Archive | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore | `POST /api/project/restore` | Restore from snapshot |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel manages the full project lifecycle. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls them back into the active workspace. Archives can be permanently deleted when no longer needed.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This provides a remote, accessible URL for stakeholders to review live prototypes without needing access to the control plane.

### Hardware Telemetry Integration

The runner integrates with hardware monitoring via `metrics_ring.py`, which reads GPU load from `/sys/devices/gpu.0/load` or Intel DRM frequency scaling paths, power draw from INA3221 I2C sensors (`/sys/bus/i2c/drivers/ina3221/`), and thermal data from `/sys/class/thermal/thermal_zone*/temp`. This enables resource-aware task scheduling on edge hardware like the AGX Orin.

## Deployment & Wiring

### Ports & Services

| Service | Port | Host |
|---|---|---|
| Kanban API & Board | `8088` | `infra-pi-01.home` |
| Sandbox Preview | `8095` | `sandbox.home` |
| DNS & TLS Ingress | `80/443` | `pihole.home` |

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on the Alpine Linux control plane. It starts from `/opt/ee-kanban-runner` and survives diskless PXE reboots because its state directory (`/mnt/telemetry-data/kanban`) resides on persistent USB mSATA storage. The `apkovl` overlay tarball (`infra-pi-01.apkovl.tar.gz`) is served by `pihole.home` to ensure the service configuration is reapplied on every boot.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring configuration consistency across the control plane.

### Sandbox Sync Mechanism

Project artifacts are transferred to `sandbox.home` via SSH using `tar --exclude=.git` to strip version control history before transfer. Files land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>` where a detached HTTP server serves them on port `8095`. The sync is triggered programmatically from the Kanban UI or via the API endpoint.

### DNS & TLS Flow

1. User navigates to `http://kanban.home`
2. Pi-hole split-DNS resolves and issues a `302` redirect
3. Browser lands on `https://maynard-homelab.dev`
4. Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate
5. Request proxies to `infra-pi-01.home:8088`

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design intent |
| **DVT** | Design Validation Test — mid-phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **LLM** | Large Language Model — AI model powering the architect and dev stages |
| **API** | Application Programming Interface — HTTP endpoints for automation |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — boots machines over network |
| **OpenRC** | Init system used by Alpine Linux for service management |
| **IaC** | Infrastructure as Code — declarative config managed in Git |
| **SSD** | Solid State Drive — persistent storage medium |
| **SSH** | Secure Shell — encrypted remote file transfer and command execution |
| **QA** | Quality Assurance — automated testing and validation layer |
| **GPU** | Graphics Processing Unit — parallel compute hardware monitored for load |
| **I2C** | Inter-Integrated Circuit — low-speed bus for sensor communication |
| **AGX Orin** | NVIDIA embedded AI computer with integrated GPU and sensors |
| **Caddy** | Web server handling TLS termination and reverse proxying |
| **Pi-hole** | Network-level ad blocker doubling as DNS server for split-DNS |

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:16 PM EST.*
