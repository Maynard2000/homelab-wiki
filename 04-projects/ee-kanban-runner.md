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

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`. This is where decomposed tasks are rendered and tested in-browser before promotion.

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS managed by Caddy.

---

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

The **📁 Projects & Archives** UI provides timestamped archive snapshots into `archive/<ID>_<TS>/`. Each snapshot captures tasks, artifacts, and the full Git repo for a project. Restoring an archive rehydrates the workspace to that exact state. Archives can be permanently deleted via the API.

### Real-Time Live Preview

The **🖥️ Live Preview** feature is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to keep the sandbox lean.

### Storage Layout

| Path | Contents |
|---|---|
| `/opt/ee-kanban-runner` | Application code (OpenRC) |
| `/mnt/telemetry-data/kanban` | Board state, config, archives |
| `/mnt/telemetry-data/kanban/projects/<ID>` | Per-project Git repos |
| `/mnt/ssd/ee-sandbox/<ID>` | Sandbox artifacts (remote) |

---

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and application code are persisted through the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. This ensures the runner survives every reboot without local storage dependency.

### Ports & Networking

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

All external access flows through `pihole.home` DNS → Caddy reverse proxy → Cloudflare DNS-01 wildcard cert.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest application code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets spec in realistic conditions. |
| **PVT** | *Production Validation Test* — Final phase validating the manufacturing process at scale. |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) used for code generation and reasoning. |
| **API** | *Application Programming Interface* — REST endpoints the runner exposes for automation. |
| **PXE** | *Preboot Execution Environment* — Network boot protocol; `infra-pi-01` boots this way. |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd). |
| **DNS** | *Domain Name System* — Resolves hostnames like `kanban.home` to IP addresses. |
| **TLS** | *Transport Layer Security* — Encryption protocol; wildcard cert via Cloudflare DNS-01. |
| **SSH** | *Secure Shell* — Encrypted remote access used to transfer artifacts to sandbox. |
| **IaC** | *Infrastructure as Code* — Managing homelab config via Ansible playbooks in Git. |
| **APKOVl** | *Alpine Package Keeper Overlay* — Persistent config archive for diskless Alpine boots. |
| **Git** | Distributed version control system; each Kanban project gets its own repo. |
| **QA** | *Quality Assurance* — Behavioral sandbox testing layer for decomposed tasks. |
| **SSD** | *Solid-State Drive* — USB mSATA SSD provides persistent storage on `infra-pi-01`. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:28 AM EST.*
