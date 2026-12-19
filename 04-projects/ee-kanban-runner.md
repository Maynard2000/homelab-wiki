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

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` via the deploy endpoint and restarts the detached preview HTTP server on `:8095`. This isolates runtime execution from the control plane, preventing any sandbox instability from affecting board state or Git repos.

### Persistent Storage Layout

All stateful data lives on the USB mSATA SSD:

| Path | Contents |
|---|---|
| `/mnt/telemetry-data/kanban/` | Board state, config, archives |
| `/mnt/telemetry-data/kanban/projects/` | Per-project Git repos |
| `/mnt/ssd/ee-sandbox/` | Deployed sandbox artifacts |

The `config.json` file holds LLM endpoint configuration, making the runner compatible with any OpenAI-compatible API — whether that's a local model or a cloud provider.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and all application code are baked into the overlay archive (`infra-pi-01.apkovl.tar.gz`) hosted on `pihole.home`. This means every PXE boot reconstructs the full runtime environment, and persistent data is recovered from the USB mSATA SSD mount.

### Deploying Updates

Updates are managed through Ansible. From the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook pushes updated application code to `/opt/ee-kanban-runner` and restarts the OpenRC service. The `deploy-ee-kanban.yml` playbook handles file synchronization and service restarts in a single idempotent run.

### Port & Network Summary

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

Traffic flows through `pihole.home` as the DNS and TLS termination point. Caddy handles wildcard certificates via Cloudflare DNS-01 challenges, and the `302` redirect from `kanban.home` routes users to the correct backend.

### Sandbox Sync Mechanism

When the `POST /api/project/deploy-sandbox` endpoint is called, the runner packages project files using `tar --exclude=.git` and transfers them over SSH to `sandbox.home`. Files land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>`, and the preview HTTP server on `:8095` is restarted to serve the latest artifacts. This keeps the sandbox isolated from the Git history and control-plane state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing with production-intent designs |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **TDD** | Test-Driven Development — writing tests before (or alongside) implementation code |
| **LLM** | Large Language Model — AI model used for code generation and design reasoning |
| **API** | Application Programming Interface — REST endpoints for programmatic control |
| **Git** | Distributed version control system for tracking source code changes |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **IaC** | Infrastructure as Code — managing servers through declarative config files |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and command execution |
| **SSD** | Solid-State Drive — persistent flash storage used for board state and repos |
| **APKOVl** | Alpine Package Overlay — archive file preserving packages and config across PXE boots |
| **Caddy** | Web server providing automatic HTTPS with built-in certificate management |
| **REST** | Representational State Transfer — architectural style for API design using HTTP methods |
| **srcdoc** | HTML iframe attribute for embedding inline HTML content directly |

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:18 PM EST.*
