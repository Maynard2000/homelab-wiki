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
│  Staging & Runtime Plane                          │
│  `sandbox.home` (`:8095`)                        │
│  Live prototype HTTP server                      │
│  Artifacts at /mnt/ssd/ee-sandbox/<PROJECT_ID>   │
└───────────────────────────────────────────────────┘
```

**Ingress** is handled by `pihole.home` via split-DNS: `http://kanban.home` issues a `302` redirect to `https://maynard-homelab.dev`, where Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate.

## Configuration & Components

### Control Plane (`infra-pi-01.home`)

| Component | Detail |
|-----------|--------|
| Service | OpenRC `ee-kanban` from `/opt/ee-kanban-runner` |
| Persistence | `infra-pi-01.apkovl.tar.gz` on `pihole.home` (diskless Alpine PXE) |
| State path | `/mnt/telemetry-data/kanban` (USB mSATA SSD) |
| Board state | `.board_state.json` |
| Config | `config.json` |
| Archives | `archive/` (timestamped snapshots) |
| Git repos | `projects/<PROJECT_ID>` (per-project) |

### Staging Plane (`sandbox.home`)

| Component | Detail |
|-----------|--------|
| Artifact path | `/mnt/ssd/ee-sandbox/<PROJECT_ID>` |
| Sync method | SSH `tar --exclude=.git` |
| Serve port | `:8095` (detached HTTP server) |

### Key API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/projects` | GET | List active projects & archives |
| `/api/project/archive` | POST | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | POST | Restore from archive snapshot |
| `/api/project/archive/delete` | POST | Permanently remove archive |
| `/api/project/deploy-sandbox` | POST | Sync to sandbox & restart preview |

### UI Features

- **Multi-Project & Archive Manager** (`📁 Projects & Archives`): Full lifecycle management of project snapshots.
- **Real-Time Live Preview** (`🖥️ Live Preview`): Docked split-pane drawer with live local browser `srcdoc` rendering, `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches.
- **Sandbox Deployment** (`🚀 Sandbox`): One-click sync to `sandbox.home` with detached preview server restart on `:8095`.

## Deployment & Wiring

### Ports & Services

| Host | Port | Role |
|------|------|------|
| `infra-pi-01.home` | `8088` | Kanban board + API |
| `sandbox.home` | `8095` | Live prototype server |
| `pihole.home` | `80/443` | DNS + redirect ingress |

### Service Management

The Kanban runner runs as an **OpenRC** service (not systemd) on diskless Alpine Linux:

```bash
rc-service ee-kanban start
rc-service ee-kanban stop
rc-service ee-kanban restart
```

Because `infra-pi-01` boots via PXE, all runtime state lives on the persistent USB mSATA SSD at `/mnt/telemetry-data/kanban`. The `apkovl` overlay tarball stored on `pihole.home` ensures the service package and configuration survive re-imaging.

### Deploying Updates

Updates are pushed via Ansible from the homelab-iac repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Sandbox Sync Flow

When triggered via the UI or API (`POST /api/project/deploy-sandbox`):

1. Project files are tarred (excluding `.git`) on `infra-pi-01`.
2. Archive is transferred over SSH to `sandbox.home`.
3. Extracted to `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. Detached HTTP server restarted on port `8095`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase confirming the design meets specifications |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual workflow board with columns representing task stages |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **OpenRC** | Lightweight init system used by Alpine Linux (alternative to systemd) |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **apkovl** | Alpine Package Overlay — tarball preserving packages/config across reboots |
| **DNS-01** | ACME challenge type proving domain ownership via DNS record (used for wildcard TLS) |
| **Caddy** | Web server handling TLS termination and reverse proxying |
| **srcdoc** | HTML attribute embedding inline document content in an iframe |
| **LLM** | Large Language Model — AI model powering the autonomous task decomposition |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **API** | Application Programming Interface — HTTP endpoints for programmatic control |
| **QA** | Quality Assurance — automated validation layer before code promotion |

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:04 PM EST.*
