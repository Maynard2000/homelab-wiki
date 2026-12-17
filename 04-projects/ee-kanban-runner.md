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
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides full lifecycle control. Archiving snapshots tasks, artifacts, and the per-project Git repo into `archive/<ID>_<TS>/`. Restoration reverses this, pulling everything back into the active workspace. Deletion is permanent.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` via `POST /api/project/deploy-sandbox`, then restarts the detached preview HTTP server on `:8095`. This isolates runtime execution from the control plane, preventing unstable prototypes from affecting board state or Git operations.

### Persistent Storage Layout

All stateful data resides on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

The `infra-pi-01.apkovl.tar.gz` overlay file, stored on `pihole.home`, ensures the OpenRC service definition and runner binaries survive diskless Alpine PXE reboots.

## Deployment & Wiring

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP/HTTPS |
| Sandbox preview | `8095` | HTTP |
| Caddy ingress | `443` | HTTPS (TLS) |

### Service Management

The runner operates as an **OpenRC** service named `ee-kanban` on Alpine Linux. It is not managed by systemd; instead, the `apkovl` overlay ensures the service unit and its dependencies are restored on every PXE boot cycle.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the `apkovl` overlay reflects any changes to the service definition or dependencies.

### Sandbox Sync Mechanism

Project artifacts are transferred to `sandbox.home` using SSH with `tar --exclude=.git`, stripping Git history from the deployment payload. Files land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>`, and the preview HTTP server is restarted in detached mode on port `8095`. This keeps the sandbox lightweight and focused on runtime serving rather than version control.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design intent |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **LLM** | Large Language Model — AI model used for architectural reasoning |
| **API** | Application Programming Interface — REST endpoints for programmatic control |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and commands |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **Git** | Distributed version control system for tracking code changes |
| **REST** | Representational State Transfer — architectural style for web APIs |
| **HTTP/HTTPS** | HyperText Transfer Protocol (Secure) — web communication protocols |
| **apkovl** | Alpine Package Keeper Overlay — persistent config archive for diskless Alpine |
| **SSD** | Solid-State Drive — fast non-volatile storage medium |
| **QA** | Quality Assurance — automated testing and validation layer |
| **Caddy** | Web server providing automatic HTTPS and reverse proxy functionality |
| **302** | HTTP redirect status code — temporarily routes requests to a new URL |

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:24 AM EST.*
