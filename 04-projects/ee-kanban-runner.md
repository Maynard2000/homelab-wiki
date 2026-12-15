# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE Kanban + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **EVT**, **DVT**, and **PVT** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the LLM reasons about system structure.
2. **Gate** — A validation checkpoint that must pass before implementation begins.
3. **Atomic Dev Decomposition** — Breaks approved work into isolated, individually testable units.

Each decomposed task undergoes **per-function unit tests** and a **behavioral sandbox QA** layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is LLM-agnostic, accepting any OpenAI-compatible endpoint for portability across cloud and local inference backends.

### Homelab Architecture (Split Control vs. Execution)

The platform separates responsibilities across two planes with DNS-level ingress:

```
┌───────────────────────────────────────────────────┐
│  Browser (Kanban UI via kanban.home)              │
│  Board view, task cards, sandbox QA, preview      │
└────────────────────┬──────────────────────────────┘
                     │ HTTPS (Cloudflare TLS)
                     ▼
┌───────────────────────────────────────────────────┐
│  Control Plane & Repo Host                        │
│  `infra-pi-01.home` (`:8088`)                    │
│  Kanban board, API, per-project Git repos        │
│  OpenRC service from /opt/ee-kanban-runner       │
│  State on USB mSATA SSD                          │
└────────────────────┬──────────────────────────────┘
                     │ SSH (tar sync)
                     ▼
┌───────────────────────────────────────────────────┐
│  Staging & Runtime Plane                         │
│  `sandbox.home` (`:8095`)                       │
│  Live prototype preview, detached HTTP server   │
│  Artifacts at /mnt/ssd/ee-sandbox/<PROJECT_ID>  │
└───────────────────────────────────────────────────┘
```

**Ingress** is handled by `pihole.home` via split-DNS: `http://kanban.home` issues a `302` redirect to `https://maynard-homelab.dev`, where Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate.

## Configuration & Components

### Control Plane (`infra-pi-01.home`)

The control plane runs as an **OpenRC** service (`ee-kanban`) from `/opt/ee-kanban-runner`. Because `infra-pi-01` boots diskless via Alpine PXE, the service definition and all persistent state survive reboots through two mechanisms:

| Item | Path / Mechanism |
|---|---|
| Service binary | `/opt/ee-kanban-runner` |
| Board state | `/mnt/telemetry-data/kanban/.board_state.json` |
| Config | `/mnt/telemetry-data/kanban/config.json` |
| Archives | `/mnt/telemetry-data/kanban/archive/` |
| Per-project Git repos | `/mnt/telemetry-data/kanban/projects/<PROJECT_ID>` |
| PXE persistence | `infra-pi-01.apkovl.tar.gz` on `pihole.home` |

All state lives on the **USB mSATA SSD** mounted at `/mnt/telemetry-data/kanban`, ensuring data survives PXE re-provisions.

### Staging Plane (`sandbox.home`)

The sandbox receives project artifacts over SSH using `tar --exclude=.git` and unpacks them into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. A detached HTTP server on port `8095` serves live prototypes for browser-based QA.

### Key Features & API Endpoints

| Feature | Endpoint |
|---|---|
| List projects & archives | `GET /api/projects` |
| Archive snapshot | `POST /api/project/archive` |
| Restore from archive | `POST /api/project/restore` |
| Delete archive | `POST /api/project/archive/delete` |
| Deploy to sandbox | `POST /api/project/deploy-sandbox` |

The **Multi-Project & Archive Manager** (`📁 Projects & Archives`) snapshots tasks, artifacts, and Git repos into timestamped directories under `archive/<ID>_<TS>/`. The **Real-Time Live Preview** (`🖥️ Live Preview`) provides a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches. The **Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`.

## Deployment & Wiring

### Ports & Services

| Host | Port | Role |
|---|---|---|
| `infra-pi-01.home` | `8088` | Kanban board & API |
| `sandbox.home` | `8095` | Live prototype preview |
| `pihole.home` | `80/443` | DNS redirect & TLS ingress |

### Service Management

The `ee-kanban` service runs under **OpenRC** (not systemd, as `infra-pi-01` runs Alpine Linux). It is registered via the `apkovl` overlay tarball stored on `pihole.home`, which is fetched at every PXE boot.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Sandbox Sync Mechanism

Project deployment to the sandbox uses SSH-based `tar` sync (excluding `.git` directories) to transfer artifacts to `/mnt/ssd/ee-sandbox/<PROJECT_ID>`, then restarts the detached HTTP server on port `8095`. This keeps the sandbox lightweight—no Git daemon or container runtime required.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability and reliability |
| **PVT** | Production Validation Test — final phase validating production-line readiness |
| **Kanban** | Visual task management board with columns representing workflow stages |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **OpenRC** | Init system used by Alpine Linux (alternative to systemd) |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **apkovl** | Alpine Package Overlay — tarball preserving packages/config across PXE boots |
| **DNS-01** | ACME challenge type proving domain ownership via DNS TXT records |
| **Caddy** | Web server handling automatic TLS certificate management |
| **IaC** | Infrastructure as Code — managing servers through declarative config files |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **API** | Application Programming Interface — HTTP endpoints for programmatic access |
| **srcdoc** | HTML attribute embedding inline document content in an iframe |
| **QA** | Quality Assurance — automated testing and validation layer |

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:54 PM EST.*
