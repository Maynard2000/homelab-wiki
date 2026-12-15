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
| List Projects | `GET /api/projects` | Active projects + archives |
| Archive | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore | `POST /api/project/restore` | Restore from archive |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle management. Archiving snapshots tasks, artifacts, and the Git repo into a timestamped directory (`archive/<ID>_<TS>/`). Restoring pulls those artifacts back into the active workspace. Deletion is permanent.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to keep the sandbox lean.

### Persistent Storage Layout

All stateful data lives on the USB mSATA SSD at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runtime configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

## Deployment & Wiring

### Service Management

The runner operates as an **OpenRC** service named `ee-kanban` on the diskless Alpine Linux host `infra-pi-01`. Because the host PXE-boots, the service definition and all runtime dependencies are baked into the overlay archive `infra-pi-01.apkovl.tar.gz`, which is served by `pihole.home` at boot time. This ensures the Kanban runner survives every reboot without manual intervention.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban API & UI | `8088` | HTTP |
| Sandbox Preview | `8095` | HTTP |
| Caddy TLS Proxy | `443` | HTTPS |

External access flows through `pihole.home` DNS, which resolves `kanban.home` and issues a `302` redirect to the Cloudflare-proxied wildcard domain `maynard-homelab.dev`. TLS termination is handled by **Caddy** using DNS-01 challenge via Cloudflare.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarting the OpenRC service.

### Hardware Telemetry Integration

The `lab-runner/metrics_ring.py` script collects GPU load, power draw (via INA3221 I²C sensors), and thermal zone temperatures from the hardware under test. It reads from standard Linux sysfs paths (`/sys/devices/gpu.0/load`, `/sys/class/thermal/thermal_zone*/temp`) and emits structured metrics for the runner's QA layer. This is critical for hardware TDD — unit tests can assert not just code correctness but also thermal and power behavior under load.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets specs |
| **PVT** | *Production Validation Test* — Final phase validating manufacturing readiness |
| **TDD** | *Test-Driven Development* — Writing tests before (or alongside) implementation code |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) used for code generation |
| **API** | *Application Programming Interface* — HTTP endpoints for programmatic control |
| **DNS** | *Domain Name System* — Resolves human-readable hostnames to IP addresses |
| **TLS** | *Transport Layer Security* — Encrypts HTTP traffic (HTTPS) |
| **PXE** | *Preboot Execution Environment* — Network boot protocol for diskless machines |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **SSD** | *Solid-State Drive* — Persistent flash storage (here, USB mSATA form factor) |
| **IaC** | *Infrastructure as Code* — Managing servers via declarative config (Ansible) |
| **SSH** | *Secure Shell* — Encrypted remote command/file transfer protocol |
| **QA** | *Quality Assurance* — Automated testing/validation layer in the pipeline |
| **GPU** | *Graphics Processing Unit* — Parallel compute hardware monitored via sysfs |
| **INA3221** | I²C power monitor chip used to measure voltage/current on hardware rails |
| **sysfs** | Linux virtual filesystem exposing kernel and device information |
| **Caddy** | Web server handling TLS termination

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:44 AM EST.*
