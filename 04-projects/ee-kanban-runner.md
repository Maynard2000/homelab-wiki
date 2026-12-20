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
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides full lifecycle control. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls them back into the active workspace. Deletion is permanent.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`, enabling remote staging and validation of prototypes outside the control plane.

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

The control plane runs as an **OpenRC** service named `ee-kanban` on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and all runtime dependencies are baked into the overlay archive `infra-pi-01.apkovl.tar.gz`, which is served by `pihole.home` at boot time. This means the Kanban runner survives full reboots without manual intervention.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Network & Ports

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

The `pihole.home` DNS server resolves `kanban.home` and issues a `302` redirect to the Cloudflare-proxied `https://maynard-homelab.dev` endpoint, which terminates TLS via a DNS-01 wildcard certificate managed by Caddy.

### Sandbox SSH Sync

The deploy-sandbox action uses SSH to transfer project artifacts via `tar --exclude=.git` piped to `sandbox.home`, ensuring Git history stays on the control plane while the sandbox receives only runtime files. The detached HTTP server on `:8095` is restarted automatically after sync.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets specs under real conditions. |
| **PVT** | *Production Validation Test* — Final phase validating the manufacturing process at scale. |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) used for task decomposition and code generation. |
| **PXE** | *Preboot Execution Environment* — Network boot protocol allowing diskless machines to load an OS image. |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd). |
| **APKOVl** | *Alpine Package Keeper Overlay* — Archive file preserving packages, configs, and services across PXE boots. |
| **DNS** | *Domain Name System* — Resolves human-readable hostnames to IP addresses. |
| **TLS** | *Transport Layer Security* — Encrypts HTTP traffic (HTTPS); certificates here use DNS-01 challenge via Cloudflare. |
| **SSH** | *Secure Shell* — Encrypted protocol for remote command execution and file transfer. |
| **REST API** | *Representational State Transfer Application Programming Interface* — HTTP-based interface using GET/POST for CRUD operations. |
| **IaC** | *Infrastructure as Code* — Managing server configs via declarative files (here, Ansible playbooks). |
| **Kanban** | Visual workflow board with columns representing task states (e.g., To Do, In Progress, Done). |
| **mSATA SSD** | Compact solid-state drive form factor used here for persistent USB-attached storage. |
| **srcdoc** | HTML `<iframe>` attribute that renders inline HTML content directly, used for live preview. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:36 PM EST.*
