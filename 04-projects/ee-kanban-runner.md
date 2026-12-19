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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS in Caddy.

## Configuration & Components

### Key Features & API Endpoints

The platform exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox & restart |

### Multi-Project & Archive Manager (`📁 Projects & Archives`)

The archive system creates timestamped snapshots of tasks, artifacts, and Git repos into `archive/<ID>_<TS>/`. Restoring an archive repopulates the active workspace, enabling safe experimentation across hardware revision cycles. Archives can be permanently deleted when no longer needed.

### Real-Time Live Preview (`🖥️ Live Preview`)

A docked split-pane drawer provides live local browser `srcdoc` rendering with a `</> Code` toggle. The preview auto-refreshes on `AI-Dev` file writes and patches, giving immediate visual feedback during the atomic decomposition phase.

### Sandbox Deployment (`🚀 Sandbox`)

The `POST /api/project/deploy-sandbox` endpoint syncs project files to `sandbox.home` via SSH and restarts the detached preview HTTP server on `:8095`. This enables remote staging of prototypes without manual intervention.

### Metrics & Hardware Telemetry

The `metrics_ring.py` runner collects GPU utilization, power draw (via INA3221 I²C sensors), and thermal zone temperatures from `/sys/class/thermal/thermal_zone*/temp`. These metrics support hardware validation during DVT/PVT phases by correlating AI-generated code changes with real-time board telemetry.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy (ingress) | `443` | HTTPS |

### Service Management

The EE Kanban runner operates as an **OpenRC** service named `ee-kanban` on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and all persistent state are captured in the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. This ensures the service survives reboots and re-provisions automatically.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and validating the API is responsive.

### Storage Layout

| Path | Purpose |
|---|---|
| `/mnt/telemetry-data/kanban` | Persistent SSD (board, repos) |
| `/mnt/ssd/ee-sandbox/` | Sandbox staging (remote) |
| `/opt/ee-kanban-runner` | Runner code (OpenRC) |

### Network Flow

1. User hits `http://kanban.home` → Pi-hole split-DNS issues `302` redirect.
2. Browser lands on `https://maynard-homelab.dev` (Caddy TLS termination).
3. Caddy proxies to `infra-pi-01.home:8088` for Kanban API/UI.
4. Sandbox deploys push artifacts to `sandbox.home:8095` via SSH.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability and reliability |
| **PVT** | Production Validation Test — final phase validating production-line processes |
| **Kanban** | Visual workflow board tracking tasks through stages (to-do, in-progress, done) |
| **TDD** | Test-Driven Development — writing tests before code to enforce correctness |
| **LLM** | Large Language Model — AI model used for architectural reasoning and code generation |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **apkovl** | Alpine Package Overlay — tarball preserving packages/config across PXE reboots |
| **IaC** | Infrastructure as Code — managing servers via declarative playbooks (Ansible) |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **SSH** | Secure Shell — encrypted remote command/file-transfer protocol |
| **API** | Application Programming Interface — REST endpoints for programmatic control |
| **GPU** | Graphics Processing Unit — parallel compute hardware monitored via metrics |
| **I²C** | Inter-Integrated Circuit — low-speed bus for sensor communication (e.g., INA3221) |
| **INA3221** | Texas Instruments power monitor IC reporting voltage/current via I²C |
| **Caddy** | Web server providing automatic HTTPS with built-in reverse proxy |
| **REST** | Representational State Transfer — architectural style for HTTP-based APIs |
| **QA** | Quality Assurance — automated testing

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:03 PM EST.*
