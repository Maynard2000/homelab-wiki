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
| Service | OpenRC (`ee-kanban`) from `/opt/ee-kanban-runner` |
| Persistence | `infra-pi-01.apkovl.tar.gz` on `pihole.home` (diskless Alpine PXE) |
| State root | `/mnt/telemetry-data/kanban` (USB mSATA SSD) |
| Board state | `.board_state.json` |
| Config | `config.json` |
| Archives | `archive/` (timestamped snapshots) |
| Git repos | `projects/<PROJECT_ID>` (per-project, isolated) |

### Staging Plane (`sandbox.home`)

| Component | Detail |
|-----------|--------|
| Artifact root | `/mnt/ssd/ee-sandbox/<PROJECT_ID>` |
| Sync method | SSH `tar --exclude=.git` |
| Serve port | `8095` (detached HTTP server) |
| Hardware | AGX Orin (RTL8822CE Wi-Fi, `ina3221` power monitoring) |

### Key API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/projects` | GET | List active projects & archives |
| `/api/project/archive` | POST | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | POST | Restore from archive snapshot |
| `/api/project/archive/delete` | POST | Permanently remove archive |
| `/api/project/deploy-sandbox` | POST | Sync to `sandbox.home`, restart `:8095` |

### UI Features

- **Multi-Project & Archive Manager** (`📁 Projects & Archives`) — Browse, snapshot, restore, and delete project states.
- **Real-Time Live Preview** (`🖥️ Live Preview`) — Docked split-pane drawer with live local browser `srcdoc` rendering, `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches.
- **Sandbox Deployment** (`🚀 Sandbox`) — One-click sync and remote preview restart.

## Deployment & Wiring

### Ports & DNS

| Hostname | Port | Role |
|----------|------|------|
| `infra-pi-01.home` | `8088` | Kanban API & UI |
| `sandbox.home` | `8095` | Live prototype server |
| `pihole.home` | `53`/`80` | DNS + redirect ingress |

### Service Management

The Kanban runner runs as an **OpenRC** service (not systemd) on Alpine Linux:

```bash
rc-service ee-kanban start
rc-service ee-kanban stop
rc-service ee-kanban restart
```

Because `infra-pi-01` boots diskless via PXE, all persistent state lives on the USB mSATA SSD at `/mnt/telemetry-data/kanban`. The `apkovl` overlay tarball stored on `pihole.home` restores package configuration across reboots.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook syncs the latest `/opt/ee-kanban-runner` code to `infra-pi-01`, restarts the OpenRC service, and ensures the persistent state directory remains intact.

### Sandbox Sync Flow

When you trigger **🚀 Sandbox** in the UI:

1. The control plane tars the project directory (excluding `.git`).
2. The tarball is piped over SSH to `sandbox.home:/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
3. A detached HTTP server is restarted on port `8095`.
4. The live preview iframe in the Kanban UI reloads from `sandbox.home:8095`.

### Metrics & Monitoring

The sandbox runner exposes GPU load and power telemetry via `/sys` filesystem probes (`metrics_ring.py`), reading `gpu.0/load`, `ina3221` I2C power sensors, and thermal zones for real-time resource dashboards.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Acronym/Term | Plain-English Definition |
|--------------|--------------------------|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase confirming the design meets specs under real conditions |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual task board with columns (e.g., To Do, In Progress, Done) for workflow tracking |
| **TDD** | Test-Driven Development — writing tests before code to enforce correctness |
| **LLM** | Large Language Model — AI model (e.g., GPT, Llama) used for code generation and reasoning |
| **OpenRC** | Lightweight init system used by Alpine Linux (alternative to systemd) |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **apkovl** | Alpine Package Overlay — tarball preserving package configs across reboots |
| **mSATA** | Mini-SATA SSD form factor, used here on USB for portable persistent storage |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **Split-DNS** | Internal DNS zone that resolves `.home` names only within the local network |
| **TLS** | Transport Layer

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:42 PM EST.*
