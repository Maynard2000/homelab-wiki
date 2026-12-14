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

**Ingress** is handled by `pihole.home` via split-DNS: `http://kanban.home` issues a `302` redirect to `https://maynard-homelab.dev`, which is fronted by Caddy using a Cloudflare DNS-01 wildcard TLS certificate.

## Configuration & Components

### Control Plane (`infra-pi-01.home`)

The control plane runs as an **OpenRC** service (`ee-kanban`) from `/opt/ee-kanban-runner`. Because `infra-pi-01` is diskless (Alpine PXE boot), the service definition and runner code are persisted across reboots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`.

All mutable state lives on the persistent USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Purpose |
|------|---------|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner & LLM config |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

### Staging Plane (`sandbox.home`)

Receives project artifacts over SSH using `tar --exclude=.git` into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. Serves live prototypes on port `8095` via a detached HTTP server.

### Key API Endpoints

| Endpoint | Method | Function |
|----------|--------|----------|
| `/api/projects` | GET | List active projects & archives |
| `/api/project/archive` | POST | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | POST | Restore from archive snapshot |
| `/api/project/archive/delete` | POST | Permanently remove archive |
| `/api/project/deploy-sandbox` | POST | Sync files to `sandbox.home` |

### UI Features

- **Multi-Project & Archive Manager** (`📁 Projects & Archives`): Full lifecycle management of project snapshots with timestamped archive directories.
- **Real-Time Live Preview** (`🖥️ Live Preview`): Docked split-pane drawer with live local browser `srcdoc` rendering, `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches.
- **Sandbox Deployment** (`🚀 Sandbox`): One-click sync to `sandbox.home` with automatic preview server restart.

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|------|------|---------|
| `infra-pi-01.home` | `8088` | Kanban board & API |
| `sandbox.home` | `8095` | Live prototype server |
| `pihole.home` | `80/443` | DNS + redirect ingress |

### Service Management

The `ee-kanban` service runs under **OpenRC** (not systemd, as `infra-pi-01` runs Alpine Linux). It starts from `/opt/ee-kanban-runner` and is restored on every PXE boot via the `apkovl` overlay archive hosted on `pihole.home`.

### Deploying Updates

Updates are pushed via Ansible from the homelab-iac repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarting the OpenRC service.

### Sandbox Sync Flow

When triggered via `POST /api/project/deploy-sandbox`, the control plane:

1. Archives the project directory (excluding `.git`) via `tar`.
2. Transfers the archive to `sandbox.home` over SSH.
3. Extracts into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. Restarts the detached HTTP preview server on `:8095`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design intent |
| **DVT** | Design Validation Test — mid-phase verifying the design meets specs under real conditions |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **Kanban** | Visual task management board with columns representing workflow stages |
| **TDD** | Test-Driven Development — writing tests before (or alongside) implementation code |
| **OpenRC** | Lightweight init system used by Alpine Linux; manages services via runscripts |
| **PXE** | Preboot Execution Environment — network booting a machine without a local disk |
| **APKOVl** | Alpine Package Keeper Overlay — a tarball persisting packages/config across Alpine reboots |
| **OpenRC service** | A background process managed by OpenRC's `rc-service` / `rc-update` commands |
| **Split-DNS** | DNS configuration where internal hosts resolve to private IPs while external queries get public or redirect responses |
| **DNS-01** | ACME challenge type proving domain ownership via DNS TXT records (used for wildcard TLS certs) |
| **Caddy** | Web server supporting automatic HTTPS and reverse proxying |
| **LLM** | Large Language Model — AI model used for code generation and architectural reasoning |
| **srcdoc** | HTML iframe attribute allowing inline HTML content without a separate file |
| **Ansible** | Automation tool for configuring and deploying software across servers via YAML playbooks |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **tar** | Tape Archive — Unix utility for bundling files into a single archive |

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:28 PM EST.*
