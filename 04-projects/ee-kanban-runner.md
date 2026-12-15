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

The platform exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | Lists active projects & archives |
| `/api/project/archive` | `POST` | Snapshots tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restores from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently removes archive |
| `/api/project/deploy-sandbox` | `POST` | Syncs files to sandbox, restarts |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides timestamped archive snapshots into `archive/<ID>_<TS>/`, capturing tasks, artifacts, and the full Git repo. Restore and delete operations are available for full lifecycle control.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095` via a single API call.

### Persistent Storage Layout

All stateful data resides on the USB mSATA SSD:

| Path | Contents |
|---|---|
| `/mnt/telemetry-data/kanban/` | Board state, config, archives |
| `/mnt/telemetry-data/kanban/projects/` | Per-project Git repos |
| `/mnt/ssd/ee-sandbox/` | Deployed sandbox artifacts |

### Hardware Telemetry Integration

The lab runner includes GPU and power monitoring via `metrics_ring.py`, reading from `/sys/devices/gpu.0/load` and INA3221 I2C power sensors. This provides real-time hardware utilization context during AI-driven development tasks, useful for tracking resource consumption on edge devices like the AGX Orin.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy (TLS ingress) | `443` | HTTPS |

### Service Management

The EE Kanban runner operates as an **OpenRC** service named `ee-kanban` on Alpine Linux. It starts from `/opt/ee-kanban-runner` and is configured to survive diskless PXE reboots through the `apkovl` overlay mechanism hosted on `pihole.home`.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Sandbox Sync Flow

1. Developer triggers `POST /api/project/deploy-sandbox` from the Kanban UI.
2. Runner tars project files (excluding `.git`) and transfers over SSH to `sandbox.home`.
3. Artifacts land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. Detached HTTP server restarts on `:8095`, serving the live prototype.

### DNS & TLS Wiring

- `pihole.home` runs split-DNS with a `302` redirect from `http://kanban.home` → `https://maynard-homelab.dev`.
- Caddy handles TLS termination using a Cloudflare DNS-01 wildcard certificate, avoiding port-forwarding requirements.
- All external access flows through the wildcard domain with automatic certificate renewal.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase confirming the design meets specifications |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual workflow management board tracking tasks through stages |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **API** | Application Programming Interface — REST endpoints for programmatic control |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts network traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — boots machines over network without local OS |
| **OpenRC** | Init system used by Alpine Linux for service management |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and commands |
| **IaC** | Infrastructure as Code — managing infrastructure via declarative configs |
| **AGX Orin** | NVIDIA embedded GPU module used in edge AI computing devices |
| **INA3221** | I2C power monitor chip providing real-time voltage/current readings |
| **Caddy** | Web server handling TLS termination and reverse proxying |
| **apkovl** | Alpine Linux overlay archive persisting config across diskless boots |
| **srcdoc** | HTML attribute enabling inline iframe content rendering |
| **mSATA** | Compact SSD form factor used for persistent storage in this setup |

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:21 PM EST.*
