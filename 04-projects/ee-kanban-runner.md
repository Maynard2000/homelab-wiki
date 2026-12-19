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

| Feature | Endpoint | Purpose |
|---|---|---|
| List projects | `GET /api/projects` | Active + archived snapshots |
| Archive project | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore project | `POST /api/project/restore` | Restore from archive |
| Delete archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle management. Archiving snapshots tasks, artifacts, and the Git repo into a timestamped directory (`archive/<ID>_<TS>/`). Restoring pulls all three back into the active workspace. Deletion permanently removes an archive snapshot.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback as the AI generates and modifies prototype code.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` via SSH and restarts the detached preview HTTP server on `:8095`. This isolates runtime execution from the control plane, keeping the Kanban host responsive.

### Persistent Storage Layout

All stateful data lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

## Deployment & Wiring

### Service Management

The Kanban runner operates as an **OpenRC** service named `ee-kanban` on the diskless Alpine PXE host `infra-pi-01`. Because the host boots stateless, persistence is achieved through an `apkovl` overlay archive (`infra-pi-01.apkovl.tar.gz`) stored on `pihole.home` and fetched at boot. The service binary lives at `/opt/ee-kanban-runner`.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| DNS / TLS ingress | `53`, `443` | DNS, HTTPS |

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### SSH Artifact Transfer

Sandbox deployment uses SSH-based `tar` piping (`tar --exclude=.git`) to transfer project artifacts to `sandbox.home`, landing in `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. The `.git` directory is excluded to keep transfers lean and avoid leaking repo history to the staging plane.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets specs under real conditions. |
| **PVT** | *Production Validation Test* — Final phase validating the design at production scale and speed. |
| **Kanban** | A visual workflow board (typically columns like To Do / In Progress / Done) for tracking task state. |
| **TDD** | *Test-Driven Development* — Writing unit tests before (or alongside) implementation code. |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) used for code generation and reasoning. |
| **OpenRC** | A lightweight init system used by Alpine Linux to manage services at boot. |
| **PXE** | *Preboot Execution Environment* — Booting a machine over the network without a local OS. |
| **apkovl** | Alpine Linux's overlay archive format — a tarball that persists packages and config across stateless boots. |
| **DNS** | *Domain Name System* — Translates human-readable hostnames to IP addresses. |
| **TLS** | *Transport Layer Security* — Encrypts network traffic (successor to SSL). |
| **SSH** | *Secure Shell* — Encrypted protocol for remote command execution and file transfer. |
| **IaC** | *Infrastructure as Code* — Managing servers and services via declarative config files (e.g., Ansible). |
| **SSD** | *Solid-State Drive* — Fast, non-volatile storage with no moving parts. |
| **API** | *Application Programming Interface* — HTTP endpoints that programs use to interact with a service. |
| **srcdoc** | An HTML `<iframe>` attribute that renders content inline without a separate URL. |
| **Caddy** | A web server that automates HTTPS/TLS certificate provisioning and renewal. |
| **Cloudflare DNS-01** | A method of proving domain ownership to obtain TLS certs via DNS record changes. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:06 PM EST.*
