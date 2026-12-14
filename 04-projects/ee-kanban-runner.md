# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE Kanban + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning EVT, DVT, and PVT phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the [LLM](/glossary#llm) reasons about system structure.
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
| State root | `/mnt/telemetry-data/kanban` |
| Persistence | `infra-pi-01.apkovl.tar.gz` on `pihole.home` |

The control plane runs as an **OpenRC service** on a diskless Alpine PXE boot. All mutable state survives reboots because it lives on the persistent USB mSATA SSD. Key files:

- **`.board_state.json`** — Kanban board state (columns, cards, task metadata).
- **`config.json`** — LLM endpoint, project settings, sandbox target.
- **`archive/`** — Timestamped snapshots of completed projects.
- **`projects/<PROJECT_ID>`** — Per-project Git repositories.

### Staging Plane — `sandbox.home`

| Item | Detail |
|------|--------|
| Port | `8095` |
| Artifact root | `/mnt/ssd/ee-sandbox/<PROJECT_ID>` |
| Sync method | SSH `tar --exclude=.git` |

The sandbox receives project artifacts via SSH tar sync and serves live prototypes on port `8095`. It runs a detached HTTP server restarted on each deploy.

### Key API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/projects` | GET | List active projects & archives |
| `/api/project/archive` | POST | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | POST | Restore from archive snapshot |
| `/api/project/archive/delete` | POST | Permanently remove archive |
| `/api/project/deploy-sandbox` | POST | Sync files to `sandbox.home` |

### UI Features

- **Multi-Project & Archive Manager** (`📁 Projects & Archives`) — Full lifecycle management of project snapshots.
- **Real-Time Live Preview** (`🖥️ Live Preview`) — Docked split-pane drawer with live local browser `srcdoc` rendering, `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches.
- **Sandbox Deployment** (`🚀 Sandbox`) — One-click sync and restart of the remote preview server.

---

## Deployment & Wiring

### Ports & DNS

| Hostname | Port | Role |
|----------|------|------|
| `infra-pi-01.home` | `8088` | Kanban API & UI |
| `sandbox.home` | `8095` | Live prototype server |
| `pihole.home` | `53`/`80` | DNS + redirect ingress |

### Service Management

The `ee-kanban` service is managed via **OpenRC** (not systemd, as the control plane runs Alpine Linux):

```bash
rc-service ee-kanban start
rc-service ee-kanban stop
rc-service ee-kanban restart
```

Because `infra-pi-01` is diskless, the OpenRC service definition and package list are persisted inside `infra-pi-01.apkovl.tar.gz` hosted on `pihole.home`. On every PXE boot, the overlay is fetched and applied before the service starts.

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab-iac repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook syncs the latest application code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarts the OpenRC service.

### Sandbox Sync Flow

When you trigger `POST /api/project/deploy-sandbox`, the control plane:

1. Archives the project directory via `tar --exclude=.git`.
2. Pipes it over SSH to `sandbox.home:/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
3. Restarts the detached HTTP server on port `8095`.

The live prototype is then accessible at `http://sandbox.home:8095`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent. |
| **DVT** | Design Validation Test — second phase confirming the design meets specs under real conditions. |
| **PVT** | Production Validation Test — final phase validating the manufacturing process at scale. |
| **LLM** | Large Language Model — AI model used for architectural reasoning and code generation. |
| **API** | Application Programming Interface — HTTP endpoints the Kanban board exposes for automation. |
| **DNS** | Domain Name System — resolves hostnames like `kanban.home` to IP addresses. |
| **TLS** | Transport Layer Security — encrypts HTTPS traffic; here via Cloudflare DNS-01 wildcard certs. |
| **PXE** | Preboot Execution Environment — network boot protocol used by diskless `infra-pi-01`. |
| **OpenRC** | Init system used by Alpine Linux; manages service lifecycle (start/stop/restart). |
| **APKOVl** | Alpine Package Overlay — tarball persisting packages and config across PXE reboots. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer. |
| **Git** | Distributed version control system; each project gets its own repo on the control plane. |
| **TDD** | Test-Driven

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:25 AM EST.*
