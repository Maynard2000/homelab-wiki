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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS via Caddy.

## Configuration & Components

### Key Features & API Endpoints

**Multi-Project & Archive Manager** (`📁 Projects & Archives`):

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |

**Real-Time Live Preview** (`🖥️ Live Preview`):
Docked split-pane drawer with live local browser `srcdoc` rendering, `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches.

**Sandbox Deployment** (`🚀 Sandbox`):
`POST /api/project/deploy-sandbox` syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`.

### Persistent Storage Layout

All stateful data resides on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner & LLM config |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

### Metrics & Hardware Telemetry

The `metrics_ring.py` module collects GPU utilization, power draw (via INA3221 I²C sensors), and thermal zone temperatures from the host hardware, feeding real-time telemetry into the runner's monitoring loop.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and all runtime dependencies are baked into the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. This ensures the Kanban runner survives every reboot without manual intervention.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles code sync, service restarts, and any configuration changes required for the new release.

### Port & DNS Summary

| Service | Port | DNS Name |
|---|---|---|
| Kanban board & API | `8088` | `kanban.home` → `maynard-homelab.dev` |
| Sandbox preview | `8095` | `sandbox.home` |
| DNS & TLS ingress | `443` | `pihole.home` (Caddy) |

### Sandbox Artifact Flow

1. Developer triggers `POST /api/project/deploy-sandbox` from the Kanban UI.
2. Runner tars the project directory (excluding `.git`) and SCPs it to `sandbox.home`.
3. Artifacts land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. A detached HTTP server restarts on `:8095`, serving the live prototype.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets spec in real conditions. |
| **PVT** | *Production Validation Test* — Final phase validating manufacturing readiness at scale. |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) used for task decomposition. |
| **API** | *Application Programming Interface* — HTTP endpoints the Kanban board exposes. |
| **DNS** | *Domain Name System* — Resolves hostnames like `kanban.home` to IP addresses. |
| **TLS** | *Transport Layer Security* — Encryption protocol for HTTPS; here via Cloudflare DNS-01. |
| **PXE** | *Preboot Execution Environment* — Network boot protocol used by `infra-pi-01`. |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management. |
| **IaC** | *Infrastructure as Code* — Declarative config managed via Ansible playbooks. |
| **SCP** | *Secure Copy Protocol* — SSH-based file transfer to the sandbox host. |
| **INA3221** | I²C power monitor chip used for hardware power telemetry. |
| **SSD** | *Solid State Drive* — Persistent USB mSATA storage for board state and repos. |
| **Split-DNS** | Internal DNS zone that resolves `.home` names to local IPs. |
| **Kanban** | Visual workflow board tracking tasks through stages (Architect → Gate → Dev). |
| **Caddy** | Web server handling TLS termination and reverse-proxy routing. |
| **srcdoc** | HTML attribute for inline iframe content, used in live preview rendering. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 08:45 AM EST.*
