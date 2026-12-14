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
│  Staging & Runtime Plane                          │
│  `sandbox.home` (`:8095`)                        │
│  Live prototype HTTP server                      │
│  Artifacts in /mnt/ssd/ee-sandbox/<PROJECT_ID>   │
└───────────────────────────────────────────────────┘
```

**Ingress** is handled by `pihole.home` via split-DNS: `http://kanban.home` issues a `302` redirect to `https://maynard-homelab.dev`, where Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate.

---

## Configuration & Components

### Control Plane (`infra-pi-01.home`)

The Kanban runner operates as an **OpenRC service** named `ee-kanban`, launched from `/opt/ee-kanban-runner`. Because `infra-pi-01` boots diskless via Alpine PXE, all persistent state is stored on a USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`. Persistence across reboots is achieved through `infra-pi-01.apkovl.tar.gz` hosted on `pihole.home`.

| Path | Purpose |
|------|---------|
| `/opt/ee-kanban-runner` | Application code & service binary |
| `/mnt/telemetry-data/kanban` | Persistent state root |
| `.board_state.json` | Kanban board state |
| `config.json` | Runtime configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

### Staging Plane (`sandbox.home`)

Receives project artifacts over SSH using `tar --exclude=.git` and unpacks them into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. A detached HTTP server serves live prototypes on port `8095`.

### Key API Endpoints

| Endpoint | Method | Function |
|----------|--------|----------|
| `/api/projects` | GET | List active projects & archives |
| `/api/project/archive` | POST | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | POST | Restore from archive snapshot |
| `/api/project/archive/delete` | POST | Permanently remove archive |
| `/api/project/deploy-sandbox` | POST | Sync files to `sandbox.home` |

### Features

- **Multi-Project & Archive Manager** — Full lifecycle management with timestamped snapshots and one-click restore.
- **Real-Time Live Preview** — Docked split-pane drawer with live `srcdoc` rendering, `</> Code` toggle, and auto-refresh on AI-Dev file writes/patches.
- **Sandbox Deployment** — One-click sync to `sandbox.home` with automatic HTTP server restart on `:8095`.

---

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|------|------|---------|
| `infra-pi-01.home` | `8088` | Kanban board & API |
| `sandbox.home` | `8095` | Live prototype server |
| `pihole.home` | `80/443` | DNS + redirect ingress |

### Service Management

The `ee-kanban` service runs under **OpenRC** (not systemd, as `infra-pi-01` runs Alpine Linux). It starts automatically on boot via the PXE-booted `apkovl` overlay.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest application code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Sandbox Sync Flow

When triggered via the UI (`POST /api/project/deploy-sandbox`), the control plane:

1. Archives the project directory with `tar --exclude=.git`
2. Transfers the archive to `sandbox.home` over SSH
3. Extracts into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`
4. Restarts the detached HTTP preview server on `:8095`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming design meets specs under real conditions |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual workflow management board with columns representing task states |
| **LLM** | Large Language Model — AI model used for code generation and design reasoning |
| **OpenRC** | Init system used by Alpine Linux for service management (alternative to systemd) |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **apkovl** | Alpine Package Overlay — tarball preserving packages/config across Alpine reboots |
| **mSATA** | Mini-SATA SSD form factor used for compact persistent storage |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **Split-DNS** | DNS configuration serving different answers to internal vs. external clients |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS connections |
| **DNS-01** | ACME challenge type proving domain ownership via DNS record for cert issuance |
| **Caddy** | Web server handling TLS termination and reverse proxying |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **Ansible** | Automation tool for provisioning and deploying via YAML playbooks |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **API** | Application Programming Interface — HTTP endpoints for programmatic interaction |
| **QA** | Quality Assurance — automated testing/validation layer before code promotion |
| **srcdoc** | HTML iframe attribute for embedding inline HTML content directly |

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:48 AM EST.*
