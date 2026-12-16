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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home`, issuing a `302` redirect to `https://maynard-homelab.dev` with Cloudflare DNS-01 wildcard TLS managed in Caddy.

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Action |
|---|---|---|
| List projects | `GET /api/projects` | Active + archive snapshots |
| Archive project | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore project | `POST /api/project/restore` | Restore from snapshot |
| Delete archive | `POST /api/project/archive/delete` | Permanent removal |
| Deploy sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides full lifecycle management: snapshotting tasks, artifacts, and Git repos into timestamped archive directories (`archive/<ID>_<TS>/`), restoring them back into the active workspace, and permanently deleting old snapshots.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`, enabling remote staging and stakeholder review without touching the control plane.

### Persistent Storage Layout

All stateful data resides on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

### GPU & Power Telemetry

The `metrics_ring.py` module in `lab-runner` collects GPU utilization and power draw from hardware sensors. It reads GPU load from `/sys/devices/gpu.0/load` or falls back to Intel DRM frequency scaling (`gt_cur_freq_mhz` / `gt_max_freq_mhz`). Power telemetry is gathered via the **INA3221** I²C sensor driver, summing `power*_input` values across all channels. Thermal zone temperatures are also polled from `/sys/class/thermal/thermal_zone*/temp`.

## Deployment & Wiring

### Ports & Services

| Service | Port | Host |
|---|---|---|
| EE Kanban (control) | `8088` | `infra-pi-01.home` |
| Sandbox preview | `8095` | `sandbox.home` |
| DNS / TLS ingress | `80/443` | `pihole.home` |

### Service Management

The EE Kanban runner runs as an **OpenRC** service named `ee-kanban` on the Alpine Linux control plane. Because `infra-pi-01` boots diskless via PXE, the service definition and all runtime dependencies are baked into the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. This ensures the service survives every reboot without manual intervention.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Sandbox Artifact Sync

Project artifacts are transferred to the staging plane over SSH using `tar --exclude=.git`, landing in `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. The sandbox HTTP server is then restarted in detached mode on port `8095`. This separation ensures that Git history never leaks into the staging environment while keeping prototype serving lightweight.

### Hardware Context

The homelab includes **NVIDIA Jetson AGX Orin** nodes (e.g., `agx-orin`) with Realtek RTL8822CE Wi-Fi and multiple USB interfaces, providing GPU-accelerated inference capacity for the LLM-agnostic runner. These nodes feed telemetry into the `lab-runner` metrics pipeline for thermal and power monitoring during extended AI task execution.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility and core functionality. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets all specifications in realistic conditions. |
| **PVT** | *Production Validation Test* — Final phase validating the manufacturing process at scale. |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, LLaMA) used for code generation and architectural reasoning. |
| **API** | *Application Programming Interface* — HTTP endpoints the Kanban board exposes for project and sandbox management. |
| **DNS** | *Domain Name System* — Naming service resolving hostnames like `kanban.home` to IP addresses. |
| **TLS** | *Transport Layer Security* — Encryption protocol securing HTTPS traffic via wildcard certificates. |
| **PXE** | *Preboot Execution Environment* — Network boot protocol allowing diskless machines to load an OS over the network. |
| **SSD** | *Solid-State Drive* — Persistent flash storage; here a USB mSATA SSD for board state and repos. |
| **OpenRC** | Dependency-based init system used by Alpine Linux to manage services like `ee-kanban`. |
| **IaC** | *Infrastructure as Code* — Managing homelab configuration declaratively via Ansible

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:12 AM EST.*
