# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE [Kanban](/glossary#kanban) + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **[EVT](/glossary#evt)**, **[DVT](/glossary#dvt)**, and **[PVT](/glossary#pvt)** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the [LLM](/06-learning/how-rag-works) reasons about system structure.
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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home`, issuing a `302` redirect to `https://maynard-homelab.dev` (Cloudflare DNS-01 wildcard TLS in Caddy).

## Configuration & Components

### Key Features & API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle management. Archiving snapshots tasks, artifacts, and the per-project Git repo into `archive/<ID>_<TS>/`. Restoring pulls those artifacts back into the active workspace. Deletion is permanent — no trash, no undo.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition loop.

### Sandbox Deployment

The **🚀 Sandbox** button calls `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts arrive via SSH using `tar --exclude=.git` to keep the staging area clean of repository history.

### Metrics & Hardware Telemetry

The runner integrates with `metrics_ring.py` for hardware-aware monitoring. It reads GPU load from `/sys/devices/gpu.0/load`, power draw via INA3221 I²C sensors (`/sys/bus/i2c/drivers/ina3221/`), and thermal data from `/sys/class/thermal/thermal_zone*/temp`. This enables resource-aware task scheduling on edge hardware like the AGX Orin.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP/HTTPS |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. It is configured from `/opt/ee-kanban-runner` and survives diskless PXE reboots because the `apkovl` overlay archive on `pihole.home` restores the service configuration and persistent data mount on every boot.

### Deploying Updates

Updates are pushed via Ansible from the `homelab-iac` repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles file synchronization, service restarts, and configuration validation across the control plane.

### Persistence Strategy

All stateful data lives on the USB mSATA SSD at `/mnt/telemetry-data/kanban`. The diskless Alpine PXE boot process on `infra-pi-01` pulls its overlay from `pihole.home`, ensuring the OpenRC service definition and mount points are re-established automatically after any reboot or power cycle.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first physical prototype validation phase |
| **DVT** | Design Validation Test — refined design verified against specs |
| **PVT** | Production Validation Test — final pre-manufacturing validation |
| **Kanban** | Visual workflow management system using boards and cards |
| **LLM** | Large Language Model — AI model powering the architect phase |
| **OpenRC** | Init system used by Alpine Linux for service management |
| **PXE** | Preboot Execution Environment — network-based diskless boot |
| **apkovl** | Alpine Package Overlay — persistent config archive for diskless systems |
| **mSATA** | Mini-SATA SSD form factor used for persistent storage |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer |
| **I²C** | Inter-Integrated Circuit — low-speed sensor bus protocol |
| **AGX Orin** | NVIDIA embedded AI computing platform used in the homelab |
| **Ansible** | Automation tool for configuration management and deployment |
| **Caddy** | Web server handling TLS termination and reverse proxying |
| **srcdoc** | HTML attribute for embedding inline HTML in iframes |
| **QA** | Quality Assurance — automated testing and validation layer |

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:17 AM EST.*
