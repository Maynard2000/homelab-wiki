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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev` (Cloudflare DNS-01 wildcard TLS in Caddy).

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Purpose |
|---|---|---|
| List Projects | `GET /api/projects` | Active + archived snapshots |
| Archive | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore | `POST /api/project/restore` | Restore from archive |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

### Real-Time Live Preview

A docked split-pane drawer provides live local browser `srcdoc` rendering with a `</> Code` toggle and auto-refresh on `AI-Dev` file writes/patches. This gives immediate visual feedback during the atomic development loop.

### Sandbox Deployment

`POST /api/project/deploy-sandbox` syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to keep the staging copy lean.

### Metrics & Hardware Telemetry

The `metrics_ring.py` runner collects GPU load, power draw (via INA3221 I²C sensors), and thermal zone temperatures from `/sys/class/thermal/thermal_zone*/temp` and `/sys/class/drm/card*/gt_cur_freq_mhz`. This feeds resource-aware scheduling so the AI runner can throttle or queue tasks under thermal or power constraints.

## Deployment & Wiring

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Because the host boots diskless via Alpine PXE, persistence is achieved through the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. All mutable state lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban API + UI | `8088` | HTTP/HTTPS |
| Sandbox Preview | `8095` | HTTP |
| DNS/Redirect | `53`/`80` | Pi-hole |

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles file sync, service restart, and any configuration changes needed to bring the runner up to date.

### Persistence & Disaster Recovery

- **Board state**: `.board_state.json` on SSD — survives reboots.
- **PXE overlay**: `apkovl.tar.gz` on Pi-hole — restores OS config on fresh PXE boot.
- **Archives**: Timestamped snapshots in `archive/<ID>_<TS>/` — manual rollback via `POST /api/project/restore`.
- **Git repos**: Per-project repos in `projects/<PROJECT_ID>` — full version history preserved on SSD.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual workflow board with columns representing task states |
| **LLM** | Large Language Model — AI model powering the autonomous task runner |
| **Gate** | Validation checkpoint that must pass before work proceeds |
| **Atomic Dev** | Smallest indivisible unit of development work, individually testable |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless clients |
| **apkovl** | Alpine Linux overlay archive — persists config across diskless reboots |
| **mSATA** | Mini-SATA SSD form factor used for persistent USB storage |
| **IaC** | Infrastructure as Code — declarative config managed via tools like Ansible |
| **INA3221** | I²C power monitor chip for measuring voltage/current on rails |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS |
| **DNS-01** | ACME challenge type proving domain ownership via DNS record |
| **srcdoc** | HTML iframe attribute for inline document rendering |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and commands |

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:46 PM EST.*
