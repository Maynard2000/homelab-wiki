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

The platform exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart `:8095` |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides timestamped archive snapshots into `archive/<ID>_<TS>/`, with full restore capability back into the active workspace. Archive deletion is permanent.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`, enabling remote staging and validation of prototypes outside the control plane.

### Persistence & Storage Layout

All persistent state lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

The `infra-pi-01.apkovl.tar.gz` overlay file, stored on `pihole.home`, ensures the OpenRC service and its configuration survive diskless Alpine PXE reboots.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy (TLS ingress) | `443` | HTTPS |

The control plane listens on `:8088` for all API and board interactions. The sandbox runtime on `:8095` serves live prototypes independently. Caddy on `pihole.home` terminates TLS using a Cloudflare DNS-01 wildcard certificate and proxies `kanban.home` traffic.

### Service Management

The `ee-kanban` service runs under **OpenRC** (not systemd) on the Alpine Linux diskless boot environment. It is launched from `/opt/ee-kanban-runner` and managed via standard OpenRC commands (`rc-service`, `rc-update`).

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service. The sandbox deployment path (`POST /api/project/deploy-sandbox`) handles runtime artifact sync separately over SSH.

### Sandbox Artifact Flow

1. Developer triggers `POST /api/project/deploy-sandbox` from the Kanban UI.
2. Control plane tars project files (excluding `.git`) and transfers over SSH to `sandbox.home`.
3. Artifacts land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. Detached HTTP server restarts on `:8095`, serving the live prototype.

This split ensures the control plane remains lightweight while the sandbox handles potentially heavy runtime workloads.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design intent |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **LLM** | Large Language Model — AI model used for task decomposition and code generation |
| **API** | Application Programming Interface — REST endpoints for programmatic control |
| **REST** | Representational State Transfer — architectural style for web API design |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — boots machines over network without local disk |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **SSD** | Solid State Drive — persistent storage medium |
| **QA** | Quality Assurance — automated testing and validation layer |
| **Git** | Distributed version control system for tracking code changes |
| **HTTP** | HyperText Transfer Protocol — foundation of web data communication |
| **Caddy** | Web server providing automatic HTTPS and reverse proxy capabilities |
| **srcdoc** | HTML iframe attribute for embedding inline HTML content directly |

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:18 AM EST.*
