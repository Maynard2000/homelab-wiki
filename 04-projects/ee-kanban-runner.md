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
│  Live prototype server, sandbox QA               │
│  Artifacts at /mnt/ssd/ee-sandbox/<PROJECT_ID>  │
└───────────────────────────────────────────────────┘
```

**Ingress** is handled by `pihole.home` via split-DNS: `http://kanban.home` issues a `302` redirect to `https://maynard-homelab.dev`, where Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate.

---

## Configuration & Components

### Control Plane — `infra-pi-01.home`

| Item | Detail |
|------|--------|
| Service | OpenRC (`ee-kanban`) |
| Install path | `/opt/ee-kanban-runner` |
| Persistence | `infra-pi-01.apkovl.tar.gz` on `pihole.home` |
| State root | `/mnt/telemetry-data/kanban` (USB mSATA) |

The control plane runs as an **OpenRC service** on a diskless Alpine PXE-booted Raspberry Pi. Because the OS is ephemeral, all persistent state lives on the USB mSATA SSD. The `apkovl` overlay archive stored on `pihole.home` ensures the service and its dependencies survive every PXE boot cycle.

**Key state files:**

- `.board_state.json` — Kanban board task data
- `config.json` — LLM endpoint, project settings
- `archive/` — Timestamped project snapshots
- `projects/<PROJECT_ID>` — Per-project Git repositories

### Staging Plane — `sandbox.home`

Receives project artifacts over SSH using `tar --exclude=.git` into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. Serves live prototypes on port `8095` via a detached HTTP server.

### API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/projects` | GET | List active projects & archives |
| `/api/project/archive` | POST | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | POST | Restore from archive snapshot |
| `/api/project/archive/delete` | POST | Permanently remove archive |
| `/api/project/deploy-sandbox` | POST | Sync to `sandbox.home`, restart `:8095` |

### Key Features

- **Multi-Project & Archive Manager** — Snapshots and restores full project state including Git history.
- **Real-Time Live Preview** — Docked split-pane drawer with live `srcdoc` rendering, `</> Code` toggle, and auto-refresh on AI-Dev file writes/patches.
- **Sandbox Deployment** — One-click sync to `sandbox.home` with automatic HTTP server restart.

---

## Deployment & Wiring

### Ports & DNS

| Host | Port | Role |
|------|------|------|
| `infra-pi-01.home` | `8088` | Kanban API & board UI |
| `sandbox.home` | `8095` | Live prototype server |
| `pihole.home` | `53` | Split-DNS resolution |

### Service Management

The `ee-kanban` service is managed via OpenRC on `infra-pi-01`:

```bash
rc-service ee-kanban start
rc-service ee-kanban stop
rc-service ee-kanban restart
```

### Deploying Updates

Updates are pushed from the homelab IaC repository using Ansible:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook syncs the latest application code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarts the OpenRC service.

### Sandbox Sync Flow

When triggered via the UI or `POST /api/project/deploy-sandbox`, the control plane:

1. Archives project files with `tar --exclude=.git`
2. Transfers over SSH to `sandbox.home:/mnt/ssd/ee-sandbox/<PROJECT_ID>`
3. Restarts the detached HTTP server on port `8095`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability and reliability |
| **PVT** | Production Validation Test — final phase validating production-line readiness |
| **Kanban** | Visual task management board with columns representing workflow stages |
| **LLM** | Large Language Model — AI model used for code generation and design reasoning |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **apkovl** | Alpine Package Overlay — archive preserving packages/config across PXE reboots |
| **mSATA** | Mini-SATA SSD form factor used for compact persistent storage |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **Split-DNS** | Internal DNS zone serving private hostnames (e.g., `.home`) |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **DNS-01** | Certificate challenge method proving domain ownership via DNS record |
| **Caddy** | Web server handling TLS termination and reverse proxying |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **Ansible** | Automation tool for provisioning and deploying services |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **API** | Application Programming Interface — HTTP endpoints for programmatic access |
| **QA** | Quality Assurance — automated testing and validation layer |
| **srcdoc** | HTML iframe attribute for inline document rendering |

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:32 AM EST.*
