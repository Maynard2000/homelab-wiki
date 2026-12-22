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

**Control Plane & Repo Host** (`infra-pi-01.home:8088`) runs as an OpenRC service (`ee-kanban`) from `/opt/ee-kanban-runner`. It persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Board state (`.board_state.json`), config (`config.json`), archives (`archive/`), and per-project Git repos (`projects/<PROJECT_ID>`) live on the persistent USB mSATA SSD at `/mnt/telemetry-data/kanban`.

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS in Caddy.

---

## Configuration & Components

### Key API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle management. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls them back into the active workspace. Deletion is permanent—no trash bin.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with:

- Live local browser `srcdoc` rendering
- `</> Code` toggle for source inspection
- Auto-refresh triggered on `AI-Dev` file writes and patches

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This gives you a remote, shareable URL for hardware prototype validation without exposing the control plane.

### Metrics & Hardware Telemetry

The `metrics_ring.py` module collects GPU utilization, power draw (via INA3221 I²C sensors), and thermal zone temperatures from the execution hardware. It reads from `/sys/devices/gpu.0/load`, `/sys/class/thermal/thermal_zone*/temp`, and `/sys/class/drm/card*/gt_cur_freq_mhz` depending on the platform's available interfaces. This feeds resource-aware scheduling so the AI runner doesn't overwhelm the hardware under test.

---

## Deployment & Wiring

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Because the Pi boots diskless via PXE, the service definition and all runtime state are persisted through the Alpine overlay archive (`infra-pi-01.apkovl.tar.gz`) hosted on `pihole.home`. On every boot, the overlay is fetched and applied before the service starts.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

### Deploying Updates

Push changes via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles file sync, service restart, and any dependency updates. The `sandbox.home` target (an AGX Orin-class device with Realtek RTL8822CE Wi-Fi) receives artifacts over SSH and manages its own preview server lifecycle independently.

### Persistence Paths

| Path | Host | Contents |
|---|---|---|
| `/mnt/telemetry-data/kanban` | `infra-pi-01` | Board state, config, repos |
| `/opt/ee-kanban-runner` | `infra-pi-01` | Service binary & scripts |
| `/mnt/ssd/ee-sandbox/` | `sandbox.home` | Deployed project artifacts |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — second phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual workflow board with columns representing task states (e.g., To Do, In Progress, Done) |
| **LLM** | Large Language Model — AI model used for architectural reasoning and code generation |
| **Atomic Dev** | Decomposition of work into the smallest individually testable units |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **APKOVl** | Alpine Package Keeper Overlay — tarball persisting packages/config across reboots |
| **Split-DNS** | DNS configuration that resolves internal hostnames differently from public ones |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS connections |
| **DNS-01** | ACME challenge method proving domain ownership via DNS record for TLS certs |
| **I²C** | Inter-Integrated Circuit — low-speed serial bus for sensor communication |
| **INA3221** | Texas Instruments power monitor chip readable over I²C |
| **AGX Orin** | NVIDIA Jetson AGX Orin — embedded ARM compute module used as sandbox runtime |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and command execution |
| **srcdoc** | HTML iframe attribute for inline document rendering without external URLs |
| **mSATA** | Mini-SATA form factor SSD used for persistent storage on compact hosts |

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:16 AM EST.*
