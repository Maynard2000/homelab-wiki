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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home`, issuing a `302` redirect to `https://maynard-homelab.dev` using Cloudflare DNS-01 wildcard TLS managed by Caddy.

---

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
- A `</> Code` toggle to switch between rendered output and source.
- Auto-refresh triggered on `AI-Dev` file writes and patches, so the preview stays in sync as the AI runner iterates.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` via SSH and restarts the detached preview HTTP server on `:8095`. This gives you a remote, shareable URL for hardware team review without exposing the control plane.

### Persistence & Diskless Boot

Because `infra-pi-01` boots via Alpine PXE (diskless), all mutable state must survive reboots. The `apkovl` overlay archive (`infra-pi-01.apkovl.tar.gz`) is stored on `pihole.home` and pulled at boot time. Application data lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`, ensuring board state, Git history, and archives persist independently of the OS image.

---

## Deployment & Wiring

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on Alpine Linux. The service binary and runtime live at `/opt/ee-kanban-runner`. No systemd is involved—Alpine uses OpenRC's `rc-service` and `rc-update` for service control.

### Ports & Network Map

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service. The `inventory.ini` file maps `infra-pi-01` and `sandbox.home` to their respective hosts.

### Sandbox SSH Wiring

Sandbox deployment uses SSH to transfer tarballs. The `tar --exclude=.git` flag strips Git history during transfer to reduce payload size and avoid leaking repo metadata to the staging plane. Artifacts land at `/mnt/ssd/ee-sandbox/<PROJECT_ID>` on `sandbox.home`.

### DNS & TLS Flow

1. User visits `http://kanban.home`.
2. Pi-hole split-DNS resolves and issues a `302` redirect.
3. Browser lands on `https://maynard-homelab.dev`.
4. Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate.
5. Traffic proxies to the appropriate backend port.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets specs in realistic conditions. |
| **PVT** | *Production Validation Test* — Final phase validating the design at manufacturing scale. |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) used for task decomposition and code generation. |
| **API** | *Application Programming Interface* — HTTP endpoints the Kanban board exposes for automation. |
| **DNS** | *Domain Name System* — Resolves human-readable hostnames to IP addresses. |
| **TLS** | *Transport Layer Security* — Encrypts HTTP traffic (HTTPS). |
| **PXE** | *Preboot Execution Environment* — Boot protocol where a machine loads its OS over the network. |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd). |
| **SSH** | *Secure Shell* — Encrypted protocol for remote command execution and file transfer. |
| **IaC** | *Infrastructure as Code* — Managing servers via declarative config files (e.g., Ansible). |
| **SSD** | *Solid-State Drive* — Fast, non-volatile storage (here, a USB mSATA form factor). |
| **mSATA** | *Mini-SATA* — Compact SSD form factor used in embedded and SBC setups. |
| **`apkovl`** | Alpine Package Overlay — A tarball preserving packages and config across diskless boots. |
| **`srcdoc`** | HTML attribute embedding inline HTML content directly

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:13 AM EST.*
