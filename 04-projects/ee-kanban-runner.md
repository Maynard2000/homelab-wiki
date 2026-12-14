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

## Configuration & Components

### Control Plane (`infra-pi-01.home`)

The runner operates as an **OpenRC service** (`ee-kanban`) from `/opt/ee-kanban-runner`. Because `infra-pi-01` boots diskless via Alpine PXE, the service definition and configuration persist across reboots through `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`.

All mutable state lives on the persistent USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Purpose |
|------|---------|
| `.board_state.json` | Current Kanban board state |
| `config.json` | Runner config (LLM endpoint, etc.) |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

### Key API Endpoints

| Endpoint | Method | Function |
|----------|--------|----------|
| `/api/projects` | GET | List active projects & archives |
| `/api/project/archive` | POST | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | POST | Restore from archive snapshot |
| `/api/project/archive/delete` | POST | Permanently remove archive |
| `/api/project/deploy-sandbox` | POST | Sync files to sandbox, restart preview |

### UI Features

- **Multi-Project & Archive Manager** (`📁 Projects & Archives`) — Browse, archive, restore, and delete project snapshots.
- **Real-Time Live Preview** (`🖥️ Live Preview`) — Docked split-pane drawer with live local browser `srcdoc` rendering, `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches.
- **Sandbox Deployment** (`🚀 Sandbox`) — One-click sync to `sandbox.home` with detached HTTP server restart on `:8095`.

## Deployment & Wiring

### Ports & Services

| Host | Port | Role |
|------|------|------|
| `infra-pi-01.home` | `8088` | Kanban board + API |
| `sandbox.home` | `8095` | Live prototype server |
| `pihole.home` | `80/443` | DNS + redirect ingress |

### Service Management

The `ee-kanban` service runs under **OpenRC** (not systemd, consistent with Alpine Linux on `infra-pi-01`). It is registered from `/opt/ee-kanban-runner` and survives PXE reboots via the `apkovl` overlay archive.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarting the OpenRC service.

### Sandbox Sync Mechanism

Project artifacts are transferred to `sandbox.home` over SSH using `tar --exclude=.git`, extracted into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. A detached HTTP server is then started (or restarted) on port `8095` to serve the live prototype.

### Hardware Telemetry Integration

The `metrics_ring.py` module on execution nodes reads GPU load from `/sys/devices/gpu.0/load` or Intel DRM frequency scaling paths, and power draw via INA3221 I²C sensors (`/sys/bus/i2c/drivers/ina3221/`). This feeds resource utilization data back into the runner for capacity-aware task scheduling.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability |
| **PVT** | Production Validation Test — final phase validating production-line readiness |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **API** | Application Programming Interface — HTTP endpoints for programmatic access |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Init system used by Alpine Linux for service management |
| **IaC** | Infrastructure as Code — managing servers via declarative config (Ansible) |
| **SSD** | Solid-State Drive — persistent storage medium |
| **GPU** | Graphics Processing Unit — parallel compute hardware |
| **I²C** | Inter-Integrated Circuit — low-speed sensor bus protocol |
| **INA3221** | Texas Instruments power monitor IC read via I²C |
| **DRM** | Direct Rendering Manager — Linux kernel subsystem for GPU access |
| **Caddy** | Web server handling TLS termination and reverse proxying |
| **DNS-01** | ACME challenge type proving domain ownership via DNS record |
| **APK OVL** | Alpine Package Overlay — tarball persisting config across PXE boots |
| **srcdoc** | HTML iframe attribute for inline document rendering |

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:58 AM EST.*
