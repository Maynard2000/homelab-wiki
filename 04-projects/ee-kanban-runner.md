# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE [Kanban](/glossary#kanban) + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **[EVT](/glossary#evt)**, **[DVT](/glossary#dvt)**, and **[PVT](/glossary#pvt)** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the [LLM](/06-learning/how-rag-works) reasons about system structure.
2. **[Gate](/glossary#gate)** — A validation checkpoint that must pass before implementation begins.
3. **[Atomic Dev](/glossary#atomic-dev) Decomposition** — Breaks approved work into isolated, individually testable units.

Each decomposed task undergoes per-function unit tests and a behavioral sandbox QA layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is **LLM-agnostic**, accepting any OpenAI-compatible endpoint for portability across cloud and local inference backends.

### Homelab Architecture (Split Control vs. Execution)

The platform separates responsibilities across two planes with DNS-level ingress:

| Plane | Host | Role |
|---|---|---|
| Control & Repo | `infra-pi-01` (`:8088`) | Kanban board, API, Git repos |
| Staging & Runtime | `sandbox.home` (`:8095`) | Live prototype serving |
| Ingress & DNS | `pihole.home` | Split-DNS redirect, TLS |

**Control Plane & Repo Host** (`infra-pi-01.home:8088`) runs as an OpenRC service (`ee-kanban`) from `/opt/ee-kanban-runner`. It persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Board state (`.board_state.json`), config (`config.json`), archives (`archive/`), and per-project Git repos (`projects/<PROJECT_ID>`) live on the persistent USB mSATA SSD at `/mnt/telemetry-data/kanban`.

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS in Caddy.

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Purpose |
|---|---|---|
| List Projects | `GET /api/projects` | Active projects + archives |
| Archive | `POST /api/project/archive` | Snapshot tasks & Git repo |
| Restore | `POST /api/project/restore` | Restore from snapshot |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to sandbox.home |

### Real-Time Live Preview

The **Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches. This gives immediate visual feedback during the atomic dev decomposition phase without leaving the Kanban board.

### Sandbox Deployment

`POST /api/project/deploy-sandbox` syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to keep the staging copy lean.

### Metrics & Hardware Telemetry

The `lab-runner/metrics_ring.py` module collects GPU load, power draw (via INA3221 I²C sensors), and thermal zone temperatures from the execution hardware. It reads from standard Linux sysfs paths (`/sys/devices/gpu.0/load`, `/sys/class/thermal/thermal_zone*/temp`) and emits structured metrics for monitoring resource utilization during AI task execution.

## Deployment & Wiring

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Because the host boots diskless via Alpine PXE, persistence is handled through the `infra-pi-01.apkovl.tar.gz` overlay archive stored on `pihole.home`. This ensures the service binary, configuration, and project data survive every reboot.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban API & UI | `8088` | HTTP |
| Sandbox Preview | `8095` | HTTP |
| DNS/Redirect | `80/443` | HTTP/HTTPS |

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Storage Layout

| Path | Purpose |
|---|---|
| `/opt/ee-kanban-runner` | Service binary & code |
| `/mnt/telemetry-data/kanban` | Persistent board state & repos |
| `/mnt/ssd/ee-sandbox/` | Sandbox staging (sandbox.home) |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design functionality |
| **DVT** | Design Validation Test — second phase confirming the design meets specs under real conditions |
| **PVT** | Production Validation Test — final phase validating the design at manufacturing scale |
| **Kanban** | Visual workflow board with columns representing task states (e.g., To Do, In Progress, Done) |
| **LLM** | Large Language Model — AI model (e.g., GPT, Llama) used for code generation and reasoning |
| **OpenRC** | Lightweight init system used by Alpine Linux for managing services |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **apkovl** | Alpine Linux overlay archive — tarball preserving user data across diskless reboots |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **IaC** | Infrastructure as Code — managing servers via declarative config files (e.g., Ansible) |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **API** | Application Programming Interface — HTTP endpoints for programmatic interaction |
| **GPU** | Graphics Processing Unit — specialized processor used for AI inference acceleration |
| **I²C** | Inter-Integrated Circuit — low-speed serial bus for sensor communication |
| **sysfs** | Linux virtual filesystem exposing kernel and hardware device information |
| **srcdoc** | HTML iframe attribute for embedding inline HTML content directly |

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:09 PM EST.*
