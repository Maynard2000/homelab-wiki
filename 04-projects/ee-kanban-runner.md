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

| Feature | Endpoint | Action |
|---|---|---|
| List projects | `GET /api/projects` | Active + archive snapshots |
| Archive project | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore project | `POST /api/project/restore` | Revert to active workspace |
| Delete archive | `POST /api/project/archive/delete` | Permanently remove snapshot |
| Deploy sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home:8095` |

### Multi-Project & Archive Manager (`📁 Projects & Archives`)

The archive system creates timestamped snapshots of tasks, artifacts, and Git repos into `archive/<ID>_<TS>/`. Restoring pulls these snapshots back into the active workspace, enabling safe experimentation across hardware design iterations.

### Real-Time Live Preview (`🖥️ Live Preview`)

A docked split-pane drawer provides live local browser `srcdoc` rendering with a `</> Code` toggle and auto-refresh on `AI-Dev` file writes/patches. This gives immediate visual feedback during the atomic development phase.

### Sandbox Deployment (`🚀 Sandbox`)

Triggering `POST /api/project/deploy-sandbox` syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to avoid shipping repository history to the staging plane.

### Metrics & Hardware Telemetry

The `metrics_ring.py` module collects GPU utilization, power draw (via INA3221 I²C sensors), and thermal zone temperatures from `/sys/class/thermal/thermal_zone*/temp`. This feeds resource monitoring for AI inference workloads running on edge hardware such as the AGX Orin platform (Realtek RTL8822CE Wi-Fi, multiple USB and wireless interfaces).

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and all runtime state are persisted through the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. This ensures the Kanban runner survives reboots without a local root filesystem.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

### Deploying Updates

Push changes via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Storage Layout

| Path | Purpose |
|---|---|
| `/mnt/telemetry-data/kanban` | Persistent USB mSATA SSD root |
| `/opt/ee-kanban-runner` | Runner binary & service code |
| `/mnt/ssd/ee-sandbox/` | Sandbox staging on `sandbox.home` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability |
| **PVT** | Production Validation Test — final phase validating production-line readiness |
| **Kanban** | Visual workflow board tracking tasks through stages (to-do, in-progress, done) |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **LLM** | Large Language Model — AI model powering the Architect and Dev stages |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **SSH** | Secure Shell — encrypted remote command/file transfer protocol |
| **API** | Application Programming Interface — HTTP endpoints for programmatic control |
| **GPU** | Graphics Processing Unit — accelerator used for AI inference workloads |
| **I²C** | Inter-Integrated Circuit — low-speed bus for sensor communication |
| **AGX Orin** | NVIDIA embedded AI computing platform used in edge deployments |
| **Caddy** | Web server providing automatic HTTPS with Cloudflare DNS-01 challenges |
| **APKOVl** | Alpine Package Keeper Overlay — persistent config archive for diskless boots |
| **Split-DNS** | DNS configuration that resolves internal hostnames differently than public |
| **QA** | Quality Assurance — automated testing and validation of generated code |

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:24 PM EST.*
