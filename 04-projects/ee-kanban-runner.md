# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE [Kanban](/glossary#kanban) + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **[EVT](/glossary#evt)**, **[DVT](/glossary#dvt)**, and **[PVT](/glossary#pvt)** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the [LLM](/06-learning/how-rag-works) reasons about system structure.
2. **[Gate](/glossary#gate)** — A validation checkpoint that must pass before implementation begins.
3. **[Atomic Dev](/glossary#atomic-dev) Decomposition** — Breaks approved work into isolated, individually testable units.

Each decomposed task undergoes per-function unit tests and a behavioral sandbox QA layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is LLM-agnostic, accepting any OpenAI-compatible endpoint for portability across cloud and local inference backends.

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

The runner exposes a REST [API](/glossary#api) for project lifecycle management and real-time preview:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart preview |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides full lifecycle control. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls them back into the active workspace. Deletion is permanent.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during atomic development tasks.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` via `POST /api/project/deploy-sandbox` and restarts the detached preview HTTP server on `:8095`. This isolates runtime execution from the control plane while keeping artifacts accessible.

### Persistence & Diskless Boot

Because `infra-pi-01` boots diskless via Alpine PXE, all stateful data is persisted through the `apkovl` overlay mechanism. The `infra-pi-01.apkovl.tar.gz` archive is hosted on `pihole.home` and pulled at boot time. This ensures the Kanban board, project repos, and configuration survive reboots without local storage.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP/HTTPS |
| Sandbox preview | `8095` | HTTP |
| Caddy (TLS ingress) | `443` | HTTPS |

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles service restarts, file syncs, and configuration updates across both the control plane (`infra-pi-01`) and the staging plane (`sandbox.home`).

### Service Management

The `ee-kanban` service runs under **OpenRC** (Alpine Linux init system), not systemd. Management commands:

```bash
rc-service ee-kanban start
rc-service ee-kanban stop
rc-service ee-kanban restart
rc-service ee-kanban status
```

The service binary lives at `/opt/ee-kanban-runner` and reads its configuration from `config.json` in the same directory.

### SSH Artifact Transfer

Sandbox deployments use SSH-based `tar` piping to transfer project artifacts:

```bash
tar --exclude=.git -czf - <project_files> | ssh sandbox.home "tar -xzf - -C /mnt/ssd/ee-sandbox/<PROJECT_ID>"
```

This excludes Git history to reduce transfer size while preserving all runtime artifacts needed for live preview.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — second phase confirming the design meets specifications |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual workflow management method using boards and cards to track task states |
| **LLM** | Large Language Model — AI model used for architectural reasoning and code generation |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **apkovl** | Alpine Package Overlay — tarball preserving state across diskless boots |
| **REST API** | Representational State Transfer Application Programming Interface — HTTP-based API for programmatic control |
| **TLS** | Transport Layer Security — cryptographic protocol for HTTPS encryption |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definitions |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **mSATA** | mini-SATA — compact SSD form factor used for persistent storage |
| **Caddy** | Web server with automatic HTTPS, used here for TLS termination and reverse proxy |
| **srcdoc** | HTML iframe attribute allowing inline HTML content rendering without external files |

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:26 PM EST.*
