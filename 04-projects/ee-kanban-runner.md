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
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove an archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart server |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** UI provides timestamped archive snapshots into `archive/<ID>_<TS>/`. Restoring an archive rehydrates tasks, artifacts, and the Git repo back into the active workspace. Archive deletion is permanent.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during atomic dev decomposition without leaving the Kanban board.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This isolates runtime execution from the control plane, preventing board state corruption from prototype code.

### Hardware Telemetry Integration

The `metrics_ring.py` module collects GPU utilization, power draw (via INA3221 I²C sensors), and thermal zone temperatures from the execution plane. It reads from `/sys/devices/gpu.0/load`, `/sys/class/drm/card*/gt_cur_freq_mhz`, and `/sys/class/thermal/thermal_zone*/temp`, outputting structured metrics for monitoring.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, all persistent state is stored on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`. The OpenRC overlay (`infra-pi-01.apkovl.tar.gz`) is served by `pihole.home` via TFTP/HTTP during boot, ensuring the service definition survives reboots.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| DNS & TLS ingress | `53`, `443` | DNS, HTTPS |

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles file synchronization, service restarts, and any configuration changes required for the new release.

### SSH Artifact Transfer

Sandbox deployment uses SSH with `tar --exclude=.git` to transfer project artifacts to `sandbox.home`. The `.git` directory is excluded to keep transfers lean and avoid leaking repository history to the staging plane.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase confirming the design meets spec under real conditions |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **TDD** | Test-Driven Development — writing tests before code to enforce correctness |
| **LLM** | Large Language Model — AI model used for architectural reasoning and code generation |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **APKOVl** | Alpine Package Keeper Overlay — persistent config archive for diskless Alpine |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **I²C** | Inter-Integrated Circuit — low-speed serial bus for sensor communication |
| **GPU** | Graphics Processing Unit — parallel compute hardware used for AI inference |
| **REST** | Representational State Transfer — API style using HTTP methods (GET, POST) |
| **SSD** | Solid-State Drive — persistent flash storage |
| **mSATA** | mini-SATA — compact SATA form factor for SSDs |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and commands |
| **QA** | Quality Assurance — automated testing layer before code promotion |
| **Caddy** | Web server with automatic HTTPS and reverse proxy capabilities |

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:19 AM EST.*
