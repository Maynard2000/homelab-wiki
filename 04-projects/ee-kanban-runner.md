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

**Control Plane & Repo Host** (`infra-pi-01.home:8088`) runs as an OpenRC service (`ee-kanban`) from `/opt/ee-kanban-runner`. It persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Board state (`.board_state.json`), config (`config.json`), archives (`archive/`), and per-project Git repos (`projects/<PROJECT_ID>`) all live on the persistent USB mSATA SSD at `/mnt/telemetry-data/kanban`.

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS via Caddy.

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Purpose |
|---|---|---|
| List Projects | `GET /api/projects` | Active projects + archives |
| Archive | `POST /api/project/archive` | Snapshot tasks & Git repo |
| Restore | `POST /api/project/restore` | Restore from archive |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`) provides full lifecycle management: timestamped archive snapshots into `archive/<ID>_<TS>/`, one-click restore back into the active workspace, and permanent deletion of stale snapshots.

**Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches. This gives immediate visual feedback during the atomic dev decomposition phase.

**Sandbox Deployment** (`🚀 Sandbox`) syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`, enabling remote staging and stakeholder review without touching the control plane.

### Persistence & Diskless Boot Strategy

Because `infra-pi-01` boots diskless via Alpine PXE, all stateful data is offloaded to the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`. The OpenRC overlay archive (`infra-pi-01.apkovl.tar.gz`) is stored on `pihole.home` and pulled at boot, ensuring the `ee-kanban` service and its configuration survive reboots without local storage.

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| `ee-kanban` (control) | `8088` | HTTP/HTTPS |
| Sandbox preview | `8095` | HTTP |
| Caddy (TLS ingress) | `443` | HTTPS |

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles service restarts, file syncs, and configuration reloads across both the control plane (`infra-pi-01`) and the staging plane (`sandbox.home`).

### SSH Artifact Transfer

Sandbox deployments use SSH-based `tar` piping (`tar --exclude=.git`) to transfer project artifacts to `sandbox.home:/mnt/ssd/ee-sandbox/<PROJECT_ID>`. The `.git` directory is excluded to keep transfers lean and avoid leaking repo history to the staging host.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility and core functionality. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets all specifications in a near-production form factor. |
| **PVT** | *Production Validation Test* — Final phase validating the manufacturing process at scale before mass production. |
| **Kanban** | A visual workflow management method using boards and cards to track work items through stages (e.g., To Do → In Progress → Done). |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) capable of reasoning, code generation, and text analysis. |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to systemd. |
| **PXE** | *Preboot Execution Environment* — Boot protocol allowing a machine to load an OS over the network without local storage. |
| **DNS** | *Domain Name System* — Internet's phonebook, translating domain names to IP addresses. |
| **Split-DNS** | A configuration where internal DNS resolves hostnames to local IPs while external DNS uses public addresses. |
| **TLS** | *Transport Layer Security* — Encryption protocol securing HTTP traffic (HTTPS). |
| **DNS-01** | A certificate validation method proving domain ownership via DNS TXT records, used for wildcard certs. |
| **IaC** | *Infrastructure as Code* — Managing infrastructure through machine-readable config files and automation (e.g., Ansible). |
| **API** | *Application Programming Interface* — Defined endpoints allowing software components to communicate programmatically. |
| **SSH** | *Secure Shell* — Encrypted protocol for remote command execution and file transfer. |
| **srcdoc** | An HTML iframe attribute that renders content directly from a string, used here for live preview rendering. |
| **QA** | *Quality Assurance* — Process of testing and validating code behavior before promotion to production. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:00 PM EST.*
