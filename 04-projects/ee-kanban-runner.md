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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, secured by a Cloudflare DNS-01 wildcard TLS certificate managed in Caddy.

## Configuration & Components

### Key Features & API Endpoints

The runner exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | Lists active projects & archives |
| `/api/project/archive` | `POST` | Snapshots tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restores from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently removes archive |
| `/api/project/deploy-sandbox` | `POST` | Syncs files to sandbox, restarts |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle control. Archiving snapshots tasks, artifacts, and the per-project Git repo into `archive/<ID>_<TS>/`. Restoring reverses this, pulling the snapshot back into the active workspace. Deletion is permanent—no trash or undo.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with:

- Live local browser `srcdoc` rendering for instant visual feedback.
- A `</> Code` toggle to switch between rendered output and raw source.
- Auto-refresh triggered on `AI-Dev` file writes and patches, so the preview updates as the AI agent iterates.

### Sandbox Deployment

The **🚀 Sandbox** button calls `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` over SSH and restarts the detached preview HTTP server on `:8095`. This gives stakeholders a live, shareable URL to review prototypes without touching the control plane.

### Hardware Telemetry Integration

The `lab-runner/metrics_ring.py` module collects real-time hardware metrics from the execution plane. It reads GPU load from `/sys/devices/gpu.0/load` or falls back to Intel DRM frequency scaling (`gt_cur_freq_mhz` / `gt_max_freq_mhz`). Power draw is sampled via INA3221 I2C sensors (`/sys/bus/i2c/drivers/ina3221/`), and thermal data comes from `/sys/class/thermal/thermal_zone*/temp`. This telemetry feeds back into the Kanban board for hardware-aware task scheduling.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and all runtime state are baked into the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. On every boot, Alpine extracts the overlay, restoring the service, its configuration, and the persistent data mount at `/mnt/telemetry-data/kanban`.

### Port Map

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP/HTTPS |
| Sandbox preview | `8095` | HTTP |

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the overlay archive reflects any configuration changes.

### SSH Artifact Transfer

Sandbox deployments use SSH-based `tar` piping. The control plane packages project files (excluding `.git` history) and transfers them to `sandbox.home:/mnt/ssd/ee-sandbox/<PROJECT_ID>`, then issues a remote restart of the preview HTTP server. This keeps Git history local to the control plane while giving the sandbox a clean, minimal artifact set.

### Persistence Strategy

All mutable state lives on the USB mSATA SSD at `/mnt/telemetry-data/kanban`:

- `.board_state.json` — Current Kanban board layout and task states.
- `config.json` — LLM endpoint, API keys, project defaults.
- `archive/` — Timestamped project snapshots.
- `projects/<PROJECT_ID>/` — Per-project Git repositories.

This design means the Pi can be wiped and PXE-rebooted at any time without data loss, as long as the SSD remains intact and the overlay archive on `pihole.home` is current.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets specs under real conditions. |
| **PVT** | *Production Validation Test* — Final phase validating the design at manufacturing scale. |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) used for task decomposition and code generation. |
| **PXE** | *Preboot Execution Environment* — Network boot protocol; the Pi loads its OS over the network. |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd). |
| **APKOVl** | *Alpine Package Keep Out Overlay* — A tarball that persists packages, configs, and state across PXE reboots. |
| **IaC** | *Infrastructure as Code* — Managing homelab configs via declarative files (Ansible, Terraform). |
| **DNS** | *Domain Name System* — Resolves hostnames like `kanban.home` to IP addresses. |
| **TLS** | *Transport Layer Security* — Encrypts HTTP traffic; here via Cloudflare DNS

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:35 AM EST.*
