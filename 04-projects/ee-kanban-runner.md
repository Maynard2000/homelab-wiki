# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE [Kanban](/glossary#kanban) + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **[EVT](/glossary#evt)**, **[DVT](/glossary#dvt)**, and **[PVT](/glossary#pvt)** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the [LLM](/06-learning/how-rag-works) reasons about system structure.
2. **Gate** — A validation checkpoint that must pass before implementation begins.
3. **Atomic Dev Decomposition** — Breaks approved work into isolated, individually testable units.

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
| Restore | `POST /api/project/restore` | Restore from archive |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to sandbox.home |

### Real-Time Live Preview

A docked split-pane drawer provides live local browser `srcdoc` rendering with a `</> Code` toggle and auto-refresh on `AI-Dev` file writes/patches. This gives immediate visual feedback during atomic development cycles without leaving the Kanban interface.

### Sandbox Deployment

The `POST /api/project/deploy-sandbox` endpoint syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to keep the staging environment lean.

### Metrics & Hardware Telemetry

The `metrics_ring.py` runner collects GPU load, power draw (via INA3221 I²C sensors), and thermal zone temperatures from `/sys/class/thermal/thermal_zone*/temp` and `/sys/class/drm/card*/gt_cur_freq_mhz`. This feeds real-time hardware health data into the Kanban board for monitoring test runs on edge devices like the AGX Orin.

## Deployment & Wiring

### Ports & Services

| Service | Port | Host |
|---|---|---|
| Kanban Board & API | `8088` | `infra-pi-01` |
| Sandbox Preview | `8095` | `sandbox.home` |
| DNS/Redirect | `80/443` | `pihole.home` |

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on Alpine Linux. It starts from `/opt/ee-kanban-runner` and survives diskless PXE reboots because the `apkovl` overlay archive is served by `pihole.home` and applied at boot.

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab-iac repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles file sync, service restart, and any configuration changes needed to bring the control plane up to date.

### Persistence Strategy

All mutable state lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`. The `apkovl` tarball on `pihole.home` ensures the OS-level configuration (service definitions, network setup) survives PXE re-provisioning. Together, these two layers guarantee zero data loss across reboots.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability |
| **PVT** | Production Validation Test — final phase validating production process |
| **Kanban** | Visual workflow board with columns representing task states |
| **LLM** | Large Language Model — AI model powering the Architect and Dev stages |
| **Gate** | A validation checkpoint that must pass before work proceeds |
| **Atomic Dev** | Decomposition of tasks into small, individually testable units |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless clients |
| **apkovl** | Alpine Package Keep Overlay — tarball preserving config across PXE boots |
| **mSATA** | Mini-SATA SSD form factor used for persistent USB storage |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **Caddy** | Web server handling TLS termination and reverse proxying |
| **Ansible** | Automation tool for configuration management and deployment |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and commands |
| **INA3221** | I²C power monitor chip used for hardware telemetry |
| **GPU** | Graphics Processing Unit — parallel compute hardware |
| **API** | Application Programming Interface — HTTP endpoints for programmatic access |
| **AGX Orin** | NVIDIA embedded AI computer used as an edge inference device |

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:01 PM EST.*
