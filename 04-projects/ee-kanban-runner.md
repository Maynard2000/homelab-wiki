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

The **📁 Projects & Archives** panel provides timestamped archive snapshots. Archiving captures tasks, artifacts, and the full Git repo into `archive/<ID>_<TS>/`. Restoration reverses this, bringing any snapshot back into the active workspace. Archives can be permanently deleted via the API.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This isolates runtime execution from the control plane, keeping the Kanban host stable.

### Storage Layout

| Path | Content |
|---|---|
| `/opt/ee-kanban-runner` | Application code (OpenRC) |
| `/mnt/telemetry-data/kanban` | Persistent SSD root |
| `projects/<PROJECT_ID>` | Per-project Git repos |
| `archive/<ID>_<TS>/` | Timestamped snapshots |
| `/mnt/ssd/ee-sandbox/` | Sandbox staging (remote) |

## Deployment & Wiring

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on the diskless Alpine PXE host `infra-pi-01`. Because the node boots stateless, persistence is achieved through the `infra-pi-01.apkovl.tar.gz` overlay archive stored on `pihole.home`. All mutable state (board JSON, config, archives, Git repos) is written to the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`, surviving reboots and PXE re-imaging.

### Port & DNS Map

| Service | Port | DNS Name |
|---|---|---|
| Kanban API & UI | `8088` | `kanban.home` → `infra-pi-01` |
| Sandbox Preview | `8095` | `sandbox.home` |
| DNS & TLS | `443` | `pihole.home` (Caddy) |

TLS is handled by **Caddy** on `pihole.home` using a **Cloudflare DNS-01 wildcard** certificate for `maynard-homelab.dev`. The `302` redirect from `http://kanban.home` routes traffic to the wildcard domain.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook syncs the latest application code to `/opt/ee-kanban-runner` and restarts the `ee-kanban` OpenRC service. No manual SSH is required for routine deployments.

### Sandbox Sync Mechanism

Project artifacts are transferred to `sandbox.home` over SSH using `tar --exclude=.git`, ensuring only runtime files are staged. The sandbox server restarts automatically after sync, serving the latest prototype on `:8095` without interrupting the control plane.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets spec in realistic conditions. |
| **PVT** | *Production Validation Test* — Final phase validating the design at manufacturing scale. |
| **Kanban** | A visual workflow board (columns like To Do, In Progress, Done) for tracking tasks. |
| **TDD** | *Test-Driven Development* — Writing unit tests before (or alongside) implementation code. |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) used for code generation and reasoning. |
| **OpenRC** | A lightweight init system used by Alpine Linux to manage services. |
| **PXE** | *Preboot Execution Environment* — Booting a machine over the network without a local OS. |
| **apkovl** | Alpine Linux overlay archive — a tarball preserving config across stateless boots. |
| **mSATA** | A compact SATA form factor for SSDs, often used in embedded/Pi projects. |
| **DNS** | *Domain Name System* — Translates human-readable hostnames to IP addresses. |
| **TLS** | *Transport Layer Security* — Encrypts HTTP traffic (HTTPS). |
| **DNS-01** | A certificate validation method proving domain ownership via DNS records. |
| **Caddy** | A web server that automates TLS certificate provisioning and renewal. |
| **IaC** | *Infrastructure as Code* — Managing servers

---
*Curated by Raphael from Git + RAG on 2026-12-15 09:13 AM EST.*
