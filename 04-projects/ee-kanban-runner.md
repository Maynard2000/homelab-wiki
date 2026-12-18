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

### Real-Time Live Preview

The UI includes a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches. This provides immediate visual feedback during the atomic development phase without requiring a separate dev server.

### Sandbox Deployment

The `POST /api/project/deploy-sandbox` endpoint syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to avoid bloating the transfer with repository history.

### Persistent Storage Layout

All stateful data resides on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

## Deployment & Wiring

### Service Management

The runner operates as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Because the host boots diskless via Alpine PXE, the service definition and all persistent state are baked into the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. This ensures the Kanban runner survives every reboot without manual intervention.

### Network Ports

| Port | Host | Service |
|---|---|---|
| `8088` | `infra-pi-01` | Kanban board & API |
| `8095` | `sandbox.home` | Live prototype server |
| `443` | `pihole.home` | Caddy TLS ingress |

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service. The `deploy-ee-kanban.yml` playbook lives in the `homelab-iac` repo alongside other infrastructure automation.

### Sandbox Artifact Flow

1. Developer triggers `POST /api/project/deploy-sandbox` from the Kanban UI.
2. Runner packages project files via `tar --exclude=.git`.
3. Archive is transferred over SSH to `sandbox.home:/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. Detached HTTP server restarts on port `8095`, serving the live prototype.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **LLM** | Large Language Model — AI model powering the Architect and Dev stages |
| **API** | Application Programming Interface — REST endpoints for programmatic control |
| **REST** | Representational State Transfer — HTTP-based API design pattern |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **SSD** | Solid-State Drive — persistent flash storage |
| **QA** | Quality Assurance — automated testing and validation layer |
| **Git** | Distributed version control system for source code history |
| **Caddy** | Web server providing automatic HTTPS with Cloudflare DNS-01 challenges |
| **srcdoc** | HTML attribute for embedding inline HTML in an iframe |
| **Ansible** | Automation tool for configuring and deploying systems via YAML playbooks |

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:43 PM EST.*
