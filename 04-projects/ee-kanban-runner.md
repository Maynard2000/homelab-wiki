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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS via Caddy.

## Configuration & Components

### Key Features & API Endpoints

The runner exposes a [REST API](/glossary#rest-api) for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle control. Archiving snapshots tasks, artifacts, and the per-project Git repo into `archive/<ID>_<TS>/`. Restoring pulls those artifacts back into the active workspace. Deletion is permanent—no trash, no undo.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle for source inspection, and auto-refresh triggered on `AI-Dev` file writes and patches. This gives immediate visual feedback as the AI generates or modifies prototype code.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` via SSH and restarts the detached preview HTTP server on `:8095`. This isolates runtime execution from the control plane, keeping the Kanban host stable even if a prototype crashes or consumes resources.

### Metrics & Hardware Telemetry

The `metrics_ring.py` module collects GPU utilization, power draw, and thermal data from the execution hardware. It reads from:

- `/sys/devices/gpu.0/load` for GPU utilization percentage
- `/sys/bus/i2c/drivers/ina3221/` for INA3221 power rail monitoring
- `/sys/class/drm/card*/gt_cur_freq_mhz` for Intel GPU frequency scaling
- `/sys/class/thermal/thermal_zone*/temp` for thermal zone temperatures

This telemetry feeds back into the homelab monitoring stack, ensuring hardware health is tracked during AI-driven development sprints.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and all persistent state are baked into the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. On every boot, Alpine extracts this overlay, restoring the service configuration, Python dependencies, and the full Kanban workspace from the USB mSATA SSD mount at `/mnt/telemetry-data/kanban`.

### Port Map

| Service | Port | Protocol |
|---|---|---|
| Kanban API & UI | `8088` | HTTP |
| Sandbox Preview | `8095` | HTTP |
| Caddy TLS Proxy | `443` | HTTPS |

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles code sync, dependency installation, and service restart. The `deploy-ee-kanban.yml` playbook lives in the `homelab-iac` repo alongside all other infrastructure automation.

### SSH Artifact Transfer

Sandbox deployment uses SSH-based `tar` piping:

```bash
tar --exclude=.git -czf - <project_files> | ssh sandbox.home "tar -xzf - -C /mnt/ssd/ee-sandbox/<PROJECT_ID>"
```

The `--exclude=.git` flag keeps Git history on the control plane only, reducing transfer size and avoiding repo corruption on the staging host.

### Persistence Strategy

| Data | Path | Storage |
|---|---|---|
| Board state & config | `/mnt/telemetry-data/kanban` | USB mSATA SSD |
| Per-project Git repos | `projects/<PROJECT_ID>` | USB mSATA SSD |
| Archive snapshots | `archive/<ID>_<TS>/` | USB mSATA SSD |
| Sandbox artifacts | `/mnt/ssd/ee-sandbox/` | Sandbox local SSD |
| Boot overlay | `infra-pi-01.apkovl.tar.gz` | `pihole.home` |

The separation ensures that even if the sandbox is wiped or re-imaged, all project history, board state, and archives survive on the control plane's persistent storage.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability |
| **PVT** | Production Validation Test — final phase validating production process |
| **Kanban** | Visual workflow board tracking tasks through stages (todo → done) |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **LLM** | Large Language Model — AI model powering the Architect and Dev stages |
| **API** | Application Programming Interface — REST endpoints for automation |
| **REST** | Representational State Transfer — HTTP-based API design pattern |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — network boot without local disk |
| **OpenRC

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:36 AM EST.*
