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

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes or patches. This gives immediate visual feedback during the Atomic Dev Decomposition stage.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` via `POST /api/project/deploy-sandbox` and restarts the detached preview HTTP server on `:8095`. This enables remote staging without touching the control plane.

### Persistent Storage Layout

All stateful data lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

- `.board_state.json` — Current Kanban board state
- `config.json` — Runner configuration (LLM endpoint, project settings)
- `archive/` — Timestamped project snapshots
- `projects/<PROJECT_ID>/` — Per-project Git repositories

The `apkovl` overlay (`infra-pi-01.apkovl.tar.gz`) ensures the OpenRC service definition and runner binaries survive diskless PXE reboots.

## Deployment & Wiring

### Service Management

The runner operates as an **OpenRC** service named `ee-kanban` on Alpine Linux. It starts from `/opt/ee-kanban-runner` and binds to port `8088`. Because `infra-pi-01` boots diskless via PXE, the service definition is baked into the `apkovl` overlay stored on `pihole.home` and fetched at boot.

### Ports & Network Map

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the `apkovl` overlay reflects the latest state.

### Sandbox SSH Sync

The sandbox deployment path uses SSH to transfer tarballs:

```bash
tar --exclude=.git -czf - <project_files> | ssh sandbox.home \
  "mkdir -p /mnt/ssd/ee-sandbox/<PROJECT_ID> && tar -xzf - -C /mnt/ssd/ee-sandbox/<PROJECT_ID>"
```

After extraction, the preview HTTP server on `sandbox.home:8095` is restarted to serve the latest artifacts.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **LLM** | Large Language Model — AI model used for code generation and design reasoning |
| **API** | Application Programming Interface — REST endpoints for programmatic control |
| **REST** | Representational State Transfer — architectural style for web-based APIs |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — boots a machine over the network without a local disk |
| **OpenRC** | Dependency-based init system used by Alpine Linux for service management |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative config files |
| **HTTP** | HyperText Transfer Protocol — foundation of data communication on the web |
| **SSD** | Solid State Drive — persistent flash-based storage |
| **QA** | Quality Assurance — automated testing and validation of code behavior |
| **Git** | Distributed version control system for tracking code changes |
| **Caddy** | Web server providing automatic HTTPS with built-in TLS certificate management |
| **DNS-01** | DNS challenge method for obtaining TLS certificates via domain ownership proof |
| **Kanban** | Visual workflow management board tracking tasks through stages |
| **TDD** | Test-Driven Development — writing tests before (or alongside) implementation code |

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:53 PM EST.*
