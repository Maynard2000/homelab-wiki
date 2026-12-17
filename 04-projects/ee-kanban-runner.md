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

The platform exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to `sandbox.home` |

### Multi-Project & Archive Manager (`📁 Projects & Archives`)

The archive system creates timestamped snapshots of tasks, artifacts, and the full Git repo into `archive/<ID>_<TS>/`. Restoring an archive rehydrates the workspace to a prior state. Archive deletion is permanent.

### Real-Time Live Preview (`🖥️ Live Preview`)

A docked split-pane drawer provides live local browser `srcdoc` rendering with a `</> Code` toggle. It auto-refreshes on `AI-Dev` file writes and patches, giving immediate visual feedback during the atomic decomposition phase.

### Sandbox Deployment (`🚀 Sandbox`)

The `POST /api/project/deploy-sandbox` endpoint syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This enables remote staging and live prototype validation without touching the control plane.

### Metrics & Hardware Telemetry

The `metrics_ring.py` script collects GPU utilization, power draw (via INA3221 I²C sensors), and thermal zone temperatures from `/sys/class/thermal/thermal_zone*/temp`. It reads GPU load from `/sys/devices/gpu.0/load` or falls back to DRM frequency scaling ratios (`gt_cur_freq_mhz` / `gt_max_freq_mhz`). This feeds the homelab's broader observability stack.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, all persistent state is stored on the USB mSATA SSD at `/mnt/telemetry-data/kanban`. The `apkovl` overlay archive (`infra-pi-01.apkovl.tar.gz`) is served by `pihole.home` and reapplied on every boot, ensuring the service binary and configuration survive reboots.

### Ports & Network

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

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarting the OpenRC service.

### SSH Artifact Transfer

Sandbox deployments use SSH-based `tar` piping (`tar --exclude=.git`) to transfer project artifacts to `sandbox.home:/mnt/ssd/ee-sandbox/<PROJECT_ID>`. The `.git` directory is excluded to keep transfers lean and avoid leaking repository history to the staging plane.

### DNS & TLS

`pihole.home` runs split-DNS so that `kanban.home` resolves internally. Caddy on the edge handles TLS termination via Cloudflare DNS-01 challenge for the wildcard certificate on `maynard-homelab.dev`, then `302`-redirects HTTP traffic to the HTTPS endpoint.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design intent |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **Kanban** | Visual workflow board tracking tasks through stages (e.g., to-do, in-progress, done) |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **API** | Application Programming Interface — REST endpoints for programmatic control |
| **REST** | Representational State Transfer — HTTP-based API style using GET/POST methods |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **Split-DNS** | Internal DNS that resolves names differently than public DNS |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Init system used by Alpine Linux for service management |
| **APKOVl** | Alpine Package Overlay — tarball preserving packages/config across PXE boots |
| **SSH** | Secure Shell — encrypted remote command and file transfer protocol |
| **IaC** | Infrastructure as Code — managing servers via declarative config (Ansible) |
| **GPU** | Graphics Processing Unit — accelerator used for AI inference workloads |
| **INA3221** | I²C power monitor chip for measuring voltage/current on rails |
| **DRM** | Direct Rendering Manager — Linux kernel subsystem for GPU access |
| **Caddy** | Web server handling TLS termination and reverse proxying |
| **mSATA** | Mini-SATA form factor

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:43 AM EST.*
