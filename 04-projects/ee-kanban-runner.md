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

### Key API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel manages the full project lifecycle. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls those back into the active workspace. Deleted archives are permanently removed — no trash bin.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback as the AI generates or modifies prototype code.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This isolates runtime execution from the control plane, keeping the Kanban host stable.

### Hardware Telemetry Integration

The `metrics_ring.py` module in the `lab-runner` stack reads GPU utilization from `/sys/devices/gpu.0/load` or Intel DRM frequency scaling paths (`gt_cur_freq_mhz` / `gt_max_freq_mhz`), power draw via INA3221 I²C sensors, and thermal zone temperatures. This feeds real-time hardware health data alongside the Kanban workflow.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, all persistent state is baked into the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. The service binary lives at `/opt/ee-kanban-runner` and reads its configuration from `config.json` in the persistent data path.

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

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the persistent data directory at `/mnt/telemetry-data/kanban` remains intact.

### Sandbox SSH Wiring

Artifact transfer to `sandbox.home` uses SSH with `tar --exclude=.git` to avoid pushing repository history. Files land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>`, where a detached HTTP server serves them on port `8095`. The sandbox is stateless from the control plane's perspective — it only receives and serves.

### Persistence Strategy

| Data | Path | Medium |
|---|---|---|
| Board state & config | `/mnt/telemetry-data/kanban` | USB mSATA SSD |
| Per-project Git repos | `projects/<PROJECT_ID>` | USB mSATA SSD |
| Archive snapshots | `archive/<ID>_<TS>/` | USB mSATA SSD |
| OS overlay | `infra-pi-01.apkovl.tar.gz` | `pihole.home` |

The diskless PXE boot model means the OS is ephemeral. Everything that matters — board state, project repos, archives — survives reboots because it lives on the persistent SSD or is restored from the overlay archive on the Pi-hole host.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **TDD** | Test-Driven Development — writing tests before code to enforce correctness |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **API** | Application Programming Interface — HTTP endpoints for programmatic access |
| **Git** | Distributed version control system for tracking code changes |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and commands |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS connections |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **SSD** | Solid State Drive — persistent flash storage medium |
| **I²C** | Inter-Integrated Circuit — low-speed bus for sensor communication |
| **GPU** | Graphics Processing Unit — parallel compute hardware |
| **Caddy** | Web server with automatic HTTPS and reverse proxy capabilities |
| **srcdoc** | HTML attribute

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:16 PM EST.*
