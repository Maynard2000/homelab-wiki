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

---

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
| Git repos | `projects/<PROJECT_ID>` (per-project, bare or working) |

The control plane runs as a diskless Alpine Linux node. All mutable state lives on the USB mSATA SSD, surviving PXE re-provisions. The `apkovl` overlay tarball on `pihole.home` ensures the OpenRC service definition and package set are reapplied on every boot.

### Staging Plane (`sandbox.home`)

Receives project artifacts via SSH using `tar --exclude=.git` into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. A detached HTTP server on port `8095` serves live prototypes for sandbox QA review.

### Key API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/projects` | GET | List active projects & archive snapshots |
| `/api/project/archive` | POST | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | POST | Restore from archive snapshot |
| `/api/project/archive/delete` | POST | Permanently remove archive |
| `/api/project/deploy-sandbox` | POST | Sync files to `sandbox.home`, restart preview |

### Live Preview

A docked split-pane drawer provides real-time local browser `srcdoc` rendering with a `</> Code` toggle and auto-refresh triggered on `AI-Dev` file writes or patches.

---

## Deployment & Wiring

### Ports & Network

| Host | Port | Role |
|------|------|------|
| `infra-pi-01.home` | `8088` | Kanban API & board UI |
| `sandbox.home` | `8095` | Live prototype HTTP server |
| `pihole.home` | `53` / `80` | DNS + redirect ingress |

### Service Management

The Kanban runner is managed as an **OpenRC** service (not systemd) on Alpine Linux:

```bash
rc-service ee-kanban start
rc-service ee-kanban stop
rc-service ee-kanban restart
```

The service binary and configuration reside at `/opt/ee-kanban-runner`. On diskless PXE boot, the `apkovl` overlay restores this directory automatically.

### Deploying Updates

Updates are pushed via Ansible from the homelab-iac repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Sandbox Deployment Flow

1. Developer triggers `POST /api/project/deploy-sandbox` from the Kanban UI.
2. Control plane SSHes to `sandbox.home` and syncs project files via `tar --exclude=.git`.
3. Files land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. The detached preview HTTP server restarts on `:8095`.
5. Developer reviews the live prototype in the sandbox QA iframe.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase confirming the design meets spec under real conditions |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **TDD** | Test-Driven Development — writing tests before code to enforce correctness |
| **LLM** | Large Language Model — AI model used for architectural reasoning and code generation |
| **OpenRC** | Init system used by Alpine Linux; manages services via `rc-service` commands |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **apkovl** | Alpine Package Overlay — tarball preserving packages/config across PXE reboots |
| **mSATA** | Mini-SATA SSD form factor used for compact persistent storage |
| **DNS-01** | ACME challenge method proving domain ownership via DNS TXT records (used for wildcard TLS) |
| **Caddy** | Web server handling TLS termination and reverse proxying |
| **srcdoc** | HTML iframe attribute allowing inline document rendering without a separate URL |
| **Split-DNS** | DNS configuration returning different answers based on query source (internal vs. external) |
| **Kanban** | Visual workflow board with columns representing task states (e.g., To Do, In Progress, Done) |
| **Sandbox** | Isolated environment for testing/previewing code without affecting production |

---
*Curated by Raphael from Git + RAG on 2026-12-14 11:34 PM EST.*
