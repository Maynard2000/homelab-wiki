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

**Multi-Project & Archive Manager** (`📁 Projects & Archives`):

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove an archive |

Archives are timestamped and stored under `archive/<ID>_<TS>/`, capturing tasks, artifacts, and the full Git repo for each project.

**Real-Time Live Preview** (`🖥️ Live Preview`):

A docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches. This gives immediate visual feedback as the AI runner generates or modifies code.

**Sandbox Deployment** (`🚀 Sandbox`):

`POST /api/project/deploy-sandbox` syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This enables remote staging and live prototype access without touching the control plane.

### Persistent Storage Layout

All stateful data lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner & LLM config |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

### LLM Agnosticism

The runner accepts any OpenAI-compatible endpoint, making it portable across cloud providers (OpenAI, Anthropic via proxy) and local inference backends (Ollama, vLLM). This avoids vendor lock-in and allows the homelab owner to swap models without code changes.

## Deployment & Wiring

### Ports & Services

| Service | Port | Host |
|---|---|---|
| Kanban board & API | `8088` | `infra-pi-01` |
| Sandbox preview server | `8095` | `sandbox.home` |
| DNS & TLS ingress | `80/443` | `pihole.home` |

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on Alpine Linux. Because `infra-pi-01` is diskless (PXE-booted), the service definition and all runtime state are persisted via the `infra-pi-01.apkovl.tar.gz` overlay archive stored on `pihole.home`. This ensures the service survives reboots and PXE re-imaging.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Sandbox Sync Flow

When deploying to the sandbox:

1. The control plane tars project files (excluding `.git`) and transfers them over SSH to `sandbox.home`.
2. Files land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
3. A detached HTTP server restarts on port `8095`, serving the live prototype.

This two-plane split keeps the control plane lean and isolated from runtime workloads, while the sandbox can be torn down or rebuilt independently.

### Hardware Telemetry Integration

The `metrics_ring.py` module in the `lab-runner` repo collects GPU utilization, power draw (via INA3221 I²C sensors), and thermal zone temperatures from `/sys/class/thermal/`. This data feeds into the homelab monitoring stack, providing visibility into the hardware under test during EVT/DVT/PVT cycles.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design intent |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **LLM** | Large Language Model — AI model used for code generation and design reasoning |
| **API** | Application Programming Interface — HTTP endpoints for programmatic control |
| **Git** | Distributed version control system for tracking code changes |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and command execution |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS connections |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **OpenRC** | Dependency-based init system used by Alpine Linux |
| **IaC** | Infrastructure as Code — managing servers via declarative config (Ansible) |
| **SSD** | Solid State Drive — persistent storage medium |
| **GPU** | Graphics Processing Unit — parallel compute hardware monitored via telemetry |
| **I²C** | Inter-Integrated Circuit — low-speed bus for sensor communication (e.g., INA3221) |
| **QA** | Quality Assurance — automated testing and validation layer |
| **HTTP** | HyperText Transfer Protocol — foundation of web data transfer |
| **Caddy** | Web server with automatic HTTPS and reverse proxy capabilities |

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:05 PM EST.*
