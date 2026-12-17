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

The runner exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle control. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls those artifacts back into the active workspace. Deletion is permanent—no trash bin.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during atomic dev decomposition without leaving the Kanban board.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` via SSH and restarts the detached preview HTTP server on `:8095`. This isolates runtime execution from the control plane, preventing any sandbox crash from affecting board state or Git history.

### Hardware Telemetry Integration

The `lab-runner/metrics_ring.py` module collects GPU load, power draw (via INA3221 I²C sensors), and thermal zone temperatures from `/sys/class/thermal/thermal_zone*/temp`. On Jetson-class hardware (e.g., AGX Orin), it reads GPU utilization from `/sys/devices/gpu.0/load` or falls back to DRM frequency scaling ratios (`gt_cur_freq_mhz` / `gt_max_freq_mhz`). This telemetry feeds into the runner's awareness of hardware resource constraints during task execution.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** (not systemd) on the Alpine Linux diskless boot environment. The service binary lives at `/opt/ee-kanban-runner` and is persisted across PXE re-provisions via the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`.

### Port Map

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

### Deploying Updates

Updates are pushed via Ansible from the homelab-iac repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles file sync, service restart, and any dependency updates. The `deploy-ee-kanban.yml` playbook is the single source of truth for rolling out changes to both the control plane and sandbox runtime.

### Storage Layout

| Path | Purpose |
|---|---|
| `/mnt/telemetry-data/kanban` | Persistent SSD (board, config, repos) |
| `/mnt/ssd/ee-sandbox/<PROJECT_ID>` | Sandbox artifacts on staging host |
| `/opt/ee-kanban-runner` | Service binary & runtime |

### Network Topology

All traffic flows through `pihole.home` as the DNS resolver and TLS terminator. The `kanban.home` hostname resolves via Pi-hole's split-DNS and redirects to the Cloudflare-proxied wildcard domain `maynard-homelab.dev`. SSH between `infra-pi-01` and `sandbox.home` uses key-based auth for artifact sync—no passwords in playbooks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability |
| **PVT** | Production Validation Test — final phase validating production process |
| **LLM** | Large Language Model — AI model powering the Architect and Dev stages |
| **API** | Application Programming Interface — REST endpoints for automation |
| **Git** | Distributed version control system for tracking code changes |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **I²C** | Inter-Integrated Circuit — low-speed bus for sensor communication |
| **INA3221** | Texas Instruments power monitor chip on I²C bus |
| **DRM** | Direct Rendering Manager — Linux kernel subsystem for GPU access |
| **AGX Orin** | NVIDIA Jetson AGX Orin — edge AI compute module with integrated GPU |
| **Ansible** | Declarative automation tool for config management and deployments |
| **Caddy** | Web server with automatic HTTPS and reverse proxy capabilities |
| **Pi-hole** | Network-level ad blocker doubling as DNS resolver |
| **mSATA** | Mini-SATA form factor SSD used for persistent storage |
|

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:09 PM EST.*
