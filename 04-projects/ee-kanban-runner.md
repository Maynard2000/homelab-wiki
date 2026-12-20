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

The runner exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart `:8095` |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides timestamped archive snapshots into `archive/<ID>_<TS>/`, with full restore capability back into the active workspace. Archives capture tasks, artifacts, and the per-project Git repo in one atomic snapshot.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` via SSH and restarts the detached preview HTTP server on `:8095`, enabling remote staging and validation of hardware prototypes.

### Persistence & Storage Layout

All stateful data resides on the persistent USB mSATA SSD:

| Path | Contents |
|---|---|
| `/mnt/telemetry-data/kanban/` | Board state, config, archives |
| `/mnt/telemetry-data/kanban/projects/` | Per-project Git repos |
| `/mnt/ssd/ee-sandbox/` | Sandbox staging artifacts |

Because `infra-pi-01` boots diskless via PXE, the OpenRC service definition and application code are baked into `infra-pi-01.apkovl.tar.gz` (hosted on `pihole.home`). This overlay archive ensures the `ee-kanban` service and its dependencies survive every reboot without local storage.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** (not systemd), consistent with the Alpine Linux base on `infra-pi-01`. The service binary lives at `/opt/ee-kanban-runner` and binds to port `8088`.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest application code to `/opt/ee-kanban-runner` and restarting the OpenRC service. The `inventory.ini` file defines target hosts including `infra-pi-01` and `sandbox.home`.

### Network Ports & DNS

| Service | Port | DNS Name |
|---|---|---|
| Kanban board & API | `8088` | `kanban.home` → `maynard-homelab.dev` |
| Sandbox preview | `8095` | `sandbox.home` |

TLS termination is handled by **Caddy** using a Cloudflare DNS-01 wildcard certificate, so no inbound port `80`/`443` exposure is needed on the Pi itself — Caddy runs at the edge and proxies to the internal hosts.

### Sandbox SSH Sync

The deploy-sandbox endpoint uses SSH to transfer project artifacts. The transfer command excludes `.git` directories (`tar --exclude=.git`) to keep sandbox payloads lean. Files land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and the preview HTTP server is restarted in a detached process.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility and core functionality. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets all specifications in a near-production form factor. |
| **PVT** | *Production Validation Test* — Final phase validating the manufacturing process at scale before mass production. |
| **Kanban** | A visual workflow board (typically columns like To Do / In Progress / Done) used to track task status through a pipeline. |
| **TDD** | *Test-Driven Development* — A practice where unit tests are written before (or alongside) implementation code. |
| **LLM** | *Large Language Model* — An AI model (e.g., GPT, Llama) capable of generating and reasoning about code and text. |
| **OpenRC** | A service manager used by Alpine Linux and other non-systemd distributions to start, stop, and manage daemons. |
| **PXE** | *Preboot Execution Environment* — A protocol allowing a machine to boot from the network without a local OS disk. |
| **apkovl** | *Alpine Package Overlay* — A tarball containing custom packages and configuration persisted across Alpine PXE reboots. |
| **mSATA** | *Mini-SATA* — A compact SATA form factor used for SSD storage in small devices like Raspberry Pi HATs. |
| **DNS** | *Domain Name System* — The internet's phonebook, translating human-readable names (e.g., `kanban.home`) to IP addresses. |
| **Split-DNS** | A DNS setup where internal clients resolve names differently than external clients, enabling local routing. |
| **TLS** | *Transport Layer Security* —

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:51 PM EST.*
