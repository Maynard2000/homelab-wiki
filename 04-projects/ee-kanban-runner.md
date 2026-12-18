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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, secured by a Cloudflare DNS-01 wildcard TLS certificate managed in Caddy.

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

The **📁 Projects & Archives** panel provides a full lifecycle manager. Archiving snapshots tasks, artifacts, and the per-project Git repo into `archive/<ID>_<TS>/`. Restoring reverses this, pulling the snapshot back into the active workspace. Deletion is permanent—no trash or soft-delete.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with:

- Live local browser `srcdoc` rendering for instant visual feedback.
- A `</> Code` toggle to switch between rendered output and source.
- Auto-refresh triggered on `AI-Dev` file writes and patches, so the preview updates in lockstep with the AI runner's output.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` via SSH and restarts the detached preview HTTP server on `:8095`. This gives you a live, externally accessible prototype without touching the control plane.

### Persistent Storage Layout

All stateful data lives on the USB mSATA SSD at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

On the sandbox side, artifacts land at `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.

## Deployment & Wiring

### Service Management

The runner runs as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Because the host is diskless (Alpine PXE boot), the service definition and all runtime state are baked into the overlay archive `infra-pi-01.apkovl.tar.gz`, which is stored on `pihole.home` and fetched at boot. This means the service survives reboots and PXE re-imaging without manual intervention.

### Network Ports

| Port | Host | Service |
|---|---|---|
| `8088` | `infra-pi-01` | Kanban board & API |
| `8095` | `sandbox.home` | Live prototype server |
| `443` | `pihole.home` | Caddy TLS ingress |

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### SSH Artifact Transfer

Sandbox deployment uses SSH with `tar --exclude=.git` to transfer project artifacts. The `.git` directory is excluded to keep transfers lean—only working files and build artifacts are sent to the sandbox for preview serving.

### DNS & TLS Flow

1. User hits `http://kanban.home`.
2. Pi-hole split-DNS resolves and issues a `302` redirect.
3. Browser lands on `https://maynard-homelab.dev`.
4. Caddy serves the wildcard TLS cert obtained via Cloudflare DNS-01 challenge.

This keeps TLS termination centralized at the ingress layer while the Kanban runner itself runs plain HTTP on `:8088`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **Kanban** | Visual workflow board with columns representing task states (e.g., To Do, In Progress, Done) |
| **LLM** | Large Language Model — AI model used for code generation and design reasoning |
| **API** | Application Programming Interface — REST endpoints for programmatic control |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and command execution |
| **IaC** | Infrastructure as Code — managing servers via declarative config files (Ansible) |
| **SSD** | Solid State Drive — persistent storage medium (here, USB mSATA) |
| **Caddy** | Web server that automates TLS certificate management and reverse proxying |
| **DNS-01** | ACME challenge type proving domain ownership via DNS TXT records |
| **srcdoc** | HTML attribute for embedding inline HTML content in an iframe |
| **REST** | Representational State Transfer

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:51 AM EST.*
