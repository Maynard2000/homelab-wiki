# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE [Kanban](/glossary#kanban) + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **[EVT](/glossary#evt)**, **[DVT](/glossary#dvt)**, and **[PVT](/glossary#pvt)** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the [LLM](/06-learning/how-rag-works) reasons about system structure.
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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home`, issuing a `302` redirect to `https://maynard-homelab.dev` (Cloudflare DNS-01 wildcard TLS in Caddy).

## Configuration & Components

### Key Features & API Endpoints

The runner exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove an archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart server |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides timestamped archive snapshots into `archive/<ID>_<TS>/`, with full restore capability back into the active workspace. Archives capture tasks, artifacts, and the per-project Git repo in one atomic snapshot.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` via SSH and restarts the detached preview HTTP server on `:8095`, enabling remote staging and prototype validation outside the control plane.

### Persistence & Diskless Boot

Because `infra-pi-01` boots diskless via Alpine PXE, all stateful data is persisted on the USB mSATA SSD. The `apkovl` overlay tarball (`infra-pi-01.apkovl.tar.gz`) is stored on `pihole.home` and pulled at boot, ensuring the OpenRC service definition and any OS-level customizations survive reboots. The Kanban application directory at `/opt/ee-kanban-runner` and all project data at `/mnt/telemetry-data/kanban` remain intact across PXE cycles.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP/HTTPS |
| Sandbox preview | `8095` | HTTP |
| Caddy (TLS ingress) | `443` | HTTPS |

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. To manage it:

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

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service. The `deploy-ee-kanban.yml` playbook lives in the `homelab-iac` repo alongside inventory definitions for all homelab hosts.

### Sandbox SSH Sync

Sandbox deployment uses SSH-based `tar` piping to transfer project artifacts:

```bash
tar --exclude=.git -czf - <project_files> | ssh sandbox.home \
  "mkdir -p /mnt/ssd/ee-sandbox/<PROJECT_ID> && tar -xzf - -C /mnt/ssd/ee-sandbox/<PROJECT_ID>"
```

After extraction, the preview HTTP server on `sandbox.home:8095` is restarted to serve the latest artifacts.

### Monitoring Integration

The `lab-runner/metrics_ring.py` script collects GPU load, power draw (via INA3221 I2C sensors), and thermal zone temperatures from `/sys/class/thermal/thermal_zone*/temp`, feeding metrics into the homelab monitoring stack. This is relevant for tracking resource utilization during AI inference workloads on the runner hardware.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to validate design intent |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase verifying manufacturing readiness |
| **Kanban** | Visual workflow management method using boards and cards to track task states |
| **LLM** | Large Language Model — AI model used for code generation and design reasoning |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **apkovl** | Alpine Package Overlay — tarball preserving OS customizations across PXE boots |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **TLS** | Transport Layer Security — cryptographic protocol for HTTPS encryption |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **IaC** | Infrastructure as Code — managing infrastructure via declarative config files |
| **REST API** | Representational State Transfer Application Programming Interface — HTTP-based API style |
| **Git** | Distributed version control system for tracking code changes |
| **QA** | Quality Assurance — systematic testing to verify correctness before promotion |
| **INA3221** | I2C power monitor chip used for measuring voltage and current draw |
| **mSATA** | Mini-SATA form factor SSD used for persistent storage on compact hardware |

---
*Curated by Raphael from Git + RAG on 2026-12-21 03:17 PM EST.*
