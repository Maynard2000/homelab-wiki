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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home`, issuing a `302` redirect to `https://maynard-homelab.dev` (Cloudflare DNS-01 wildcard TLS in Caddy).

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

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides timestamped archive snapshots into `archive/<ID>_<TS>/`, with full restore capability back into the active workspace. Archives capture tasks, artifacts, and the per-project Git repo in one atomic snapshot.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition loop.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` via `POST /api/project/deploy-sandbox`, restarting the detached preview HTTP server on `:8095`. This enables remote staging and validation of prototypes outside the control plane.

### Persistent Storage Layout

All stateful data resides on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

The sandbox plane uses `/mnt/ssd/ee-sandbox/<PROJECT_ID>` as its artifact landing zone, receiving files via SSH tar transfer with `.git` directories excluded.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux, launched from `/opt/ee-kanban-runner`. Because `infra-pi-01` operates in a diskless PXE boot configuration, the service definition and all runtime dependencies are baked into the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. This ensures the Kanban runner survives every reboot without manual intervention.

### Network Ports

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| DNS & TLS ingress | `53`, `443` | DNS/TLS |

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the persistent data directory at `/mnt/telemetry-data/kanban` remains untouched.

### Hardware Telemetry Integration

The `metrics_ring.py` module in the lab-runner collects GPU utilization, power draw (via INA3221 I²C sensors), and thermal zone temperatures from `/sys/class/thermal/thermal_zone*/temp`. This data feeds into the homelab monitoring stack, providing real-time hardware health context alongside the Kanban workflow — useful when correlating build/test cycles with thermal throttling or power events on edge devices like the AGX Orin.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **LLM** | Large Language Model — AI model used for architectural reasoning and code generation |
| **API** | Application Programming Interface — REST endpoints for programmatic control |
| **REST** | Representational State Transfer — web architecture style using HTTP methods |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux |
| **IaC** | Infrastructure as Code — managing servers via declarative config (Ansible) |
| **SSH** | Secure Shell — encrypted remote access protocol for file transfer |
| **GPU** | Graphics Processing Unit — parallel compute hardware monitored for load |
| **I²C** | Inter-Integrated Circuit — low-speed bus for sensor communication |
| **AGX Orin** | NVIDIA embedded AI computer with integrated GPU and power telemetry |
| **srcdoc** | HTML iframe attribute for inline document rendering without external URLs |
| **QA** | Quality Assurance — automated testing and validation layer |
| **TDD** | Test-Driven Development — writing tests before implementation code |

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:48 AM EST.*
