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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, backed by Cloudflare DNS-01 wildcard TLS in Caddy.

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Purpose |
|---|---|---|
| List Projects | `GET /api/projects` | Active projects + archives |
| Archive | `POST /api/project/archive` | Snapshot tasks & Git repo |
| Restore | `POST /api/project/restore` | Restore from archive |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to sandbox.home |

### Real-Time Live Preview

A docked split-pane drawer provides live local browser `srcdoc` rendering with a `</> Code` toggle and auto-refresh on `AI-Dev` file writes and patches. This gives immediate visual feedback during the Atomic Dev stage without leaving the Kanban interface.

### Sandbox Deployment

The `POST /api/project/deploy-sandbox` endpoint syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to keep the staging environment lean.

### Metrics & Hardware Telemetry

The `metrics_ring.py` module collects GPU load, power draw, and thermal data from the execution plane. It reads from:

- `/sys/devices/gpu.0/load` for GPU utilization percentage
- `/sys/bus/i2c/drivers/ina3221/` for INA3221 power rail monitoring
- `/sys/class/thermal/thermal_zone*/temp` for thermal zone temperatures
- `/sys/class/drm/card*/gt_cur_freq_mhz` as a fallback GPU load source

This telemetry feeds back into the Kanban board's hardware TDD validation loop, ensuring sandbox runs stay within thermal and power envelopes.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP/HTTPS |
| Sandbox Preview | `8095` | HTTP |
| Caddy (ingress) | `443` | HTTPS (TLS) |

### Service Management

The Kanban runner operates as an **OpenRC** service named `ee-kanban` on the Alpine-based `infra-pi-01`. Because the host boots diskless via PXE, the service definition and all persistent state are captured in the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. This ensures the runner survives every reboot without manual intervention.

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles code sync, service restart, and any configuration changes required for the new release.

### Persistence Layout

| Path | Content |
|---|---|
| `/mnt/telemetry-data/kanban` | Board state, config, archives |
| `/opt/ee-kanban-runner` | Application code & service |
| `/mnt/ssd/ee-sandbox/` | Staged prototypes on sandbox |
| `pihole.home` | PXE overlay (`apkovl.tar.gz`) |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability |
| **PVT** | Production Validation Test — final phase validating production process |
| **Kanban** | Visual workflow board with columns representing task states |
| **LLM** | Large Language Model — AI model powering the Architect stage |
| **Atomic Dev** | Decomposition of work into small, individually testable units |
| **TDD** | Test-Driven Development — writing tests before implementation |
| **OpenRC** | Init system used by Alpine Linux for service management |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless hosts |
| **APKOVl** | Alpine Package Keeper Overlay — persistent config archive for diskless Alpine |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **IaC** | Infrastructure as Code — managing servers via declarative configs |
| **SSH** | Secure Shell — encrypted remote command/file transfer protocol |
| **GPU** | Graphics Processing Unit — parallel compute hardware monitored for load |
| **INA3221** | Texas Instruments power monitor IC for measuring rail voltage/current |
| **Caddy** | Web server providing automatic HTTPS with Cloudflare DNS-01 challenges |
| **QA** | Quality Assurance — automated validation layer before task promotion |

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:35 PM EST.*
