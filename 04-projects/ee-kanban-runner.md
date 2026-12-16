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

The runner exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox & restart |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** UI provides timestamped archive snapshots. Archiving captures tasks, artifacts, and the full Git repo into `archive/<ID>_<TS>/`. Restoring brings any snapshot back into the active workspace. Archives can be permanently deleted when no longer needed.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This provides remote staging for stakeholder review without touching the control plane.

### Metrics & Hardware Telemetry

The lab-runner includes a `metrics_ring.py` module that reads GPU load from `/sys/devices/gpu.0/load` or Intel DRM sysfs paths (`gt_cur_freq_mhz` / `gt_max_freq_mhz`), power draw via INA3221 I²C sensors (`hwmon` power inputs), and thermal zone temperatures from `/sys/class/thermal/thermal_zone*/temp`. This feeds the homelab's observability stack.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and all persistent state are captured in the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. On each boot, the overlay is fetched, restoring the service config, application code at `/opt/ee-kanban-runner`, and symlinks to the persistent data mount.

### Persistent Storage Layout

| Path | Content |
|---|---|
| `/mnt/telemetry-data/kanban` | Board state, config, archives |
| `/mnt/telemetry-data/kanban/projects/` | Per-project Git repos |
| `/mnt/ssd/ee-sandbox/` | Sandbox staging (sandbox.home) |

### Deploying Updates

Updates are pushed via Ansible from the `homelab-iac` repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles code sync, service restart, and any configuration changes. The `deploy-ee-kanban.yml` playbook is the single entry point for all updates to both the control plane and sandbox runtime.

### Port & DNS Summary

| Service | Port | DNS Name |
|---|---|---|
| Kanban API & UI | `8088` | `kanban.home` → `maynard-homelab.dev` |
| Sandbox Preview | `8095` | `sandbox.home` |
| DNS / TLS | `53`, `443` | `pihole.home` |

### Related Hardware

The homelab includes an **AGX Orin** node (`agx-orin.yaml` in `homelab-iac/hardware/`) with an RTL8822CE Wi-Fi adapter and multiple Ethernet interfaces, available for GPU-accelerated inference workloads that the LLM-agnostic runner can target.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **LLM** | Large Language Model — AI model used for code generation and design reasoning |
| **API** | Application Programming Interface — REST endpoints for programmatic control |
| **Git** | Distributed version control system for tracking code changes |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Init system and service manager used by Alpine Linux |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts network traffic (HTTPS) |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and commands |
| **I²C** | Inter-Integrated Circuit — low-speed bus for sensor communication |
| **GPU** | Graphics Processing Unit — parallel compute hardware for AI inference |
| **QA** | Quality Assurance — automated testing and validation layer |
| **REST** | Representational State Transfer — architectural style for web APIs |
| **Ansible** | Automation tool for configuration management and deployment |
| **AGX Orin** | NVIDIA Jetson AGX Orin — embedded GPU compute module |
| **mSATA** | Mini-SATA — compact SSD form factor used for persistent storage |
| **Caddy** | Web server providing automatic HTTPS with

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:32 PM EST.*
