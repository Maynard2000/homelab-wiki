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
| List Projects | `GET /api/projects` | Active + archive snapshots |
| Archive | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore | `POST /api/project/restore` | Restore from archive |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

### Multi-Project & Archive Manager (`📁 Projects & Archives`)

The archive system creates timestamped snapshots of tasks, artifacts, and Git repos into `archive/<ID>_<TS>/`. Restoring pulls these back into the active workspace. Archives can be permanently deleted via the API.

### Real-Time Live Preview (`🖥️ Live Preview`)

A docked split-pane drawer provides live local browser `srcdoc` rendering with a `</> Code` toggle and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic decomposition phase.

### Sandbox Deployment (`🚀 Sandbox`)

The `POST /api/project/deploy-sandbox` endpoint syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to avoid pushing repository history to the staging plane.

### Hardware Telemetry Integration

The `metrics_ring.py` runner collects GPU utilization, power draw (via INA3221 I²C sensors), and thermal zone temperatures from `/sys/class/thermal/thermal_zone*/temp`. This feeds hardware monitoring dashboards alongside the Kanban workflow, enabling thermal-aware build scheduling on edge devices like the AGX Orin.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| Kanban Board & API | `8088` | HTTP |
| Sandbox Preview | `8095` | HTTP |
| Caddy Ingress | `443` | HTTPS |

### Persistence & Boot

The `infra-pi-01` node boots diskless via Alpine PXE. The `infra-pi-01.apkovl.tar.gz` overlay archive (hosted on `pihole.home`) restores the OpenRC `ee-kanban` service definition and all runtime dependencies on each boot. All mutable state lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`, surviving PXE re-provisions.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles service restarts, file syncs, and configuration reloads across both the control plane and staging plane.

### SSH Artifact Transfer

Sandbox deployments use SSH-based `tar` piping:

```bash
tar --exclude=.git -czf - -C /mnt/telemetry-data/kanban/projects/<ID> . | \
  ssh sandbox.home "mkdir -p /mnt/ssd/ee-sandbox/<ID> && tar -xzf - -C /mnt/ssd/ee-sandbox/<ID>"
```

This excludes Git history to minimize transfer size while preserving all build artifacts and source files needed for live preview.

### TLS & DNS Routing

Caddy on the ingress layer terminates TLS using a Cloudflare DNS-01 wildcard certificate for `*.maynard-homelab.dev`. The `kanban.home` hostname resolves via Pi-hole split-DNS and issues a `302` redirect to the public-facing HTTPS endpoint.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — second phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual workflow board with columns representing task states |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Init system used by Alpine Linux for service management |
| **APKOVl** | Alpine Package Keep Over — overlay archive persisting config across PXE boots |
| **mSATA** | Mini-SATA SSD form factor used for persistent storage |
| **IaC** | Infrastructure as Code — managing servers via declarative configs (Ansible) |
| **DNS-01** | ACME challenge type proving domain ownership via DNS record |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS |
| **INA3221** | I²C power monitor chip measuring voltage/current on rails |
| **GPU** | Graphics Processing Unit — parallel compute hardware |
| **AGX Orin** | NVIDIA embedded AI computer module used in edge deployments |
| **SSH** | Secure Shell — encrypted remote command/file transfer protocol |
| **Caddy** | Web server handling TLS termination and reverse proxying |
| **Pi-hole** | Network-level ad blocker doubling as DNS server for split-horizon routing |

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:55 AM EST.*
