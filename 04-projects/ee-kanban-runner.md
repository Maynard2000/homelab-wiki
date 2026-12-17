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

| Feature | Endpoint | Purpose |
|---|---|---|
| List Projects | `GET /api/projects` | Active + archived snapshots |
| Archive | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore | `POST /api/project/restore` | Restore from archive |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle management. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls those back into the active workspace. Deletion is permanent.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during atomic dev decomposition without leaving the Kanban board.

### Sandbox Deployment

The **🚀 Sandbox** button (`POST /api/project/deploy-sandbox`) syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to keep the staging copy lean.

### Persistence & Diskless Boot

Because `infra-pi-01` boots diskless via Alpine PXE, all mutable state is stored on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`. The `apkovl` overlay tarball (`infra-pi-01.apkovl.tar.gz`) is served by `pihole.home` and captures the OpenRC service registration and any package-level customizations across reboots.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP/HTTPS |
| Sandbox preview | `8095` | HTTP |
| Caddy (TLS ingress) | `443` | HTTPS |

### Service Management

The Kanban runner is managed as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. It starts from `/opt/ee-kanban-runner` and is registered via the `apkovl` overlay so it survives PXE re-provisioning.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service. The sandbox staging plane receives artifacts on-demand through the Kanban UI's deploy button rather than through Ansible, keeping the two planes decoupled.

### SSH Artifact Transfer

Sandbox deployment uses SSH to push tarballs:

```bash
tar --exclude=.git -czf - <project_files> | ssh sandbox.home \
  "mkdir -p /mnt/ssd/ee-sandbox/<PROJECT_ID> && tar -xzf - -C /mnt/ssd/ee-sandbox/<PROJECT_ID>"
```

After extraction, the detached HTTP server on `sandbox.home:8095` is restarted to serve the updated prototype.

### TLS & DNS Flow

1. `pihole.home` resolves `kanban.home` via split-DNS.
2. A `302` redirect sends traffic to `https://maynard-homelab.dev`.
3. Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate.
4. Requests proxy to `infra-pi-01.home:8088` for the Kanban API and UI.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets spec in realistic conditions. |
| **PVT** | *Production Validation Test* — Final phase validating the design at production scale. |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) used for task decomposition. |
| **API** | *Application Programming Interface* — HTTP endpoints the Kanban board exposes. |
| **PXE** | *Preboot Execution Environment* — Network boot protocol used by `infra-pi-01`. |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management. |
| **apkovl** | Alpine Package Overlay — A tarball capturing customizations for diskless boots. |
| **mSATA** | Mini-SATA — Compact SSD form factor used for persistent storage. |
| **SSH** | *Secure Shell* — Encrypted protocol for remote file transfer and commands. |
| **TLS** | *Transport Layer Security* — Encryption protocol for HTTPS traffic. |
| **DNS** | *Domain Name System* — Resolves hostnames to IP addresses. |
| **Split-DNS** | DNS configuration that resolves internal hostnames differently from public ones. |
| **IaC** | *Infrastructure as Code* — Managing infrastructure via declarative code (Ansible). |
| **Kanban** | Visual workflow board tracking tasks through stages (to-do, in-progress, done). |
| **QA** | *Quality

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:09 AM EST.*
