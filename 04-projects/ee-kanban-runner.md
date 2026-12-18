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

### Multi-Project & Archive Manager

The **📁 Projects & Archives** UI provides timestamped archive snapshots. Archiving captures tasks, artifacts, and the full Git repo into `archive/<ID>_<TS>/`. Restoration reverses this, pulling everything back into the active workspace. Deleted archives are permanently removed.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This isolates runtime execution from the control plane, preventing any sandbox instability from affecting board state or Git history.

### Persistent Storage Layout

All stateful data lives on the USB mSATA SSD at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

## Deployment & Wiring

### Service Management

The runner operates as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Because the host boots diskless via Alpine PXE, the service definition and all runtime dependencies are baked into the overlay archive `infra-pi-01.apkovl.tar.gz`, which is served by `pihole.home` at boot time. This ensures the Kanban runner survives every reboot without manual intervention.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

External access flows through `pihole.home` → Caddy → `infra-pi-01:8088`. The wildcard TLS certificate is issued via Cloudflare DNS-01 challenge, eliminating port-forwarding requirements for certificate renewal.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the overlay archive reflects any dependency changes.

### Sandbox Artifact Transfer

Project artifacts are transferred to the staging plane using SSH with `tar --exclude=.git`, keeping the sandbox lean by omitting version control history. Artifacts land at `/mnt/ssd/ee-sandbox/<PROJECT_ID>` on `sandbox.home`, where a detached HTTP server serves them on port `8095`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability |
| **PVT** | Production Validation Test — final phase validating production-line readiness |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **LLM** | Large Language Model — AI model used for architectural reasoning and code generation |
| **REST API** | Representational State Transfer Application Programming Interface — HTTP-based API style |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **APKOVl** | Alpine Package Keeper Overlay — persistent config archive for diskless Alpine |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **DNS-01** | DNS-based domain validation challenge for TLS certificate issuance |
| **Caddy** | Web server with automatic HTTPS and reverse-proxy capabilities |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **Git** | Distributed version control system for tracking code changes |
| **SSD** | Solid-State Drive — persistent flash storage |
| **IaC** | Infrastructure as Code — managing infrastructure via declarative config files |
| **Ansible** | Automation tool for provisioning and deploying using YAML playbooks |
| **srcdoc** | HTML iframe attribute for embedding inline HTML content directly |
| **QA** | Quality Assurance — automated testing and validation layer |

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:36 AM EST.*
