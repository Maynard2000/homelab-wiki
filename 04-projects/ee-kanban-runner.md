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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS in Caddy.

## Configuration & Components

### Key Features & API Endpoints

The runner exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** UI provides timestamped archive snapshots. Archiving captures tasks, artifacts, and the full Git repo into `archive/<ID>_<TS>/`. Restoration reverses this, pulling everything back into the active workspace. Deleted archives are permanently removed.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during atomic development tasks.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This isolates runtime execution from the control plane, preventing development artifacts from destabilizing the Kanban host.

### Hardware Telemetry Integration

The runner's metrics layer (`metrics_ring.py`) reads GPU load from `/sys/devices/gpu.0/load` or Intel DRM frequency scaling paths (`/sys/class/drm/card*/gt_cur_freq_mhz`), INA3221 power rail sensors via I²C hwmon, and thermal zone temperatures. This feeds resource utilization data into the board for capacity-aware task scheduling.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and all persistent state are baked into the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. On each boot, the overlay is fetched, and the service starts automatically from `/opt/ee-kanban-runner`.

### Port Map

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles file synchronization, service restarts, and any configuration changes needed to bring the runner up to date.

### Storage Layout

| Path | Purpose |
|---|---|
| `/opt/ee-kanban-runner` | Application code (OpenRC) |
| `/mnt/telemetry-data/kanban` | Persistent state (USB mSATA) |
| `/mnt/ssd/ee-sandbox/` | Sandbox artifacts (remote) |

The persistent USB mSATA SSD at `/mnt/telemetry-data/kanban` survives PXE re-provisioning cycles, ensuring board state, archives, and Git repos are never lost during infrastructure resets.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design intent and core functionality. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets all specifications under real conditions. |
| **PVT** | *Production Validation Test* — Final phase validating the manufacturing process at scale. |
| **TDD** | *Test-Driven Development* — Writing unit tests before (or alongside) implementation code. |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) used for code generation and reasoning. |
| **PXE** | *Preboot Execution Environment* — Network boot protocol allowing diskless machines to load an OS image. |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd). |
| **APKOVl** | *Alpine Package Keeper Overlay* — A tarball capturing persistent state for diskless Alpine boots. |
| **IaC** | *Infrastructure as Code* — Managing infrastructure through declarative, version-controlled configs. |
| **DNS-01** | A TLS certificate validation method using DNS TXT records (supports wildcard certs). |
| **INA3221** | A Texas Instruments I²C power monitor IC for measuring voltage/current on rails. |
| **DRM** | *Direct Rendering Manager* — Linux kernel subsystem for GPU/display management. |
| **mSATA** | A compact SATA form factor used for SSDs in embedded/single-board computers. |
| **REST API** | An architectural style using HTTP methods (GET, POST) for stateless client-server communication. |
| **srcdoc** | An HTML iframe attribute allowing inline HTML content without an external file. |
| **Split-DNS** | Serving different DNS responses based on the requester's network location. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:16 AM EST.*
