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

The **📁 Projects & Archives** UI provides timestamped archive snapshots. Archiving captures tasks, artifacts, and the full Git repo into `archive/<ID>_<TS>/`. Restoration reverses this, bringing any archived project back into the active workspace. Archives can be permanently deleted via the API.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic development cycle.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This isolates runtime execution from the control plane, preventing any sandbox crash from affecting the Kanban board or Git repos.

### Hardware Telemetry Integration

The `metrics_ring.py` module collects GPU utilization, power draw (via INA3221 I²C sensors), and thermal zone temperatures from `/sys/class/thermal/thermal_zone*/temp`. This feeds hardware health data into the runner's monitoring context during test execution.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` is diskless (PXE-booted), the service definition and all runtime state are persisted via the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. This ensures the Kanban runner survives every reboot without local storage dependency.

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

This playbook handles file synchronization, service restarts, and any configuration changes needed to bring the runner up to date.

### Storage Layout

| Path | Purpose |
|---|---|
| `/opt/ee-kanban-runner` | Application code |
| `/mnt/telemetry-data/kanban` | Board state, config, archives |
| `/mnt/ssd/ee-sandbox/<ID>` | Sandbox artifacts |

The persistent USB mSATA SSD at `/mnt/telemetry-data/kanban` is the single source of truth for all project data. The sandbox SSD at `/mnt/ssd/ee-sandbox/` is ephemeral staging space, safe to wipe and redeploy.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **LLM** | Large Language Model — AI model powering the Architect and Dev stages |
| **API** | Application Programming Interface — REST endpoints for automation |
| **Git** | Distributed version control system for tracking code changes |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — boots a machine over the network |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **I²C** | Inter-Integrated Circuit — low-speed bus for sensor communication |
| **INA3221** | Texas Instruments power monitor chip on I²C bus |
| **IaC** | Infrastructure as Code — managing servers via declarative configs |
| **SSD** | Solid State Drive — persistent flash storage |
| **QA** | Quality Assurance — automated testing and validation layer |
| **GPU** | Graphics Processing Unit — parallel compute hardware |
| **Caddy** | Web server providing automatic TLS certificate management |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer |
| **srcdoc** | HTML attribute for embedding inline HTML in an iframe |
| **REST** | Representational State Transfer — architectural style for web APIs |

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:20 PM EST.*
