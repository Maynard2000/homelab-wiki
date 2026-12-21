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

The runner exposes a REST [API](/glossary#api) for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

### Real-Time Live Preview

A docked split-pane drawer provides live local browser `srcdoc` rendering with a `</> Code` toggle and auto-refresh on `AI-Dev` file writes/patches. This gives immediate visual feedback during the atomic dev decomposition phase without leaving the Kanban interface.

### Sandbox Deployment

The `POST /api/project/deploy-sandbox` endpoint syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to avoid shipping repository history to the staging plane.

### Metrics & Hardware Telemetry

The `metrics_ring.py` module collects GPU utilization, power draw, and thermal data from the execution hardware. It reads from:

- `/sys/devices/gpu.0/load` for GPU load percentage
- `/sys/bus/i2c/drivers/ina3221/` for INA3221 power rail monitoring
- `/sys/class/drm/card*/gt_cur_freq_mhz` for GPU frequency scaling
- `/sys/class/thermal/thermal_zone*/temp` for thermal zone temperatures

This telemetry feeds back into the Kanban board's task monitoring, allowing the AI runner to throttle or pause workloads based on thermal headroom.

## Deployment & Wiring

### Service Management

The control plane runs as an **OpenRC** service named `ee-kanban` on Alpine Linux. The service definition lives within `/opt/ee-kanban-runner` and is persisted across diskless PXE reboots via the `apkovl` overlay archive mechanism.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP/HTTPS |
| Sandbox preview | `8095` | HTTP |
| Caddy reverse proxy | `443` | HTTPS (TLS) |

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab-iac repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles file synchronization, service restarts, and any configuration changes required for the new release.

### Persistence Strategy

Because `infra-pi-01` boots diskless via PXE, all mutable state must survive reboots. The strategy uses two mechanisms:

1. **`apkovl` overlay** — Stores the OpenRC service definition and runner code on `pihole.home`, fetched at boot.
2. **USB mSATA SSD** — Mounted at `/mnt/telemetry-data/kanban`, holds all board state, project repos, and archives.

The sandbox plane (`sandbox.home`) uses its own local SSD at `/mnt/ssd/ee-sandbox/` for artifact storage, independent of the control plane's persistence layer.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability |
| **PVT** | Production Validation Test — final phase validating production process |
| **Kanban** | Visual workflow management method using boards and cards |
| **LLM** | Large Language Model — AI model powering the autonomous task runner |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux |
| **apkovl** | Alpine Package Overlay — compressed archive persisting OS customizations |
| **mSATA** | Mini-SATA form factor SSD, used here for USB-attached persistent storage |
| **TLS** | Transport Layer Security — cryptographic protocol for HTTPS encryption |
| **DNS-01** | DNS-based ACME challenge method for automated certificate issuance |
| **REST API** | Representational State Transfer Application Programming Interface |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and commands |
| **TDD** | Test-Driven Development — methodology requiring tests before code |
| **INA3221** | Texas Instruments power monitor IC for measuring voltage/current rails |
| **Caddy** | Web server with automatic HTTPS, used as reverse proxy here |

---
*Curated by Raphael from Git + RAG on 2026-12-21 05:12 PM EST.*
