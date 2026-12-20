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

The runner exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** UI provides a timestamped snapshot system. Archiving captures tasks, artifacts, and the full Git repo into `archive/<ID>_<TS>/`. Restoring reverses this, bringing a snapshot back into the active workspace. Archives can be permanently deleted via the API.

### Real-Time Live Preview

The **🖥️ Live Preview** feature is a docked split-pane drawer with live local browser `srcdoc` rendering. It includes a `</> Code` toggle and auto-refreshes on `AI-Dev` file writes and patches, giving immediate visual feedback during the atomic dev decomposition phase.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This provides a remote, accessible URL for stakeholders to review prototypes without needing direct access to the control plane.

### Hardware Telemetry Integration

The `lab-runner/metrics_ring.py` script collects real-time hardware metrics from the execution plane, reading GPU load from `/sys/devices/gpu.0/load` or Intel DRM frequency scaling paths, power draw via INA3221 I2C sensors (`/sys/bus/i2c/drivers/ina3221`), and thermal data from `/sys/class/thermal/thermal_zone*/temp`. This feeds into the runner's awareness of resource constraints during task execution.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on the Alpine Linux control plane host. Because `infra-pi-01` boots diskless via PXE, the service definition and all runtime state are persisted inside the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. This ensures the Kanban runner survives every reboot without manual intervention.

### Network & Ports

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

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the persistent data directory at `/mnt/telemetry-data/kanban` remains intact.

### SSH Artifact Transfer

Sandbox deployments use SSH with `tar --exclude=.git` to transfer project artifacts to `sandbox.home`, keeping the staging plane lightweight by omitting version control history. The receiving end extracts into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and launches the preview server.

### Persistence Strategy

All mutable state lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban` on the control plane. This includes:

- `.board_state.json` — current Kanban board state
- `config.json` — runner configuration
- `archive/` — timestamped project snapshots
- `projects/<PROJECT_ID>` — per-project Git repositories

The staging plane uses `/mnt/ssd/ee-sandbox/` for deployed artifacts, separate from the control plane's data path.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **LLM** | Large Language Model — AI model used for architectural reasoning and code generation |
| **API** | Application Programming Interface — REST endpoints for programmatic control |
| **REST** | Representational State Transfer — web API style using HTTP methods |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and command execution |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **GPU** | Graphics Processing Unit — secondary processor used for parallel compute |
| **I2C** | Inter-Integrated Circuit — low-speed serial bus for sensor communication |
| **INA3221** | Texas Instruments power monitor IC reading voltage/current over I2C |
| **DRM** | Direct Rendering Manager — Linux kernel subsystem for GPU access |
| **SSD** | Solid State Drive — persistent flash storage |
| **mSATA** | Mini-SATA — compact SSD form factor used on USB adapter boards |
| **QA** | Quality Assurance

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:52 AM EST.*
