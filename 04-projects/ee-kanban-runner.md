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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home`, issuing a `302` redirect to `https://maynard-homelab.dev` (Cloudflare DNS-01 wildcard TLS in Caddy).

---

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Purpose |
|---|---|---|
| List Projects | `GET /api/projects` | Active projects + archives |
| Archive | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore | `POST /api/project/restore` | Restore from archive |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

### Real-Time Live Preview

A docked split-pane drawer provides live local browser `srcdoc` rendering with a `</> Code` toggle and auto-refresh on `AI-Dev` file writes/patches. This gives immediate visual feedback during the atomic dev decomposition phase without leaving the Kanban interface.

### Sandbox Deployment

`POST /api/project/deploy-sandbox` syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to keep the staging environment lean and avoid repo bloat.

### Persistence & Diskless Boot

Because `infra-pi-01` boots diskless via Alpine PXE, all mutable state is persisted through the `apkovl` overlay mechanism. The archive file `infra-pi-01.apkovl.tar.gz` is hosted on `pihole.home` and pulled at boot time. This ensures the `ee-kanban` service, its configuration, and all project data survive reboots and OS reinstalls without local storage.

---

## Deployment & Wiring

### Ports & Services

| Service | Port | Host | Protocol |
|---|---|---|---|
| Kanban API/UI | `8088` | `infra-pi-01.home` | HTTP |
| Sandbox Preview | `8095` | `sandbox.home` | HTTP |
| DNS/Redirect | `80/443` | `pihole.home` | HTTP/HTTPS |

### Service Management

The `ee-kanban` service runs under **OpenRC** (Alpine Linux init system), not systemd. It is launched from `/opt/ee-kanban-runner` and managed via standard OpenRC commands (`rc-service`, `rc-update`).

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarting the OpenRC service. The `inventory.ini` file defines host targeting for the control plane.

### Data Paths

| Path | Host | Contents |
|---|---|---|
| `/mnt/telemetry-data/kanban` | `infra-pi-01` | Board state, config, repos |
| `/opt/ee-kanban-runner` | `infra-pi-01` | Runner source code |
| `/mnt/ssd/ee-sandbox/<ID>` | `sandbox.home` | Deployed prototypes |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability |
| **PVT** | Production Validation Test — final phase validating production processes |
| **Kanban** | Visual workflow board tracking tasks through stages (to-do, in-progress, done) |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **API** | Application Programming Interface — HTTP endpoints for programmatic access |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **SSH** | Secure Shell — encrypted remote command/file transfer protocol |
| **QA** | Quality Assurance — automated testing/validation layer |
| **SSD** | Solid State Drive — persistent flash storage |
| **`apkovl`** | Alpine Package Overlay — tarball preserving state across diskless boots |
| **`srcdoc`** | HTML attribute embedding inline document content in an iframe |
| **Caddy** | Web server handling TLS termination and reverse proxying |
| **Ansible** | Automation tool for configuring and deploying to remote hosts |

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:27 AM EST.*
