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

### Multi-Project & Archive Manager

The **📁 Projects & Archives** UI provides timestamped archive snapshots into `archive/<ID>_<TS>/`. Restoring an archive rehydrates tasks, artifacts, and the Git repo back into the active workspace. Archive deletion is permanent.

### Real-Time Live Preview

The **🖥️ Live Preview** is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during atomic development tasks.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts arrive via SSH using `tar --exclude=.git` to avoid transferring repository history.

### Metrics & Hardware Telemetry

The `lab-runner/metrics_ring.py` script collects GPU utilization, power draw, and thermal data from sysfs paths (`/sys/devices/gpu.0/load`, INA3221 I²C power monitors, `/sys/class/thermal/thermal_zone*/temp`). This feeds hardware health monitoring into the runner's decision loop, ensuring thermal or power constraints don't block task execution.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and all runtime state are persisted through the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. On each boot, Alpine restores the overlay, making `/opt/ee-kanban-runner` and its persistent data at `/mnt/telemetry-data/kanban` available immediately.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

### Deploying Updates

Updates are pushed via Ansible from the `homelab-iac` repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service. The persistent data directory (`/mnt/telemetry-data/kanban`) is untouched by deployments, preserving board state, archives, and project Git repos across updates.

### SSH Artifact Transfer

Sandbox deployments use SSH to push tarballs to `sandbox.home`. The `--exclude=.git` flag ensures only working-tree artifacts are transferred, keeping sync payloads small and avoiding credential leakage through repository history.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability and reliability |
| **PVT** | Production Validation Test — final phase validating production-line readiness |
| **TDD** | Test-Driven Development — writing tests before (or alongside) implementation code |
| **LLM** | Large Language Model — AI model used for architectural reasoning and code generation |
| **API** | Application Programming Interface — REST endpoints for programmatic control |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS connections |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **SSD** | Solid-State Drive — persistent flash storage used for board state and repos |
| **OpenRC** | Dependency-based init system used by Alpine Linux for service management |
| **GPU** | Graphics Processing Unit — hardware monitored for utilization during tasks |
| **I²C** | Inter-Integrated Circuit — low-speed bus used to read power monitor chips (INA3221) |
| **sysfs** | Virtual filesystem in Linux exposing kernel and hardware device information |
| **QA** | Quality Assurance — behavioral sandbox testing layer for decomposed tasks |
| **REST** | Representational State Transfer — architectural style for the HTTP API |
| **Caddy** | Web server handling TLS termination and reverse proxying |
| **Ansible** | Automation tool for deploying configuration and code to remote hosts |

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:09 PM EST.*
