# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE [Kanban](/glossary#kanban) + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **[EVT](/glossary#evt)**, **[DVT](/glossary#dvt)**, and **[PVT](/glossary#pvt)** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the [LLM](/06-learning/how-rag-works) reasons about system structure.
2. **[Gate](/glossary#gate)** — A validation checkpoint that must pass before implementation begins.
3. **[Atomic Dev](/glossary#atomic-dev) Decomposition** — Breaks approved work into isolated, individually testable units.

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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS in Caddy.

---

## Configuration & Components

### Key Features & API Endpoints

The runner exposes a REST API for multi-project management, live preview, and sandbox deployment:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to `sandbox.home` |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides full lifecycle management. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls those back into the active workspace. Deletion is permanent.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` via `POST /api/project/deploy-sandbox` and restarts the detached preview HTTP server on `:8095`.

### Persistence & Diskless Boot

Because `infra-pi-01` boots via Alpine PXE (diskless), all stateful data is persisted through two mechanisms:

- **`infra-pi-01.apkovl.tar.gz`** — Stored on `pihole.home`, this overlay archive carries the OpenRC service definition and any local config changes across reboots.
- **USB mSATA SSD** (`/mnt/telemetry-data/kanban`) — Holds the actual project data: board state, config, archives, and per-project Git repositories.

---

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| EE Kanban (control) | `8088` | HTTP/HTTPS |
| Sandbox preview | `8095` | HTTP |
| Caddy reverse proxy | `443` | HTTPS (TLS) |

### Service Management

The EE Kanban runner runs as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. To manage it:

```bash
rc-service ee-kanban start
rc-service ee-kanban stop
rc-service ee-kanban restart
```

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the service.

### Sandbox SSH Wiring

Project artifacts are transferred to `sandbox.home` over SSH using `tar --exclude=.git` to strip Git history from the payload. Files land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>`, where a detached HTTP server serves them on port `8095`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility and core functionality. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets all specifications in a near-production form factor. |
| **PVT** | *Production Validation Test* — Final phase validating the manufacturing process at scale before mass production. |
| **Kanban** | A visual workflow management method using boards and cards to track work items through stages (e.g., To Do → In Progress → Done). |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) capable of reasoning, code generation, and text analysis. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others as an alternative to systemd. |
| **PXE** | *Preboot Execution Environment* — Network boot protocol allowing a machine to load an OS image over the network without a local disk. |
| **APKOVl** | *Alpine Package Keep Out Overlay* — A tarball that Alpine Linux uses to persist user changes across diskless/PXE reboots. |
| **DNS** | *Domain Name System* — The internet's phonebook, translating domain names (e.g., `kanban.home`) to IP addresses. |
| **Split-DNS** | A configuration where internal DNS resolves hostnames to local IPs while external DNS resolves to public addresses. |
| **TLS** | *Transport Layer Security* — Cryptographic protocol providing encrypted communication (successor to SSL). |
| **Caddy** | A web server known for automatic HTTPS certificate management and reverse proxy capabilities. |
| **SSH** | *Secure Shell* — Encrypted protocol for remote command execution and file transfer. |
| **REST API** | *Representational State Transfer Application Programming Interface* — A stateless HTTP-based interface for software communication using standard methods (GET, POST, etc.). |
| **IaC** | *Infrastructure as Code* — Managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Ansible** | An automation tool for configuring, provisioning, and deploying software across servers using YAML playbooks. |
| **mSATA SSD** | A compact solid-state drive form factor, often used in embedded systems and single-board computers for persistent storage.

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:23 PM EST.*
