# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE [Kanban](/glossary#kanban) + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **[EVT](/glossary#evt)**, **[DVT](/glossary#dvt)**, and **[PVT](/glossary#pvt)** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the [LLM](/06-learning/how-rag-works) reasons about system structure.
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

The runner exposes a REST [API](/glossary#api) for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove an archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to `sandbox.home` |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides timestamped snapshots into `archive/<ID>_<TS>/`, capturing tasks, artifacts, and the full Git repo for each project. Restoration reverses the process back into the active workspace.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` via SSH and restarts the detached preview HTTP server on `:8095`, enabling remote hardware-in-the-loop testing and stakeholder review.

### Metrics & Hardware Telemetry

The `metrics_ring.py` module collects GPU utilization, power draw, and thermal data from the execution hardware. It reads from multiple kernel interfaces depending on the platform:

- **GPU load**: `/sys/devices/gpu.0/load` (Intel) or `/sys/class/drm/card*/gt_cur_freq_mhz` ratio (AMD/Intel discrete).
- **Power**: INA3221 I²C sensors via `/sys/bus/i2c/drivers/ina3221/*/hwmon/hwmon*/power*_input`.
- **Thermal**: `/sys/class/thermal/thermal_zone*/temp`.

This telemetry feeds back into the Kanban board, giving visibility into resource consumption during AI-driven task execution.

### LLM Agnosticism

The runner accepts any OpenAI-compatible API endpoint. This means you can point it at cloud providers (OpenAI, Anthropic via proxy), local inference servers (Ollama, vLLM), or edge devices like the AGX Orin in the homelab. The `config.json` on the control plane holds the endpoint URL and API key.

## Deployment & Wiring

### Ports & Services

| Service | Port | Host | Protocol |
|---|---|---|---|
| Kanban API & UI | `8088` | `infra-pi-01` | HTTP |
| Sandbox Preview | `8095` | `sandbox.home` | HTTP |
| Caddy TLS Ingress | `443` | `pihole.home` | HTTPS |

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on the Alpine Linux diskless boot of `infra-pi-01`. The service script lives in `/etc/init.d/` and points to `/opt/ee-kanban-runner`. Because the host is diskless (PXE-booted), all runtime state is persisted via the `infra-pi-01.apkovl.tar.gz` overlay archive stored on `pihole.home` and restored at boot.

The sandbox preview server on `sandbox.home:8095` runs as a detached process, restarted by the `deploy-sandbox` API call. Project files land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook syncs the latest runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarts the `ee-kanban` OpenRC service. The `inventory.ini` defines host groups and SSH credentials for the control plane and sandbox targets.

### Git Persistence

Each project maintains its own Git repo under `projects/<PROJECT_ID>`. The AI task runner commits changes atomically after each decomposed task passes its unit tests and sandbox QA gate. This gives a full audit trail of AI-generated code changes, with the ability to roll back to any commit or restore from a timestamped archive snapshot.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability |
| **PVT** | Production Validation Test — final phase validating production-line readiness |
| **Kanban** | Visual workflow board with columns representing task states (e.g., Backlog, In Progress, Done) |
| **LLM** | Large Language Model — AI model (e.g., GPT-4, Llama) used for code generation and reasoning |
| **OpenRC** | Lightweight init system used by Alpine Linux, manages services via `/etc/init.d/` scripts |
| **PXE** | Preboot Execution Environment — network boot protocol used for diskless hosts |
| **apkovl** | Alpine Linux overlay archive — tarball preserving runtime state across PXE reboots |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **TLS** | Transport Layer Security — cryptographic protocol providing HTTPS encryption |
| **DNS** | Domain Name System — translates hostnames (e.g

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:39 PM EST.*
