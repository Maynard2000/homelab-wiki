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
| State path | `/mnt/telemetry-data/kanban` on USB mSATA SSD |
| Board state | `.board_state.json` |
| Config | `config.json` |
| Archives | `archive/` (timestamped snapshots) |
| Git repos | `projects/<PROJECT_ID>` (per-project) |

### Staging Plane (`sandbox.home`)

| Component | Detail |
|-----------|--------|
| Artifact path | `/mnt/ssd/ee-sandbox/<PROJECT_ID>` |
| Sync method | SSH `tar --exclude=.git` |
| Serve port | `8095` (detached HTTP server) |

### Key API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/projects` | GET | List active projects & archives |
| `/api/project/archive` | POST | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | POST | Restore from archive snapshot |
| `/api/project/archive/delete` | POST | Permanently remove archive |
| `/api/project/deploy-sandbox` | POST | Sync to sandbox & restart preview |

### Real-Time Live Preview

The UI includes a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic decomposition phase without leaving the Kanban board.

### Sandbox Deployment Flow

When triggered via `POST /api/project/deploy-sandbox`, the control plane syncs project files over SSH to `sandbox.home` and restarts the detached preview HTTP server on port `8095`. This isolates runtime execution from the control plane, preventing resource contention on the Pi.

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|------|------|---------|
| `infra-pi-01.home` | `8088` | Kanban board + API |
| `sandbox.home` | `8095` | Live prototype server |
| `pihole.home` | `80/443` | DNS + redirect ingress |

### Service Management

The Kanban runner runs as an **OpenRC** service (not systemd) because `infra-pi-01` boots diskless Alpine Linux via PXE. The service definition lives at `/opt/ee-kanban-runner` and is persisted across reboots through the `apkovl` overlay archive stored on `pihole.home`. This means the service survives full power cycles without local storage dependency.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarting the OpenRC service.

### Persistence Strategy

Because `infra-pi-01` is diskless (PXE-booted Alpine), all mutable state is written to the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`. The `apkovl` tarball on `pihole.home` captures package selections and service configurations, enabling full disaster recovery by re-PXE-booting and pulling the overlay.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability and reliability |
| **PVT** | Production Validation Test — final phase validating production-line readiness |
| **Kanban** | Visual task management board with columns representing workflow stages |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **API** | Application Programming Interface — HTTP endpoints for programmatic access |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Init system used by Alpine Linux (alternative to systemd) |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTPS traffic |
| **DNS-01** | DNS-based certificate challenge method for wildcard TLS certs |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **APK OVL** | Alpine Package Overlay — tarball persisting packages/config across PXE boots |
| **SSD** | Solid-State Drive — fast non-volatile storage |
| **HTTP** | HyperText Transfer Protocol — foundation of web communication |
| **srcdoc** | HTML attribute embedding inline document content in an iframe |
| **Git** | Distributed version control system for tracking code changes |
| **Ansible** | Automation tool for provisioning and deploying via YAML playbooks |

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:23 PM EST.*
