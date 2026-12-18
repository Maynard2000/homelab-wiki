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
| List Projects | `GET /api/projects` | Active projects + archives |
| Archive | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore | `POST /api/project/restore` | Restore from snapshot |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle management. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls them back into the active workspace. Deletion is permanent.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This isolates runtime execution from the control plane, preventing board-state corruption from prototype code.

### Persistence & Diskless Boot Strategy

Because `infra-pi-01` boots diskless via Alpine PXE, all mutable state is stored on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`. The `apkovl` overlay archive (`infra-pi-01.apkovl.tar.gz`) is served by `pihole.home` and captures the OpenRC service definition and any package customizations. On every boot, the overlay is applied, the `ee-kanban` service starts, and the board reads its state from persistent storage.

## Deployment & Wiring

### Ports & Network Map

| Service | Port | Protocol |
|---|---|---|
| Kanban API & UI | `8088` | HTTP |
| Sandbox Preview | `8095` | HTTP |
| Caddy TLS Proxy | `443` | HTTPS |

### Service Management

The `ee-kanban` service runs under **OpenRC** (not systemd), consistent with the Alpine Linux base on `infra-pi-01`. The service binary lives at `/opt/ee-kanban-runner` and is registered via the `apkovl` overlay.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and verifying the API is responsive.

### Sandbox Artifact Transfer

Sandbox deployment uses SSH-based `tar` transfer:

```bash
tar --exclude=.git -czf - <project_files> | ssh sandbox.home \
  "mkdir -p /mnt/ssd/ee-sandbox/<PROJECT_ID> && tar -xzf - -C /mnt/ssd/ee-sandbox/<PROJECT_ID>"
```

The `.git` directory is excluded to keep sandbox payloads lean. The preview HTTP server on `sandbox.home:8095` is restarted in detached mode after each sync.

### Hardware Telemetry Integration

The `metrics_ring.py` script in the `lab-runner` directory collects GPU utilization, power draw (via INA3221 I²C sensors), and thermal zone temperatures from `/sys` filesystem nodes. This data feeds into the homelab monitoring stack, providing hardware health context alongside the Kanban workflow.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual workflow board with columns representing task states |
| **LLM** | Large Language Model — AI model used for task decomposition |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **apkovl** | Alpine Package Overlay — archive capturing customizations for diskless boots |
| **mSATA** | Mini-SATA — compact SSD form factor used for persistent storage |
| **IaC** | Infrastructure as Code — managing servers via declarative configs (Ansible) |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS connections |
| **DNS-01** | DNS-based challenge method for issuing wildcard TLS certificates |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **INA3221** | Texas Instruments I²C power monitor chip for measuring voltage/current |
| **srcdoc** | HTML attribute for embedding inline HTML content in an iframe |
| **API** | Application Programming Interface — HTTP endpoints for programmatic access |
| **GPU** | Graphics Processing Unit — parallel compute hardware for AI inference |

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:50 PM EST.*
