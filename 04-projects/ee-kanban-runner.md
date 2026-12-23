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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, backed by Cloudflare DNS-01 wildcard TLS in Caddy.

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

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides full lifecycle control — snapshotting tasks, artifacts, and Git repos into timestamped `archive/<ID>_<TS>/` directories, with restore and permanent-delete operations.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches. This gives immediate visual feedback during the Atomic Dev Decomposition stage.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`, enabling remote hardware-in-the-loop testing.

### Metrics & Hardware Telemetry

The `lab-runner/metrics_ring.py` module collects GPU utilization, power draw, and thermal data from local hardware. It reads from `/sys/devices/gpu.0/load` for GPU load percentage, `/sys/bus/i2c/drivers/ina3221/` for INA3221 power monitor rails, and `/sys/class/thermal/thermal_zone*/temp` for thermal zones. This feeds the homelab's observability stack, allowing you to correlate AI runner workloads with hardware resource consumption — critical when running inference on edge devices like the AGX Orin.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux (not systemd). It is configured from `/opt/ee-kanban-runner` and survives diskless PXE reboots because the `apkovl` overlay archive on `pihole.home` restores the service configuration and persistent data mount on every boot.

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code, restarting the [OpenRC](/glossary#openrc) service, and ensuring the persistent data paths remain intact.

### Port & Network Summary

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

All external access flows through `pihole.home` DNS resolution → Caddy reverse proxy → upstream service. The Cloudflare DNS-01 wildcard certificate covers `*.maynard-homelab.dev` for TLS termination.

### Data Persistence Paths

| Path | Content |
|---|---|
| `/mnt/telemetry-data/kanban` | Board state, config, archives, Git repos |
| `/mnt/ssd/ee-sandbox/<PROJECT_ID>` | Deployed sandbox artifacts |
| `/opt/ee-kanban-runner` | Runner application code |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first prototype build phase to verify design feasibility |
| **DVT** | Design Validation Test — second phase confirming the design meets specs under real conditions |
| **PVT** | Production Validation Test — final phase validating the manufacturing process at scale |
| **Kanban** | A visual workflow management method using boards and cards to track task states |
| **LLM** | Large Language Model — AI model (e.g., GPT, Llama) used for reasoning and code generation |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to systemd |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **APKOVl** | Alpine Package Keeper Overlay — a tarball preserving Alpine config across reboots |
| **mSATA SSD** | A compact SATA-form-factor solid-state drive used for persistent storage |
| **INA3221** | A Texas Instruments I2C power monitor IC for measuring voltage/current on rails |
| **AGX Orin** | NVIDIA Jetson AGX Orin — an edge AI computing module with integrated GPU |
| **DNS-01** | A Let's Encrypt/ACME challenge type proving domain ownership via DNS TXT records |
| **Caddy** | A web server supporting automatic HTTPS and reverse proxying |
| **srcdoc** | An HTML iframe attribute allowing inline HTML content without external files |
| **REST API** | Representational State Transfer API — a stateless HTTP interface for CRUD operations |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled files |
| **Split-DNS** | A DNS configuration returning different responses based on query source (internal vs. external) |

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:38 PM EST.*
