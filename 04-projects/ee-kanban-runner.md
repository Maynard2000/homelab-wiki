# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE Kanban + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **EVT**, **DVT**, and **PVT** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the LLM reasons about system structure.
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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` via a `302` redirect to `https://maynard-homelab.dev`, secured by a Cloudflare DNS-01 wildcard TLS certificate managed in Caddy.

## Configuration & Components

### Key Features & API Endpoints

The platform exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | Lists active projects & archives |
| `/api/project/archive` | `POST` | Snapshots tasks, artifacts, Git repo |
| `/api/project/restore` | `POST` | Restores from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently removes an archive |
| `/api/project/deploy-sandbox` | `POST` | Syncs files to sandbox, restarts preview |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle control. Archiving snapshots tasks, artifacts, and the per-project Git repo into `archive/<ID>_<TS>/` with a timestamp. Restoring reverses this, bringing the workspace back to the archived state. Deletion is permanent and irreversible.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering. It includes a `</> Code` toggle for source inspection and auto-refreshes on `AI-Dev` file writes or patches — giving immediate visual feedback as the AI runner generates and modifies code.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` over SSH and restarts the detached preview HTTP server on `:8095`. This provides a remote, accessible URL for stakeholders to review live prototypes without needing direct access to the control plane.

### Metrics & Hardware Telemetry

The `lab-runner/metrics_ring.py` module collects GPU utilization, power draw, and thermal data from the execution hardware. It reads from multiple kernel interfaces depending on the platform:

- **GPU load**: `/sys/devices/gpu.0/load` (scaled by 10) or Intel DRM `gt_cur_freq_mhz` / `gt_max_freq_mhz` ratio.
- **Power**: INA3221 I²C power monitors via `/sys/bus/i2c/drivers/ina3221/*/hwmon/hwmon*/power*_input`.
- **Thermal**: `/sys/class/thermal/thermal_zone*/temp`.

This telemetry feeds into the homelab monitoring stack, ensuring the AI runner's execution environment stays within safe thermal and power envelopes.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and all runtime state are baked into the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. On every boot, Alpine loads this overlay, restoring the service configuration and making `/opt/ee-kanban-runner` available.

### Persistent Storage Layout

All mutable state lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runtime configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the sandbox SSH deployment path remains functional.

### Port & DNS Summary

| Service | Port | DNS Name |
|---|---|---|
| Kanban board & API | `8088` | `kanban.home` → `maynard-homelab.dev` |
| Sandbox preview | `8095` | `sandbox.home` |
| DNS & TLS | `53`, `443` | `pihole.home` |

TLS termination is handled by Caddy using a Cloudflare DNS-01 wildcard certificate, meaning no inbound port forwarding is required — validation happens via the Cloudflare API.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility and core functionality. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets all specifications in a near-production form factor. |
| **PVT** | *Production Validation Test* — Final phase validating the manufacturing process at scale before mass production. |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) used for code generation and architectural reasoning. |
| **API** | *Application Programming Interface* — REST endpoints allowing programmatic control of the Kanban board and deployment pipeline. |
| **REST** | *Representational State Transfer* — Architectural style for the HTTP-based API (GET, POST methods). |
| **DNS** | *Domain Name System* — Resolves human-readable hostnames (e.g., `kanban.home`) to IP addresses. |
| **TLS** | *Transport Layer Security* — Encryption protocol securing HTTPS traffic; here via Cloudflare DNS-01 wildcard certs. |
| **PXE** | *Preboot Execution Environment* — Network boot protocol used by `infra-pi-01` to load Alpine Linux without a local disk. |
| **OpenRC** | Dependency-based init system used by

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:13 AM EST.*
