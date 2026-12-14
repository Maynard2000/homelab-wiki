# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE Kanban + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning EVT, DVT, and PVT phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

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
│  Artifacts at /mnt/ssd/ee-sandbox/<PROJECT_ID>  │
└───────────────────────────────────────────────────┘
```

**Ingress** is handled by `pihole.home` via split-DNS: `http://kanban.home` issues a `302` redirect to `https://maynard-homelab.dev`, where Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate.

---

## Configuration & Components

### Control Plane — `infra-pi-01.home`

| Item | Detail |
|------|--------|
| Service | OpenRC `ee-kanban` |
| Install path | `/opt/ee-kanban-runner` |
| Persistence | `infra-pi-01.apkovl.tar.gz` on `pihole.home` |
| State root | `/mnt/telemetry-data/kanban` (USB mSATA SSD) |

The control plane runs as an **OpenRC service** on a diskless Alpine PXE boot node. Because the root filesystem is ephemeral, the service definition and all persistent state survive reboots via two mechanisms:

- **apkovl overlay** — `infra-pi-01.apkovl.tar.gz` stored on `pihole.home` is fetched at PXE boot, restoring the OpenRC service unit and any package-level customizations.
- **USB mSATA SSD** — Board state, configuration, archives, and per-project Git repositories are stored under `/mnt/telemetry-data/kanban`, which persists independently of the PXE boot cycle.

Key state files:

| File / Directory | Purpose |
|------------------|---------|
| `.board_state.json` | Kanban board task positions & metadata |
| `config.json` | LLM endpoint, project settings |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repositories |

### Staging Plane — `sandbox.home`

The staging plane receives project artifacts over SSH using `tar --exclude=.git` and unpacks them into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. A detached HTTP server on port **8095** serves live prototypes for sandbox QA review.

### Key API Endpoints

| Endpoint | Method | Function |
|----------|--------|----------|
| `/api/projects` | GET | List active projects & archives |
| `/api/project/archive` | POST | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | POST | Restore from archive snapshot |
| `/api/project/archive/delete` | POST | Permanently remove an archive |
| `/api/project/deploy-sandbox` | POST | Sync files to `sandbox.home`, restart preview server |

### UI Features

- **Multi-Project & Archive Manager** (`📁 Projects & Archives`) — Full lifecycle management of project snapshots with timestamped archive directories.
- **Real-Time Live Preview** (`🖥️ Live Preview`) — Docked split-pane drawer with live local browser `srcdoc` rendering, `</> Code` toggle, and auto-refresh on `AI-Dev` file writes or patches.
- **Sandbox Deployment** (`🚀 Sandbox`) — One-click sync and restart of the remote preview server.

---

## Deployment & Wiring

### Ports & Network

| Host | Port | Role |
|------|------|------|
| `infra-pi-01.home` | `8088` | Kanban board & API |
| `sandbox.home` | `8095` | Live prototype HTTP server |
| `pihole.home` | `80/443` | DNS, redirect, TLS ingress |

### Service Management

The `ee-kanban` service is managed via **OpenRC** (not systemd, as the host runs Alpine Linux):

```bash
rc-service ee-kanban start
rc-service ee-kanban stop
rc-service ee-kanban restart
```

The service unit is restored on every PXE boot from the apkovl overlay, ensuring zero-touch recovery.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest application code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Sandbox Sync Flow

When triggered via the `🚀 Sandbox` button or `POST /api/project/deploy-sandbox`:

1. Control plane packages project files: `tar --exclude=.git`
2. Transfers over SSH to `sandbox.home`
3. Unpacks into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`
4. Restarts the detached HTTP server on `:8095`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design intent |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **Kanban** | Visual task management board with columns representing workflow stages |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **OpenRC** | Init system used by Alpine Linux for service management |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **apkovl** | Alpine Package Overlay — tarball preserving packages/configs across reboots |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts network traffic (HTTPS) |
| **DNS-01** | ACME challenge type proving domain ownership via DNS record |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **API** | Application Programming Interface — HTTP endpoints for programmatic access |
| **IaC**

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:50 AM EST.*
