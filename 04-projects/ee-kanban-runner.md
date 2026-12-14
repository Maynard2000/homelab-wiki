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

**Ingress** is handled by `pihole.home` via split-DNS: `http://kanban.home` issues a `302` redirect to `https://maynard-homelab.dev`, which terminates TLS via a Cloudflare DNS-01 wildcard certificate managed by Caddy.

---

## Configuration & Components

### Control Plane — `infra-pi-01.home`

| Path | Purpose |
|------|---------|
| `/opt/ee-kanban-runner` | Application root (OpenRC service) |
| `/mnt/telemetry-data/kanban` | Persistent state (USB mSATA SSD) |
| `.board_state.json` | Current Kanban board state |
| `config.json` | Runtime configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repositories |

The service runs as an **OpenRC** init script (`ee-kanban`). Because `infra-pi-01` is diskless (Alpine PXE boot), persistence is achieved via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home` — this overlay archive restores the service configuration and mount points on every boot.

### Staging Plane — `sandbox.home`

Receives project artifacts over SSH using `tar --exclude=.git` into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. A detached HTTP server on port `8095` serves live prototypes for browser-based QA.

### Key API Endpoints

| Endpoint | Method | Function |
|----------|--------|----------|
| `/api/projects` | GET | List active projects & archives |
| `/api/project/archive` | POST | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | POST | Restore from archive snapshot |
| `/api/project/archive/delete` | POST | Permanently remove archive |
| `/api/project/deploy-sandbox` | POST | Sync to sandbox & restart server |

### UI Features

- **Multi-Project & Archive Manager** (`📁 Projects & Archives`) — Full lifecycle management of project snapshots.
- **Real-Time Live Preview** (`🖥️ Live Preview`) — Docked split-pane drawer with live local browser `srcdoc` rendering, `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches.
- **Sandbox Deployment** (`🚀 Sandbox`) — One-click sync to `sandbox.home` with detached preview server restart.

---

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|------|------|---------|
| `infra-pi-01.home` | `8088` | Kanban board & API |
| `sandbox.home` | `8095` | Live prototype server |
| `pihole.home` | `80/443` | DNS + redirect ingress |

### Service Management

The Kanban runner uses **OpenRC** (not systemd) on Alpine Linux:

```bash
rc-service ee-kanban start
rc-service ee-kanban stop
rc-service ee-kanban restart
```

### Deploying Updates

Updates are pushed via Ansible from the homelab-iac repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the application code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Sandbox Sync Mechanism

The `POST /api/project/deploy-sandbox` endpoint performs:

1. `tar --exclude=.git` of the project directory on `infra-pi-01`
2. SSH transfer to `sandbox.home`
3. Extraction into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`
4. Restart of the detached HTTP server on `:8095`

### Persistence Strategy

Since `infra-pi-01` boots diskless via PXE, all mutable state lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`. The `apkovl.tar.gz` overlay on `pihole.home` ensures the OpenRC service definition and mount configuration survive reboots.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — first physical prototype validation phase |
| **DVT** | Design Validation Test — second phase verifying design meets specs |
| **PVT** | Production Validation Test — final phase before mass production |
| **Kanban** | Visual workflow management board with columns representing task states |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **OpenRC** | Init system used by Alpine Linux (alternative to systemd) |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **APKOVl** | Alpine Package Keep Out Overlay — persistent config archive for Alpine |
| **Split-DNS** | DNS configuration that resolves internal hostnames differently externally |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS connections |
| **DNS-01** | ACME challenge type proving domain ownership via DNS record |
| **Caddy** | Web server that automates TLS certificate management |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **API** | Application Programming Interface — HTTP endpoints for programmatic access |
| **Git** | Distributed version control system for tracking code changes |
| **SSD** | Solid State Drive — persistent flash storage medium |
| **mSATA** | Mini-SATA form factor SSD, commonly used in SBCs via USB adapter |
| **Sandbox** | Isolated environment for testing code without affecting production |
| **srcdoc** | HTML iframe attribute for inline document rendering |
| **Ansible**

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:19 AM EST.*
