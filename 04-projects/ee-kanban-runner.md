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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS in Caddy.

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
| `config.json` | Runtime configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

### LLM Agnosticism

The runner accepts any OpenAI-compatible endpoint, making it portable across cloud providers (OpenAI, Anthropic via proxy) and local inference backends (Ollama, vLLM). This avoids vendor lock-in and allows the homelab owner to swap models without code changes.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, the service definition and all runtime dependencies are baked into the `infra-pi-01.apkovl.tar.gz` overlay archive hosted on `pihole.home`. This ensures the Kanban runner survives every reboot without manual intervention.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| DNS & TLS ingress | `53`, `443` | DNS / HTTPS |

### Deploying Updates

Updates are pushed via Ansible from the `homelab-iac` repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the persistent data directory at `/mnt/telemetry-data/kanban` remains untouched.

### Sandbox Artifact Sync

When deploying to the sandbox plane, the runner uses SSH with `tar --exclude=.git` to transfer project artifacts to `/mnt/ssd/ee-sandbox/<PROJECT_ID>` on `sandbox.home`. The detached HTTP server on port `8095` is then restarted to serve the latest prototype. This keeps Git history on the control plane while giving the staging environment a clean, artifact-only copy.

### Archive & Restore Workflow

Archiving snapshots tasks, artifacts, and the full Git repo into `archive/<ID>_<TS>/`. Restoring reverses this, pulling the snapshot back into the active workspace. Deleted archives are permanently removed with no recovery path, so exercise caution with `POST /api/project/archive/delete`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility and core functionality. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets all specifications under real-world conditions. |
| **PVT** | *Production Validation Test* — Final phase validating the manufacturing process at scale before mass production. |
| **Kanban** | A visual workflow management method using boards and cards to track work items through stages (e.g., To Do → In Progress → Done). |
| **TDD** | *Test-Driven Development* — A practice where unit tests are written before (or alongside) implementation code to ensure correctness. |
| **LLM** | *Large Language Model* — An AI model (e.g., GPT-4, Llama) capable of generating and reasoning about text and code. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other distributions as an alternative to systemd. |
| **PXE** | *Preboot Execution Environment* — A protocol allowing a machine to boot from the network rather than a local disk. |
| **APKOVl** | *Alpine Package Keeper Overlay* — A compressed archive containing persistent configuration and packages for Alpine's diskless boot mode. |
| **mSATA** | *Mini-SATA* — A compact form factor for SATA storage, commonly used in embedded and single-board computer setups. |
| **SSH** | *Secure Shell* — A cryptographic network protocol for secure remote command execution and file transfer. |
| **DNS** | *Domain Name System* — The internet's phonebook, translating human-readable domain names to IP addresses. |
| **TLS** | *Transport Layer Security* — A cryptographic protocol providing encrypted communication over a network (successor to SSL). |
| **API** | *Application Programming Interface* — A set of defined endpoints allowing software components to communicate programmatically. |
| **Ansible** | An open-source automation tool for configuring, deploying, and

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:27 PM EST.*
