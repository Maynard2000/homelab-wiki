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
| Archive | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore | `POST /api/project/restore` | Restore from snapshot |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle management. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls them back into the active workspace. Deletion is permanent.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition loop.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This isolates runtime execution from the control plane, keeping the Kanban host stable.

### LLM Agnosticism

The runner accepts any OpenAI-compatible endpoint, making it portable across cloud APIs and local inference backends. This means you can swap between providers without changing the core pipeline logic.

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on `infra-pi-01`. Because the host boots diskless via Alpine PXE, persistence is handled through the `infra-pi-01.apkovl.tar.gz` overlay archive stored on `pihole.home`. All mutable state lives on the USB mSATA SSD at `/mnt/telemetry-data/kanban`, surviving reboots and PXE re-imaging.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban API & Board | `8088` | HTTP/HTTPS |
| Sandbox Preview | `8095` | HTTP |
| DNS & TLS Ingress | `443` | HTTPS (Caddy) |

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarting the OpenRC service.

### Sandbox SSH Sync

Artifact transfer to `sandbox.home` uses SSH with `tar --exclude=.git` to avoid shipping repository history. Files land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>`, and a detached HTTP server is restarted on port `8095` to serve the live prototype.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets specs in real conditions. |
| **PVT** | *Production Validation Test* — Final phase validating the manufacturing process at scale. |
| **Kanban** | A visual workflow board (columns like To Do, In Progress, Done) for tracking tasks. |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) that generates or reasons about text/code. |
| **OpenRC** | A lightweight init system used by Alpine Linux to manage services at boot. |
| **PXE** | *Preboot Execution Environment* — Booting a machine over the network instead of a local disk. |
| **APKOVl** | Alpine Linux's overlay archive file that persists user changes across diskless boots. |
| **IaC** | *Infrastructure as Code* — Managing servers via declarative config files and automation tools. |
| **Ansible** | An automation tool that pushes config and code to remote servers over SSH. |
| **Split-DNS** | Routing different DNS responses based on whether the query comes from inside or outside the network. |
| **TLS** | *Transport Layer Security* — Encryption protocol that secures HTTP traffic (HTTPS). |
| **Caddy** | A web server that automates TLS certificate management, used here for ingress. |
| **mSATA SSD** | A small-form-factor solid-state drive used for persistent local storage. |
| **srcdoc** | An HTML iframe attribute that renders content directly in the page without a separate URL. |
| **Atomic Dev** | Breaking work into the smallest testable unit so each piece can be validated independently. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:13 AM EST.*
