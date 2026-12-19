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

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides full lifecycle control. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls them back into the active workspace. Deletion is permanent.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` via the deploy endpoint and restarts the detached preview HTTP server on `:8095`.

### Storage Layout

All persistent state lives under `/mnt/telemetry-data/kanban` on the USB mSATA SSD:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

### Metrics Collection

The `lab-runner/metrics_ring.py` module collects hardware telemetry from edge devices. It reads GPU load from `/sys/devices/gpu.0/load` or falls back to Intel DRM frequency scaling (`gt_cur_freq_mhz` / `gt_max_freq_mhz`). Power draw is sampled via INA3221 I²C sensors (`/sys/bus/i2c/drivers/ina3221/`) and thermal data from `/sys/class/thermal/thermal_zone*/temp`. Output is a colon-delimited ring format (`GPU:%.1f:0:0:0`, `PWR:%.1f`) suitable for time-series ingestion.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` is diskless (PXE-booted), the service definition and all runtime state are baked into the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. This ensures the Kanban runner survives every reboot without local storage.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles code sync, service restart, and any configuration changes. The `sandbox.home` staging plane receives artifacts over SSH using `tar --exclude=.git` to strip repository metadata before transfer.

### Edge Device Hardware

The platform also tracks edge hardware such as the **AGX Orin** (NVIDIA Jetson-class module with Realtek RTL8822CE Wi-Fi). The `homelab-iac/hardware/agx-orin.yaml` inventory file records interface states, MAC addresses, and PCI device details for automated provisioning and monitoring.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets specs |
| **PVT** | *Production Validation Test* — Final phase validating manufacturing readiness |
| **TDD** | *Test-Driven Development* — Writing tests before code to enforce correctness |
| **LLM** | *Large Language Model* — AI model powering the Architect and decomposition stages |
| **API** | *Application Programming Interface* — REST endpoints for project management |
| **Git** | Distributed version control system for tracking code changes |
| **PXE** | *Preboot Execution Environment* — Network boot protocol for diskless machines |
| **OpenRC** | Init system used by Alpine Linux for service management |
| **DNS** | *Domain Name System* — Resolves hostnames to IP addresses |
| **TLS** | *Transport Layer Security* — Encrypts HTTP traffic (HTTPS) |
| **I²C** | *Inter-Integrated Circuit* — Low-speed bus for sensor communication |
| **GPU** | *Graphics Processing Unit* — Parallel compute hardware monitored for load |
| **IaC** | *Infrastructure as Code* — Managing servers via declarative config files |
| **SSH** | *Secure Shell* — Encrypted protocol for remote file transfer and commands |
| **SSD** | *Solid-State Drive* — Fast persistent storage (USB mSATA in this setup) |
| **QA** | *Quality Assurance* — Behavioral sandbox testing layer for code validation |
| **AGX Orin** | NVIDIA Jetson-class edge AI module with integrated GPU |

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:30 AM EST.*
