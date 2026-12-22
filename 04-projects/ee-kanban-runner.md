# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE [Kanban](/glossary#kanban) + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **[EVT](/glossary#evt)**, **[DVT](/glossary#dvt)**, and **[PVT](/glossary#pvt)** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the [LLM](/06-learning/how-rag-works) reasons about system structure.
2. **Gate** — A validation checkpoint that must pass before implementation begins.
3. **[Atomic Dev](/glossary#atomic-dev) Decomposition** — Breaks approved work into isolated, individually testable units.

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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, backed by Cloudflare DNS-01 wildcard TLS in Caddy.

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Purpose |
|---|---|---|
| List Projects | `GET /api/projects` | Active + archived snapshots |
| Archive | `POST /api/project/archive` | Snapshot tasks, artifacts, Git |
| Restore | `POST /api/project/restore` | Restore from archive |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle management. Archiving snapshots tasks, artifacts, and the per-project Git repo into `archive/<ID>_<TS>/`. Restoring pulls those back into the active workspace. Deletion permanently removes a snapshot.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase without leaving the Kanban board.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` via SSH and restarts the detached preview HTTP server on `:8095`. This isolates runtime execution from the control plane, keeping the Pi focused on orchestration.

### Metrics & Hardware Telemetry

The `lab-runner/metrics_ring.py` script collects GPU load, power draw (via INA3221 I²C sensors), and thermal zone temperatures from the execution hardware. It reads from `/sys/devices/gpu.0/load`, `/sys/class/drm/card*/gt_cur_freq_mhz`, and `/sys/class/thermal/thermal_zone*/temp`, outputting structured metrics for monitoring.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** (not systemd) on Alpine Linux. It starts from `/opt/ee-kanban-runner` and is configured to survive diskless PXE reboots through the `apkovl` overlay mechanism.

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Kanban Board & API | `8088` | HTTP |
| Sandbox Preview | `8095` | HTTP |
| SSH (artifact sync) | `22` | SSH |

### Storage Layout

| Path | Purpose |
|---|---|
| `/opt/ee-kanban-runner` | Service binary & code |
| `/mnt/telemetry-data/kanban` | Persistent board state & repos |
| `/mnt/ssd/ee-sandbox/` | Sandbox project artifacts |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to validate design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability |
| **PVT** | Production Validation Test — final phase validating production process |
| **Kanban** | Visual workflow board with columns representing task states |
| **LLM** | Large Language Model — AI model powering the Architect phase |
| **OpenRC** | Init system used by Alpine Linux for service management |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **apkovl** | Alpine Linux overlay archive persisting config across reboots |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and commands |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **IaC** | Infrastructure as Code — managing servers via declarative configs (Ansible) |
| **GPU** | Graphics Processing Unit — parallel compute hardware monitored for load |
| **INA3221** | I²C power monitor chip used to measure voltage and current draw |
| **mSATA** | Mini-SATA form factor SSD used for persistent storage |
| **API** | Application Programming Interface — HTTP endpoints for programmatic access |
| **QA** | Quality Assurance — automated testing layer before code promotion |

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:41 AM EST.*
