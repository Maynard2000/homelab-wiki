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
| Control & Repo | `infra-pi-01.home` (`:8088`) | Kanban board, API, Git repos |
| Staging & Runtime | `sandbox.home` (`:8095`) | Live prototype serving |
| Ingress & DNS | `pihole.home` | Split-DNS redirect, TLS |

**Control Plane & Repo Host** (`infra-pi-01.home:8088`) runs as an OpenRC service (`ee-kanban`) from `/opt/ee-kanban-runner`. It persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Board state (`.board_state.json`), config (`config.json`), archives (`archive/`), and per-project Git repos (`projects/<PROJECT_ID>`) all live on the persistent USB mSATA SSD at `/mnt/telemetry-data/kanban`.

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home`, issuing a `302` redirect to `https://maynard-homelab.dev` (Cloudflare DNS-01 wildcard TLS in Caddy).

---

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Action |
|---|---|---|
| List projects | `GET /api/projects` | Active + archive snapshots |
| Archive project | `POST /api/project/archive` | Snapshot to `archive/` |
| Restore project | `POST /api/project/restore` | Revert to active workspace |
| Delete archive | `POST /api/project/archive/delete` | Permanent removal |
| Deploy sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel lists all active projects alongside timestamped archive snapshots. Archiving captures tasks, artifacts, and the full Git repo into `archive/<ID>_<TS>/`. Restoring reverses this, pulling everything back into the active workspace. Archives can be permanently deleted when no longer needed.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with:

- Live local browser `srcdoc` rendering
- `</> Code` toggle for source inspection
- Auto-refresh triggered on `AI-Dev` file writes and patches

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This enables remote staging and live prototype review without touching the control plane.

### Persistent Storage Layout

| Path | Purpose |
|---|---|
| `/mnt/telemetry-data/kanban` | Board state, config, archives |
| `/mnt/telemetry-data/kanban/projects/` | Per-project Git repos |
| `/opt/ee-kanban-runner` | Application code (OpenRC) |
| `/mnt/ssd/ee-sandbox/` | Sandbox staging on `sandbox.home` |

---

## Deployment & Wiring

### OpenRC Service

The application runs as an OpenRC service named `ee-kanban` on `infra-pi-01`. Because the host boots diskless via Alpine PXE, the service definition and all persistent data are baked into the `infra-pi-01.apkovl.tar.gz` overlay archive stored on `pihole.home`. This ensures the Kanban runner survives every reboot without manual intervention.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban API & UI | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

All external access flows through `pihole.home` DNS → Caddy reverse proxy → internal service ports.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest application code to `/opt/ee-kanban-runner` and restarting the OpenRC service. The `deploy-ee-kanban.yml` playbook lives in the `homelab-iac` repo alongside all other infrastructure automation.

### Sandbox Artifact Transfer

Project artifacts are transferred to the staging plane over SSH using:

```bash
tar --exclude=.git | ssh sandbox.home "tar -x -C /mnt/ssd/ee-sandbox/<PROJECT_ID>"
```

The `.git` directory is excluded to keep sandbox payloads lean. The detached HTTP server on `sandbox.home:8095` is restarted automatically after each sync.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — Early hardware build phase to validate design feasibility. |
| **DVT** | *Design Validation Test* — Mid-phase testing with production-like components. |
| **PVT** | *Production Validation Test* — Final phase confirming manufacturing readiness. |
| **Kanban** | A visual workflow management method using boards and cards to track task states. |
| **TDD** | *Test-Driven Development* — Writing tests before (or alongside) implementation code. |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) used for code generation and reasoning. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distros. |
| **PXE** | *Preboot Execution Environment* — Booting a machine over the network without a local disk. |
| **apkovl** | Alpine Linux overlay archive — a tarball preserving config and packages across PXE reboots. |
| **mSATA** | A compact SATA form factor used for SSD storage in embedded/single-board systems. |
| **DNS** | *Domain Name System* — Translates human-readable hostnames to IP addresses. |
| **TLS** | *Transport Layer Security* — Encrypts network traffic (successor to SSL). |
| **IaC** | *Infrastructure as Code* — Managing infrastructure through declarative, versioned config files. |
| **Ansible** | An automation tool for provisioning and deploying using YAML playbooks. |
| **API** | *Application Programming Interface* — Programmatic endpoints for interacting with software. |
| **SSH** | *Secure Shell* — Encrypted protocol for remote command execution and file transfer. |
| **srcdoc** | An HTML iframe attribute that renders content inline without an external URL. |
| **Caddy** | A web server supporting automatic HTTPS and reverse proxying. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:11 PM EST.*
