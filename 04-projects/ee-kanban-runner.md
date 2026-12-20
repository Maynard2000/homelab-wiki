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

| Feature | Endpoint | Action |
|---|---|---|
| List projects | `GET /api/projects` | Active + archive snapshots |
| Archive project | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore project | `POST /api/project/restore` | Revert to active workspace |
| Delete archive | `POST /api/project/archive/delete` | Permanent removal |
| Deploy sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides full lifecycle management: snapshot tasks, artifacts, and Git repos into timestamped archive directories (`archive/<ID>_<TS>/`), restore them back into the active workspace, or permanently delete old snapshots.

**Real-Time Live Preview** (`🖥️ Live Preview`) offers a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes or patches. This gives immediate visual feedback as the AI runner generates and modifies prototype code.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` via `POST /api/project/deploy-sandbox` and restarts the detached preview HTTP server on `:8095`, enabling remote access to live prototypes.

### Persistence & Diskless Boot

Because `infra-pi-01` boots diskless via Alpine PXE, all mutable state is persisted through two mechanisms:

- **`infra-pi-01.apkovl.tar.gz`** — Stored on `pihole.home`, this overlay archive captures installed packages, service configs, and OpenRC customizations across reboots.
- **`/mnt/telemetry-data/kanban`** — The persistent USB mSATA SSD mount holds all project data, board state, and Git repositories independent of the OS lifecycle.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy (ingress) | `443` | HTTPS (TLS) |

The control plane listens on `:8088` and is exposed externally only through Caddy's reverse proxy on `:443` with wildcard TLS. The sandbox runtime on `:8095` serves prototype artifacts directly.

### Service Management

The `ee-kanban` service runs under **OpenRC** (not systemd), consistent with the Alpine Linux base on `infra-pi-01`. The service binary lives at `/opt/ee-kanban-runner` and is registered via the `apkovl` overlay so it survives PXE reboots.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarting the OpenRC service. The `inventory.ini` file defines host variables for both the control plane and sandbox targets.

### Sandbox Artifact Flow

1. Developer triggers `POST /api/project/deploy-sandbox` from the Kanban UI.
2. Runner packages project files via `tar --exclude=.git`.
3. Artifacts are transferred over SSH to `sandbox.home` at `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. A detached HTTP server restarts on `:8095`, serving the live prototype.

This separation ensures that experimental AI-generated code never touches the control plane's filesystem directly, maintaining isolation between development orchestration and runtime execution.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **API** | Application Programming Interface — HTTP endpoints for programmatic control |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — boots a machine over the network |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and commands |
| **SSD** | Solid State Drive — persistent flash storage |
| **QA** | Quality Assurance — automated testing and validation layer |
| **srcdoc** | HTML iframe attribute for embedding inline HTML content directly |
| **apkovl** | Alpine Package Overlay — tarball persisting packages/configs across reboots |
| **Caddy** | Web server providing automatic HTTPS and reverse proxy functionality |
| **Kanban** | Visual workflow board tracking tasks through stages (to-do, in-progress, done) |
| **TDD** | Test-Driven Development — writing tests before implementation code |

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:33 AM EST.*
