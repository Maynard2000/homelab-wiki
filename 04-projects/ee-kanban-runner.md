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

The runner exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync to sandbox, restart server |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides timestamped archive snapshots into `archive/<ID>_<TS>/`. Archiving captures tasks, artifacts, and the full Git repo. Restoration reverses the process, bringing any archived project back into the active workspace. Deletion is permanent.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This provides immediate visual feedback during the atomic development phase.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to strip repository metadata before staging.

### Persistent Storage Layout

All stateful data resides on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

## Deployment & Wiring

### OpenRC Service

The runner operates as an OpenRC service named `ee-kanban` on `infra-pi-01`. Because the host boots diskless via Alpine PXE, the service definition and all application code are persisted through the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. On each boot, the overlay restores `/opt/ee-kanban-runner` and the service starts automatically.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

External access flows through `pihole.home` DNS, which redirects `kanban.home` to the Cloudflare-proxied wildcard domain `maynard-homelab.dev`. TLS termination is handled by Caddy using DNS-01 challenge certificates from Cloudflare.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook syncs the latest runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarts the `ee-kanban` OpenRC service.

### Sandbox SSH Wiring

Sandbox deployment uses SSH to transfer tarballs to `sandbox.home`. The target directory `/mnt/ssd/ee-sandbox/<PROJECT_ID>` is isolated per project. The preview HTTP server runs detached on port `8095` and is restarted on each deploy to pick up new artifacts.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual workflow board with columns representing task states |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Init system used by Alpine Linux for service management |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts network traffic (HTTPS) |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **API** | Application Programming Interface — HTTP endpoints for programmatic access |
| **Git** | Distributed version control system for tracking code changes |
| **IaC** | Infrastructure as Code — managing infrastructure via declarative configs |
| **SSD** | Solid State Drive — persistent flash storage |
| **mSATA** | Mini-SATA form factor for compact SSD drives |
| **Caddy** | Web server handling TLS termination and reverse proxying |
| **DNS-01** | Certificate challenge method proving domain ownership via DNS records |
| **srcdoc** | HTML attribute for embedding inline HTML in iframes |
| **QA** | Quality Assurance — automated testing and validation layer |
| **TDD** | Test-Driven Development — writing tests before implementation code |

---
*Curated by Raphael from Git + RAG on 2026-12-15 06:50 AM EST.*
