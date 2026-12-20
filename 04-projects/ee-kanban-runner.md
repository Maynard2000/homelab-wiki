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

The **📁 Projects & Archives** panel provides full lifecycle control. Archiving snapshots tasks, artifacts, and the per-project Git repo into `archive/<ID>_<TS>/`. Restoring pulls those artifacts back into the active workspace. Deletion is permanent — no trash or soft-delete.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with:

- Live local browser `srcdoc` rendering for instant visual feedback.
- A `</> Code` toggle to switch between rendered output and source.
- Auto-refresh triggered on `AI-Dev` file writes and patches.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` over SSH and restarts the detached preview HTTP server on `:8095`. This gives stakeholders and test engineers a live URL without touching the control plane.

### Persistent Storage Layout

All stateful data lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

---

## Deployment & Wiring

### Service Management

The runner runs as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Because the host boots diskless via Alpine PXE, the service definition and all runtime dependencies are baked into the overlay archive `infra-pi-01.apkovl.tar.gz`, which is served by `pihole.home` at boot time. This means the service survives reboots without any local disk persistence beyond the USB mSATA SSD.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Port & Network Summary

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

### Sandbox Artifact Flow

1. Developer clicks **🚀 Sandbox** in the Kanban UI.
2. Runner packages project files via `tar --exclude=.git`.
3. Archive is transferred over SSH to `sandbox.home`.
4. Files are extracted to `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
5. Detached HTTP server restarts on `:8095`.
6. Live prototype is accessible at `sandbox.home:8095`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to validate design feasibility. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets specs in realistic conditions. |
| **PVT** | *Production Validation Test* — Final phase verifying manufacturing readiness at scale. |
| **LLM** | *Large Language Model* — AI model powering the Architect and decomposition stages. |
| **API** | *Application Programming Interface* — REST endpoints exposed by the runner. |
| **REST** | *Representational State Transfer* — Architectural style for the HTTP-based API. |
| **PXE** | *Preboot Execution Environment* — Network boot protocol used by `infra-pi-01`. |
| **OpenRC** | Dependency-based init system used by Alpine Linux for service management. |
| **DNS** | *Domain Name System* — Resolves hostnames like `kanban.home` to IP addresses. |
| **TLS** | *Transport Layer Security* — Encryption protocol for HTTPS, managed via Caddy. |
| **IaC** | *Infrastructure as Code* — Declarative config management (Ansible playbooks). |
| **SSD** | *Solid-State Drive* — The USB mSATA drive providing persistent storage. |
| **SSH** | *Secure Shell* — Encrypted protocol for file transfer to the sandbox host. |
| **HTTP** | *HyperText Transfer Protocol* — Protocol for serving the Kanban board and previews. |
| **HTTPS** | HTTP over TLS — Encrypted web traffic. |
| **Git** | Distributed version control system for per-project source tracking. |
| **srcdoc** | HTML attribute enabling inline iframe rendering of live previews. |
| **QA** | *Quality Assurance* — Behavioral sandbox testing layer for decomposed tasks. |
| **Caddy** | Web server handling TLS termination and reverse proxying. |
| **DNS-01** |

---
*Curated by Raphael from Git + RAG on 2026-12-20 10:50 AM EST.*
