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
| List Projects | `GET /api/projects` | Active projects + archives |
| Archive | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore | `POST /api/project/restore` | Restore from snapshot |
| Delete Archive | `POST /api/project/archive/delete` | Remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle management. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls them back into the active workspace. Deletion permanently removes a snapshot.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback as the AI generates or modifies prototype code.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to keep the staging directory clean of version control metadata.

### Persistence & Diskless Boot

Because `infra-pi-01` boots diskless via Alpine PXE, all mutable state is stored on the persistent USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`. The OpenRC overlay (`infra-pi-01.apkovl.tar.gz`) is served by `pihole.home` and reapplied on every boot, ensuring the `ee-kanban` service is registered and configured automatically without manual intervention.

## Deployment & Wiring

### Ports & Services

| Service | Port | Host |
|---|---|---|
| EE Kanban (control) | `8088` | `infra-pi-01` |
| Sandbox preview | `8095` | `sandbox.home` |
| DNS / TLS ingress | `80/443` | `pihole.home` |

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban`. On `infra-pi-01`, it is started automatically after the PXE overlay is applied. The sandbox preview server on `sandbox.home` runs as a detached HTTP process, restarted on each deploy.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the overlay archive on `pihole.home` reflects any configuration changes.

### Data Flow Summary

1. Developer creates tasks on the Kanban board at `kanban.home` (redirected via `pihole.home`).
2. AI runner decomposes tasks through Architect → Gate → Atomic Dev pipeline.
3. Generated code is previewed locally via `srcdoc` in the Live Preview drawer.
4. On approval, `POST /api/project/deploy-sandbox` pushes artifacts to `sandbox.home:8095` over SSH.
5. Live prototype is served from `/mnt/ssd/ee-sandbox/<PROJECT_ID>` for stakeholder review.
6. Completed projects are archived via the Archive Manager for audit and reproducibility.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming design meets specs under real conditions |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **LLM** | Large Language Model — AI model used for code generation and task decomposition |
| **API** | Application Programming Interface — HTTP endpoints for programmatic control |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — boots a machine over the network without a local disk |
| **OpenRC** | Init system used by Alpine Linux for service management |
| **SSH** | Secure Shell — encrypted protocol for remote file transfer and command execution |
| **IaC** | Infrastructure as Code — managing servers via declarative config files (Ansible) |
| **SSD** | Solid State Drive — persistent storage medium |
| **QA** | Quality Assurance — automated testing and validation of generated code |
| **srcdoc** | HTML iframe attribute for embedding inline HTML content directly |
| **302** | HTTP redirect status code — temporarily routes requests to a different URL |
| **DNS-01** | ACME challenge method proving domain ownership via DNS records for TLS certs |

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:05 AM EST.*
