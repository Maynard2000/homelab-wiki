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

| Feature | Endpoint | Purpose |
|---|---|---|
| List Projects | `GET /api/projects` | Active projects + archives |
| Archive | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore | `POST /api/project/restore` | Restore from snapshot |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle management. Archiving snapshots tasks, artifacts, and the Git repo into a timestamped directory (`archive/<ID>_<TS>/`). Restoration reverses this, pulling everything back into the active workspace. Deletion permanently removes a snapshot.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback as the AI generates or modifies prototype code.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to keep the staging directory clean of version control metadata.

### Persistence Strategy

Because `infra-pi-01` boots diskless via Alpine PXE, all mutable state is written to the persistent USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`. The OpenRC overlay (`infra-pi-01.apkovl.tar.gz`) is stored on `pihole.home` and pulled at boot, ensuring the `ee-kanban` service and its configuration survive every reboot cycle.

## Deployment & Wiring

### Ports & Services

| Service | Port | Host |
|---|---|---|
| EE Kanban (control) | `8088` | `infra-pi-01` |
| Sandbox preview | `8095` | `sandbox.home` |
| DNS / TLS ingress | `443` | `pihole.home` |

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. The service binary lives at `/opt/ee-kanban-runner`. On a diskless Alpine PXE boot, the overlay archive restores the service definition automatically.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Sandbox SSH Wiring

Sandbox deployment uses SSH from `infra-pi-01` to `sandbox.home`. The transfer command excludes `.git` directories to avoid bloating the staging area. Files land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>`, and a detached HTTP server is started or restarted on port `8095` to serve the live prototype.

### DNS & TLS Flow

1. User navigates to `http://kanban.home`.
2. `pihole.home` issues a `302` redirect to `https://maynard-homelab.dev`.
3. Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate.
4. Traffic routes to `infra-pi-01.home:8088` for the Kanban board.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets specs under real conditions. |
| **PVT** | *Production Validation Test* — Final phase validating the manufacturing process at scale. |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) used for code generation and reasoning. |
| **API** | *Application Programming Interface* — HTTP endpoints the Kanban board exposes for automation. |
| **PXE** | *Preboot Execution Environment* — Network boot protocol used by `infra-pi-01` for diskless boot. |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to systemd). |
| **DNS** | *Domain Name System* — Translates hostnames to IP addresses; split-DNS resolves locally. |
| **TLS** | *Transport Layer Security* — Encrypts HTTP traffic; wildcard cert covers `*.maynard-homelab.dev`. |
| **SSH** | *Secure Shell* — Encrypted protocol for remote file transfer and command execution. |
| **IaC** | *Infrastructure as Code* — Managing homelab config via version-controlled playbooks. |
| **SSD** | *Solid-State Drive* — Persistent storage (USB mSATA) holding board state and repos. |
| **srcdoc** | HTML attribute embedding inline HTML content inside an `<iframe>` for live preview. |
| **Split-DNS** | DNS configuration where internal hostnames resolve differently than public ones. |
| **Overlay (apkovl)** | Alpine Linux archive preserving packages and config across diskless reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:12 AM EST.*
