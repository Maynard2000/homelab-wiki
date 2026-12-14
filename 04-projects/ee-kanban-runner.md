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
│  Live prototype HTTP server                     │
│  Artifacts in /mnt/ssd/ee-sandbox/<PROJECT_ID>  │
└───────────────────────────────────────────────────┘
```

**Ingress** is handled by `pihole.home` via split-DNS: `http://kanban.home` issues a `302` redirect to `https://maynard-homelab.dev`, where Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate.

## Configuration & Components

### Control Plane (`infra-pi-01.home`)

| Component | Path / Detail |
|-----------|---------------|
| App root | `/opt/ee-kanban-runner` |
| Board state | `.board_state.json` |
| Config | `config.json` |
| Archives | `archive/` |
| Git repos | `projects/<PROJECT_ID>` |
| Persistent storage | USB mSATA SSD at `/mnt/telemetry-data/kanban` |
| Service manager | OpenRC (`ee-kanban`) |

The service persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` hosted on `pihole.home`. All board state, project repos, and archive snapshots live on the USB mSATA SSD, surviving reboots and PXE re-imaging.

### Staging Plane (`sandbox.home`)

Receives project artifacts over SSH using `tar --exclude=.git` into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. Serves live prototypes on port `8095` via a detached HTTP server.

### Key API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/projects` | GET | List active projects & archives |
| `/api/project/archive` | POST | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | POST | Restore from archive snapshot |
| `/api/project/archive/delete` | POST | Permanently remove archive |
| `/api/project/deploy-sandbox` | POST | Sync files to sandbox, restart preview |

### UI Features

- **Multi-Project & Archive Manager** (`📁 Projects & Archives`): Full lifecycle management of project snapshots with timestamped archive directories (`archive/<ID>_<TS>/`).
- **Real-Time Live Preview** (`🖥️ Live Preview`): Docked split-pane drawer with live local browser `srcdoc` rendering, `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches.
- **Sandbox Deployment** (`🚀 Sandbox`): One-click sync to `sandbox.home` with automatic preview server restart.

## Deployment & Wiring

### Ports & Services

| Host | Port | Role |
|------|------|------|
| `infra-pi-01.home` | `8088` | Kanban board & API |
| `sandbox.home` | `8095` | Live prototype server |
| `pihole.home` | `80/443` | DNS + redirect ingress |

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. It starts from `/opt/ee-kanban-runner` and is configured to survive Alpine PXE reboots through the `apkovl` overlay mechanism.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the application code to `/opt/ee-kanban-runner` and restarting the OpenRC service. The sandbox deployment is triggered from within the Kanban UI via the `/api/project/deploy-sandbox` endpoint, which SSHes to `sandbox.home` and syncs project files using `tar`.

### Persistence Strategy

| Layer | Mechanism |
|-------|-----------|
| OS boot | Alpine PXE + `apkovl` overlay |
| App state | USB mSATA SSD (`/mnt/telemetry-data/kanban`) |
| Sandbox artifacts | SSD (`/mnt/ssd/ee-sandbox/`) |
| TLS certs | Cloudflare DNS-01 wildcard via Caddy |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — second phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **Kanban** | Visual workflow board with columns representing task states |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **apkovl** | Alpine Package Overlay — tarball preserving config across PXE reboots |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **SSH** | Secure Shell — encrypted remote command/file-transfer protocol |
| **API** | Application Programming Interface — HTTP endpoints for programmatic access |
| **QA** | Quality Assurance — automated testing/validation layer |
| **DNS-01** | DNS-based certificate validation challenge used by Let's Encrypt/Cloudflare |

---
*Curated by Raphael from Git + RAG on 2026-12-14 10:11 AM EST.*
