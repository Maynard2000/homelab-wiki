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
| Project listing | `GET /api/projects` | Active projects + archives |
| Archive snapshot | `POST /api/project/archive` | Snapshot tasks, artifacts, Git |
| Restore | `POST /api/project/restore` | Restore into active workspace |
| Delete archive | `POST /api/project/archive/delete` | Permanently remove snapshot |
| Sandbox deploy | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home:8095` |

### Multi-Project & Archive Manager (`📁 Projects & Archives`)

The archive system creates timestamped snapshots of tasks, artifacts, and Git repos into `archive/<ID>_<TS>/`. Restores pull these snapshots back into the active workspace. Deletion is permanent—no trash or soft-delete.

### Real-Time Live Preview (`🖥️ Live Preview`)

A docked split-pane drawer provides live local browser `srcdoc` rendering with a `</> Code` toggle. It auto-refreshes on `AI-Dev` file writes and patches, giving immediate visual feedback during the atomic decomposition phase.

### Sandbox Deployment (`🚀 Sandbox`)

The `POST /api/project/deploy-sandbox` endpoint syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This enables remote staging without manual SSH intervention.

### Metrics & Hardware Telemetry

The `metrics_ring.py` module collects GPU utilization, power draw (via INA3221 I²C sensors), and thermal zone temperatures from `/sys/class/thermal/thermal_zone*/temp`. It supports both Intel GPU (`/sys/devices/gpu.0/load`) and DRM-based GPU frequency scaling (`/sys/class/drm/card*/gt_cur_freq_mhz`), making it adaptable across heterogeneous hardware targets.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP/HTTPS |
| Sandbox preview | `8095` | HTTP |
| Caddy (TLS ingress) | `443` | HTTPS |

### Service Management

The EE Kanban runner operates as an **OpenRC** service named `ee-kanban` on Alpine Linux. It starts from `/opt/ee-kanban-runner` and is configured to survive diskless PXE reboots through the `apkovl` overlay mechanism.

### Deploying Updates

Updates are pushed via Ansible from the homelab-iac repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles file synchronization, service restarts, and any configuration changes needed to bring the runner up to date.

### Persistence Strategy

Because `infra-pi-01` boots disklessly via PXE, all mutable state must live on persistent storage. The USB mSATA SSD mounted at `/mnt/telemetry-data/kanban` holds:

- `.board_state.json` — current Kanban board state
- `config.json` — runner configuration
- `archive/` — timestamped project snapshots
- `projects/<PROJECT_ID>` — per-project Git repositories

The `apkovl` tarball (`infra-pi-01.apkovl.tar.gz`) stored on `pihole.home` carries the OpenRC service definition and any OS-level customizations across reboots.

### Sandbox Artifact Flow

1. Developer triggers `POST /api/project/deploy-sandbox` from the Kanban UI.
2. Control plane tars project files (excluding `.git`) and transfers over SSH.
3. Artifacts land at `/mnt/ssd/ee-sandbox/<PROJECT_ID>` on `sandbox.home`.
4. Detached HTTP server restarts on `:8095`, serving the live prototype.

This separation ensures that experimental or AI-generated code never runs on the control plane, maintaining stability of the Kanban board and Git hosting.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability |
| **PVT** | Production Validation Test — final phase validating production process |
| **Kanban** | Visual workflow board with columns representing task states |
| **TDD** | Test-Driven Development — write tests before implementation code |
| **LLM** | Large Language Model — AI model used for architectural reasoning |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux |
| **apkovl** | Alpine Package Overlay — tarball preserving customizations across PXE boots |
| **mSATA** | Mini-SATA form factor SSD connected via USB enclosure |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **Caddy** | Web server with automatic HTTPS certificate management |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and commands |
| **Git** | Distributed version control system for source code history |
| **API** | Application Programming Interface — HTTP endpoints for programmatic access |
| **I²C** | Inter-Integrated Circuit — low-speed bus for sensor communication |
| **INA3221** | Texas Instruments power monitor IC on I²C bus |
| **DRM** | Direct Rendering Manager — Linux kernel subsystem for GPU access |

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:02 AM EST.*
