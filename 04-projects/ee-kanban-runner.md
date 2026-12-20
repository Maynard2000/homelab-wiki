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
| List Projects | `GET /api/projects` | Active + archived snapshots |
| Archive | `POST /api/project/archive` | Snapshot tasks, artifacts, Git |
| Restore | `POST /api/project/restore` | Restore into active workspace |
| Delete Archive | `POST /api/project/archive/delete` | Permanently remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to sandbox, restart `:8095` |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle management. Archiving snapshots tasks, artifacts, and the per-project Git repo into `archive/<ID>_<TS>/`. Restoring pulls those artifacts back into the active workspace. Deletion is permanent—no trash or soft-delete.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase without leaving the Kanban board.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This isolates runtime execution from the control plane, preventing any sandbox crash from affecting the Kanban board or Git repos.

### Metrics & Hardware Telemetry

The `lab-runner/metrics_ring.py` module collects GPU utilization, power draw, and thermal data from the execution hardware. It reads from `/sys/devices/gpu.0/load` for GPU load, `/sys/bus/i2c/drivers/ina3221/` for INA3221 power monitors, and `/sys/class/thermal/thermal_zone*/temp` for thermal zones. This telemetry feeds back into the Kanban board's task monitoring, giving visibility into hardware resource consumption during TDD runs.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and all runtime state are baked into the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. On each boot, Alpine loads this overlay, restoring the service config and all persistent paths.

### Persistent Storage Layout

| Path | Contents |
|---|---|
| `/mnt/telemetry-data/kanban` | Board state, config, archives |
| `/mnt/telemetry-data/kanban/projects/` | Per-project Git repos |
| `/mnt/ssd/ee-sandbox/` | Sandbox artifacts (remote) |

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the overlay archive reflects any configuration changes.

### Network & Port Summary

| Service | Port | Protocol |
|---|---|---|
| Kanban Board & API | `8088` | HTTP/HTTPS |
| Sandbox Preview | `8095` | HTTP |
| DNS & TLS Ingress | `53`, `443` | UDP/TCP |

All external access routes through `pihole.home` → Caddy → Cloudflare DNS-01 wildcard TLS. Internal SSH transfers between `infra-pi-01` and `sandbox.home` use `tar --exclude=.git` for artifact sync.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **TDD** | Test-Driven Development — writing tests before code to enforce correctness |
| **LLM** | Large Language Model — AI model used for architectural reasoning and code generation |
| **API** | Application Programming Interface — HTTP endpoints for programmatic control |
| **Git** | Distributed version control system for tracking code and project history |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **GPU** | Graphics Processing Unit — parallel compute hardware used for AI inference |
| **INA3221** | Texas Instruments power monitor IC for measuring voltage/current on rails |
| **OpenRC** | Dependency-based init system used by Alpine Linux |
| **APKOVl** | Alpine Package Keep-Out Volume — overlay archive persisting config across PXE boots |
| **SSD** | Solid-State Drive — persistent flash storage |
| **Caddy** | Web server providing automatic HTTPS with built-in ACME/TLS support |
| **ACME** | Automatic Certificate Management Environment — protocol for automated TLS certs |
| **srcdoc** | HTML iframe attribute for embedding inline HTML content directly |

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:03 AM EST.*
