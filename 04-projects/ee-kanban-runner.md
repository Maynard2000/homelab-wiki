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

**Control Plane & Repo Host** (`infra-pi-01.home:8088`) runs as an OpenRC service (`ee-kanban`) from `/opt/ee-kanban-runner`. It persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Board state (`.board_state.json`), config (`config.json`), archives (`archive/`), and per-project Git repos (`projects/<PROJECT_ID>`) all live on the persistent USB mSATA SSD at `/mnt/telemetry-data/kanban`.

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, secured by Cloudflare DNS-01 wildcard TLS in Caddy.

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Purpose |
|---|---|---|
| List Projects | `GET /api/projects` | Active projects & archives |
| Archive | `POST /api/project/archive` | Snapshot tasks + Git repo |
| Restore | `POST /api/project/restore` | Restore from archive |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to sandbox.home |

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches. This gives immediate visual feedback as the AI agent generates or modifies prototype code.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to keep the staging directory clean of version control metadata.

### Multi-Project & Archive Manager

The **📁 Projects & Archives** interface manages the full lifecycle of a hardware project. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls them back into the active workspace. This enables clean transitions between EVT, DVT, and PVT phases without losing historical state.

### Metrics & Hardware Telemetry

The `metrics_ring.py` module collects GPU utilization, power draw (via INA3221 sensors), and thermal zone temperatures from the host. It reads from `/sys/devices/gpu.0/load`, `/sys/class/drm/card*/gt_cur_freq_mhz`, and `/sys/class/thermal/thermal_zone*/temp`, providing real-time hardware health context alongside AI task execution.

## Deployment & Wiring

### Service Management

The EE Kanban runner operates as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. The service binary lives at `/opt/ee-kanban-runner` and is persisted across diskless Alpine PXE reboots via the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`.

### Port Summary

| Service | Port | Host |
|---|---|---|
| Kanban API & Board | `8088` | `infra-pi-01` |
| Sandbox Preview | `8095` | `sandbox.home` |
| DNS / TLS Ingress | `80/443` | `pihole.home` |

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab-iac repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles file synchronization, service restarts, and any configuration changes needed to bring the runner up to date.

### Storage Layout

| Path | Purpose |
|---|---|
| `/opt/ee-kanban-runner` | Service binary & code |
| `/mnt/telemetry-data/kanban` | Persistent board state & repos |
| `/mnt/ssd/ee-sandbox/` | Sandbox staging on sandbox.home |
| `archive/` | Timestamped project snapshots |

### Network Flow

1. User accesses `http://kanban.home` → Pi-hole issues `302` redirect.
2. Browser lands on `https://maynard-homelab.dev` (Caddy TLS termination).
3. Request routes to `infra-pi-01.home:8088` for Kanban API.
4. Sandbox deploys push artifacts to `sandbox.home:8095` via SSH.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design intent |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **Kanban** | Visual workflow management method using boards, columns, and cards |
| **LLM** | Large Language Model — AI model (e.g., GPT, Llama) used for reasoning and code generation |
| **OpenRC** | Init system used by Alpine Linux for managing services |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **APKOVl** | Alpine Package Keep Over — overlay archive persisting changes across reboots |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **TLS** | Transport Layer Security — cryptographic protocol for HTTPS encryption |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **Caddy** | Web server with automatic HTTPS and reverse proxy capabilities |
| **Ansible** | Automation tool for configuration management and application deployment |
| **Git** | Distributed version control system for tracking code changes |
| **srcdoc** | HTML iframe attribute for embedding inline HTML content directly |
| **GPU** | Graphics Processing Unit — specialized processor for parallel computation |
| **INA3221** | I2C power monitor chip for measuring voltage and current draw |
| **mSATA** | Mini-SATA form factor SSD used for compact persistent storage |

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:55 PM EST.*
