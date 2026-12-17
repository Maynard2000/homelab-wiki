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

The board exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle control. Archiving snapshots tasks, artifacts, and the per-project Git repo into `archive/<ID>_<TS>/`. Restoring reverses this, pulling the snapshot back into the active workspace. Deletion is permanent and irreversible.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle for source inspection, and auto-refresh triggered on `AI-Dev` file writes and patches. This gives immediate visual feedback as the AI runner generates or modifies code.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` via SSH and restarts the detached preview HTTP server on `:8095`. This isolates runtime execution from the control plane, preventing any sandbox-side failure from disrupting the Kanban board or Git operations.

### Metrics & Hardware Telemetry

The `lab-runner/metrics_ring.py` script collects GPU utilization, power draw, and thermal data from local hardware. It reads from `/sys/devices/gpu.0/load` or falls back to `/sys/class/drm/card*/gt_cur_freq_mhz` for GPU percentage, polls INA3221 I2C power monitors for wattage, and reads `/sys/class/thermal/thermal_zone*/temp` for temperature — enabling resource-aware task scheduling on constrained hardware.

## Deployment & Wiring

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and all runtime state are baked into the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. This ensures the service survives every reboot without manual intervention.

### Ports & Network Map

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

### Persistent Storage Layout

All mutable state lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Current Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

Sandbox artifacts are stored separately on `sandbox.home` at `/mnt/ssd/ee-sandbox/<PROJECT_ID>`, keeping the two planes fully decoupled.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility and core functionality. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets all specifications under real-world conditions. |
| **PVT** | *Production Validation Test* — Final phase validating that the manufacturing process can produce consistent, quality units. |
| **TDD** | *Test-Driven Development* — A methodology where unit tests are written before (or alongside) implementation code. |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) used for code generation and architectural reasoning. |
| **PXE** | *Preboot Execution Environment* — Network boot protocol allowing machines to load an OS image without a local disk. |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to systemd. |
| **APKOVl** | *Alpine Package Keeper Overlay* — A tarball that Alpine Linux uses to persist changes across diskless/PXE boots. |
| **DNS** | *Domain Name System* — The internet's directory service translating domain names to IP addresses. |
| **TLS** | *Transport Layer Security* — Cryptographic protocol providing encrypted communication (successor to SSL). |
| **IaC** | *Infrastructure as Code* — Managing and provisioning infrastructure through machine-readable definition files. |
| **SSD** | *Solid-State Drive* — Non-volatile storage using flash memory, no moving parts. |
| **GPU** | *Graphics Processing Unit* — Specialized processor for parallel computation, often used for AI inference. |
| **I2C** | *Inter-Integrated Circuit* — A simple two-wire serial bus for connecting low-speed peripherals like power monitors. |
| **SSH** | *Secure Shell

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:20 AM EST.*
