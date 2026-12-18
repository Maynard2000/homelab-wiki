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

---

## Configuration & Components

### Key Features & API Endpoints

The runner exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to `sandbox.home` |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle control. Archiving snapshots tasks, artifacts, and the per-project Git repo into `archive/<ID>_<TS>/`. Restoration reverses this, pulling everything back into the active workspace. Deletion is permanent — no trash, no undo.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle for source inspection, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic decomposition phase without leaving the Kanban board.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This is the bridge between the control plane's development state and the staging plane's live serving.

### Metrics & Hardware Telemetry

The `lab-runner/metrics_ring.py` module collects GPU utilization, power draw, and thermal data from the execution hardware. It reads from multiple kernel interfaces depending on platform:

- **GPU load**: `/sys/devices/gpu.0/load` (Intel) or `/sys/class/drm/card*/gt_cur_freq_mhz` ratio (AMD/Intel discrete).
- **Power**: INA3221 I2C sensors via `/sys/bus/i2c/drivers/ina3221/*/hwmon/hwmon*/power*_input`.
- **Thermal**: `/sys/class/thermal/thermal_zone*/temp`.

This telemetry feeds back into the runner's awareness of resource constraints during task execution.

---

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` is diskless (PXE-booted), the service definition and all runtime state are persisted via the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. On every boot, Alpine restores this overlay, bringing the Kanban runner back online with full state intact.

### Persistent Storage Layout

| Path | Contents |
|---|---|
| `/opt/ee-kanban-runner` | Application code & service binary |
| `/mnt/telemetry-data/kanban` | Board state, config, archives, Git repos |
| `/mnt/ssd/ee-sandbox/<ID>` | Staged project artifacts on sandbox |

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles code sync, service restart, and any configuration changes. The `homelab-iac` repo also manages hardware inventory (e.g., `hardware/agx-orin.yaml` for the AGX Orin node with its Realtek RTL8822CE Wi-Fi adapter and associated network interfaces).

### Port Summary

| Service | Port | Host |
|---|---|---|
| Kanban API & UI | `8088` | `infra-pi-01` |
| Sandbox preview | `8095` | `sandbox.home` |
| DNS & TLS ingress | `80/443` | `pihole.home` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility. |
| **DVT** | Design Validation Test — mid-phase confirming the design meets spec under real conditions. |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness. |
| **Kanban** | Visual workflow board with columns representing task states (e.g., Backlog, In Progress, Done). |
| **TDD** | Test-Driven Development — writing tests before code to enforce correctness. |
| **LLM** | Large Language Model — AI model used for code generation and architectural reasoning. |
| **API** | Application Programming Interface — REST endpoints for programmatic control. |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines. |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management. |
| **DNS** | Domain Name System — resolves hostnames to IP addresses; here used for split-horizon routing. |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS); wildcard cert via Cloudflare DNS-01. |
| **IaC** | Infrastructure as Code — managing homelab config declaratively via Ansible playbooks. |
| **GPU** | Graphics Processing Unit — parallel compute hardware; telemetry tracked for load awareness. |
| **INA3221** | I2C power monitor chip providing per-rail voltage/current/power readings. |
| **SSH** | Secure Shell — encrypted remote access protocol used for artifact

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:41 AM EST.*
