# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE [Kanban](/glossary#kanban) + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **[EVT](/glossary#evt)**, **[DVT](/glossary#dvt)**, and **[PVT](/glossary#pvt)** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the [LLM](/06-learning/how-rag-works) reasons about system structure.
2. **Gate** — A validation checkpoint that must pass before implementation begins.
3. **[Atomic Dev](/glossary#atomic-dev) Decomposition** — Breaks approved work into isolated, individually testable units.

Each decomposed task undergoes per-function unit tests and a behavioral sandbox QA layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is LLM-agnostic, accepting any OpenAI-compatible endpoint for portability across cloud and local inference backends.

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

---

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Action |
|---|---|---|
| List projects | `GET /api/projects` | Active + archive snapshots |
| Archive project | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore project | `POST /api/project/restore` | Restore to workspace |
| Delete archive | `POST /api/project/archive/delete` | Permanent removal |
| Deploy sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle management. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls those snapshots back into the active workspace. Deletion is permanent—no trash, no undo.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with:

- Live local browser `srcdoc` rendering
- `</> Code` toggle for source inspection
- Auto-refresh triggered on `AI-Dev` file writes and patches

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This gives you a live, externally accessible prototype without touching the control plane.

### Metrics & Hardware Telemetry

The runner integrates with `metrics_ring.py` for hardware-level observability. It reads GPU load from `/sys/devices/gpu.0/load`, power draw via INA3221 I²C sensors (`/sys/bus/i2c/drivers/ina3221/`), and thermal data from `/sys/class/thermal/thermal_zone*/temp`. This feeds into Prometheus-style metrics for monitoring AI workload intensity on edge hardware.

---

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** (not systemd) on the Alpine Linux diskless boot. The service definition lives in `/etc/init.d/ee-kanban` and starts from `/opt/ee-kanban-runner`. Because `infra-pi-01` boots via PXE, all persistent state is stored on the USB mSATA SSD and restored via the `apkovl` overlay tarball hosted on `pihole.home`.

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles file sync, service restart, and any dependency updates. The inventory file (`inventory.ini`) maps `infra-pi-01` and `sandbox.home` to their respective hosts.

### Port & Network Summary

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP/HTTPS |
| Sandbox preview | `8095` | HTTP |
| DNS & TLS ingress | `53`, `443` | DNS/TLS |

### SSH Artifact Transfer

Sandbox deployments use SSH with `tar --exclude=.git` to transfer project artifacts to `sandbox.home:/mnt/ssd/ee-sandbox/<PROJECT_ID>`. The `.git` directory is excluded to reduce transfer size and avoid conflicts with the control plane's authoritative repo history.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first prototype build phase to verify design feasibility |
| **DVT** | Design Validation Test — second phase confirming the design meets specs under real conditions |
| **PVT** | Production Validation Test — final phase validating the design at manufacturing scale |
| **Kanban** | Visual workflow management method using boards and cards to track task state |
| **LLM** | Large Language Model — AI model (e.g., GPT, Llama) used for reasoning and code generation |
| **OpenRC** | Init system used by Alpine Linux; manages services via `/etc/init.d/` scripts |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **APKOVl** | Alpine Package Keeper Overlay — tarball storing persistent config across PXE reboots |
| **mSATA** | Mini-SATA — compact SSD form factor used for persistent storage on embedded boards |
| **IaC** | Infrastructure as Code — managing servers via declarative configs (Ansible, Terraform) |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **Caddy** | Web server with automatic HTTPS; used here for TLS termination |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **API** | Application Programming Interface — HTTP endpoints for programmatic interaction |
| **INA3221** | I²C power monitor chip used to measure voltage and current on hardware rails |
| **I²C** | Inter-Integrated Circuit — low-speed serial bus for sensor communication |
| **GPU** | Graphics Processing Unit — parallel compute hardware used for AI inference |
| **Prometheus** | Metrics collection and alerting toolkit; standard for infrastructure monitoring |
| **Split-DNS** | DNS configuration that resolves internal hostnames differently from public ones |

---
*Curated by Raphael from Git + RAG on 2026-12-22 11:56 AM EST.*
