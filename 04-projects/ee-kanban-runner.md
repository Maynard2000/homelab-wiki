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
| Control & Repo | `infra-pi-01.home` (`:8088`) | Kanban board, API, Git repos |
| Staging & Runtime | `sandbox.home` (`:8095`) | Live prototype serving |
| Ingress & DNS | `pihole.home` | Split-DNS redirect, TLS |

**Control Plane & Repo Host** (`infra-pi-01.home:8088`) runs as an OpenRC service (`ee-kanban`) from `/opt/ee-kanban-runner`. It persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Board state (`.board_state.json`), config (`config.json`), archives (`archive/`), and per-project Git repos (`projects/<PROJECT_ID>`) all live on the persistent USB mSATA SSD at `/mnt/telemetry-data/kanban`.

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS in Caddy.

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Purpose |
|---|---|---|
| Project list | `GET /api/projects` | Active projects + archives |
| Archive snapshot | `POST /api/project/archive` | Snapshot tasks, artifacts, Git |
| Restore | `POST /api/project/restore` | Restore from archive |
| Delete archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle management. Archiving snapshots tasks, artifacts, and the per-project Git repo into `archive/<ID>_<TS>/`. Restoring pulls those artifacts back into the active workspace. Deletion is permanent.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to keep the staging area clean of version control metadata.

### Hardware Telemetry Integration

The `lab-runner/metrics_ring.py` module collects GPU load, power draw (via INA3221 I²C sensors), and thermal zone temperatures from the execution plane. It reads from `/sys/devices/gpu.0/load`, `/sys/class/drm/card*/gt_cur_freq_mhz`, and `/sys/class/thermal/thermal_zone*/temp`, providing real-time hardware health context during AI-driven test runs.

## Deployment & Wiring

### Ports & Services

| Service | Port | Host |
|---|---|---|
| Kanban board + API | `8088` | `infra-pi-01.home` |
| Sandbox preview | `8095` | `sandbox.home` |
| DNS + TLS ingress | `443` | `pihole.home` |

### Persistence Model

`infra-pi-01` boots diskless via Alpine PXE. The `apkovl` overlay archive (`infra-pi-01.apkovl.tar.gz`) is served by `pihole.home` and contains the OpenRC service definition for `ee-kanban`. All mutable state lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`, surviving reboots and PXE re-imaging.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the application code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the `apkovl` overlay reflects any service definition changes.

### Sandbox SSH Wiring

The control plane SSHes into `sandbox.home` to push tarballs. The sandbox extracts into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and runs a detached HTTP server on `:8095`. No persistent session is required — each deploy is idempotent and replaces the prior artifact set.

### DNS & TLS Flow

1. User hits `http://kanban.home` → Pi-hole resolves via split-DNS.
2. Caddy issues a `302` redirect to `https://maynard-homelab.dev`.
3. Cloudflare DNS-01 challenge provisions the wildcard TLS certificate.
4. Traffic routes to `infra-pi-01.home:8088` internally.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability |
| **PVT** | Production Validation Test — final phase validating production-line readiness |
| **Kanban** | Visual workflow board with columns representing task states |
| **LLM** | Large Language Model — AI model used for architectural reasoning and code generation |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **apkovl** | Alpine Package Overlay — tarball preserving packages/config across PXE boots |
| **mSATA** | Mini-SATA form factor SSD connected via USB bridge |
| **IaC** | Infrastructure as Code — managing servers through declarative config files |
| **Ansible** | Automation tool that pushes config and code to remote hosts via SSH |
| **DNS-01** | ACME challenge type proving domain ownership via DNS TXT record |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **Caddy** | Web server with automatic HTTPS and reverse-proxy capabilities |
| **Pi-hole** | Network-level ad blocker doubling as DNS server for split-horizon resolution |
| **Split-DNS** | Returning different DNS answers based on query source (internal vs. external) |
| **INA3221** | I²C power monitor chip measuring voltage/current on hardware rails |
| **srcdoc** | HTML iframe attribute embedding content directly without a separate URL |
| **I²C** | Inter-Integrated Circuit — two

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:56 PM EST.*
