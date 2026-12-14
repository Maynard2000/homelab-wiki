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
│  Artifacts at /mnt/ssd/ee-sandbox/<PROJECT_ID>   │
└───────────────────────────────────────────────────┘
```

**Ingress** is handled by `pihole.home` via split-DNS: `http://kanban.home` issues a `302` redirect to `https://maynard-homelab.dev`, which terminates TLS via a Cloudflare DNS-01 wildcard certificate managed by Caddy.

---

## Configuration & Components

### Control Plane (`infra-pi-01.home`)

The control plane runs as an **OpenRC service** named `ee-kanban` from `/opt/ee-kanban-runner`. Because `infra-pi-01` is a diskless Alpine PXE client, the service definition and all persistent state survive reboots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`.

| Path on USB mSATA SSD | Purpose |
|---|---|
| `/mnt/telemetry-data/kanban/.board_state.json` | Board state |
| `/mnt/telemetry-data/kanban/config.json` | Runtime config |
| `/mnt/telemetry-data/kanban/archive/` | Timestamped snapshots |
| `/mnt/telemetry-data/kanban/projects/<ID>` | Per-project Git repos |

### Staging Plane (`sandbox.home`)

Receives project artifacts over SSH using `tar --exclude=.git` into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. A detached HTTP server on port **8095** serves live prototypes for sandbox QA.

### Key Features & API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | GET | List active projects & archives |
| `/api/project/archive` | POST | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | POST | Restore from archive snapshot |
| `/api/project/archive/delete` | POST | Permanently remove archive |
| `/api/project/deploy-sandbox` | POST | Sync files to sandbox, restart `:8095` |

The **Real-Time Live Preview** (`🖥️ Live Preview`) provides a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes or patches.

---

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|---|---|---|
| `infra-pi-01.home` | `8088` | Kanban board & API |
| `sandbox.home` | `8095` | Sandbox preview HTTP |
| `pihole.home` | `80/443` | DNS + redirect ingress |

### Service Management

The `ee-kanban` service is managed via **OpenRC** (not systemd, as `infra-pi-01` runs Alpine Linux). It starts automatically on boot from the apkovl overlay.

### Deploying Updates

Updates are pushed via Ansible from the homelab-iac repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook syncs the latest Kanban runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarts the OpenRC service.

### Sandbox Sync Flow

When triggered via the `🚀 Sandbox` button or `POST /api/project/deploy-sandbox`, the control plane:

1. Archives the project directory (excluding `.git`).
2. Transfers the tarball to `sandbox.home` over SSH.
3. Extracts into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. Restarts the detached HTTP server on `:8095`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **LLM** | Large Language Model — AI model used for task decomposition and code generation |
| **API** | Application Programming Interface — HTTP endpoints for programmatic control |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — boots a machine over the network (no local disk) |
| **OpenRC** | Init system used by Alpine Linux for service management |
| **apkovl** | Alpine Package Keeper Overlay — tarball preserving packages/config across PXE reboots |
| **SSD** | Solid-State Drive — persistent storage medium |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **Git** | Distributed version control system for tracking code changes |
| **Ansible** | Automation tool for configuring and deploying systems via YAML playbooks |
| **Caddy** | Web server that automates TLS certificate management |
| **srcdoc** | HTML attribute allowing inline iframe content rendering |
| **QA** | Quality Assurance — automated testing layer for behavioral correctness |
| **302** | HTTP redirect status code — temporarily routes request to another URL |

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:41 AM EST.*
