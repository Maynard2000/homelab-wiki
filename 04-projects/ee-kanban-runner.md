# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE [Kanban](/glossary#kanban) + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **[EVT](/glossary#evt)**, **[DVT](/glossary#dvt)**, and **[PVT](/glossary#pvt)** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the [LLM](/06-learning/how-rag-works) reasons about system structure.
2. **[Gate](/glossary#gate)** — A validation checkpoint that must pass before implementation begins.
3. **[Atomic Dev](/glossary#atomic-dev) Decomposition** — Breaks approved work into isolated, individually testable units.

Each decomposed task undergoes per-function unit tests and a behavioral sandbox QA layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is **LLM-agnostic**, accepting any OpenAI-compatible endpoint for portability across cloud and local inference backends.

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
| `/api/project/deploy-sandbox` | `POST` | Sync files to `sandbox.home` |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides a full lifecycle manager. Archiving snapshots tasks, artifacts, and the per-project Git repo into `archive/<ID>_<TS>/`. Restoring reverses this, bringing the workspace back to a prior state. Deletion is permanent.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during atomic development tasks without leaving the Kanban interface.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` via SSH and restarts the detached preview HTTP server on `:8095`. This provides remote staging for prototypes that need to be accessed from other devices on the network.

### Metrics & Hardware Telemetry

The runner integrates with hardware monitoring via `metrics_ring.py`, which reads GPU load from `/sys/devices/gpu.0/load` or Intel DRM frequency scaling paths (`/sys/class/drm/card*/gt_cur_freq_mhz`), INA3221 power sensors via I²C hwmon, and thermal zone temperatures from `/sys/class/thermal/thermal_zone*/temp`. This data feeds into dashboards for tracking resource utilization during AI task execution.

---

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux (not systemd). It starts from `/opt/ee-kanban-runner` and is configured to survive diskless PXE reboots because the application directory and state files reside on the persistent USB mSATA SSD rather than the root filesystem.

### Ansible Playbook

Deploying updates to the EE Kanban runner is a single command:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring configuration consistency.

### Port & Network Summary

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP/HTTPS |
| Sandbox preview | `8095` | HTTP |
| DNS & TLS ingress | `53`, `443` | DNS/TLS |

### Persistence Model

| Data Path | Purpose |
|---|---|
| `/mnt/telemetry-data/kanban` | Board state, config, archives |
| `/mnt/ssd/ee-sandbox/` | Deployed sandbox artifacts |
| `infra-pi-01.apkovl.tar.gz` | Alpine diskless persistence overlay |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming the design meets specs under real conditions |
| **PVT** | Production Validation Test — final phase validating the manufacturing process at scale |
| **Kanban** | A visual workflow management method using boards and cards to track task states |
| **LLM** | Large Language Model — AI model (e.g., GPT, Llama) used for reasoning and code generation |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to systemd) |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **mSATA** | A compact SSD form factor used for persistent storage on small boards |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts network traffic (successor to SSL) |
| **I²C** | Inter-Integrated Circuit — a low-speed serial bus for connecting sensors and chips |
| **hwmon** | Hardware Monitor — Linux subsystem exposing sensor data via sysfs |
| **REST API** | Representational State Transfer Application Programming Interface — HTTP-based service interface |
| **Git** | A distributed version control system for tracking code changes |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **Ansible** | An automation tool for configuring and deploying software across servers |
| **Caddy** | A web server that provides automatic HTTPS with built-in TLS certificate management |
| **srcdoc** | An HTML iframe attribute that renders content directly from a string, used for live preview |

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:41 PM EST.*
