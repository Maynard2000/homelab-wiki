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
| List Projects | `GET /api/projects` | Active projects + archives |
| Archive | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore | `POST /api/project/restore` | Restore from snapshot |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle management. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls them back into the active workspace. Deletion is permanent.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This isolates runtime execution from the control plane, keeping the board responsive even under heavy prototype load.

### Persistence & Diskless Boot

Because `infra-pi-01` boots diskless via Alpine PXE, all stateful data is written to the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`. The OpenRC overlay (`infra-pi-01.apkovl.tar.gz`) is stored on `pihole.home` and fetched at boot, ensuring the `ee-kanban` service is registered and starts automatically after every PXE cycle.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban API & UI | `8088` | HTTP/HTTPS |
| Sandbox Preview | `8095` | HTTP |
| DNS & Redirect | `53`/`80` | DNS/HTTP |

### Service Management

The `ee-kanban` service runs under **OpenRC** (not systemd), consistent with the Alpine Linux base on `infra-pi-01`. The service binary lives at `/opt/ee-kanban-runner` and is registered via the PXE overlay archive.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the overlay archive on `pihole.home` reflects any service changes.

### Sandbox SSH Sync

Project deployment to `sandbox.home` uses SSH with `tar --exclude=.git` to transfer artifacts into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. The detached HTTP server on port `8095` is restarted automatically after sync, making the latest prototype available immediately.

### Hardware Telemetry Integration

The `metrics_ring.py` module on edge devices (e.g., AGX Orin) reads GPU load from `/sys/devices/gpu.0/load`, power draw via INA3221 I2C sensors, and thermal zone temperatures. This data feeds back into the Kanban board's hardware test validation, closing the loop between physical device state and the TDD pipeline.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design intent |
| **DVT** | Design Validation Test — mid-phase confirming design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **TDD** | Test-Driven Development — writing tests before code to enforce correctness |
| **LLM** | Large Language Model — AI model powering the Architect and Dev stages |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **SSH** | Secure Shell — encrypted remote command/file transfer protocol |
| **API** | Application Programming Interface — HTTP endpoints for programmatic control |
| **GPU** | Graphics Processing Unit — parallel compute chip used for AI inference |
| **I2C** | Inter-Integrated Circuit — low-speed sensor bus protocol |
| **AGX Orin** | NVIDIA Jetson edge AI computer with integrated GPU and sensors |
| **Caddy** | Web server with automatic HTTPS and reverse proxy capabilities |
| **mSATA** | Mini-SATA SSD form factor used for persistent storage |
| **QA** | Quality Assurance — automated testing and validation layer |

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:17 PM EST.*
