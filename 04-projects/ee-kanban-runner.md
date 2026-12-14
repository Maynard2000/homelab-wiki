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
│  `sandbox.home` (`:8095`)                        │
│  Live prototype HTTP server                      │
│  Artifacts at /mnt/ssd/ee-sandbox/<PROJECT_ID>   │
└───────────────────────────────────────────────────┘
```

**Ingress** is handled by `pihole.home` via split-DNS: `http://kanban.home` issues a `302` redirect to `https://maynard-homelab.dev`, where Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate.

## Configuration & Components

### Control Plane (`infra-pi-01.home`)

All persistent state lives on the USB mSATA SSD at `/mnt/telemetry-data/kanban`:

| Path | Purpose |
|------|---------|
| `.board_state.json` | Kanban board task state |
| `config.json` | Runner config (LLM endpoint, etc.) |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

The service runs as an **OpenRC** init script (`ee-kanban`) from `/opt/ee-kanban-runner`. Because `infra-pi-01` is diskless (Alpine PXE boot), the runner directory and its dependencies are persisted across reboots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`.

### Staging Plane (`sandbox.home`)

Receives project artifacts over SSH using `tar --exclude=.git` into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. A detached HTTP server on port `8095` serves live prototypes for browser-based QA.

### Key API Endpoints

| Endpoint | Method | Function |
|----------|--------|----------|
| `/api/projects` | GET | List active projects & archives |
| `/api/project/archive` | POST | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | POST | Restore from archive snapshot |
| `/api/project/archive/delete` | POST | Permanently remove archive |
| `/api/project/deploy-sandbox` | POST | Sync files to `sandbox.home` |

### UI Features

- **Multi-Project & Archive Manager** (`📁 Projects & Archives`) — Browse, snapshot, and restore project states.
- **Real-Time Live Preview** (`🖥️ Live Preview`) — Docked split-pane drawer with live local browser `srcdoc` rendering, `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches.
- **Sandbox Deployment** (`🚀 Sandbox`) — One-click sync to `sandbox.home` and preview server restart.

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|------|------|---------|
| `infra-pi-01.home` | `8088` | Kanban board + API |
| `sandbox.home` | `8095` | Live prototype HTTP server |
| `pihole.home` | `80/443` | DNS + redirect ingress |

### Service Management

The Kanban runner uses **OpenRC** (not systemd) on Alpine Linux:

```bash
rc-service ee-kanban start
rc-service ee-kanban stop
rc-service ee-kanban restart
```

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook syncs the latest runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarts the OpenRC service.

### Sandbox Sync Mechanism

When triggered via the UI or API, the runner executes:

```bash
tar --exclude=.git -czf - projects/<PROJECT_ID> | \
  ssh sandbox.home "mkdir -p /mnt/ssd/ee-sandbox/<PROJECT_ID> && tar -xzf - -C /mnt/ssd/ee-sandbox/"
```

It then restarts the detached HTTP server on `:8095` to serve the updated prototype.

### Persistence Across PXE Boots

Since `infra-pi-01` boots diskless via PXE, all custom state must survive reboots. The `apkovl` overlay archive (`infra-pi-01.apkovl.tar.gz`) on `pihole.home` captures `/opt/ee-kanban-runner` and any installed packages, ensuring the runner is available immediately after each boot without manual intervention.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — second phase confirming the design meets specs in realistic conditions |
| **PVT** | Production Validation Test — final phase validating manufacturability at scale |
| **Kanban** | Visual workflow board with columns representing task states (e.g., To Do, In Progress, Done) |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **LLM** | Large Language Model — AI model used for code generation and architectural reasoning |
| **OpenRC** | Init system used by Alpine Linux for managing services (alternative to systemd) |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **apkovl** | Alpine Package Overlay — tarball persisting packages and config across PXE reboots |
| **DNS-01** | DNS-based certificate challenge method for issuing TLS certs without exposing the server publicly |
| **Caddy** | Web server providing automatic HTTPS with built-in ACME/TLS certificate management |
| **Split-DNS** | DNS configuration returning different answers based on client location (internal vs. external) |
| **srcdoc** | HTML iframe attribute allowing inline HTML content without a separate file |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled files |
| **mSATA** | Mini-SATA form factor SSD, commonly used in embedded/single-board computers via USB adapter |

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:37 PM EST.*
