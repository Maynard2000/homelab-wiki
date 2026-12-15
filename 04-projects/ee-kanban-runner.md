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

| Item | Detail |
|------|--------|
| Service | OpenRC `ee-kanban` |
| Install path | `/opt/ee-kanban-runner` |
| Persistence | `infra-pi-01.apkovl.tar.gz` on `pihole.home` |
| State root | `/mnt/telemetry-data/kanban` (USB mSATA SSD) |

The control plane runs as an **OpenRC service** on a diskless Alpine PXE-booted Raspberry Pi. Because the OS is ephemeral, all persistent state is stored on a USB mSATA SSD. The `apkovl` overlay archive on `pihole.home` ensures the service and its dependencies survive every PXE boot cycle.

Key state files under `/mnt/telemetry-data/kanban`:

- **`.board_state.json`** — Kanban board task data (columns, cards, metadata).
- **`config.json`** — Runtime configuration (LLM endpoint, project settings).
- **`archive/`** — Timestamped project snapshots.
- **`projects/<PROJECT_ID>`** — Per-project Git repositories.

### Staging Plane (`sandbox.home`)

| Item | Detail |
|------|--------|
| Port | `8095` |
| Artifact root | `/mnt/ssd/ee-sandbox/<PROJECT_ID>` |
| Sync method | SSH `tar --exclude=.git` |

The sandbox receives project artifacts via SSH tar sync and serves live prototypes on port `8095`. This detached HTTP server is restarted on each deploy.

### Key Features & API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to `sandbox.home` |

**Real-Time Live Preview** provides a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes or patches.

## Deployment & Wiring

### Ports & DNS

| Hostname | Port | Role |
|----------|------|------|
| `infra-pi-01.home` | `8088` | Kanban API & board UI |
| `sandbox.home` | `8095` | Live prototype server |
| `pihole.home` | `53` | Split-DNS resolver |

DNS resolution for `kanban.home` is managed by Pi-hole, redirecting to the Cloudflare-proxied wildcard domain `maynard-homelab.dev`. Caddy handles TLS termination with a DNS-01 challenge via Cloudflare.

### Service Management

The Kanban runner runs as an **OpenRC** service (not systemd, due to Alpine Linux):

```bash
rc-service ee-kanban start
rc-service ee-kanban stop
rc-service ee-kanban restart
```

The service binary and dependencies are restored on every boot from the `apkovl` overlay stored on `pihole.home`.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook syncs the latest code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarts the OpenRC service.

### Sandbox Deploy Flow

Triggered from the Kanban UI or via API:

1. `POST /api/project/deploy-sandbox` initiates the deploy.
2. Project files are synced to `sandbox.home` via `tar --exclude=.git` over SSH.
3. Files land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. The detached preview HTTP server on `:8095` is restarted.
5. Live prototypes are accessible at `sandbox.home:8095`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **API** | Application Programming Interface — HTTP endpoints for programmatic access |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — boots an OS over the network |
| **OpenRC** | Init system used by Alpine Linux for service management |
| **apkovl** | Alpine Package Keeper Overlay — persists packages/config across PXE reboots |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **SSH** | Secure Shell — encrypted remote access protocol for file sync |
| **SSD** | Solid-State Drive — fast persistent storage (USB mSATA form factor here) |
| **Caddy** | Web server handling reverse proxy and automatic

---
*Curated by Raphael from Git + RAG on 2026-12-15 02:05 AM EST.*
