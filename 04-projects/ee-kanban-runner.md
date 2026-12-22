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

## Configuration & Components

### Key Features & API Endpoints

The runner exposes a [REST API](/glossary#rest-api) for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides full lifecycle control — snapshotting tasks, artifacts, and Git repos into timestamped `archive/<ID>_<TS>/` directories, with restore and permanent-delete operations.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches. This gives instant visual feedback during the Atomic Dev stage without leaving the Kanban interface.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` via the deploy endpoint and restarts the detached preview HTTP server on `:8095`, enabling remote staging and stakeholder review.

### Persistent Storage Layout

All stateful data lives on the USB mSATA SSD:

| Path | Contents |
|---|---|
| `/mnt/telemetry-data/kanban/.board_state.json` | Board state |
| `/mnt/telemetry-data/kanban/config.json` | Runner config |
| `/mnt/telemetry-data/kanban/archive/` | Timestamped snapshots |
| `/mnt/telemetry-data/kanban/projects/<ID>` | Per-project Git repos |

### Hardware Telemetry Integration

The `metrics_ring.py` module collects GPU load, power draw (via INA3221 I²C sensors), and thermal zone temperatures from the host hardware, feeding real-time metrics into the runner's monitoring layer. This is particularly relevant on Jetson-class hardware (e.g., AGX Orin) where GPU utilization and power envelopes directly affect build and inference performance.

## Deployment & Wiring

### Service Management

The runner runs as an **OpenRC** service named `ee-kanban` on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and all persistent state are captured in the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. This ensures the Kanban runner survives every reboot without manual intervention.

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles code sync, service restart, and any configuration changes required for the new release.

### Port & DNS Summary

| Service | Port | DNS Entry |
|---|---|---|
| Kanban board & API | `8088` | `kanban.home` → `302` |
| Sandbox preview | `8095` | `sandbox.home` |
| TLS termination | `443` | Caddy wildcard cert |

### Sandbox Artifact Flow

1. Developer triggers `POST /api/project/deploy-sandbox`.
2. Runner tars project files (excluding `.git`) and ships them over SSH to `sandbox.home`.
3. Artifacts land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. A detached HTTP server restarts on `:8095`, serving the live prototype.

This two-plane split keeps the control plane lightweight and Git-centric while offloading compute-heavy preview serving to the sandbox host.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility and core functionality. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets all specifications in a near-production form factor. |
| **PVT** | *Production Validation Test* — Final phase validating the manufacturing process at production scale. |
| **Kanban** | A visual workflow management method using boards and cards to track work items through stages (e.g., To Do → In Progress → Done). |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) capable of reasoning, code generation, and text analysis. |
| **Atomic Dev** | A decomposition strategy where work is broken into the smallest independently testable units, each with its own unit tests. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions to manage services. |
| **PXE** | *Preboot Execution Environment* — A protocol allowing a machine to boot an OS over the network without a local disk. |
| **apkovl** | *Alpine Package Keeper Overlay* — A tarball capturing Alpine Linux configuration and packages for persistent state across diskless boots. |
| **DNS** | *Domain Name System* — The internet's directory service, mapping human-readable hostnames to IP addresses. |
| **Split-DNS** | A configuration where internal DNS resolves hostnames differently than external DNS, enabling local routing. |
| **TLS** | *Transport Layer Security* — Cryptographic protocol providing encrypted communication over a network (successor to SSL). |
| **Caddy** | A web server that provides automatic HTTPS/TLS certificate management,

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:50 AM EST.*
