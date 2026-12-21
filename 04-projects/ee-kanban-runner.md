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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS in Caddy.

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Purpose |
|---|---|---|
| List Projects | `GET /api/projects` | Active + archived snapshots |
| Archive | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore | `POST /api/project/restore` | Restore from archive |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides full lifecycle management — snapshotting tasks, artifacts, and Git repos into timestamped archive directories (`archive/<ID>_<TS>/`), with restore and permanent-delete operations.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches. This gives immediate visual feedback during atomic dev decomposition without leaving the Kanban interface.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` via SSH and restarts the detached preview HTTP server on `:8095`, enabling remote prototype validation.

### Metrics & Hardware Telemetry

The runner integrates with `metrics_ring.py` for hardware-aware monitoring. It reads GPU load from `/sys/devices/gpu.0/load` or falls back to DRM frequency scaling (`gt_cur_freq_mhz` / `gt_max_freq_mhz`), power draw via INA3221 I²C sensors (`/sys/bus/i2c/drivers/ina3221/`), and thermal zones from `/sys/class/thermal/thermal_zone*/temp`. This telemetry feeds back into task scheduling decisions on resource-constrained hardware targets like the AGX Orin.

### LLM Agnosticism

The runner accepts any OpenAI-compatible API endpoint, making it portable across:
- Cloud providers (OpenAI, Anthropic via proxy)
- Local inference (Ollama, vLLM on the [AGX Orin](/glossary#agx-orin) or other [GPU](/glossary#gpu) nodes)

This design avoids vendor lock-in and allows the homelab owner to route tasks to whichever model is best suited for the decomposition stage.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP/HTTPS |
| Sandbox preview | `8095` | HTTP |
| Caddy ingress | `443` | TLS |

### Service Management

The EE Kanban runner uses **OpenRC** (not systemd) as its init system, consistent with the Alpine Linux base on `infra-pi-01`. The service is named `ee-kanban` and runs from `/opt/ee-kanban-runner`. Persistence across diskless PXE boots is handled by the `apkovl` overlay archive (`infra-pi-01.apkovl.tar.gz`) hosted on `pihole.home`, which restores the service configuration and data mount points on every boot.

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles file synchronization, service restarts, and any configuration changes. The `deploy-ee-kanban.yml` playbook is the single source of truth for rolling out new versions to the control plane.

### Sandbox SSH Wiring

Project deployment to the sandbox uses SSH with `tar` piping:

```bash
tar --exclude=.git -czf - <project_files> | ssh sandbox.home "tar -xzf - -C /mnt/ssd/ee-sandbox/<PROJECT_ID>"
```

The `.git` directory is excluded to keep sandbox artifacts lightweight. After extraction, the preview HTTP server is restarted on `:8095` to serve the latest prototype.

### Data Persistence Layout

| Path | Content |
|---|---|
| `/mnt/telemetry-data/kanban` | Board state, config, archives |
| `/opt/ee-kanban-runner` | Application code |
| `/mnt/ssd/ee-sandbox/` | Deployed prototypes |

All persistent data lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`, ensuring state survives reboots and PXE re-imaging.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability |
| **PVT** | Production Validation Test — final phase validating production process |
| **Kanban** | Visual workflow management method using boards and cards |
| **LLM** | Large Language Model — AI model used for task decomposition |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **apkovl** | Alpine Package Overlay — archive preserving config across PXE boots |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **IaC** | Infrastructure as Code — managing servers via declarative configs |
| **SSH** | Secure Shell — encrypted remote command/file transfer protocol |
| **API** | Application Programming Interface — HTTP endpoints for programmatic access |
| **GPU**

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:22 PM EST.*
