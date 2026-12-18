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

The runner exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides full lifecycle control. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls them back into the active workspace. Deletion is permanent.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during atomic development tasks.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` via SSH and restarts the detached preview HTTP server on `:8095`, enabling remote prototype validation without touching the control plane.

### Persistent Storage Layout

All stateful data lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

The `infra-pi-01.apkovl.tar.gz` overlay file, stored on `pihole.home`, ensures the OpenRC service definition and runner binaries survive diskless Alpine PXE reboots.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP/HTTPS |
| Sandbox preview | `8095` | HTTP |
| Caddy (ingress) | `443` | TLS (wildcard) |

The control plane listens on `:8088` and is exposed externally via `pihole.home`'s Caddy reverse proxy with a Cloudflare DNS-01 wildcard certificate. The sandbox runtime on `:8095` serves live prototypes independently.

### Service Management

The `ee-kanban` service runs under **OpenRC** (not systemd), consistent with the Alpine Linux base on `infra-pi-01`. The service definition is embedded in the `apkovl` overlay and starts automatically on boot.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the persistent data directory at `/mnt/telemetry-data/kanban` remains intact.

### Sandbox SSH Sync

Sandbox deployment uses SSH with `tar --exclude=.git` to transfer project artifacts to `sandbox.home` at `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. The detached HTTP server on `:8095` is restarted after each sync, making the latest prototype immediately available for review.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design intent |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **LLM** | Large Language Model — AI model powering the Architect and Dev stages |
| **API** | Application Programming Interface — REST endpoints for project control |
| **REST** | Representational State Transfer — HTTP-based API design pattern |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux |
| **SSH** | Secure Shell — encrypted remote command/file transfer protocol |
| **IaC** | Infrastructure as Code — managing servers via declarative configs |
| **QA** | Quality Assurance — automated testing/validation layer |
| **SSD** | Solid State Drive — persistent storage medium |
| **HTTP** | HyperText Transfer Protocol — foundation of web data transfer |
| **Git** | Distributed version control system for source code history |
| **srcdoc** | HTML attribute for inline iframe content rendering |
| **Caddy** | Web server providing automatic HTTPS and reverse proxying |
| **APKOVl** | Alpine Package Keeper Overlay — persistent config archive for diskless Alpine |

---
*Curated by Raphael from Git + RAG on 2026-12-17 08:53 PM EST.*
