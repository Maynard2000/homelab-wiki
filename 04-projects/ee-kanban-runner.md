# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE Kanban + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **EVT**, **DVT**, and **PVT** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the [LLM](/glossary#llm) reasons about system structure.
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
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** UI provides timestamped archive snapshots. Archiving captures tasks, artifacts, and the per-project Git repo into `archive/<ID>_<TS>/`. Restoration reverses this, pulling the snapshot back into the active workspace. Archives can be permanently deleted via the API.

### Real-Time Live Preview

The **🖥️ Live Preview** feature is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This enables remote staging and stakeholder review without touching the control plane.

### Hardware Telemetry Integration

The `lab-runner/metrics_ring.py` module collects GPU load, power draw (via INA3221 I²C sensors), and thermal zone temperatures from the execution hardware. This data feeds into the runner's awareness of resource constraints during task scheduling.

## Deployment & Wiring

### Ports & Services

| Service | Port | Host | Protocol |
|---|---|---|---|
| Kanban board & API | `8088` | `infra-pi-01.home` | HTTP |
| Sandbox preview | `8095` | `sandbox.home` | HTTP |
| DNS & TLS ingress | `53`, `443` | `pihole.home` | DNS/TLS |

### Persistence & Boot

The `infra-pi-01` node is a diskless Alpine PXE client. Its entire userspace state is captured in `infra-pi-01.apkovl.tar.gz`, served by `pihole.home` via TFTP/HTTP during PXE boot. The `ee-kanban` OpenRC service starts from `/opt/ee-kanban-runner` after boot, reading all persistent data from the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`.

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the persistent data directory remains intact.

### Sandbox SSH Sync

Project deployment to the sandbox uses SSH with `tar --exclude=.git` to transfer artifacts into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. The detached HTTP server on `:8095` is restarted automatically after sync, making the prototype available immediately.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **API** | Application Programming Interface — REST endpoints for programmatic control |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — boots a machine over the network |
| **TFTP** | Trivial File Transfer Protocol — lightweight file transfer used in PXE |
| **OpenRC** | Dependency-based init system used by Alpine Linux |
| **IaC** | Infrastructure as Code — managing servers via declarative configs |
| **SSD** | Solid State Drive — persistent storage medium |
| **GPU** | Graphics Processing Unit — parallel compute hardware |
| **I²C** | Inter-Integrated Circuit — low-speed sensor bus protocol |
| **INA3221** | Texas Instruments power monitor chip on I²C bus |
| **Caddy** | Web server providing automatic HTTPS with Cloudflare DNS-01 |
| **Ansible** | Automation tool for provisioning and deploying services |
| **Git** | Distributed version control system for source code history |
| **REST** | Representational State Transfer — architectural style for web APIs |
| **SSH** | Secure Shell — encrypted remote command and file transfer protocol |

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:05 AM EST.*
