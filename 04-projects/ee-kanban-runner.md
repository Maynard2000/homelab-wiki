# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE Kanban + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning EVT, DVT, and PVT phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the LLM reasons about system structure.
2. **Gate** — A validation checkpoint that must pass before implementation begins.
3. **Atomic Dev Decomposition** — Breaks approved work into isolated, individually testable units.

Each decomposed task undergoes **per-function unit tests** and a **behavioral sandbox QA** layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is LLM-agnostic, accepting any OpenAI-compatible endpoint for portability across cloud and local inference backends.

### Homelab Architecture (Split Control vs. Execution)

The platform separates responsibilities across two planes with DNS-level ingress:

```
┌─────────────────────────────────────────────────────────┐
│  Browser (Kanban UI via kanban.home)                    │
│  - Board view, task cards, sandbox QA, live preview     │
└────────────────────┬────────────────────────────────────┘
                     │ HTTPS (Cloudflare TLS)
                     ▼
┌─────────────────────────────────────────────────────────┐
│  Control Plane & Repo Host                              │
│  infra-pi-01.home:8088                                 │
│  - Kanban board, API, per-project Git repos            │
│  - OpenRC service from /opt/ee-kanban-runner           │
│  - State on USB mSATA SSD                              │
└────────────────────┬────────────────────────────────────┘
                     │ SSH (tar --exclude=.git)
                     ▼
┌─────────────────────────────────────────────────────────┐
│  Staging & Runtime Plane                               │
│  sandbox.home:8095                                     │
│  - Live prototype HTTP server                          │
│  - /mnt/ssd/ee-sandbox/<PROJECT_ID>                    │
└─────────────────────────────────────────────────────────┘
```

- **Control Plane & Repo Host** (`infra-pi-01.home:8088`): Runs as an OpenRC service (`ee-kanban`) from `/opt/ee-kanban-runner`. Persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Board state (`.board_state.json`), config (`config.json`), archives (`archive/`), and per-project Git repos (`projects/<PROJECT_ID>`) live on the persistent USB mSATA SSD at `/mnt/telemetry-data/kanban`.
- **Staging & Runtime Plane** (`sandbox.home:8095`): Receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.
- **Ingress & Split-DNS** (`pihole.home`): `http://kanban.home` issues a `302` redirect to `https://maynard-homelab.dev` (Cloudflare DNS-01 wildcard TLS in Caddy).

## Configuration & Components

### Key Features & API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | GET | Lists active projects and archive snapshots |
| `/api/project/archive` | POST | Snapshots tasks, artifacts, Git repo |
| `/api/project/restore` | POST | Restores archived project to workspace |
| `/api/project/archive/delete` | POST | Permanently removes an archive |
| `/api/project/deploy-sandbox` | POST | Syncs files to `sandbox.home`, restarts preview |

### UI Components

- **Multi-Project & Archive Manager (`📁 Projects & Archives`)**: Full lifecycle management — create, archive, restore, and delete project snapshots with timestamped directories (`archive/<ID>_<TS>/`).
- **Real-Time Live Preview (`🖥️ Live Preview`)**: Docked split-pane drawer with live local browser `srcdoc` rendering, `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches.
- **Sandbox Deployment (`🚀 Sandbox`)**: One-click sync to `sandbox.home` with detached HTTP server restart on `:8095`.

### Storage Layout

| Path | Role |
|---|---|
| `/mnt/telemetry-data/kanban` | Persistent USB mSATA SSD root |
| `/opt/ee-kanban-runner` | Application binary/service |
| `/mnt/ssd/ee-sandbox/` | Sandbox staging on `sandbox.home` |

## Deployment & Wiring

### Ports & Services

| Hostname | Port | Service |
|---|---|---|
| `infra-pi-01.home` | 8088 | Kanban control plane (OpenRC) |
| `sandbox.home` | 8095 | Live prototype HTTP server |
| `pihole.home` | 80/443 | DNS + 302 redirect ingress |

### Service Management

The runner operates as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Because `infra-pi-01` is a diskless Alpine PXE client, persistence is achieved through the `apkovl` overlay archive (`infra-pi-01.apkovl.tar.gz`) hosted on `pihole.home`. This ensures the service binary, configuration, and startup hooks survive every reboot by re-applying the overlay at boot time.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles file synchronization to `/opt/ee-kanban-runner`, service restart, and any required dependency updates. No external database or message queue is required — state is stored entirely in per-project Git repos and JSON files on the persistent SSD.

### Sandbox Sync Flow

1. User triggers `POST /api/project/deploy-sandbox` from the Kanban UI.
2. Control plane packages project files via `tar --exclude=.git`.
3. Archive is transferred over SSH to `sandbox.home:/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. Detached HTTP server restarts on port `8095`, serving the live prototype.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase confirming the design meets specifications |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless clients |
| **apkovl** | Alpine Package Overlay — tarball preserving config/packages across PXE reboots |
| **IaC** | Infrastructure as Code — managing servers through declarative code (Ansible) |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and command execution |
| **QA** | Quality Assurance — automated testing and validation layer |
| **SSD** | Solid State Drive — persistent flash storage medium |
| **REST** | Representational State Transfer — API style using HTTP methods (GET/POST) |

---
*Curated by Raphael from Git + RAG on 2026-12-13 11:09 PM EST.*
