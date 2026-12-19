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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` via a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS in Caddy.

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

### Real-Time Live Preview

The UI includes a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic decomposition phase without leaving the Kanban board.

### Sandbox Deployment

The `POST /api/project/deploy-sandbox` endpoint syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to avoid shipping repository history to the staging plane.

### Persistence & Diskless Boot Strategy

Because `infra-pi-01` boots disklessly via PXE, all mutable state is persisted through an Alpine `apkovl` overlay archive (`infra-pi-01.apkovl.tar.gz`) hosted on `pihole.home`. The overlay captures the OpenRC service definition and any runtime configuration baked into `/opt/ee-kanban-runner`. Actual project data lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`, surviving reboots independently of the OS image.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy (ingress) | `443` | HTTPS |

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on Alpine Linux. It is not managed by systemd; instead, it uses the native Alpine init system. The service binary and supporting files reside in `/opt/ee-kanban-runner`.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarting the OpenRC service. The `inventory.ini` file defines host variables for both the control plane and staging plane targets.

### Archive & Restore Workflow

Archives are timestamped snapshots stored under `archive/<ID>_<TS>/`. They capture the full project state: task board JSON, generated artifacts, and the per-project Git repository. The restore endpoint reverses this, bringing a snapshot back into the active workspace for continued iteration. Archive deletion is permanent and irreversible.

### Git Integration

Each project maintains its own Git repository under `projects/<PROJECT_ID>`. The runner commits AI-generated code changes directly, providing version history for every decomposition cycle. When deploying to the sandbox, `.git` directories are explicitly excluded from the transfer to keep staging artifacts lean.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability |
| **PVT** | Production Validation Test — final phase validating production process |
| **LLM** | Large Language Model — AI model powering the Architect and Dev stages |
| **API** | Application Programming Interface — REST endpoints for automation |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer |
| **REST** | Representational State Transfer — stateless API architecture style |
| **IaC** | Infrastructure as Code — managing servers via declarative configs |
| **OpenRC** | Dependency-based init system used by Alpine Linux |
| **apkovl** | Alpine Package Overlay — archive preserving config across PXE boots |
| **mSATA** | Mini-SATA SSD form factor used for persistent USB storage |
| **srcdoc** | HTML attribute for inline iframe content rendering |
| **Caddy** | Web server handling TLS termination and reverse proxying |
| **Kanban** | Visual workflow board tracking task state transitions |
| **QA** | Quality Assurance — automated testing and validation layer |

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:01 AM EST.*
