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

**Ingress** is handled by `pihole.home` via split-DNS: `http://kanban.home` issues a `302` redirect to `https://maynard-homelab.dev`, which terminates TLS via a Cloudflare DNS-01 wildcard certificate managed in Caddy.

## Configuration & Components

### Control Plane (`infra-pi-01.home`)

The Kanban runner operates as an **OpenRC service** named `ee-kanban`, installed from `/opt/ee-kanban-runner`. Because `infra-pi-01` is a diskless Alpine PXE client, the service and its configuration persist across reboots via the overlay archive `infra-pi-01.apkovl.tar.gz` hosted on `pihole.home`.

All persistent state lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Purpose |
|------|---------|
| `.board_state.json` | Kanban board state (tasks, columns) |
| `config.json` | Runner config (LLM endpoint, keys) |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repositories |

### Staging Plane (`sandbox.home`)

Project artifacts are synced over SSH using `tar --exclude=.git` into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. A detached HTTP server on port `8095` serves live prototypes for sandbox QA review.

### Key API Endpoints

| Endpoint | Method | Function |
|----------|--------|----------|
| `/api/projects` | GET | List active projects & archives |
| `/api/project/archive` | POST | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | POST | Restore from archive snapshot |
| `/api/project/archive/delete` | POST | Permanently remove an archive |
| `/api/project/deploy-sandbox` | POST | Sync files to `sandbox.home:8095` |

### Real-Time Live Preview

The UI includes a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the Atomic Dev Decomposition stage without requiring a full sandbox deploy.

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|------|------|---------|
| `infra-pi-01.home` | `8088` | Kanban board & API (OpenRC) |
| `sandbox.home` | `8095` | Live prototype HTTP server |
| `pihole.home` | `80/443` | DNS + Caddy TLS termination |

### Service Management

The `ee-kanban` service runs under OpenRC on `infra-pi-01`. To manage it:

```bash
rc-service ee-kanban start
rc-service ee-kanban stop
rc-service ee-kanban restart
```

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Sandbox Deploy Flow

When triggered from the Kanban UI (`🚀 Sandbox` button), the control plane executes:

1. `tar --exclude=.git` of the project directory on `infra-pi-01`
2. SSH transfer to `sandbox.home`
3. Extraction into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`
4. Restart of the detached preview HTTP server on `:8095`

This keeps the sandbox environment isolated from the Git history while providing a clean, deployable artifact for QA review.

### Persistence & Diskless Boot

Since `infra-pi-01` boots via PXE (diskless Alpine), all customizations—including the `ee-kanban` OpenRC service definition, Python dependencies, and configuration—are baked into the `apkovl` overlay tarball. Any change to the runner's runtime dependencies requires regenerating and redeploying this overlay to survive a reboot.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase confirming the design meets specifications |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **LLM** | Large Language Model — AI model used for code generation and design reasoning |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless clients |
| **apkovl** | Alpine Package Overlay — tarball preserving customizations across PXE reboots |
| **IaC** | Infrastructure as Code — managing servers via declarative configs (Ansible) |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **SSH** | Secure Shell — encrypted remote command/file transfer protocol |
| **API** | Application Programming Interface — HTTP endpoints for programmatic access |
| **Git** | Distributed version control system for tracking code changes |
| **Caddy** | Web server handling TLS termination and reverse proxying |
| **QA** | Quality Assurance — testing and validation of artifacts before promotion |
| **Split-DNS** | DNS configuration routing internal vs. external queries differently |

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:06 AM EST.*
