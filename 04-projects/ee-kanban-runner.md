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

**Ingress** is handled by `pihole.home`: `http://kanban.home` issues a `302` redirect to `https://maynard-homelab.dev`, which terminates Cloudflare DNS-01 wildcard TLS in Caddy.

## Configuration & Components

### Key Features & API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | GET | List active projects & archives |
| `/api/project/archive` | POST | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | POST | Restore from archive snapshot |
| `/api/project/archive/delete` | POST | Permanently remove archive |
| `/api/project/deploy-sandbox` | POST | Sync files to sandbox, restart |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle management. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls those back into the active workspace. Deletion is permanent—no trash bin.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase without leaving the Kanban board.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This provides a remote, shareable URL for stakeholders to review prototypes running on actual hardware-adjacent infrastructure.

### Storage Layout

| Path | Contents |
|---|---|
| `/opt/ee-kanban-runner` | Application code (OpenRC) |
| `/mnt/telemetry-data/kanban` | Board state, config, repos |
| `/mnt/ssd/ee-sandbox/<ID>` | Deployed sandbox artifacts |

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Because the Pi boots diskless via Alpine PXE, the service definition and application code survive reboots through the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. This means any change to the runner must be baked into the apkovl or pushed via the deploy playbook.

### Deploying Updates

Updates are pushed via Ansible from the homelab-iac repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest application code to `/opt/ee-kanban-runner` and restarting the OpenRC service. The sandbox plane receives artifacts on-demand via the deploy-sandbox API endpoint rather than through the playbook.

### SSH Artifact Sync

Project artifacts move from control to staging via SSH using `tar --exclude=.git` piped to `sandbox.home`. The `.git` directory is excluded to keep sandbox payloads lean—only working files and build artifacts are transferred. The sandbox server is restarted in detached mode after each sync.

### DNS & TLS Flow

1. User navigates to `http://kanban.home`
2. `pihole.home` split-DNS resolves and issues `302` → `https://maynard-homelab.dev`
3. Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate
4. Request proxies to `infra-pi-01.home:8088`

This keeps certificate management centralized and avoids per-service cert provisioning.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming the design meets specs under real conditions |
| **PVT** | Production Validation Test — final phase validating the design at manufacturing scale |
| **Kanban** | Visual task management board with columns representing workflow stages |
| **TDD** | Test-Driven Development — writing tests before code to enforce correctness |
| **LLM** | Large Language Model — AI model used for architectural reasoning and code generation |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **apkovl** | Alpine Package Overlay — tarball preserving packages/config across PXE reboots |
| **mSATA** | Mini-SATA SSD form factor used for persistent USB-attached storage |
| **DNS-01** | ACME challenge type proving domain control via DNS record for TLS certs |
| **Caddy** | Web server handling TLS termination and reverse proxying |
| **srcdoc** | HTML iframe attribute for inline document rendering without a separate URL |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **API** | Application Programming Interface — HTTP endpoints for programmatic interaction |
| **Ansible** | Automation tool for configuring and deploying services via playbooks |

---
*Curated by Raphael from Git + RAG on 2026-12-15 02:49 AM EST.*
