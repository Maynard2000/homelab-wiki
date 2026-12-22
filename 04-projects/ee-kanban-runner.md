# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE [Kanban](/glossary#kanban) + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **[EVT](/glossary#evt)**, **[DVT](/glossary#dvt)**, and **[PVT](/glossary#pvt)** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the [LLM](/06-learning/how-rag-works) reasons about system structure.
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

| Feature | Endpoint | Purpose |
|---|---|---|
| Multi-Project Manager | `GET /api/projects` | Lists active projects & archives |
| Archive Snapshot | `POST /api/project/archive` | Snapshots tasks, artifacts, Git |
| Restore Project | `POST /api/project/restore` | Restores from archive snapshot |
| Delete Archive | `POST /api/project/archive/delete` | Permanently removes snapshot |
| Sandbox Deploy | `POST /api/project/deploy-sandbox` | Syncs files to `sandbox.home` |

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches. This gives immediate visual feedback as the AI runner generates and modifies code during the Atomic Dev phase.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to keep the staging directory clean of version control metadata.

### Metrics & Hardware Telemetry

The `metrics_ring.py` module collects GPU utilization, power draw, and thermal data from the execution hardware. It reads from multiple kernel interfaces depending on platform:

- **GPU load**: `/sys/devices/gpu.0/load` or Intel DRM `gt_cur_freq_mhz` / `gt_max_freq_mhz` ratio.
- **Power**: INA3221 I²C power monitors via `/sys/bus/i2c/drivers/ina3221/*/hwmon/hwmon*/power*_input`.
- **Thermal**: `/sys/class/thermal/thermal_zone*/temp`.

This telemetry feeds back into the Kanban board's task monitoring, giving visibility into resource consumption during AI-driven builds.

## Deployment & Wiring

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Because the host boots diskless via Alpine PXE, the service definition and all persistent state are captured in the `apkovl` overlay archive (`infra-pi-01.apkovl.tar.gz`) hosted on `pihole.home` and fetched at boot time.

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the persistent data directory at `/mnt/telemetry-data/kanban` remains intact.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

### Network Topology

All traffic flows through `pihole.home` for DNS resolution and TLS termination. The `kanban.home` hostname resolves via Pi-hole's split-DNS and redirects to the Cloudflare-proxied wildcard domain `maynard-homelab.dev`. Internal SSH transfers between `infra-pi-01` and `sandbox.home` stay on the local network, avoiding external exposure.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — second phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual workflow board with columns representing task states (e.g., To Do, In Progress, Done) |
| **LLM** | Large Language Model — AI model used for code generation and architectural reasoning |
| **Atomic Dev** | Decomposition of tasks into small, isolated, individually testable units |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **apkovl** | Alpine Package Keeper Overlay — archive capturing persistent state for diskless Alpine |
| **mSATA** | Mini-SATA form factor SSD, used here as persistent USB-attached storage |
| **IaC** | Infrastructure as Code — managing servers via declarative configs (Ansible playbooks) |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS connections |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **Split-DNS** | DNS configuration returning different answers for internal vs. external queries |
| **INA3221** | I²C power monitor chip for measuring voltage, current, and power on hardware rails |
| **DRM** | Direct Rendering Manager — Linux kernel subsystem for GPU/display management |
| **srcdoc** | HTML iframe attribute allowing inline HTML content without a separate file |
| **Caddy** | Web server providing automatic HTTPS with built-in ACME/TLS certificate management |
| **Cloudflare DNS-01** | DNS-based challenge method for obtaining TLS certificates via a DNS provider |

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:04 AM EST.*
