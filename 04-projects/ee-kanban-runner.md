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

| Feature | Endpoint | Action |
|---|---|---|
| List projects | `GET /api/projects` | Active + archive snapshots |
| Archive project | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore project | `POST /api/project/restore` | Restore to workspace |
| Delete archive | `POST /api/project/archive/delete` | Permanent removal |
| Deploy sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle management. Archiving snapshots tasks, artifacts, and the Git repo into a timestamped directory (`archive/<ID>_<TS>/`). Restoring pulls those artifacts back into the active workspace. Archives can be permanently deleted when no longer needed.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This enables remote staging and live prototype review without touching the control plane.

### Metrics & Hardware Telemetry

The lab-runner's `metrics_ring.py` collects GPU utilization, power draw (via INA3221 I²C sensors), and thermal zone temperatures from sysfs. This data feeds into Prometheus-style metrics for homelab observability, ensuring hardware health is tracked alongside software deployment.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP/HTTPS |
| Sandbox preview | `8095` | HTTP |
| Pi-hole DNS | `53` | UDP/TCP |
| Caddy (TLS) | `443` | HTTPS |

### Service Management

The EE Kanban runner operates as an **OpenRC** service named `ee-kanban` on the Alpine Linux diskless boot. The service script lives at `/opt/ee-kanban-runner` and is persisted via the `apkovl` overlay archive. On the sandbox side, the preview HTTP server runs as a detached process managed through the deploy API.

### Deploying Updates

Updates are pushed via Ansible from the homelab-iac repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles file synchronization, service restarts, and configuration validation across both the control and staging planes.

### Persistence & Diskless Boot

Because `infra-pi-01` boots diskless via PXE, all stateful data lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`. The `apkovl` tarball (`infra-pi-01.apkovl.tar.gz`) is stored on `pihole.home` and pulled at boot time, ensuring the OpenRC service and its dependencies survive reboots without local storage.

### SSH Artifact Transfer

Sandbox deployments use SSH with `tar --exclude=.git` to transfer project artifacts to `sandbox.home:/mnt/ssd/ee-sandbox/<PROJECT_ID>`. This keeps Git history on the control plane while giving the sandbox a clean working tree for live preview serving.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — second phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual workflow board with columns representing task states (e.g., To Do, In Progress, Done) |
| **TDD** | Test-Driven Development — writing tests before code to enforce correctness |
| **LLM** | Large Language Model — AI model used for code generation and design reasoning |
| **API** | Application Programming Interface — HTTP endpoints for programmatic control |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **Ansible** | Automation tool for configuration management and deployment playbooks |
| **I²C** | Inter-Integrated Circuit — low-speed serial bus for sensor communication |
| **INA3221** | Texas Instruments power monitor chip accessed via I²C for wattage telemetry |
| **sysfs** | Linux virtual filesystem exposing kernel and hardware device information |
| **mSATA** | Mini-SATA form factor SSD used for persistent storage on compact boards |
| **Caddy** | Web server with automatic HTTPS and reverse proxy capabilities |
| **srcdoc** | HTML iframe attribute for embedding inline HTML content directly |
| **apkovl** | Alpine Linux overlay archive — persists packages and config across diskless boots |

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:14 AM EST.*
