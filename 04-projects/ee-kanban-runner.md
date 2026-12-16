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
| Control & Repo | `infra-pi-01.home` (`:8088`) | Kanban board, API, Git repos |
| Staging & Runtime | `sandbox.home` (`:8095`) | Live prototype serving |
| Ingress & DNS | `pihole.home` | Split-DNS redirect, TLS |

**Control Plane & Repo Host** (`infra-pi-01.home:8088`) runs as an OpenRC service (`ee-kanban`) from `/opt/ee-kanban-runner`. It persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Board state (`.board_state.json`), config (`config.json`), archives (`archive/`), and per-project Git repos (`projects/<PROJECT_ID>`) all live on the persistent USB mSATA SSD at `/mnt/telemetry-data/kanban`.

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS in Caddy.

---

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

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`.

### Persistent Storage Layout

| Path | Contents |
|---|---|
| `/mnt/telemetry-data/kanban` | Board state, config, archives |
| `/mnt/telemetry-data/kanban/projects/<ID>` | Per-project Git repos |
| `/mnt/ssd/ee-sandbox/<ID>` | Deployed sandbox artifacts |

---

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and all persistent state are baked into the `apkovl` overlay archive (`infra-pi-01.apkovl.tar.gz`) hosted on `pihole.home`. On each boot, the overlay is fetched, the service starts automatically, and the Kanban board is available at `:8088`.

### Deploying Updates

Updates are pushed via Ansible from the homelab-iac repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Port & DNS Summary

| Service | Port | DNS Entry |
|---|---|---|
| Kanban Board | `8088` | `kanban.home` → `maynard-homelab.dev` |
| Sandbox Preview | `8095` | `sandbox.home` |
| DNS/TLS | `80/443` | `pihole.home` (Caddy) |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets specs in realistic conditions. |
| **PVT** | *Production Validation Test* — Final phase validating the manufacturing process at scale. |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) used for task decomposition and code generation. |
| **API** | *Application Programming Interface* — HTTP endpoints the Kanban board exposes for automation. |
| **Git** | Distributed version control system for tracking code and project history. |
| **PXE** | *Preboot Execution Environment* — Network boot protocol; `infra-pi-01` boots without a local OS disk. |
| **OpenRC** | Lightweight init system used by Alpine Linux to manage services. |
| **apkovl** | *Alpine Package Overlay* — A tarball containing persistent config/state for diskless Alpine systems. |
| **Ansible** | Automation tool for configuring and deploying software across servers via YAML playbooks. |
| **DNS** | *Domain Name System* — Translates hostnames (e.g., `kanban.home`) to IP addresses. |
| **TLS** | *Transport Layer Security* — Encryption protocol; wildcard certs issued via Cloudflare DNS-01 challenge. |
| **Caddy** | Web server providing reverse proxy and automatic TLS termination. |
| **SSH** | *Secure Shell* — Encrypted protocol used to transfer sandbox artifacts to `sandbox.home`. |
| **mSATA** | Small-form-factor SATA SSD used for persistent local storage on the Pi. |
| **srcdoc** | HTML attribute allowing inline iframe content rendering without a separate file. |
| **Kanban** | Visual workflow board with columns representing task stages (e.g., To Do, In Progress, Done). |

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:27 AM EST.*
