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

| Feature | Endpoint | Purpose |
|---|---|---|
| Multi-Project Mgr | `GET /api/projects` | List active & archived projects |
| Archive | `POST /api/project/archive` | Snapshot tasks, artifacts, Git |
| Restore | `POST /api/project/restore` | Restore from archive snapshot |
| Delete Archive | `POST /api/project/archive/delete` | Permanently remove snapshot |
| Sandbox Deploy | `POST /api/project/deploy-sandbox` | Sync & restart on `:8095` |

**Real-Time Live Preview** (`🖥️ Live Preview`) provides a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches.

### Persistent Storage Layout

All stateful data resides on the USB mSATA SSD:

- `/mnt/telemetry-data/kanban/.board_state.json` — Kanban board state
- `/mnt/telemetry-data/kanban/config.json` — Runner configuration
- `/mnt/telemetry-data/kanban/archive/` — Timestamped archive snapshots
- `/mnt/telemetry-data/kanban/projects/<PROJECT_ID>` — Per-project Git repos

### Sandbox Storage

On `sandbox.home`, deployed artifacts land at `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. The detached preview HTTP server binds to port `8095` and serves rendered prototypes for remote QA.

## Deployment & Wiring

### Ports & Services

| Service | Port | Host |
|---|---|---|
| Kanban board & API | `8088` | `infra-pi-01` |
| Sandbox preview | `8095` | `sandbox.home` |
| DNS / TLS ingress | `443` | `pihole.home` |

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Because the host is diskless (Alpine PXE boot), the service definition and all runtime dependencies are baked into the overlay archive `infra-pi-01.apkovl.tar.gz`, which is served by `pihole.home` at boot time. This ensures the service survives every reboot without manual intervention.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook syncs the latest runner code to `/opt/ee-kanban-runner` and restarts the `ee-kanban` OpenRC service.

### Sandbox Deployment Flow

1. From the Kanban UI, trigger `POST /api/project/deploy-sandbox`.
2. The runner tars the project directory (excluding `.git`) and ships it over SSH to `sandbox.home`.
3. Artifacts extract to `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. The detached preview HTTP server restarts on `:8095`, serving the live prototype.

### Archive & Restore Workflow

Archives capture a full snapshot of tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring replays that snapshot back into the active workspace, enabling safe experimentation with rollback capability.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **LLM** | Large Language Model — AI model used for code generation and design reasoning |
| **API** | Application Programming Interface — HTTP endpoints for programmatic control |
| **Git** | Distributed version control system for tracking code changes |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and command execution |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS connections |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Init system used by Alpine Linux to manage services at boot |
| **SSD** | Solid-State Drive — persistent flash storage |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **Ansible** | Automation tool that executes playbooks to configure remote hosts |
| **Caddy** | Web server that handles TLS termination and reverse proxying |
| **QA** | Quality Assurance — automated testing and validation of code behavior |
| **srcdoc** | HTML attribute for embedding inline HTML content in an iframe |
| **Overlay archive** | Alpine's `.apkovl.tar.gz` — persists packages and config across PXE reboots |

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:08 AM EST.*
