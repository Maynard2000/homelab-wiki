# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE Kanban + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **EVT**, **DVT**, and **PVT** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the LLM reasons about system structure.
2. **Gate** — A validation checkpoint that must pass before implementation begins.
3. **Atomic Dev Decomposition** — Breaks approved work into isolated, individually testable units.

Each decomposed task undergoes **per-function unit tests** and a **behavioral sandbox QA** layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is LLM-agnostic, accepting any OpenAI-compatible endpoint for portability across cloud and local inference backends.

### Homelab Architecture (Split Control vs. Execution)

The platform separates responsibilities across two planes with DNS-level ingress:

| Plane | Host | Role |
|---|---|---|
| Control & Repo | `infra-pi-01` (`:8088`) | Kanban board, API, Git repos |
| Staging & Runtime | `sandbox.home` (`:8095`) | Live prototype serving |
| Ingress & DNS | `pihole.home` | Split-DNS redirect, TLS |

**Control Plane & Repo Host** (`infra-pi-01.home:8088`) runs as an OpenRC service (`ee-kanban`) from `/opt/ee-kanban-runner`. It persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Board state (`.board_state.json`), config (`config.json`), archives (`archive/`), and per-project Git repos (`projects/<PROJECT_ID>`) all live on the persistent USB mSATA SSD at `/mnt/telemetry-data/kanban`.

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS in Caddy.

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Purpose |
|---|---|---|
| List Projects | `GET /api/projects` | Active + archived snapshots |
| Archive | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore | `POST /api/project/restore` | Restore from archive |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides full lifecycle management: archiving snapshots tasks, artifacts, and Git repos into timestamped directories (`archive/<ID>_<TS>/`), restoring them back into the active workspace, and permanently deleting old snapshots.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` via `POST /api/project/deploy-sandbox` and restarts the detached preview HTTP server on `:8095`.

### Persistence & Storage Layout

All stateful data resides on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

The `infra-pi-01` node boots diskless via Alpine PXE. Its `apkovl` overlay (containing the OpenRC service definition and any local config) is stored on `pihole.home` and fetched at boot, ensuring the `ee-kanban` service starts automatically after every reboot without local persistent storage on the Pi itself.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| Kanban API & UI | `8088` | HTTP |
| Sandbox Preview | `8095` | HTTP |
| Caddy TLS Proxy | `443` | HTTPS |

### Service Management

The `ee-kanban` service runs under **OpenRC** (not systemd), consistent with the Alpine Linux base on `infra-pi-01`. The service definition is baked into the `apkovl` overlay and starts from `/opt/ee-kanban-runner`.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Sandbox Artifact Transfer

Project artifacts are transferred to the staging plane over SSH using:

```bash
tar --exclude=.git | ssh sandbox.home "tar -x -C /mnt/ssd/ee-sandbox/<PROJECT_ID>"
```

The `.git` directory is excluded to keep sandbox payloads lean. The preview HTTP server on `sandbox.home:8095` is restarted in detached mode after each sync.

### DNS & TLS Flow

1. User navigates to `http://kanban.home`.
2. Pi-hole split-DNS resolves and issues a `302` redirect to `https://maynard-homelab.dev`.
3. Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate and proxies to `infra-pi-01:8088`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **API** | Application Programming Interface — HTTP endpoints for programmatic access |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **SSH** | Secure Shell — encrypted remote command and file transfer protocol |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **apkovl** | Alpine Package Overlay — tarball preserving local config across PXE reboots |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **SSD** | Solid-State Drive — fast persistent storage medium |
| **QA** | Quality Assurance — automated testing and validation layer |
| **HTTP** | HyperText Transfer Protocol — foundation of web data transfer |
| **Caddy** | Web server providing automatic HTTPS and reverse proxy capabilities |

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:22 PM EST.*
