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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home`, issuing a `302` redirect to `https://maynard-homelab.dev` with Cloudflare DNS-01 wildcard TLS managed in Caddy.

## Configuration & Components

### Key Features & API Endpoints

The Kanban runner exposes a REST API for project lifecycle management, live preview, and sandbox deployment:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

**Multi-Project & Archive Manager** (`📁 Projects & Archives`): Archives capture tasks, artifacts, and the full Git repo into timestamped directories under `archive/<ID>_<TS>/`. Restoring reverses the process, bringing the snapshot back into the active workspace. Archives can be permanently deleted via the API.

**Real-Time Live Preview** (`🖥️ Live Preview`): A docked split-pane drawer provides live local browser `srcdoc` rendering with a `</> Code` toggle. It auto-refreshes on `AI-Dev` file writes and patches, giving immediate visual feedback during atomic development.

**Sandbox Deployment** (`🚀 Sandbox`): The `POST /api/project/deploy-sandbox` endpoint syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`, enabling remote staging and stakeholder review without touching the control plane.

### Persistent Storage Layout

All stateful data resides on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

## Deployment & Wiring

### Service Management

The runner operates as an **OpenRC** service named `ee-kanban` on the diskless Alpine Linux host `infra-pi-01`. Because the host PXE-boots, the service definition and all runtime files are persisted inside the overlay archive `infra-pi-01.apkovl.tar.gz`, which is served by `pihole.home` on every boot. This ensures the Kanban runner and its data survive full host re-provisioning.

### Deploying Updates

Application updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Port & Network Summary

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| DNS redirect | `80` | HTTP → 302 |

All external access routes through `pihole.home` split-DNS, which redirects `kanban.home` to the Cloudflare-proxied wildcard domain with TLS termination handled by Caddy.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — Early hardware build phase to verify design feasibility. |
| **DVT** | *Design Validation Test* — Mid-phase testing with production-like components. |
| **PVT** | *Production Validation Test* — Final phase confirming manufacturing readiness. |
| **LLM** | *Large Language Model* — AI model powering the Architect and Dev stages. |
| **PXE** | *Preboot Execution Environment* — Network boot protocol used by `infra-pi-01`. |
| **OpenRC** | Dependency-based init system used by Alpine Linux for service management. |
| **APKOVl** | Alpine Overlay archive — persists packages, configs, and services across PXE boots. |
| **mSATA** | Mini-SATA form factor SSD used for persistent USB-attached storage. |
| **DNS** | *Domain Name System* — Resolves hostnames to IPs; split-DNS redirects internally. |
| **TLS** | *Transport Layer Security* — Encryption protocol; wildcard cert via Cloudflare DNS-01. |
| **IaC** | *Infrastructure as Code* — Declarative config managed in Git (Ansible playbooks). |
| **REST API** | HTTP-based interface for programmatic control of the Kanban runner. |
| **Kanban** | Visual workflow board tracking tasks through stages (Architect → Gate → Dev). |
| **TDD** | *Test-Driven Development* — Writing unit tests before or alongside implementation. |
| **srcdoc** | HTML iframe attribute for inline rendering of live previews without a server. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:40 AM EST.*
