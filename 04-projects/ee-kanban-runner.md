# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE [Kanban](/glossary#kanban) + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **[EVT](/glossary#evt)**, **[DVT](/glossary#dvt)**, and **[PVT](/glossary#pvt)** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the [LLM](/06-learning/how-rag-works) reasons about system structure.
2. **Gate** — A validation checkpoint that must pass before implementation begins.
3. **Atomic Dev Decomposition** — Breaks approved work into isolated, individually testable units.

Each decomposed task undergoes per-function unit tests and a behavioral sandbox QA layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is **LLM-agnostic**, accepting any OpenAI-compatible endpoint for portability across cloud and local inference backends.

### Homelab Architecture (Split Control vs. Execution)

The platform separates responsibilities across two planes with DNS-level ingress:

| Plane | Host | Role |
|---|---|---|
| Control & Repo | `infra-pi-01` (`:8088`) | Kanban board, API, Git repos |
| Staging & Runtime | `sandbox.home` (`:8095`) | Live prototype serving |
| Ingress & DNS | `pihole.home` | Split-DNS redirect, TLS |

**Control Plane & Repo Host** (`infra-pi-01.home:8088`) runs as an OpenRC service (`ee-kanban`) from `/opt/ee-kanban-runner`. It persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Board state (`.board_state.json`), config (`config.json`), archives (`archive/`), and per-project Git repos (`projects/<PROJECT_ID>`) all live on the persistent USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`.

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH using `tar --exclude=.git` into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, secured by Cloudflare DNS-01 wildcard TLS managed in Caddy.

## Configuration & Components

### Key Features & API Endpoints

The platform exposes a [REST API](/glossary#rest-api) for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove an archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart server |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides full lifecycle control. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls them back into the active workspace. Deletion is permanent.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during atomic development tasks without leaving the Kanban interface.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` via the deploy endpoint and restarts the detached preview HTTP server on `:8095`, making prototypes accessible at the staging URL for stakeholder review.

### Metrics & Hardware Telemetry

The `metrics_ring.py` runner collects GPU utilization, power draw, and thermal data from the execution hardware. It reads from `/sys/devices/gpu.0/load` or falls back to `/sys/class/drm/card*/gt_cur_freq_mhz` for GPU percentage, polls INA3221 I²C power monitors via `/sys/bus/i2c/drivers/ina3221/` for wattage, and reads `/sys/class/thermal/thermal_zone*/temp` for thermal headroom. This telemetry feeds back into the Kanban board for capacity-aware task scheduling.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on `infra-pi-01`. Because the host boots diskless via Alpine PXE, all persistent state is stored on the USB mSATA SSD at `/mnt/telemetry-data/kanban`. The `apkovl` overlay archive (`infra-pi-01.apkovl.tar.gz`) is served from `pihole.home` and reapplied on every boot, ensuring the service configuration and installed packages survive reboots.

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and validating the API is responsive.

### Port & Network Summary

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP/HTTPS |
| Sandbox preview | `8095` | HTTP |
| DNS & TLS ingress | `53`, `443` | UDP/TCP |

### Sandbox Artifact Transfer

Project artifacts are transferred to the staging plane using SSH with `tar --exclude=.git` to avoid pushing repository history. Files land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>` where a detached HTTP server serves them on `:8095`. The deploy endpoint handles both the sync and the server restart in a single call.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming the design meets specs under real conditions |
| **PVT** | Production Validation Test — final phase validating the manufacturing process at scale |
| **Kanban** | Visual workflow board with columns representing task states (e.g., Backlog, In Progress, Done) |
| **LLM** | Large Language Model — AI model used for architectural reasoning and code generation |
| **Gate** | A validation checkpoint that must pass before work proceeds to the next stage |
| **Atomic Dev** | Decomposition of tasks into small, isolated, individually testable units |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to systemd |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **apkovl** | Alpine Package Overlay — a tarball storing package list and config for persistent state across PXE boots |
| **mSATA SSD** | A compact SATA-form solid-state drive used here for persistent USB-attached storage |
| **INA3221** | A Texas Instruments I²C power monitor chip for measuring voltage, current, and wattage |
| **I²C** | Inter-Integrated Circuit — a low-speed serial bus for connecting sensors and peripherals |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts network traffic (successor to SSL) |
| **Caddy** | A web server that automates TLS certificate management, including DNS-01 challenges |
| **DNS-01** | A certificate validation method using DNS TXT records instead of HTTP, enabling wildcard certs |
| **REST API** | Representational State Transfer Application Programming Interface — HTTP-based interface using GET/POST |
| **srcdoc** | An HTML iframe attribute that renders content directly in the attribute value,

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:18 PM EST.*
