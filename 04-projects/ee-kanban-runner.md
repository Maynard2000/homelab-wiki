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
| Control & Repo | `infra-pi-01.home` (`:8088`) | Kanban board, API, Git repos |
| Staging & Runtime | `sandbox.home` (`:8095`) | Live prototype serving |
| Ingress & DNS | `pihole.home` | Split-DNS redirect, TLS |

**Control Plane & Repo Host** (`infra-pi-01.home:8088`) runs as an OpenRC service (`ee-kanban`) from `/opt/ee-kanban-runner`. It persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Board state (`.board_state.json`), config (`config.json`), archives (`archive/`), and per-project Git repos (`projects/<PROJECT_ID>`) all live on the persistent USB mSATA SSD at `/mnt/telemetry-data/kanban`.

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS via Caddy.

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Purpose |
|---|---|---|
| Multi-Project | `GET /api/projects` | List active projects & archives |
| Archive | `POST /api/project/archive` | Snapshot tasks, artifacts, Git |
| Restore | `POST /api/project/restore` | Restore from archive snapshot |
| Delete Archive | `POST /api/project/archive/delete` | Permanently remove snapshot |
| Sandbox Deploy | `POST /api/project/deploy-sandbox` | Sync to sandbox, restart `:8095` |

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase without leaving the Kanban board.

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle management. Archiving captures tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/` with a timestamp. Restoring pulls a snapshot back into the active workspace. Deletion is permanent—no soft-delete or trash layer.

### Storage Layout

| Path | Contents |
|---|---|
| `/mnt/telemetry-data/kanban` | Board state, config, archives |
| `projects/<PROJECT_ID>` | Per-project Git repos |
| `/mnt/ssd/ee-sandbox/<PROJECT_ID>` | Sandbox-staged artifacts |

## Deployment & Wiring

### Ports & Services

| Service | Port | Host |
|---|---|---|
| `ee-kanban` (OpenRC) | `8088` | `infra-pi-01.home` |
| Sandbox preview HTTP | `8095` | `sandbox.home` |
| Caddy (TLS ingress) | `443` | `pihole.home` |

### Persistence Across PXE Boots

Because `infra-pi-01` is diskless and boots via Alpine PXE, the `ee-kanban` service and all project data survive reboots through the `infra-pi-01.apkovl.tar.gz` overlay archive stored on `pihole.home`. The actual project data lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`, independent of the OS overlay.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Sandbox Deployment Flow

When you trigger **🚀 Sandbox**, the runner:

1. Packages project files via `tar --exclude=.git`.
2. Transfers the archive over SSH to `sandbox.home`.
3. Extracts into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. Restarts the detached preview HTTP server on `:8095`.

This keeps the staging plane isolated from the control plane—no Git history leaks to the sandbox, and prototype serving never blocks Kanban operations.

### DNS & TLS Wiring

`pihole.home` runs split-DNS so that `kanban.home` resolves internally. Caddy handles TLS termination using a Cloudflare DNS-01 wildcard certificate for `maynard-homelab.dev`, redirecting all `http://kanban.home` traffic to the HTTPS endpoint.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **LLM** | Large Language Model — AI model powering the Architect and Dev stages |
| **API** | Application Programming Interface — HTTP endpoints for board/project control |
| **Git** | Distributed version control system for tracking project code changes |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Init system used by Alpine Linux to manage services like `ee-kanban` |
| **DNS** | Domain Name System — resolves hostnames like `kanban.home` to IPs |
| **TLS** | Transport Layer Security — encrypts HTTPS traffic between client and server |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and commands |
| **IaC** | Infrastructure as Code — managing homelab config via version-controlled files |
| **mSATA** | Mini-SATA SSD form factor used for persistent storage on `infra-pi-01` |
| **Caddy** | Web server handling TLS termination and reverse proxy duties |
| **DNS-01** | ACME challenge method proving domain ownership via DNS record |
| **srcdoc** | HTML attribute for embedding inline HTML content in an iframe |
| **QA** | Quality Assurance — behavioral sandbox testing layer for decomposed tasks |
| **TDD** | Test-Driven Development — writing tests before implementation code |

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:42 AM EST.*
