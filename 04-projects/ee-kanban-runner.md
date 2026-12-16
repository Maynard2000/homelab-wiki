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

| Feature | Endpoint | Action |
|---|---|---|
| List Projects | `GET /api/projects` | Active + archive snapshots |
| Archive | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore | `POST /api/project/restore` | Restore to workspace |
| Delete Archive | `POST /api/project/archive/delete` | Permanent removal |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync + restart `:8095` |

### Multi-Project & Archive Manager (`📁 Projects & Archives`)

The archive system creates timestamped snapshots of tasks, artifacts, and Git repos into `archive/<ID>_<TS>/`. Restoring pulls these back into the active workspace. Archives can be permanently deleted via the API.

### Real-Time Live Preview (`🖥️ Live Preview`)

A docked split-pane drawer provides live local browser `srcdoc` rendering with a `</> Code` toggle. It auto-refreshes on `AI-Dev` file writes and patches, giving immediate visual feedback during the atomic development cycle.

### Sandbox Deployment (`🚀 Sandbox`)

The `POST /api/project/deploy-sandbox` endpoint syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to keep the sandbox clean of version control history.

### Hardware Telemetry Integration

The runner integrates with hardware monitoring via `metrics_ring.py`, which reads GPU load from `/sys/devices/gpu.0/load`, power draw from INA3221 I2C sensors (`/sys/bus/i2c/drivers/ina3221/`), and thermal data from `/sys/class/thermal/thermal_zone*/temp`. This supports the **agx-orin** target hardware (Realtek RTL8822CE Wi-Fi, dual USB interfaces) used in sandbox execution environments.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| Kanban API & Board | `8088` | HTTP |
| Sandbox Preview | `8095` | HTTP |
| Caddy (TLS) | `443` | HTTPS |

### Persistence Model

The `infra-pi-01` node boots diskless via Alpine PXE. All persistent state is stored on a USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`. The `apkovl` overlay archive (`infra-pi-01.apkovl.tar.gz`) is served from `pihole.home` and captures the OpenRC service configuration for `ee-kanban` across reboots.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Sandbox Artifact Flow

1. Developer triggers `POST /api/project/deploy-sandbox` from the Kanban UI.
2. Runner packages project files via `tar --exclude=.git`.
3. Artifacts are transferred over SSH to `sandbox.home:/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. The detached HTTP server on `:8095` is restarted to serve the live prototype.
5. `pihole.home` DNS resolves `kanban.home` → `https://maynard-homelab.dev` for external access.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — second phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual workflow board tracking tasks through stages (to-do, in-progress, done) |
| **TDD** | Test-Driven Development — writing tests before code to enforce correctness |
| **LLM** | Large Language Model — AI model used for architectural reasoning and code generation |
| **API** | Application Programming Interface — HTTP endpoints for programmatic control |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Init system used by Alpine Linux for managing services |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and command execution |
| **IaC** | Infrastructure as Code — managing servers via declarative config files (Ansible) |
| **SSD** | Solid State Drive — persistent storage medium |
| **INA3221** | I2C power monitor chip for measuring voltage and current draw |
| **GPU** | Graphics Processing Unit — parallel compute hardware used for AI inference |
| **I2C** | Inter-Integrated Circuit — low-speed serial bus for sensor communication |
| **Caddy** | Web server handling TLS termination and reverse proxying |
| **srcdoc** | HTML attribute for embedding inline HTML content in an iframe |
| **QA** | Quality Assurance — automated testing and validation layer |

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:16 PM EST.*
