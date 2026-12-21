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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home`, issuing a `302` redirect to `https://maynard-homelab.dev` (Cloudflare DNS-01 wildcard TLS in Caddy).

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Action |
|---|---|---|
| Multi-Project Manager | `GET /api/projects` | Lists active projects & archives |
| Archive Snapshot | `POST /api/project/archive` | Snapshots tasks, artifacts, Git |
| Archive Restore | `POST /api/project/restore` | Restores into active workspace |
| Archive Delete | `POST /api/project/archive/delete` | Permanently removes snapshot |
| Sandbox Deploy | `POST /api/project/deploy-sandbox` | Syncs files to `sandbox.home` |

### Real-Time Live Preview

The **Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches. This gives immediate visual feedback during atomic dev decomposition without leaving the Kanban board.

### Sandbox Deployment

`POST /api/project/deploy-sandbox` syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to keep the staging environment clean of version control history.

### Metrics & Hardware Telemetry

The lab-runner includes a `metrics_ring.py` module that reads GPU load from `/sys/devices/gpu.0/load` or `/sys/class/drm/card*/gt_cur_freq_mhz`, power draw via INA3221 I²C sensors (`/sys/bus/i2c/drivers/ina3221`), and thermal data from `/sys/class/thermal/thermal_zone*/temp`. This provides real-time hardware health visibility during AI task execution on edge devices like the AGX Orin.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| Kanban Board & API | `8088` | HTTP/HTTPS |
| Sandbox Preview | `8095` | HTTP |
| Caddy Reverse Proxy | `443` | HTTPS (TLS) |

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on Alpine Linux. It starts from `/opt/ee-kanban-runner` and is configured to survive diskless PXE reboots through the `apkovl` overlay mechanism. The overlay tarball (`infra-pi-01.apkovl.tar.gz`) is hosted on `pihole.home` and fetched at boot time.

### Deploying Updates

Updates are managed via Ansible playbooks from the `homelab-iac` repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code, restarting the [OpenRC](/glossary#openrc) service, and ensuring configuration consistency across the control plane.

### Persistence Strategy

All mutable state lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`. This includes:

- `.board_state.json` — Current Kanban board state
- `config.json` — Runner configuration (LLM endpoints, project settings)
- `archive/` — Timestamped project snapshots
- `projects/<PROJECT_ID>` — Per-project Git repositories

The diskless Alpine PXE boot process means the root filesystem is ephemeral. The `apkovl` overlay ensures the service definition and runner code persist, while the SSD handles all data durability.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — First hardware prototype validation phase |
| **DVT** | Design Validation Test — Second phase confirming design meets specs |
| **PVT** | Production Validation Test — Final phase before mass production |
| **Kanban** | Visual workflow management method using boards and cards |
| **LLM** | Large Language Model — AI model powering the task decomposition |
| **OpenRC** | Init system used by Alpine Linux for service management |
| **PXE** | Preboot Execution Environment — Network boot protocol |
| **apkovl** | Alpine Package Overlay — Persistent config archive for diskless boots |
| **TDD** | Test-Driven Development — Writing tests before implementation code |
| **SSH** | Secure Shell — Encrypted protocol for remote file transfer |
| **TLS** | Transport Layer Security — Encryption protocol for HTTPS |
| **DNS** | Domain Name System — Translates domain names to IP addresses |
| **API** | Application Programming Interface — HTTP endpoints for automation |
| **I²C** | Inter-Integrated Circuit — Low-speed sensor bus protocol |
| **AGX Orin** | NVIDIA Jetson edge AI module with integrated GPU |
| **mSATA** | Mini-SATA SSD form factor used for persistent storage |

---
*Curated by Raphael from Git + RAG on 2026-12-21 04:33 PM EST.*
