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
| List Projects | `GET /api/projects` | Active projects + archives |
| Archive | `POST /api/project/archive` | Snapshot tasks & Git repo |
| Restore | `POST /api/project/restore` | Restore from archive |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle management. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls them back into the active workspace. Deletion is permanent.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts arrive via SSH using `tar --exclude=.git` to keep the staging area clean.

### Persistence & Diskless Boot

Because `infra-pi-01` boots diskless via Alpine PXE, all stateful data is stored on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`. The `apkovl` overlay archive (`infra-pi-01.apkovl.tar.gz`) is hosted on `pihole.home` and reapplied on every boot, ensuring the `ee-kanban` OpenRC service and its configuration survive reboots without local storage.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy (ingress) | `443` | HTTPS |

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. To manage it:

```bash
rc-service ee-kanban start
rc-service ee-kanban stop
rc-service ee-kanban restart
```

The service binary lives at `/opt/ee-kanban-runner` and reads its configuration from `config.json` in the persistent data directory.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the service.

### Sandbox SSH Wiring

The control plane pushes artifacts to the staging plane over SSH. The deploy command uses `tar --exclude=.git` to package project files and transfers them to `/mnt/ssd/ee-sandbox/<PROJECT_ID>` on `sandbox.home`, then restarts the preview HTTP server on port `8095`.

### DNS & TLS Flow

1. User visits `http://kanban.home`
2. `pihole.home` issues a `302` redirect to `https://maynard-homelab.dev`
3. Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate
4. Requests route to `infra-pi-01.home:8088`

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design intent |
| **DVT** | Design Validation Test — mid-phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual workflow board tracking tasks through stages (e.g., to-do, in-progress, done) |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **API** | Application Programming Interface — HTTP endpoints for programmatic access |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS connections |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **Ansible** | Automation tool that executes playbooks to configure and deploy services |
| **Caddy** | Web server that provides automatic HTTPS with built-in certificate management |
| **apkovl** | Alpine Package Overlay — archive preserving packages and config across PXE boots |
| **mSATA** | Mini-SATA SSD form factor used for compact persistent storage |
| **srcdoc** | HTML attribute for embedding rendered content directly in an iframe |
| **QA** | Quality Assurance — automated testing layer validating code behavior |
| **TDD** | Test-Driven Development — writing tests before (or alongside) implementation |

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:20 AM EST.*
