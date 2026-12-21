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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, secured by a Cloudflare DNS-01 wildcard TLS certificate managed in Caddy.

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Action |
|---|---|---|
| Multi-Project & Archives | `GET /api/projects` | Lists active projects + archives |
| Archive snapshot | `POST /api/project/archive` | Snapshots tasks, artifacts, Git |
| Archive restore | `POST /api/project/restore` | Restores into active workspace |
| Archive delete | `POST /api/project/archive/delete` | Permanently removes snapshot |
| Sandbox deploy | `POST /api/project/deploy-sandbox` | Syncs files to `sandbox.home:8095` |

**Real-Time Live Preview** (`🖥️ Live Preview`) provides a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches.

### Persistent Storage Layout

All stateful data resides on the USB [mSATA](/glossary#msata) SSD:

| Path | Contents |
|---|---|
| `/mnt/telemetry-data/kanban/.board_state.json` | Board state |
| `/mnt/telemetry-data/kanban/config.json` | Runner config |
| `/mnt/telemetry-data/kanban/archive/` | Timestamped snapshots |
| `/mnt/telemetry-data/kanban/projects/<ID>` | Per-project Git repos |

### Hardware Telemetry Integration

The runner integrates with hardware monitoring via `metrics_ring.py`, which reads GPU load from `/sys/devices/gpu.0/load`, power draw from INA3221 I²C sensors (`/sys/bus/i2c/drivers/ina3221`), and thermal data from `/sys/class/thermal/thermal_zone*/temp`. This enables real-time resource awareness during AI task execution on edge hardware such as the AGX Orin.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** (not systemd) on Alpine Linux. It starts from `/opt/ee-kanban-runner` and is configured to survive diskless PXE reboots through the `apkovl` overlay mechanism persisted on `pihole.home`.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP/HTTPS |
| Sandbox preview | `8095` | HTTP |

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarting the OpenRC service.

### Sandbox Deployment Flow

1. Developer triggers `POST /api/project/deploy-sandbox` from the Kanban UI.
2. Runner packages project files via `tar --exclude=.git`.
3. Archive is transferred over SSH to `sandbox.home:/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. A detached HTTP server restarts on port `8095`, serving the live prototype.

### DNS & TLS Wiring

- `pihole.home` resolves `kanban.home` and issues a `302` redirect to `https://maynard-homelab.dev`.
- [Caddy](/glossary#caddy) manages [TLS](/glossary#tls) via Cloudflare DNS-01 challenge for wildcard certificates.
- No inbound port forwarding required for external access; all TLS termination happens at the Caddy reverse proxy.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase confirming design meets specifications |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual workflow management method using boards and cards to track task states |
| **LLM** | Large Language Model — AI model capable of reasoning and code generation |
| **OpenRC** | Init system used by Alpine Linux for service management (alternative to systemd) |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **apkovl** | Alpine Linux overlay archive — persists packages/config across reboots |
| **IaC** | Infrastructure as Code — managing infrastructure via declarative code (Ansible) |
| **AGX Orin** | NVIDIA embedded AI computing platform with GPU and I²C sensor interfaces |
| **INA3221** | Texas Instruments I²C power monitor chip for measuring voltage/current |
| **DNS-01** | ACME challenge method proving domain ownership via DNS record for TLS |
| **Caddy** | Web server acting as reverse proxy with automatic HTTPS/TLS management |
| **srcdoc** | HTML iframe attribute for embedding inline HTML content directly |
| **mSATA SSD** | Compact solid-state drive form factor used for persistent USB storage |

---
*Curated by Raphael from Git + RAG on 2026-12-21 03:55 PM EST.*
