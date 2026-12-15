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

| Feature | Endpoint | Purpose |
|---|---|---|
| Project listing | `GET /api/projects` | Active + archived snapshots |
| Archive | `POST /api/project/archive` | Snapshot tasks & Git repo |
| Restore | `POST /api/project/restore` | Restore from archive |
| Delete archive | `POST /api/project/archive/delete` | Remove snapshot |
| Sandbox deploy | `POST /api/project/deploy-sandbox` | Sync to sandbox, restart |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel lists all active projects and timestamped archive snapshots. Archiving captures tasks, artifacts, and the full Git repo into `archive/<ID>_<TS>/`. Restoring pulls a snapshot back into the active workspace. Archives can be permanently deleted via the API.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts arrive via SSH using `tar --exclude=.git` to keep the sandbox clean of version control history.

### Hardware Telemetry Integration

The runner integrates with hardware monitoring via `metrics_ring.py`, which reads GPU load from `/sys/devices/gpu.0/load` or Intel DRM sysfs paths (`/sys/class/drm/card*/gt_cur_freq_mhz`), power draw from INA3221 I2C sensors (`/sys/bus/i2c/drivers/ina3221`), and thermal data from `/sys/class/thermal/thermal_zone*/temp`. This enables resource-aware task scheduling on edge hardware like the AGX Orin.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy (TLS ingress) | `443` | HTTPS |

### Persistence Model

Because `infra-pi-01` boots diskless via Alpine PXE, all stateful data lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`. The OpenRC service definition and application code are baked into the `apkovl` overlay archive (`infra-pi-01.apkovl.tar.gz`) hosted on `pihole.home` and fetched at boot. This means code updates require rebuilding the overlay, while board state and project repos survive reboots untouched.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the application code to `/opt/ee-kanban-runner`, restarting the OpenRC `ee-kanban` service, and (if needed) rebuilding the `apkovl` overlay for persistence across PXE boots.

### Sandbox Wiring

The sandbox plane (`sandbox.home:8095`) runs a simple detached HTTP server. Deployment is triggered from the Kanban UI or API, which SSHs into the sandbox host, extracts the tarball into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`, and restarts the server process. No systemd unit is required on the sandbox side—the server is managed as a detached process by the deploy script.

### DNS & TLS Flow

1. User hits `http://kanban.home` → Pi-hole split-DNS resolves to `infra-pi-01`.
2. Caddy on `pihole.home` issues a `302` redirect to `https://maynard-homelab.dev`.
3. Cloudflare DNS-01 wildcard TLS certificate covers the domain.
4. Traffic routes to `infra-pi-01.home:8088` for the Kanban app.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual workflow board with columns representing task states |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Init system used by Alpine Linux for service management |
| **apkovl** | Alpine Package Overlay — tarball preserving config/code across PXE boots |
| **mSATA** | Mini-SATA form factor SSD, used here on USB for persistent storage |
| **DNS-01** | DNS-based ACME challenge for TLS certificate issuance |
| **IaC** | Infrastructure as Code — managing servers via declarative configs (Ansible) |
| **INA3221** | I2C power monitor chip for reading voltage/current on hardware rails |
| **AGX Orin** | NVIDIA Jetson AGX Orin — edge AI compute module with integrated GPU |
| **srcdoc** | HTML iframe attribute for inline document rendering without a server |
| **Caddy** | Web server providing automatic HTTPS and

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:09 PM EST.*
