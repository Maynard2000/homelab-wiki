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

The runner exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync to sandbox, restart `:8095` |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides timestamped archive snapshots into `archive/<ID>_<TS>/`, with full restore capability back into the active workspace. Archives capture tasks, artifacts, and the per-project Git repo in one bundle.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback as the AI generates and modifies prototype code.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` via the deploy endpoint and restarts the detached preview HTTP server on `:8095`, making prototypes accessible at the staging plane's address.

### Persistence & Storage Layout

All stateful data resides on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

- `.board_state.json` — Kanban board column/task state
- `config.json` — LLM endpoint, project settings
- `archive/` — Timestamped project snapshots
- `projects/<PROJECT_ID>` — Per-project Git repositories

The `infra-pi-01.apkovl.tar.gz` overlay file (hosted on `pihole.home`) ensures the OpenRC service definition and runner binary survive Alpine PXE re-imaging.

## Deployment & Wiring

### Ports & Services

| Service | Port | Host |
|---|---|---|
| EE Kanban (control) | `8088` | `infra-pi-01.home` |
| Sandbox preview | `8095` | `sandbox.home` |
| DNS / TLS ingress | `80/443` | `pihole.home` |

### Service Management

The runner is managed as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Because the host boots diskless via PXE, the service definition is baked into the Alpine overlay archive (`infra-pi-01.apkovl.tar.gz`) rather than a traditional systemd unit. This means standard `rc-service ee-kanban start/stop/restart` applies.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service. Sandbox deployments are triggered programmatically through the `/api/project/deploy-sandbox` endpoint, which SSHes artifacts to `sandbox.home` and restarts the preview server.

### Hardware Telemetry Integration

The `metrics_ring.py` module in the lab-runner collects GPU utilization, power draw (via INA3221 I²C sensors), and thermal zone temperatures from `/sys` filesystem nodes. This data feeds into the homelab monitoring stack, providing hardware health context during active development sprints on edge devices like the AGX Orin.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design intent |
| **DVT** | Design Validation Test — mid-phase confirming manufacturability and reliability |
| **PVT** | Production Validation Test — final phase validating production-line readiness |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **APKOVl** | Alpine Package Keep Out Overlay — persistent config archive for diskless Alpine |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **IaC** | Infrastructure as Code — managing servers via declarative scripts (Ansible) |
| **SSH** | Secure Shell — encrypted remote command/file-transfer protocol |
| **GPU** | Graphics Processing Unit — parallel compute chip used for AI inference |
| **I²C** | Inter-Integrated Circuit — low-speed sensor bus protocol |
| **AGX Orin** | NVIDIA Jetson edge AI computer with integrated GPU and power sensors |
| **REST API** | Representational State Transfer Application Programming Interface — HTTP-based service interface |
| **srcdoc** | HTML iframe attribute for inline document rendering without external URLs |

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:05 PM EST.*
