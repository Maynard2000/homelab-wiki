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

### Multi-Project & Archive Manager

The **📁 Projects & Archives** UI provides full lifecycle control. Archiving snapshots tasks, artifacts, and the per-project Git repo into `archive/<ID>_<TS>/`. Restoring pulls that snapshot back into the active workspace. Deletion is permanent—no trash or undo.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle for source inspection, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This isolates runtime execution from the control plane, preventing any sandbox instability from affecting board state or Git repos.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and all runtime state are baked into the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. This ensures the Kanban runner survives every reboot without manual intervention.

### Persistent Storage Layout

All mutable state lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

- `.board_state.json` — Current Kanban board state
- `config.json` — Runner configuration (LLM endpoint, project settings)
- `archive/` — Timestamped project snapshots
- `projects/<PROJECT_ID>` — Per-project Git repositories

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles code sync, service restart, and any configuration changes required for the new release.

### Port & Network Summary

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP/HTTPS |
| Sandbox preview | `8095` | HTTP |
| DNS & TLS ingress | `53`, `443` | DNS/TLS |

All external access routes through `pihole.home` split-DNS and Caddy's reverse proxy with Cloudflare DNS-01 wildcard TLS.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design intent |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux |
| **APKOVl** | Alpine Package Keeper Overlay — persistent config archive for diskless Alpine |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts network traffic (successor to SSL) |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **REST** | Representational State Transfer — API style using HTTP methods |
| **QA** | Quality Assurance — systematic testing to verify correctness |
| **SSD** | Solid-State Drive — fast non-volatile storage medium |
| **Caddy** | Web server with automatic HTTPS and reverse proxy capabilities |
| **Git** | Distributed version control system for tracking code changes |

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:03 AM EST.*
