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

The **📁 Projects & Archives** panel lists all active projects and timestamped archive snapshots. Archiving captures tasks, artifacts, and the full Git repo into `archive/<ID>_<TS>/`. Restoring pulls a snapshot back into the active workspace. Archives can be permanently deleted via the delete endpoint.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback as the AI generates and modifies prototype code.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to keep the sandbox lean.

### Persistent Storage Layout

All stateful data lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

## Deployment & Wiring

### OpenRC Service

The runner runs as an OpenRC service named `ee-kanban` from `/opt/ee-kanban-runner` on `infra-pi-01`. Because `infra-pi-01` is a diskless Alpine PXE client, the service definition and all runtime dependencies are baked into the overlay archive `infra-pi-01.apkovl.tar.gz`, which is served by `pihole.home` on every boot. This ensures the Kanban runner survives reboots and PXE re-imaging without manual intervention.

### Ports & Networking

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

External access flows through `pihole.home` split-DNS, which redirects `kanban.home` to the Cloudflare-proxied wildcard domain `maynard-homelab.dev`. TLS termination is handled by Caddy using DNS-01 challenges via Cloudflare.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook syncs the latest runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarts the OpenRC service.

### Sandbox Artifact Flow

1. Developer clicks **🚀 Sandbox** in the Kanban UI.
2. `POST /api/project/deploy-sandbox` fires on the control plane.
3. Project files are tarred (excluding `.git`) and sent over SSH to `sandbox.home`.
4. Artifacts land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
5. A detached HTTP server restarts on `:8095`, serving the live prototype.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **LLM** | Large Language Model — AI model powering the task decomposition pipeline |
| **API** | Application Programming Interface — HTTP endpoints for programmatic control |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — boots a machine over the network |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **SSD** | Solid-State Drive — persistent flash storage |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and commands |
| **Git** | Distributed version control system for tracking code changes |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **QA** | Quality Assurance — automated validation of code behavior |
| **Caddy** | Web server handling TLS termination and reverse proxying |
| **DNS-01** | Certificate challenge method proving domain ownership via DNS records |
| **srcdoc** | HTML attribute embedding inline HTML content inside an iframe |
| **Overlay (apkovl)** | Alpine Linux archive preserving packages and config across reboots |

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:42 AM EST.*
