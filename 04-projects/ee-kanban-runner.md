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

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`. This keeps execution isolated from the control plane.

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

The **📁 Projects & Archives** panel provides full lifecycle control. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls them back into the active workspace. Deletion is permanent.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes or patches. This gives immediate visual feedback during atomic dev decomposition.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts arrive via SSH with `.git` excluded to keep the staging footprint minimal.

### Persistent Storage Layout

All stateful data resides on the USB mSATA SSD:

| Path | Contents |
|---|---|
| `/mnt/telemetry-data/kanban` | Board state, config, archives |
| `/mnt/telemetry-data/kanban/projects/` | Per-project Git repos |
| `/mnt/ssd/ee-sandbox/` | Staged prototypes (sandbox) |

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and runner code are baked into the overlay archive `infra-pi-01.apkovl.tar.gz`, which is served by `pihole.home` at boot time. This ensures the Kanban runner survives every reboot without manual intervention.

### Network Ports

| Port | Host | Service |
|---|---|---|
| `8088` | `infra-pi-01` | Kanban board & API |
| `8095` | `sandbox.home` | Live prototype server |
| `443` | `pihole.home` | Caddy TLS ingress |

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service. The `deploy-ee-kanban.yml` playbook lives in the `homelab-iac` repository alongside all other infrastructure automation.

### Hardware Telemetry Integration

The `lab-runner/metrics_ring.py` script collects GPU load, power draw (via INA3221 I²C sensors), and thermal zone temperatures from `/sys/class/thermal/thermal_zone*/temp`. This feeds into the broader homelab monitoring stack, providing hardware health context during test runs on edge devices like the AGX Orin.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets specs in real conditions. |
| **PVT** | *Production Validation Test* — Final phase validating manufacturing readiness at scale. |
| **LLM** | *Large Language Model* — AI model powering the Architect and decomposition stages. |
| **TDD** | *Test-Driven Development* — Workflow where tests are written before implementation. |
| **PXE** | *Preboot Execution Environment* — Network boot protocol used by diskless Alpine. |
| **OpenRC** | Dependency-based init system used by Alpine Linux (replaces systemd). |
| **APKOVl** | *Alpine Package Keeper Overlay* — Persistent config archive for diskless boots. |
| **SSH** | *Secure Shell* — Encrypted protocol for remote file transfer and commands. |
| **TLS** | *Transport Layer Security* — Encryption protocol for HTTPS connections. |
| **DNS** | *Domain Name System* — Resolves hostnames to IP addresses. |
| **I²C** | *Inter-Integrated Circuit* — Low-speed serial bus for sensor communication. |
| **GPU** | *Graphics Processing Unit* — Parallel compute hardware monitored via sysfs. |
| **REST** | *Representational State Transfer* — Architectural style for the API endpoints. |
| **IaC** | *Infrastructure as Code* — Declarative config management via Ansible playbooks. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:07 AM EST.*
