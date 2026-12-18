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

**Multi-Project & Archive Manager (`📁 Projects & Archives`)**

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects + archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |

**Real-Time Live Preview (`🖥️ Live Preview`)**

A docked split-pane drawer with live local browser `srcdoc` rendering, `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches. This provides immediate visual feedback during the Atomic Dev Decomposition stage without leaving the Kanban interface.

**Sandbox Deployment (`🚀 Sandbox`)**

`POST /api/project/deploy-sandbox` syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This bridges the control plane's development state to the staging plane's runtime environment.

### Persistent Storage Layout

All mutable state lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

### Hardware Telemetry Integration

The runner integrates with hardware monitoring via `metrics_ring.py`, which reads GPU load from `/sys/devices/gpu.0/load` or Intel DRM frequency scaling paths (`/sys/class/drm/card*/gt_cur_freq_mhz`), INA3221 power rail sensors via I²C hwmon, and thermal zone temperatures from `/sys/class/thermal/thermal_zone*/temp`. This enables resource-aware task scheduling during hardware validation phases.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** (not systemd) on the diskless Alpine Linux PXE-booted `infra-pi-01`. Because the host boots stateless, the OpenRC service definition and all application code are persisted inside the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. This archive is fetched at boot via PXE/TFTP, ensuring the Kanban runner survives power cycles without local persistent boot media.

### Network Ports

| Port | Host | Service |
|---|---|---|
| `8088` | `infra-pi-01` | Kanban board + API |
| `8095` | `sandbox.home` | Live prototype server |
| `443` | `pihole.home` | Caddy TLS ingress |

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the `apkovl` overlay archive on `pihole.home` reflects the current state for future PXE boots.

### Sandbox Sync Flow

1. Developer triggers `POST /api/project/deploy-sandbox` from the Kanban UI.
2. Runner tars project files (excluding `.git`) and transfers over SSH to `sandbox.home`.
3. Files land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. Detached HTTP server restarts on `:8095`, serving the live prototype.
5. Developer accesses `sandbox.home:8095` to validate behavior in the staging environment.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — second phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual workflow board with columns representing task states (e.g., To Do, In Progress, Done) |
| **LLM** | Large Language Model — AI model used for code generation and architectural reasoning |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **apkovl** | Alpine Package Overlay archive — persists packages/config across stateless boots |
| **mSATA** | Mini-SATA form factor SSD, here used as USB-attached persistent storage |
| **IaC** | Infrastructure as Code — managing servers via declarative configs (Ansible playbooks) |
| **TLS** | Transport Layer Security — encrypted communication protocol for HTTPS |
| **DNS-01** | DNS-based domain validation method for issuing wildcard certificates |
| **INA3221** | Texas Instruments I²C power monitor chip for measuring voltage/current rails |
| **hwmon** | Linux hardware monitoring subsystem exposing sensor data via sysfs |
| **srcdoc** | HTML iframe attribute allowing inline HTML content without external requests |
| **sysfs** | Virtual filesystem (`/sys`) exposing kernel and device information to userspace |

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:19 PM EST.*
