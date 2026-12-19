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
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart `:8095` |

### Real-Time Live Preview

A docked split-pane drawer provides live local browser `srcdoc` rendering with a `</> Code` toggle and auto-refresh on `AI-Dev` file writes or patches. This gives immediate visual feedback during atomic development tasks without leaving the Kanban interface.

### Sandbox Deployment

The `POST /api/project/deploy-sandbox` endpoint syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to avoid pushing repository history to the staging plane.

### Persistent Storage Layout

All stateful data resides on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

## Deployment & Wiring

### Service Management

The runner operates as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Because the host boots diskless via Alpine PXE, the service definition and all application code are persisted inside the overlay archive `infra-pi-01.apkovl.tar.gz`, which is stored on `pihole.home` and fetched at boot. This ensures the Kanban runner survives re-imaging and reboots without manual intervention.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP/HTTPS |
| Sandbox preview | `8095` | HTTP |
| DNS/TLS ingress | `53`, `443` | DNS, TLS |

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarting the OpenRC service.

### Sandbox Artifact Flow

1. Developer triggers `POST /api/project/deploy-sandbox` from the Kanban UI.
2. Runner packages project files via `tar --exclude=.git`.
3. Artifacts are transferred over SSH to `sandbox.home:/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. The detached HTTP server on `:8095` is restarted, serving the live prototype.

### Monitoring Integration

The `metrics_ring.py` script on edge devices (e.g., AGX Orin) collects GPU load, power draw via INA3221 sensors, and thermal zone temperatures, feeding into the homelab observability stack. This provides hardware-level telemetry that can inform engineering decisions during EVT/DVT testing phases.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design functionality |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual workflow board with columns representing task states (e.g., To Do, In Progress, Done) |
| **LLM** | Large Language Model — AI model used for architectural reasoning and code generation |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **apkovl** | Alpine Package Overlay — compressed archive persisting packages and configs across PXE boots |
| **mSATA** | Mini-SATA SSD form factor used for compact persistent storage |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — cryptographic protocol for HTTPS encryption |
| **Caddy** | Web server with automatic HTTPS and reverse proxy capabilities |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative configuration files |
| **Ansible** | Automation tool for provisioning and deploying software across hosts |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **REST API** | Representational State Transfer Application Programming Interface — HTTP-based API for CRUD operations |
| **srcdoc** | HTML iframe attribute for embedding inline HTML content directly |
| **AGX Orin** | NVIDIA Jetson AGX Orin — embedded AI computing platform used as a homelab edge device |
| **INA3221** | Texas Instruments power monitor IC for measuring voltage, current, and power on rails |
| **GPU** | Graphics Processing Unit — parallel compute hardware used for AI inference and rendering |

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:40 AM EST.*
