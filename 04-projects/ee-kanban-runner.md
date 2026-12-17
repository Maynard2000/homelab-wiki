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

The platform exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides full lifecycle control — snapshotting tasks, artifacts, and Git repos into timestamped archive directories (`archive/<ID>_<TS>/`), restoring them back into the active workspace, and permanent deletion of stale snapshots.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during atomic development tasks without leaving the Kanban interface.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` via the deploy endpoint and restarts the detached preview HTTP server on `:8095`, enabling remote validation of hardware prototypes and firmware dashboards.

### Persistent Storage Layout

All stateful data resides on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runtime configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

The `infra-pi-01.apkovl.tar.gz` overlay file, stored on `pihole.home`, ensures the OpenRC service definition and runner binaries survive diskless Alpine PXE reboots.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP/HTTPS |
| Sandbox preview | `8095` | HTTP |
| Caddy (TLS ingress) | `443` | HTTPS |

The control plane listens on `:8088` and is fronted by Caddy on `pihole.home` for TLS termination. The sandbox runtime on `:8095` serves raw prototype content without TLS, intended for internal homelab access only.

### Service Management

The `ee-kanban` service runs under **OpenRC** (not systemd) on the Alpine Linux diskless boot environment. The service definition is embedded in the `apkovl` overlay archive, which is fetched from `pihole.home` at boot time. This means no manual systemd unit files are needed — the service auto-starts on every PXE boot cycle.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarting the OpenRC service. The `deploy-ee-kanban.yml` playbook lives in the `homelab-iac` repo alongside all other infrastructure automation.

### Sandbox Deployment Flow

When triggered via the `🚀 Sandbox` button or `POST /api/project/deploy-sandbox`:

1. Project files are archived with `tar --exclude=.git` to strip version control history.
2. The archive is transferred over SSH to `sandbox.home`.
3. Files are extracted into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. The detached preview HTTP server is restarted on port `8095`.

This flow ensures the sandbox always reflects the latest AI-generated code without carrying unnecessary Git metadata.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **LLM** | Large Language Model — AI model powering the Architect and Dev stages |
| **API** | Application Programming Interface — REST endpoints for project management |
| **REST** | Representational State Transfer — HTTP-based API design pattern |
| **Git** | Distributed version control system for tracking code changes |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and commands |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **SSD** | Solid State Drive — persistent storage medium for board state and repos |
| **QA** | Quality Assurance — automated testing layer for behavioral validation |
| **HTTP** | HyperText Transfer Protocol — foundation of web data communication |
| **Caddy** | Web server providing automatic TLS certificate management |
| **TLA** | Three-Letter Acronym —

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:21 PM EST.*
