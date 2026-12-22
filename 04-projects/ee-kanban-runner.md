# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE [Kanban](/glossary#kanban) + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **[EVT](/glossary#evt)**, **[DVT](/glossary#dvt)**, and **[PVT](/glossary#pvt)** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the [LLM](/06-learning/how-rag-works) reasons about system structure.
2. **Gate** — A validation checkpoint that must pass before implementation begins.
3. **[Atomic Dev](/glossary#atomic-dev) Decomposition** — Breaks approved work into isolated, individually testable units.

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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, secured by a Cloudflare DNS-01 wildcard TLS certificate managed in Caddy.

---

## Configuration & Components

### Key Features & API Endpoints

The runner exposes a REST [API](/glossary#api) for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides a full lifecycle manager. Archiving snapshots tasks, artifacts, and the per-project Git repo into `archive/<ID>_<TS>/`. Restoring pulls those artifacts back into the active workspace. Deletion is permanent—no trash bin.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with:

- Live local browser `srcdoc` rendering for instant visual feedback.
- A `</> Code` toggle to inspect generated source.
- Auto-refresh triggered on `AI-Dev` file writes and patches.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` via SSH and restarts the detached preview HTTP server on `:8095`. This gives stakeholders a live URL to interact with prototypes without touching the control plane.

### Persistent Storage Layout

All stateful data lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

```
/opt/ee-kanban-runner/
├── .board_state.json      # Kanban board state
├── config.json            # LLM endpoint & project config
├── archive/               # Timestamped project snapshots
└── projects/<PROJECT_ID>/ # Per-project Git repos
```

The `infra-pi-01.apkovl.tar.gz` overlay file (stored on `pihole.home`) ensures the OpenRC service definition and any OS-level customizations survive diskless PXE reboots.

---

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy (TLS ingress) | `443` | HTTPS |

### Service Management

The runner runs as an **OpenRC** service named `ee-kanban` on the Alpine-based `infra-pi-01`. To start, stop, or restart:

```bash
rc-service ee-kanban restart
```

Because the host is diskless (PXE-booted), the `apkovl` overlay on `pihole.home` re-applies the service registration on every boot—no manual intervention needed after a power cycle.

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles file sync, dependency installation, and service restart in a single idempotent run.

### Sandbox SSH Wiring

The control plane pushes artifacts to the sandbox using SSH with `tar`:

```bash
tar --exclude=.git -czf - <project_files> | ssh sandbox.home \
  "mkdir -p /mnt/ssd/ee-sandbox/<PROJECT_ID> && tar -xzf - -C /mnt/ssd/ee-sandbox/<PROJECT_ID>"
```

After extraction, the sandbox restarts its HTTP server on `:8095` to serve the latest build.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility and core functionality. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets all specifications under real-world conditions. |
| **PVT** | *Production Validation Test* — Final phase validating the manufacturing process at scale before mass production. |
| **Kanban** | A visual workflow management method using boards and cards to track work items through stages (e.g., To Do → In Progress → Done). |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) capable of generating and reasoning about text/code. |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to systemd. |
| **PXE** | *Preboot Execution Environment* — Boot protocol allowing a machine to load an OS over the network without a local disk. |
| **apkovl** | *Alpine Package Keeper Overlay* — A tarball storing Alpine Linux customizations, applied on boot for diskless setups. |
| **TLS** | *Transport Layer Security* — Cryptographic protocol providing encrypted communication (successor to SSL). |
| **DNS-01** | A certificate validation method proving domain ownership via DNS record creation, used for wildcard certs. |
| **IaC** | *Infrastructure as Code* — Managing and provisioning infrastructure through machine-readable definition files (e.g., Ansible). |
| **REST API** | *Representational State Transfer Application Programming Interface* — A web API using standard HTTP methods (GET, POST) for operations. |
| **srcdoc** | An HTML `<iframe>` attribute that renders inline HTML content directly, used here for live preview

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:12 AM EST.*
