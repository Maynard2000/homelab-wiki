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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home`, issuing a `302` redirect to `https://maynard-homelab.dev` with Cloudflare DNS-01 wildcard TLS managed by Caddy.

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Purpose |
|---|---|---|
| List Projects | `GET /api/projects` | Active projects + archives |
| Archive | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore | `POST /api/project/restore` | Restore from snapshot |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides full lifecycle management. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls them back into the active workspace. Archives can be permanently deleted when no longer needed.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback as the AI generates or modifies prototype code.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` via the deploy endpoint and restarts the detached preview HTTP server on `:8095`, making prototypes accessible from any device on the network.

### Persistence & Diskless Boot Strategy

Because `infra-pi-01` boots diskless via Alpine PXE, all mutable state must survive reboots. The `infra-pi-01.apkovl.tar.gz` overlay archive, hosted on `pihole.home`, captures the OpenRC service definition and any boot-time configuration. The actual project data lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`, which persists independently of the PXE boot cycle. This means a full OS reinstall or PXE re-image only requires restoring the `.apkovl.tar.gz` — project data remains untouched on the SSD.

## Deployment & Wiring

### Ports & Services

| Service | Port | Host |
|---|---|---|
| Kanban API + UI | `8088` | `infra-pi-01` |
| Sandbox Preview | `8095` | `sandbox.home` |
| DNS / Redirect | `80/443` | `pihole.home` |

The Kanban service runs under OpenRC (not systemd) as the `ee-kanban` service unit. On `sandbox.home`, the preview server is a detached HTTP process restarted on each deploy.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarting the OpenRC service. The `deploy-ee-kanban.yml` playbook is the single command needed to roll out changes — no manual SSH or file copying required.

### Sandbox Deploy Flow

When you trigger `POST /api/project/deploy-sandbox`, the runner:

1. Archives the project directory via `tar --exclude=.git`.
2. Transfers the archive to `sandbox.home` over SSH.
3. Extracts into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. Restarts the preview HTTP server on port `8095`.

This flow ensures the `.git` directory never leaves the control plane, keeping repo history isolated while still delivering working prototypes to the staging environment.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **LLM** | Large Language Model — AI model used for code generation and task decomposition |
| **API** | Application Programming Interface — HTTP endpoints the Kanban board exposes |
| **PXE** | Preboot Execution Environment — network boot protocol used by `infra-pi-01` |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **DNS** | Domain Name System — resolves hostnames like `kanban.home` to IP addresses |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS connections |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and command execution |
| **IaC** | Infrastructure as Code — managing homelab config via version-controlled files |
| **QA** | Quality Assurance — automated testing layer validating AI-generated code |
| **SSD** | Solid State Drive — persistent storage medium (USB mSATA on `infra-pi-01`) |
| **UI** | User Interface — the visual Kanban board and preview drawer |
| **HTTP** | HyperText Transfer Protocol — protocol serving the Kanban UI and sandbox previews |
| **`.apkovl.tar.gz`** | Alpine package overlay archive — captures boot-time config for diskless PXE persistence |
| **`srcdoc`** | HTML attribute enabling inline iframe rendering without a separate server request |

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:52 AM EST.*
