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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS via Caddy.

## Configuration & Components

### Key Features & API Endpoints

**Multi-Project & Archive Manager** (`📁 Projects & Archives`):

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | Lists active projects & archives |
| `/api/project/archive` | `POST` | Snapshots tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restores from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently removes an archive |

**Real-Time Live Preview** (`🖥️ Live Preview`):
A docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes or patches. This gives immediate visual feedback as the AI generates or modifies code without requiring a manual page reload.

**Sandbox Deployment** (`🚀 Sandbox`):
`POST /api/project/deploy-sandbox` syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This is the bridge between the control plane's development state and the staging plane's live serving.

### Persistent Storage Layout

All stateful data resides on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

### Metrics & Hardware Telemetry

The `lab-runner/metrics_ring.py` module collects GPU utilization, power draw, and thermal data from the hardware. It reads from multiple sysfs paths depending on the platform:

- **GPU load**: `/sys/devices/gpu.0/load` (scaled to percentage) or Intel DRM fallback via `gt_cur_freq_mhz` / `gt_max_freq_mhz`.
- **Power**: INA3221 I²C power monitors at `/sys/bus/i2c/drivers/ina3221/*/*/hwmon/hwmon*/power*_input`, summed and reported in watts.
- **Thermal**: `/sys/class/thermal/thermal_zone*/temp` for temperature zone readings.

This telemetry feeds into the homelab's monitoring stack, providing real-time visibility into compute load during AI inference and sandbox execution.

## Deployment & Wiring

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on Alpine Linux. Because `infra-pi-01` is diskless (PXE-booted), the service definition and all runtime state are persisted via the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. This archive is fetched at boot and applied as the root filesystem overlay, ensuring the service survives reboots.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

External access flows through `pihole.home`'s split-DNS configuration. `kanban.home` resolves internally and issues a `302` redirect to the Cloudflare-proxied `https://maynard-homelab.dev` endpoint, which terminates TLS via a DNS-01 wildcard certificate managed by Caddy.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the `apkovl` overlay is updated for persistence across PXE boots.

### Sandbox SSH Sync

Project deployment to the staging plane uses SSH-based `tar` piping. The `deploy-sandbox` API endpoint packages the project directory (excluding `.git`), transfers it to `sandbox.home`, extracts it into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`, and restarts the preview HTTP server bound to port `8095`. This keeps the staging environment isolated from the control plane's Git history while providing a clean, servable artifact.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility and core functionality. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets all specifications in a near-production form factor. |
| **PVT** | *Production Validation Test* — Final phase validating the manufacturing process at scale before mass production. |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, LLaMA) used for code generation and architectural reasoning. |
| **API** | *Application Programming Interface* — HTTP endpoints the Kanban board exposes for project management and automation. |
| **Git** | Distributed version control system used to track per-project code changes. |
| **PXE** | *Preboot Execution Environment* — Network boot protocol allowing diskless machines to load an OS over the network. |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management. |
| **DNS** | *Domain Name System* — Resolves hostnames to IP addresses; split-DNS means internal and external resolution differ. |
| **TLS** | *Transport Layer Security* — Encryption protocol for HTTPS

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:23 PM EST.*
