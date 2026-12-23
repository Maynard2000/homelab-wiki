# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE [Kanban](/glossary#kanban) + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **[EVT](/glossary#evt)**, **[DVT](/glossary#dvt)**, and **[PVT](/glossary#pvt)** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the [LLM](/06-learning/how-rag-works) reasons about system structure.
2. **Gate** — A validation checkpoint that must pass before implementation begins.
3. **Atomic Dev Decomposition** — Breaks approved work into isolated, individually testable units.

Each decomposed task undergoes per-function unit tests and a behavioral sandbox QA layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is **LLM-agnostic**, accepting any OpenAI-compatible endpoint for portability across cloud and local inference backends.

### Homelab Architecture (Split Control vs. Execution)

The platform separates responsibilities across two planes with DNS-level ingress:

| Plane | Host | Role |
|---|---|---|
| Control & Repo | `infra-pi-01` (`:8088`) | Kanban board, API, Git repos |
| Staging & Runtime | `sandbox.home` (`:8095`) | Live prototype serving |
| Ingress & DNS | `pihole.home` | Split-DNS redirect, TLS |

**Control Plane & Repo Host** (`infra-pi-01.home:8088`) runs as an OpenRC service (`ee-kanban`) from `/opt/ee-kanban-runner`. It persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Board state (`.board_state.json`), config (`config.json`), archives (`archive/`), and per-project Git repos (`projects/<PROJECT_ID>`) live on the persistent USB mSATA SSD at `/mnt/telemetry-data/kanban`.

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS in Caddy.

## Configuration & Components

### Key Features & API Endpoints

The runner exposes a REST [API](/glossary#api) for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

### Real-Time Live Preview

A docked split-pane drawer provides live local browser `srcdoc` rendering with a `</> Code` toggle and auto-refresh on `AI-Dev` file writes/patches. This gives immediate visual feedback during atomic development without leaving the Kanban interface.

### Sandbox Deployment

The `POST /api/project/deploy-sandbox` endpoint syncs project files to `sandbox.home` over SSH and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via `tar --exclude=.git` to keep the sandbox lean and avoid repo bloat.

### Metrics & Hardware Telemetry

The `lab-runner/metrics_ring.py` script collects GPU utilization, power draw (via INA3221 I²C sensors), and thermal zone temperatures from the execution hardware. GPU load is read from `/sys/devices/gpu.0/load` or derived from `gt_cur_freq_mhz` / `gt_max_freq_mhz` ratios on Intel-class devices. Power readings aggregate across all INA3221 channels and report in watts. This telemetry feeds back into the runner's awareness of resource constraints during task execution.

### Hardware Target: AGX Orin

The execution hardware is identified in `homelab-iac/hardware/agx-orin.yaml` — an NVIDIA AGX Orin module with:

- **Wi-Fi**: Realtek RTL8822CE 802.11ac PCIe adapter (`rtl88x2ce` driver)
- **USB interfaces**: Multiple ports (ethernet-over-USB `usb0`, `usb1`)
- **Probed state**: Network interfaces tracked with MAC addresses and link state

This board serves as the sandbox runtime, providing sufficient compute for local LLM inference and prototype serving.

## Deployment & Wiring

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Because `infra-pi-01` is diskless (Alpine PXE boot), persistence is achieved through:

- **`infra-pi-01.apkovl.tar.gz`** — Stored on `pihole.home`, this overlay archive restores the service configuration, installed packages, and service enablement on every boot.
- **`/mnt/telemetry-data/kanban`** — USB mSATA SSD mount point holding all mutable state (board JSON, config, archives, Git repos).

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban API & UI | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles file synchronization, service restarts, and any configuration changes needed to bring the runner up to date.

### Archive & Restore Workflow

The archive system provides point-in-time snapshots:

1. **Archive** — `POST /api/project/archive` captures tasks, artifacts, and the full Git repo into `archive/<ID>_<TS>/` with a timestamp.
2. **Restore** — `POST /api/project/restore` rolls back the active workspace to a chosen snapshot.
3. **Delete** — `POST /api/project/archive/delete` permanently removes unwanted snapshots.

This gives hardware iteration cycles a safety net — each EVT/DVT/PVT phase transition can be archived before proceeding.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — second phase confirming the design meets specs in real conditions |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual workflow management method using boards and cards to track task states |
| **LLM** | Large Language Model — AI model capable of reasoning and code generation |
| **Gate** | A validation checkpoint that must pass before work proceeds to the next stage |
| **Atomic Dev** | Decomposition of work into the smallest individually testable units |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **APKOVl** | Alpine Package Keeper Overlay — tarball persisting packages/config across boots |
| **mSATA** | Mini-SATA — compact SSD form factor used for persistent storage |
| **IaC** | Infrastructure as Code — managing servers via declarative config (Ansible) |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **Caddy** | Web server supporting automatic HTTPS and reverse proxying |
| **INA3221** | I²C power monitor chip measuring

---
*Curated by Raphael from Git + RAG on 2026-12-23 01:32 AM EST.*
