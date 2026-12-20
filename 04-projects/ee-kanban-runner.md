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
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |

**Real-Time Live Preview** (`🖥️ Live Preview`):
Docked split-pane drawer with live local browser `srcdoc` rendering, `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches.

**Sandbox Deployment** (`🚀 Sandbox`):
`POST /api/project/deploy-sandbox` syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`.

### Persistent Storage Layout

All stateful data resides on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runtime configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

### Metrics & Hardware Telemetry

The `metrics_ring.py` module collects GPU utilization, power draw, and thermal data from the execution plane. It reads from `/sys/devices/gpu.0/load` (or falls back to `/sys/class/drm/card*/gt_cur_freq_mhz` for Intel GPUs), aggregates power via INA3221 I²C sensors (`/sys/bus/i2c/drivers/ina3221/`), and samples thermal zones from `/sys/class/thermal/thermal_zone*/temp`. This feeds the homelab's observability stack.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy (ingress) | `443` | HTTPS |

### Service Management

The EE Kanban runner operates as an **OpenRC** service named `ee-kanban` on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and all runtime dependencies are baked into the overlay archive `infra-pi-01.apkovl.tar.gz`, which is fetched from `pihole.home` at boot. This ensures the Kanban service starts automatically after every reboot without manual intervention.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest application code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the overlay archive reflects any new dependencies.

### Sandbox Artifact Sync

Project artifacts are deployed to the staging plane via SSH using `tar --exclude=.git` to strip version control history before transfer. Files land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>` on `sandbox.home`, where a detached HTTP server serves them on port `8095`. The `POST /api/project/deploy-sandbox` endpoint automates this entire flow from the Kanban UI.

### Network Topology Summary

```
[Browser] → pihole.home (Caddy, 443/TLS)
  → 302 redirect → maynard-homelab.dev
    → infra-pi-01.home:8088 (Kanban control plane)
    → sandbox.home:8095 (live prototype preview)
```

All inter-plane communication stays on the local network. SSH is used for artifact transfer between the control plane and the sandbox. No external dependencies are required beyond the Cloudflare DNS-01 challenge for wildcard TLS certificate issuance.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **LLM** | Large Language Model — AI model used for architectural reasoning and code generation |
| **API** | Application Programming Interface — HTTP endpoints for programmatic control |
| **Git** | Distributed version control system for tracking code changes |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **SSD** | Solid State Drive — persistent flash storage |
| **GPU** | Graphics Processing Unit — secondary processor used for AI inference |
| **I²C** | Inter-Integrated Circuit — low-speed bus for sensor communication |
| **INA3221** | Texas Instruments power monitor chip read via I²C for wattage telemetry |
| **Caddy** | Web server providing automatic HTTPS and reverse proxy functionality |
| **Overlay archive** |

---
*Curated by Raphael from Git + RAG on 2026-12-20 10:05 AM EST.*
