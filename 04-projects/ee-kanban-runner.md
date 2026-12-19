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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, secured by a Cloudflare DNS-01 wildcard TLS certificate managed in Caddy.

## Configuration & Components

### Key Features & API Endpoints

The platform exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle control. Archiving snapshots tasks, artifacts, and the Git repo into `archive/<ID>_<TS>/`. Restoring pulls them back into the active workspace. Deletion is permanent—no trash or undo.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with:

- Live local browser `srcdoc` rendering for instant visual feedback.
- A `</> Code` toggle to switch between rendered output and source.
- Auto-refresh triggered on `AI-Dev` file writes and patches.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This gives stakeholders and test engineers a live URL without touching the control plane.

### Persistent Storage Layout

All stateful data lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runtime configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

## Deployment & Wiring

### Service Management

The runner operates as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Because the host boots diskless via Alpine PXE, the service definition and all application code are baked into the overlay archive `infra-pi-01.apkovl.tar.gz`, which is fetched from `pihole.home` at boot. This means any code change requires updating the overlay or deploying via Ansible.

### Deploying Updates

Updates are pushed through the homelab Ansible automation:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarting the `ee-kanban` OpenRC service.

### Port & DNS Wiring

| Service | Port | DNS Name |
|---|---|---|
| Kanban control plane | `8088` | `kanban.home` → `maynard-homelab.dev` |
| Sandbox preview | `8095` | `sandbox.home` |

TLS termination is handled by **Caddy** using a **Cloudflare DNS-01** wildcard certificate, so no inbound port `80`/`443` forwarding is needed on the Pi itself—Caddy manages the challenge-response over the DNS API.

### Sandbox SSH Sync

Project deployment to the sandbox plane uses SSH with `tar --exclude=.git` to transfer artifacts into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. The `.git` exclusion keeps the sandbox lightweight and avoids leaking repo history to the staging environment.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets spec in realistic conditions. |
| **PVT** | *Production Validation Test* — Final phase validating the design at production scale and speed. |
| **Kanban** | A visual workflow board (columns like To Do, In Progress, Done) for tracking task state. |
| **TDD** | *Test-Driven Development* — Writing tests before code to enforce correctness by design. |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) used for code generation and reasoning. |
| **OpenRC** | A lightweight init system used by Alpine Linux to manage services at boot. |
| **PXE** | *Preboot Execution Environment* — Booting a machine over the network without a local disk. |
| **APKOVl** | *Alpine Package Keep Out Overlay* — A tarball preserving packages and config across Alpine PXE reboots. |
| **DNS-01** | A TLS certificate challenge method that proves domain ownership via a DNS TXT record. |
| **Caddy** | A web server that automates HTTPS/TLS certificate provisioning and renewal. |
| **Split-DNS** | Routing DNS queries differently based on source—internal names resolve locally. |
| **SSH** | *Secure Shell* — Encrypted protocol for remote command execution and file transfer. |
| **REST API** | An HTTP-based interface using standard methods (`GET`, `POST`) for programmatic access. |
| **srcdoc** | An HTML `<iframe>` attribute that renders content inline without a separate file. |
| **Ansible** | An automation tool for configuring and deploying software across servers via YAML playbooks. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:50 AM EST.*
