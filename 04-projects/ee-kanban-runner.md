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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS managed by Caddy.

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Purpose |
|---|---|---|
| List Projects | `GET /api/projects` | Active projects + archives |
| Archive | `POST /api/project/archive` | Snapshot tasks & Git repo |
| Restore | `POST /api/project/restore` | Restore from archive |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to sandbox.home |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle management. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls them back into the active workspace. Deletion permanently removes a snapshot.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to keep the staging area clean of version control history.

### Metrics & Hardware Telemetry

The lab runner includes a `metrics_ring.py` module that reads GPU load from `/sys/devices/gpu.0/load`, power draw via INA3221 I²C sensors (`/sys/bus/i2c/drivers/ina3221/`), and thermal zone temperatures from `/sys/class/thermal/thermal_zone*/temp`. This provides real-time hardware health monitoring alongside the AI task execution pipeline.

## Deployment & Wiring

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Because the host boots diskless via Alpine PXE, persistence is achieved through `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. This overlay archive ensures the service binary, configuration, and startup scripts survive every reboot.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban API & UI | `8088` | HTTP/HTTPS |
| Sandbox Preview | `8095` | HTTP |
| DNS & TLS | `53`, `443` | UDP/TCP |

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the persistent storage paths remain intact.

### Storage Layout

| Path | Purpose |
|---|---|
| `/opt/ee-kanban-runner` | Service binary & code |
| `/mnt/telemetry-data/kanban` | Board state, config, repos |
| `/mnt/ssd/ee-sandbox/` | Sandbox staging area |
| `archive/<ID>_<TS>/` | Timestamped snapshots |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first prototype build phase to verify design feasibility |
| **DVT** | Design Validation Test — second phase confirming the design meets specs under real conditions |
| **PVT** | Production Validation Test — final phase validating the manufacturing process at scale |
| **Kanban** | A visual workflow management method using boards and cards to track task states |
| **LLM** | Large Language Model — AI model (e.g., GPT, Llama) used for reasoning and code generation |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to systemd |
| **PXE** | Preboot Execution Environment — network boot protocol allowing diskless machines to load an OS |
| **APKOVl** | Alpine Package Keeper Overlay — a tarball preserving packages and config across PXE reboots |
| **IaC** | Infrastructure as Code — managing servers via declarative config files (e.g., Ansible) |
| **TLS** | Transport Layer Security — encryption protocol securing HTTP traffic (HTTPS) |
| **DNS** | Domain Name System — translates human-readable hostnames to IP addresses |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **Git** | Distributed version control system for tracking code changes and collaboration |
| **API** | Application Programming Interface — HTTP endpoints allowing programs to interact with the system |
| **QA** | Quality Assurance — automated testing layer validating code behavior before promotion |
| **INA3221** | A Texas Instruments I²C power monitor chip used for measuring voltage and current |
| **I²C** | Inter-Integrated Circuit — a low-speed serial bus protocol for connecting sensors and chips |
| **mSATA** | Mini-SATA — a compact SSD form factor used in embedded and single-board computers |
| **Caddy** | A web server that provides automatic HTTPS with built-in TLS certificate management |

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:22 AM EST.*
