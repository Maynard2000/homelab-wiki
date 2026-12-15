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
│  Artifacts at /mnt/ssd/ee-sandbox/<PROJECT_ID>  │
└───────────────────────────────────────────────────┘
```

**Ingress** is handled by `pihole.home` via split-DNS: `http://kanban.home` issues a `302` redirect to `https://maynard-homelab.dev`, where Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate.

## Configuration & Components

### Control Plane (`infra-pi-01.home`)

| Component | Detail |
|-----------|--------|
| Service manager | OpenRC (`ee-kanban`) |
| Install path | `/opt/ee-kanban-runner` |
| Persistence | `infra-pi-01.apkovl.tar.gz` on `pihole.home` (diskless Alpine PXE) |
| State root | `/mnt/telemetry-data/kanban` (USB mSATA SSD) |

Key files on the persistent SSD:

- `.board_state.json` — Kanban board state (tasks, columns, metadata)
- `config.json` — LLM endpoint, project settings
- `archive/` — Timestamped project snapshots
- `projects/<PROJECT_ID>` — Per-project Git repositories

### Staging Plane (`sandbox.home`)

Receives project artifacts via SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.

### Key Features & API Endpoints

| Feature | Endpoint |
|---------|----------|
| List projects & archives | `GET /api/projects` |
| Archive snapshot | `POST /api/project/archive` |
| Restore from archive | `POST /api/project/restore` |
| Delete archive | `POST /api/project/archive/delete` |
| Deploy to sandbox | `POST /api/project/deploy-sandbox` |

**Real-Time Live Preview** (`🖥️ Live Preview`) provides a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`.

## Deployment & Wiring

### Ports & Services

| Host | Port | Role |
|------|------|------|
| `infra-pi-01.home` | `8088` | Kanban board + API |
| `sandbox.home` | `8095` | Live prototype server |
| `pihole.home` | `80/443` | DNS + redirect ingress |

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Because the Pi boots diskless via PXE, the service definition and all dependencies are persisted inside the `apkovl` overlay archive hosted on `pihole.home`. On every boot, Alpine restores the overlay, making `/opt/ee-kanban-runner` and its OpenRC init script available without local storage.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook syncs the latest runner code to `/opt/ee-kanban-runner` and restarts the `ee-kanban` OpenRC service.

### Sandbox Sync Mechanism

When triggered from the UI (`POST /api/project/deploy-sandbox`), the control plane:

1. Archives the project directory (excluding `.git`) via `tar`.
2. Transfers the archive over SSH to `sandbox.home`.
3. Extracts into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. Restarts the detached HTTP server on port `8095`.

This keeps the staging environment isolated from the Git history while providing instant live-preview access for QA validation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — second phase confirming the design meets specs under real conditions |
| **PVT** | Production Validation Test — final phase validating the manufacturing process at scale |
| **TDD** | Test-Driven Development — writing tests before (or alongside) implementation code |
| **LLM** | Large Language Model — AI model used for code generation and architectural reasoning |
| **API** | Application Programming Interface — HTTP endpoints for programmatic interaction |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — boots a machine over the network without local storage |
| **OpenRC** | Lightweight init/service manager used by Alpine Linux |
| **apkovl** | Alpine Package Overlay — a tarball preserving packages and config across diskless boots |
| **IaC** | Infrastructure as Code — managing servers via declarative, version-controlled configs |
| **QA** | Quality Assurance — systematic testing to verify correctness before promotion |
| **SSD** | Solid-State Drive — fast non-volatile storage used for persistent state |
| **Caddy** | Web server handling TLS termination and reverse proxying |
| **DNS-01** | ACME challenge type proving domain ownership via DNS TXT records (used for wildcard certs) |

---
*Curated by Raphael from Git + RAG on 2026-12-14 10:42 PM EST.*
