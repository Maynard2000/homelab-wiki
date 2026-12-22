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

**Control Plane & Repo Host** (`infra-pi-01.home:8088`) runs as an OpenRC service (`ee-kanban`) from `/opt/ee-kanban-runner`. It persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Board state (`.board_state.json`), config (`config.json`), archives (`archive/`), and per-project Git repos (`projects/<PROJECT_ID>`) live on the persistent USB mSATA SSD at `/mnt/telemetry-data/kanban`.

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS via Caddy.

---

## Configuration & Components

### Key Features & API Endpoints

The runner exposes a REST [API](/glossary#api) for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

### Real-Time Live Preview

A docked split-pane drawer provides live local browser `srcdoc` rendering with a `</> Code` toggle and auto-refresh on `AI-Dev` file writes/patches. This gives immediate visual feedback during the Atomic Dev stage without leaving the Kanban board.

### Sandbox Deployment

The `🚀 Sandbox` button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to keep the staging area lean.

### Metrics & Hardware Telemetry

The `metrics_ring.py` module collects GPU utilization, power draw, and thermal data from the execution hardware. It reads from:

- `/sys/devices/gpu.0/load` — GPU load percentage
- `/sys/bus/i2c/drivers/ina3221/` — INA3221 power monitor rails
- `/sys/class/thermal/thermal_zone*/temp` — Thermal zone temperatures
- `/sys/class/drm/card*/gt_cur_freq_mhz` — GPU frequency scaling ratio

This telemetry feeds back into the Kanban board, giving visibility into resource consumption during AI task execution.

---

## Deployment & Wiring

### Service Management

The EE Kanban runner runs as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. The service binary lives at `/opt/ee-kanban-runner` and persists across diskless Alpine PXE boots through the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP/HTTPS |
| Sandbox preview | `8095` | HTTP |

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Data Persistence

All stateful data resides on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

- `.board_state.json` — Current Kanban board state
- `config.json` — Runner configuration (LLM endpoint, project settings)
- `archive/` — Timestamped project snapshots
- `projects/<PROJECT_ID>` — Per-project Git repositories

The sandbox staging area on `sandbox.home` uses `/mnt/ssd/ee-sandbox/<PROJECT_ID>` for deployed artifacts.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — First hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — Second phase confirming the design meets specs in real conditions |
| **PVT** | Production Validation Test — Final phase validating manufacturing readiness at scale |
| **Kanban** | Visual workflow management method using boards and cards to track task states |
| **LLM** | Large Language Model — AI model (e.g., GPT, Llama) used for code generation and reasoning |
| **Atomic Dev** | Decomposition of work into the smallest individually testable units |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **PXE** | Preboot Execution Environment — Network boot protocol for diskless machines |
| **APKOVl** | Alpine Package Keeper Overlay — Persistent config archive for diskless Alpine |
| **mSATA** | Mini-SATA SSD form factor used for compact persistent storage |
| **IaC** | Infrastructure as Code — Managing infrastructure via declarative config (Ansible, etc.) |
| **TLS** | Transport Layer Security — Encryption protocol for HTTPS connections |
| **DNS-01** | DNS-based domain validation method for issuing wildcard certificates |
| **Caddy** | Web server with automatic HTTPS, used here as reverse proxy and TLS terminator |
| **INA3221** | I2C power monitor chip for measuring voltage, current, and power on rails |
| **GPU** | Graphics Processing Unit — Parallel compute hardware used for AI inference |
| **REST API** | Representational State Transfer API — Standard HTTP-based interface for software communication |
| **SSH** | Secure Shell — Encrypted protocol for remote file transfer and command execution |
| **srcdoc** | HTML iframe attribute for embedding inline HTML content directly |

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:34 AM EST.*
