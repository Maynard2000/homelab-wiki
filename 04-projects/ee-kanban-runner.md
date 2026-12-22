# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE [Kanban](/glossary#kanban) + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **[EVT](/glossary#evt)**, **[DVT](/glossary#dvt)**, and **[PVT](/glossary#pvt)** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the [LLM](/06-learning/how-rag-works) reasons about system structure.
2. **Gate** — A validation checkpoint that must pass before implementation begins.
3. **[Atomic Dev](/glossary#atomic-dev) Decomposition** — Breaks approved work into isolated, individually testable units.

Each decomposed task undergoes **per-function unit tests** and a **behavioral sandbox QA** layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is LLM-agnostic, accepting any OpenAI-compatible endpoint for portability across cloud and local inference backends.

### Homelab Architecture (Split Control vs. Execution)

The platform separates responsibilities across two planes with DNS-level ingress:

| Plane | Host | Role |
|---|---|---|
| Control & Repo | `infra-pi-01` (`:8088`) | Kanban board, API, Git repos |
| Staging & Runtime | `sandbox.home` (`:8095`) | Live prototype serving |
| Ingress & DNS | `pihole.home` | Split-DNS redirect, TLS |

**Control Plane & Repo Host** (`infra-pi-01.home:8088`) runs as an OpenRC service (`ee-kanban`) from `/opt/ee-kanban-runner`. It persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Board state (`.board_state.json`), config (`config.json`), archives (`archive/`), and per-project Git repos (`projects/<PROJECT_ID>`) live on the persistent USB mSATA SSD at `/mnt/telemetry-data/kanban`.

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, secured by a Cloudflare DNS-01 wildcard TLS certificate managed in Caddy.

## Configuration & Components

### Key Features & API Endpoints

The runner exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart preview |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides full snapshot-and-restore semantics. Archiving captures tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoration reverses this, bringing any snapshot back into the active workspace. Deletion is permanent.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` via `POST /api/project/deploy-sandbox` and restarts the detached preview HTTP server on `:8095`, enabling remote staging and stakeholder review without touching the control plane.

### Persistence & Diskless Boot

Because `infra-pi-01` boots diskless via Alpine PXE, all stateful data is persisted on the USB mSATA SSD. The `apkovl` overlay archive (`infra-pi-01.apkovl.tar.gz`) is stored on `pihole.home` and pulled at boot time, ensuring the OpenRC service configuration and any system-level customizations survive a reboot. The Kanban working directory at `/mnt/telemetry-data/kanban` holds all project data independently of the OS image.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP/HTTPS |
| Sandbox preview | `8095` | HTTP |
| Caddy reverse proxy | `443` | HTTPS (TLS) |

The Kanban board is accessed externally via `https://maynard-homelab.dev` through Caddy's reverse proxy. Internally, `infra-pi-01` listens on `:8088` and `sandbox.home` on `:8095`. Pi-hole handles DNS resolution for `kanban.home` and `sandbox.home` within the homelab zone.

### Service Management

The EE Kanban runner runs as an **OpenRC** service named `ee-kanban` on Alpine Linux. The service binary and working directory reside at `/opt/ee-kanban-runner`. To manage the service:

```bash
rc-service ee-kanban start
rc-service ee-kanban stop
rc-service ee-kanban restart
```

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarting the OpenRC service. The inventory file (`inventory.ini`) defines host variables for `infra-pi-01`, `sandbox.home`, and any other targets in the deployment topology.

### Sandbox SSH Sync

Project deployment to the sandbox uses SSH-based `tar` piping:

```bash
tar --exclude=.git -czf - <project_files> | ssh sandbox.home "tar -xzf - -C /mnt/ssd/ee-sandbox/<PROJECT_ID>"
```

This excludes Git history to minimize transfer size while preserving all build artifacts and source files needed for live preview rendering.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — second phase confirming the design meets specs under real conditions |
| **PVT** | Production Validation Test — final phase validating the design at manufacturing scale |
| **Kanban** | Visual workflow management method using boards and cards to track task state |
| **LLM** | Large Language Model — AI model (e.g., GPT, Llama) used for reasoning and code generation |
| **PXE** | Preboot Execution Environment — network boot protocol allowing diskless OS startup |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **apkovl** | Alpine Package Overlay — archive preserving customizations across diskless boots |
| **mSATA** | Mini-SATA — compact SSD form factor used for persistent storage on embedded boards |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — cryptographic protocol encrypting HTTP traffic (HTTPS) |
| **Caddy** | Web server with automatic HTTPS, used here as a reverse proxy with TLS termination |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configs |
| **Ansible** | Automation tool for configuration management and application deployment |
| **REST API** | Representational State Transfer Application Programming Interface — HTTP-based interface for software communication |
| **srcdoc** | HTML iframe attribute allowing inline HTML content rendering

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:54 AM EST.*
