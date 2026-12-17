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

The **📁 Projects & Archives** UI provides a full project lifecycle manager. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoration reverses this, pulling the snapshot back into the active workspace. Deletion is permanent—no trash or undo.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle for source inspection, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase without leaving the Kanban board.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` via SSH and restarts the detached preview HTTP server on `:8095`. This isolates runtime execution from the control plane, keeping the Kanban host lean and the sandbox environment disposable.

### LLM Agnosticism

The runner accepts any OpenAI-compatible endpoint, meaning you can point it at cloud APIs (OpenAI, Anthropic via proxy) or local inference (Ollama, vLLM) without code changes. This is configured in `config.json` on the persistent SSD.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` is diskless (PXE-booted), the service definition and all runtime state are persisted via the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. On every boot, Alpine restores the overlay, making `/opt/ee-kanban-runner` and the service registration available without manual intervention.

### Ports & Network Map

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

All external access routes through `pihole.home` (Caddy + Cloudflare DNS-01 wildcard cert). Internal SSH transfers between `infra-pi-01` and `sandbox.home` use standard port `22`.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the `apkovl` overlay reflects any new dependencies or service changes.

### Storage Layout

| Path | Purpose |
|---|---|
| `/mnt/telemetry-data/kanban` | Board state, config, archives, Git repos |
| `/opt/ee-kanban-runner` | Runner application code |
| `/mnt/ssd/ee-sandbox/<ID>` | Deployed sandbox artifacts |

The persistent USB mSATA SSD at `/mnt/telemetry-data/kanban` survives PXE reboots and is the single source of truth for all project data. The sandbox SSD at `/mnt/ssd/ee-sandbox/` is treated as ephemeral—artifacts can be redeployed at any time from the control plane.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **TDD** | Test-Driven Development — writing tests before (or alongside) implementation code |
| **LLM** | Large Language Model — AI model used for architectural reasoning and code generation |
| **API** | Application Programming Interface — REST endpoints for programmatic control |
| **Git** | Distributed version control system for tracking code and project history |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and command execution |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — boots a machine over the network without a local disk |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **Ansible** | Automation tool for configuring and deploying systems via YAML playbooks |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, versioned configs |
| **`srcdoc`** | HTML attribute allowing inline HTML rendering inside an `<iframe>` without a separate file |
| **`apkovl`** | Alpine Package Overlay — a tarball preserving packages, configs, and services across diskless boots |
| **Caddy** | Web server with automatic HTTPS, used here as the TLS

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:58 AM EST.*
