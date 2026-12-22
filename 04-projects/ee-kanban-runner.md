# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE [Kanban](/glossary#kanban) + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **[EVT](/glossary#evt)**, **[DVT](/glossary#dvt)**, and **[PVT](/glossary#pvt)** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the [LLM](/06-learning/how-rag-works) reasons about system structure.
2. **Gate** — A validation checkpoint that must pass before implementation begins.
3. **Atomic Dev Decomposition** — Breaks approved work into isolated, individually testable units.

Each decomposed task undergoes per-function unit tests and a behavioral sandbox QA layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is LLM-agnostic, accepting any OpenAI-compatible endpoint for portability across cloud and local inference backends.

### Homelab Architecture (Split Control vs. Execution)

The platform separates responsibilities across two planes with DNS-level ingress:

| Plane | Host | Role |
|---|---|---|
| Control & Repo | `infra-pi-01` (`:8088`) | Kanban board, API, Git repos |
| Staging & Runtime | `sandbox.home` (`:8095`) | Live prototype serving |
| Ingress & DNS | `pihole.home` | Split-DNS redirect, TLS |

**Control Plane & Repo Host** (`infra-pi-01.home:8088`) runs as an OpenRC service (`ee-kanban`) from `/opt/ee-kanban-runner`. It persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Board state (`.board_state.json`), config (`config.json`), archives (`archive/`), and per-project Git repos (`projects/<PROJECT_ID>`) all live on the persistent USB mSATA SSD at `/mnt/telemetry-data/kanban`.

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, secured by Cloudflare DNS-01 wildcard TLS in Caddy.

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Purpose |
|---|---|---|
| List Projects | `GET /api/projects` | Active + archived snapshots |
| Archive | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore | `POST /api/project/restore` | Restore from archive |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

**Real-Time Live Preview** (`🖥️ Live Preview`) provides a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`.

### Metrics & Hardware Telemetry

The `metrics_ring.py` runner collects GPU utilization, power draw, and thermal data from the execution hardware. It reads from:

- **GPU load**: `/sys/devices/gpu.0/load` (Jetson-style) or `/sys/class/drm/card*/gt_cur_freq_mhz` (Intel-style)
- **Power**: INA3221 I²C sensors via `/sys/bus/i2c/drivers/ina3221/`
- **Thermal**: `/sys/class/thermal/thermal_zone*/temp`

This telemetry feeds back into the runner's resource-aware scheduling, ensuring tasks are dispatched only when the execution node has adequate headroom.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| Kanban API & UI | `8088` | HTTP/HTTPS |
| Sandbox Preview | `8095` | HTTP |
| SSH (artifact sync) | `22` | SSH |

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on Alpine Linux. It starts from `/opt/ee-kanban-runner` and is configured to survive diskless PXE reboots through the `apkovl` overlay mechanism.

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code, restarting the [OpenRC](/glossary#openrc) service, and ensuring the persistent data paths remain intact.

### Sandbox Artifact Flow

1. Developer clicks **🚀 Sandbox** in the Kanban UI.
2. `POST /api/project/deploy-sandbox` triggers an SSH `tar` transfer to `sandbox.home`.
3. Artifacts land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. A detached HTTP server restarts on `:8095`, serving the live prototype.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design intent |
| **DVT** | Design Validation Test — mid-phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual task board with columns representing workflow stages |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **Atomic Dev** | Smallest possible unit of development work, individually testable |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **PXE** | Preboot Execution Environment — booting a machine over the network |
| **apkovl** | Alpine Package Overlay — a tarball preserving packages/config across reboots |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS connections |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **API** | Application Programming Interface — HTTP endpoints for programmatic access |
| **GPU** | Graphics Processing Unit — specialized processor for parallel compute |
| **INA3221** | Texas Instruments I²C power monitor chip for measuring voltage/current |
| **mSATA** | Mini-SATA — compact SSD form factor used for persistent storage |
| **Caddy** | Web server that automates TLS certificate management |
| **srcdoc** | HTML attribute allowing inline iframe content rendering |

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:49 PM EST.*
