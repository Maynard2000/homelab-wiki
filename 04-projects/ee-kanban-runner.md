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
| `/api/projects` | `GET` | Lists active projects & archives |
| `/api/project/archive` | `POST` | Snapshots tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restores from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently removes archive |
| `/api/project/deploy-sandbox` | `POST` | Syncs files to sandbox, restarts `:8095` |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides full lifecycle control. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoration reverses this, pulling everything back into the active workspace. Deletion is permanent.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` via the deploy endpoint and restarts the detached preview HTTP server on `:8095`, enabling remote staging of prototypes without touching the control plane.

### Persistent Storage Layout

All stateful data lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

On the sandbox side, artifacts land at `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.

## Deployment & Wiring

### Service Management

The control plane runs as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Because the host boots diskless via Alpine PXE, the service definition and all runtime dependencies are baked into the overlay archive `infra-pi-01.apkovl.tar.gz`, which is served by `pihole.home` at boot time. This means the Kanban runner survives reboots and PXE re-imaging without manual intervention.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

External access flows through `pihole.home` DNS, which resolves `kanban.home` and redirects to the Cloudflare-proxied wildcard domain `maynard-homelab.dev`. TLS termination uses a DNS-01 wildcard certificate managed by Caddy.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarting the OpenRC service. Sandbox deployments of individual project artifacts are triggered through the `POST /api/project/deploy-sandbox` endpoint rather than Ansible, keeping project-level iteration fast and decoupled from infrastructure updates.

### Sandbox Artifact Transfer

The sandbox receives artifacts over SSH using `tar --exclude=.git` to strip version control metadata before transfer. This keeps the sandbox payload lean and avoids leaking repo history into the staging environment. The detached preview HTTP server on `:8095` is restarted automatically after each sync.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **LLM** | Large Language Model — AI model used for architectural reasoning and code generation |
| **API** | Application Programming Interface — REST endpoints for programmatic control |
| **REST** | Representational State Transfer — HTTP-based API design pattern |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux |
| **IaC** | Infrastructure as Code — managing servers via declarative configs (Ansible) |
| **SSD** | Solid State Drive — persistent storage medium |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and commands |
| **QA** | Quality Assurance — automated testing and validation layer |
| **HTTP** | HyperText Transfer Protocol — foundation of web communication |
| **HTTPS** | HTTP over TLS — encrypted web communication |
| **srcdoc** | HTML attribute for embedding inline HTML content in an iframe |
| **DNS-01** | DNS-based domain validation method for issuing TLS certificates |
| **Caddy** | Web server with automatic HTTPS and reverse proxy capabilities |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:20 PM EST.*
