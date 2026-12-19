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

| Feature | Endpoint | Purpose |
|---|---|---|
| List Projects | `GET /api/projects` | Active + archived snapshots |
| Archive | `POST /api/project/archive` | Snapshot tasks, artifacts, Git |
| Restore | `POST /api/project/restore` | Restore from archive |
| Delete Archive | `POST /api/project/archive/delete` | Permanently remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home:8095` |

### Multi-Project & Archive Manager (`📁 Projects & Archives`)

The archive system creates timestamped snapshots of tasks, artifacts, and per-project Git repos into `archive/<ID>_<TS>/`. Restoring replays the full workspace state back into the active board. Deletion is permanent—no trash or soft-delete layer.

### Real-Time Live Preview (`🖥️ Live Preview`)

A docked split-pane drawer provides live local browser `srcdoc` rendering with a `</> Code` toggle. It auto-refreshes on `AI-Dev` file writes and patches, giving immediate visual feedback during the atomic decomposition phase.

### Sandbox Deployment (`🚀 Sandbox`)

Triggering `POST /api/project/deploy-sandbox` syncs project files to `sandbox.home` via SSH and restarts the detached preview HTTP server on `:8095`. This is the mechanism by which decomposed, unit-tested tasks become visible as running prototypes.

### Hardware Telemetry Integration

The `metrics_ring.py` module in the lab-runner collects GPU utilization, power draw (via INA3221 I²C sensors), and thermal zone temperatures from `/sys` filesystem paths. This feeds hardware validation data back into the Kanban workflow during DVT/PVT phases where thermal and power envelope verification is critical.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban API + UI | `8088` | HTTP/HTTPS |
| Sandbox Preview | `8095` | HTTP |
| Caddy TLS Ingress | `443` | HTTPS |

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and all persistent state are baked into the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. On each boot, the overlay is fetched, mounted, and the service starts automatically.

### Deploying Updates

Updates are pushed via Ansible from the homelab-iac repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service. The persistent data directory (`/mnt/telemetry-data/kanban`) is untouched by deploys—only application code is replaced.

### Storage Layout

| Path | Purpose |
|---|---|
| `/opt/ee-kanban-runner` | Application code (ephemeral) |
| `/mnt/telemetry-data/kanban` | Persistent state (USB mSATA) |
| `/mnt/ssd/ee-sandbox/` | Sandbox artifacts on staging host |

The separation ensures that code updates never risk corrupting board state or project archives, while the sandbox path on `sandbox.home` is isolated from the control plane's storage entirely.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability and reliability |
| **PVT** | Production Validation Test — final phase validating production-line readiness |
| **LLM** | Large Language Model — AI model powering the Architect and decomposition stages |
| **API** | Application Programming Interface — HTTP endpoints for programmatic control |
| **Git** | Distributed version control system for tracking code and project history |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and command execution |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Init system and service manager used by Alpine Linux |
| **I²C** | Inter-Integrated Circuit — low-speed serial bus for sensor communication |
| **INA3221** | Texas Instruments power monitor IC accessed via I²C for wattage telemetry |
| **mSATA** | Mini-SATA form factor SSD used for persistent USB-attached storage |
| **Ansible** | Declarative automation tool for infrastructure configuration and deployment |
| **Caddy** | Web server providing automatic HTTPS with Cloudflare DNS-01 challenges |
| **TDD** | Test-Driven Development — writing tests before (or alongside) implementation |
| **QA** | Quality Assurance — automated validation layer for decomposed tasks |
| **GPU** | Graphics Processing Unit — monitored for utilization during AI inference workloads |

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:47 PM EST.*
