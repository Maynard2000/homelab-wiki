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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS in Caddy.

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Action |
|---|---|---|
| List projects | `GET /api/projects` | Active + archive snapshots |
| Archive project | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore project | `POST /api/project/restore` | Restore to workspace |
| Delete archive | `POST /api/project/archive/delete` | Permanent removal |
| Deploy sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle management. Archiving snapshots tasks, artifacts, and the Git repo into a timestamped directory (`archive/<ID>_<TS>/`). Restoring pulls those artifacts back into the active workspace. Archives can be permanently deleted when no longer needed.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with:
- Live local browser `srcdoc` rendering
- `</> Code` toggle for source inspection
- Auto-refresh triggered on `AI-Dev` file writes and patches

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to keep the sandbox lean.

### Persistent Storage Layout

| Path | Purpose |
|---|---|
| `/mnt/telemetry-data/kanban` | Board state, config, archives |
| `/opt/ee-kanban-runner` | Application code (OpenRC) |
| `/mnt/ssd/ee-sandbox/<ID>` | Sandbox artifacts on staging |

## Deployment & Wiring

### Ports & Services

| Service | Port | Host |
|---|---|---|
| Kanban board & API | `8088` | `infra-pi-01.home` |
| Sandbox preview | `8095` | `sandbox.home` |
| DNS & TLS ingress | `80/443` | `pihole.home` |

### OpenRC Service

The Kanban runner runs as an OpenRC service named `ee-kanban` on `infra-pi-01`. Because the host boots diskless via Alpine PXE, the service definition and all persistent state are baked into the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. This ensures the service survives every reboot without manual intervention.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest application code to `/opt/ee-kanban-runner` and restarting the OpenRC service. The `inventory.ini` file defines target hosts for the play.

### DNS & TLS Flow

1. User visits `http://kanban.home`
2. Pi-hole split-DNS resolves and issues a `302` redirect
3. Browser lands on `https://maynard-homelab.dev`
4. Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate
5. Reverse proxy routes to `infra-pi-01.home:8088`

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing with production-intent designs |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **API** | Application Programming Interface — HTTP endpoints for programmatic access |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **SSD** | Solid-State Drive — fast persistent storage medium |
| **QA** | Quality Assurance — automated testing and validation layer |
| **Caddy** | Web server supporting automatic HTTPS and reverse proxying |
| **DNS-01** | DNS-based challenge method for obtaining TLS certificates |
| **srcdoc** | HTML attribute for embedding inline HTML in an iframe |
| **apkovl** | Alpine Linux overlay archive — persists packages and config across PXE boots |

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:26 AM EST.*
