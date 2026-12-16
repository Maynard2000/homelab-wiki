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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS in Caddy.

## Configuration & Components

### Key API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides full lifecycle management. Archiving snapshots tasks, artifacts, and the per-project Git repo into `archive/<ID>_<TS>/`. Restoring pulls those artifacts back into the active workspace. Deletion is permanent—no trash or soft-delete.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with:

- Live local browser `srcdoc` rendering for instant visual feedback.
- A `</> Code` toggle to switch between rendered output and raw source.
- Auto-refresh triggered on `AI-Dev` file writes and patches, so the preview updates as the AI agent iterates.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` via SSH and restarts the detached preview HTTP server on `:8095`. This gives you a remote, shareable URL for stakeholders to review prototypes without exposing the control plane.

### Persistent Storage Layout

All stateful data lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Current Kanban board state |
| `config.json` | Runner config, LLM endpoint |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

## Deployment & Wiring

### Service Management

The runner runs as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Because the host is diskless (Alpine PXE boot), the service definition and all runtime state are baked into the `apkovl` overlay archive (`infra-pi-01.apkovl.tar.gz`) hosted on `pihole.home`. This means every PXE boot automatically restores the service configuration and persistent data mount without manual intervention.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Port & DNS Summary

| Service | Port | DNS Name |
|---|---|---|
| Kanban board & API | `8088` | `kanban.home` → `maynard-homelab.dev` |
| Sandbox preview | `8095` | `sandbox.home` |
| DNS & TLS ingress | `80/443` | `pihole.home` |

TLS termination is handled by **Caddy** using a Cloudflare DNS-01 wildcard certificate, so all traffic to `maynard-homelab.dev` is HTTPS by default.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility and core functionality. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets all specifications under real-world conditions. |
| **PVT** | *Production Validation Test* — Final phase validating the manufacturing process at scale before mass production. |
| **Kanban** | A visual workflow management method using boards and cards to track work items through stages (e.g., To Do → In Progress → Done). |
| **TDD** | *Test-Driven Development* — A practice where unit tests are written before (or alongside) implementation code to ensure correctness. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distros as an alternative to systemd. |
| **PXE** | *Preboot Execution Environment* — A protocol allowing a machine to boot from the network instead of a local disk. |
| **apkovl** | *Alpine Package Overlay* — A tarball containing Alpine Linux configuration and packages, applied on boot for diskless setups. |
| **LLM** | *Large Language Model* — An AI model (e.g., GPT, Llama) capable of generating and reasoning about text and code. |
| **DNS** | *Domain Name System* — The internet's phonebook, translating human-readable domain names to IP addresses. |
| **TLS** | *Transport Layer Security* — A cryptographic protocol encrypting network traffic (successor to SSL). |
| **SSH** | *Secure Shell* — A protocol for encrypted remote command-line access to a machine. |
| **IaC** | *Infrastructure as Code* — The practice of managing and provisioning infrastructure through machine-readable config files (e.g., Ansible, Terraform). |
| **srcdoc** | An HTML `<iframe>` attribute that embeds HTML content directly as a string, used here for live preview rendering. |
| **Caddy** | A web server with automatic HTTPS, used here for TLS termination and reverse proxying. |
| **DNS-01** | A certificate issuance challenge method that proves domain

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:57 AM EST.*
