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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS managed in Caddy.

---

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

### Multi-Project & Archive Manager

The **📁 Projects & Archives** UI panel provides:

- **Listing** — Active projects and timestamped archive snapshots via `GET /api/projects`.
- **Archiving** — Snapshots tasks, artifacts, and the full Git repo into `archive/<ID>_<TS>/`.
- **Restoring** — Rehydrates tasks, artifacts, and Git repo back into the active workspace.
- **Cleanup** — Permanently removes an archive snapshot via `POST /api/project/archive/delete`.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with:

- Live local browser `srcdoc` rendering for instant visual feedback.
- A `</> Code` toggle for source inspection.
- Auto-refresh triggered on `AI-Dev` file writes and patches.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` over SSH and restarts the detached preview HTTP server on `:8095`. This gives stakeholders a live URL to review prototypes without touching the control plane.

### Hardware Metrics Collection

The `metrics_ring.py` module on edge hardware (e.g., AGX Orin) collects GPU load, power draw (via INA3221 I²C sensors), and thermal zone temperatures from `/sys` filesystem nodes, feeding telemetry back into the homelab monitoring stack.

---

## Deployment & Wiring

### Service Management

The EE Kanban runner runs as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Because the host is diskless (Alpine PXE boot), the service definition and all persistent state are captured in the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. On every boot, the overlay is fetched and applied, restoring the service and its data automatically.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarting the OpenRC service.

### Sandbox Wiring

Sandbox deployments use SSH to transfer tarballs (`tar --exclude=.git`) from the control plane to `sandbox.home`, extracting into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. A detached HTTP server is then started on port `8095` to serve the prototype. No manual intervention is required — the entire flow is triggered from the Kanban UI.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility and core functionality. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets all specifications in a near-production form factor. |
| **PVT** | *Production Validation Test* — Final phase validating the manufacturing process at scale before mass production. |
| **Kanban** | A visual workflow management method using boards and cards to track work items through stages (e.g., To Do → In Progress → Done). |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) capable of reasoning, code generation, and text analysis. |
| **Atomic Dev** | A decomposition strategy where tasks are broken into the smallest independently testable units of work. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distros as an alternative to systemd. |
| **PXE** | *Preboot Execution Environment* — A protocol for booting a machine over the network without a local disk. |
| **apkovl** | *Alpine Package Overlay* — A tarball containing Alpine Linux configuration and packages, applied at boot for diskless setups. |
| **DNS** | *Domain Name System* — The internet's phonebook, translating domain names to IP addresses. |
| **Split-DNS** | A DNS configuration where internal resolvers return private IPs for local services while external resolvers see public addresses. |
| **TLS** | *Transport Layer Security* — The cryptographic protocol behind HTTPS, encrypting traffic between client and server. |
| **IaC** | *Infrastructure as Code* — The practice of managing and provisioning infrastructure through machine-readable definition files (e.g., Ansible playbooks). |
| **INA3221** | A Texas Instruments I²C-based triple-channel power/energy monitor IC used for hardware telemetry. |
| **AGX Orin** | NVIDIA's embedded

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:36 AM EST.*
