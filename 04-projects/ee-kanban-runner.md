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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, secured by a Cloudflare DNS-01 wildcard TLS certificate managed in Caddy.

## Configuration & Components

### Key Features & API Endpoints

The platform exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`): Archives capture tasks, artifacts, and the full Git repo into timestamped directories under `archive/<ID>_<TS>/`. Restoring an archive rehydrates the workspace to a prior state. Archives can be permanently deleted via the API.

**Real-Time Live Preview** (`🖥️ Live Preview`): A docked split-pane drawer provides live local browser `srcdoc` rendering with a `</> Code` toggle. It auto-refreshes on `AI-Dev` file writes and patches, giving immediate visual feedback during atomic development tasks.

**Sandbox Deployment** (`🚀 Sandbox`): The `POST /api/project/deploy-sandbox` endpoint syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This enables remote staging and live prototype validation without touching the control plane.

### Persistent Storage Layout

All stateful data resides on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runtime configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

On the staging plane, artifacts land at `/mnt/ssd/ee-sandbox/<PROJECT_ID>` on `sandbox.home`.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on `infra-pi-01`. Because the host boots diskless via Alpine PXE, the service definition and all runtime dependencies are baked into the overlay archive `infra-pi-01.apkovl.tar.gz`, which is served by `pihole.home` at boot time. This ensures the Kanban runner survives every reboot without manual intervention.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Port Summary

| Service | Port | Host |
|---|---|---|
| Kanban board & API | `8088` | `infra-pi-01` |
| Sandbox preview | `8095` | `sandbox.home` |
| DNS & TLS ingress | `80/443` | `pihole.home` |

### Sandbox Sync Flow

1. Developer triggers `POST /api/project/deploy-sandbox` from the Kanban UI.
2. Control plane tars project files (excluding `.git`) and transfers over SSH.
3. Artifacts extract to `/mnt/ssd/ee-sandbox/<PROJECT_ID>` on `sandbox.home`.
4. A detached HTTP server restarts on `:8095`, serving the live prototype.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility and core functionality. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets all specifications in a near-production form factor. |
| **PVT** | *Production Validation Test* — Final phase validating the manufacturing process at scale before mass production. |
| **Kanban** | A visual workflow management method using boards and cards to track work items through stages (e.g., To Do → In Progress → Done). |
| **TDD** | *Test-Driven Development* — A practice where unit tests are written before implementation code, ensuring every function is validated. |
| **LLM** | *Large Language Model* — An AI model (e.g., GPT, Llama) capable of generating and reasoning about code and system designs. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions to manage services. |
| **PXE** | *Preboot Execution Environment* — A protocol allowing a machine to boot an OS over the network without a local disk. |
| **APKOVl** | *Alpine Package Keeper Overlay* — A tarball that Alpine Linux loads at boot to persist packages, configs, and services across diskless sessions. |
| **SSH** | *Secure Shell* — A cryptographic network protocol for secure remote command execution and file transfer. |
| **TLS** | *Transport Layer Security* — A cryptographic protocol providing encrypted communication over a network (successor to SSL). |
| **DNS** | *Domain Name System* — The internet's phonebook, translating human-readable hostnames (e.g., `kanban.home`) to IP addresses. |
| **Split-DNS** | A DNS configuration where internal resolvers return different (often local) addresses for the same hostname compared to external resolvers. |
| **IaC** | *Infrastructure as Code* — The practice of managing and provisioning infrastructure through machine-readable definition

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:47 PM EST.*
