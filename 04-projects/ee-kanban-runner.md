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

The **📁 Projects & Archives** panel provides full lifecycle management. Archiving snapshots tasks, artifacts, and the per-project Git repo into `archive/<ID>_<TS>/` with a timestamp. Restoring pulls those artifacts back into the active workspace. Deletion is permanent—no soft-delete or trash layer.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with:

- **Live local browser `srcdoc` rendering** — renders output directly in the board UI without a separate server.
- **`</>` Code toggle** — switches between rendered preview and raw source view.
- **Auto-refresh** — triggers on `AI-Dev` file writes and patches, keeping the preview in sync with the runner's output.

### Sandbox Deployment

The **🚀 Sandbox** button calls `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` via SSH and restarts the detached preview HTTP server on `:8095`. This gives you a real, network-accessible URL for stakeholder review or hardware-in-the-loop testing without touching the control plane.

### Persistent Storage Layout

All stateful data lives on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner & LLM config |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

---

## Deployment & Wiring

### OpenRC Service

The runner runs as an **OpenRC** service named `ee-kanban` on Alpine Linux. The service binary and scripts live at `/opt/ee-kanban-runner`. Because `infra-pi-01` boots diskless via PXE, the service definition and all runtime dependencies are baked into the overlay archive `infra-pi-01.apkovl.tar.gz`, which is served by `pihole.home` at boot time. This means a full OS reinstall only requires regenerating the `apkovl` overlay—no manual service setup.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| Caddy TLS ingress | `443` | HTTPS |

All external access flows through `pihole.home` → Caddy → Cloudflare DNS-01 wildcard cert. Internal SSH between `infra-pi-01` and `sandbox.home` uses key-based auth for artifact transfer.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repo:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and verifying the API is responsive. No manual SSH or copy-paste required.

### Sandbox Artifact Transfer

Sandbox deployment uses `tar --exclude=.git` piped over SSH to `sandbox.home`, extracting into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. The `--exclude=.git` flag keeps the sandbox lean—no Git history is shipped to the runtime plane, only working files.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — first hardware build phase to verify design feasibility |
| **DVT** | *Design Validation Test* — second phase confirming the design meets spec in real conditions |
| **PVT** | *Production Validation Test* — final phase validating the design at manufacturing scale |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) used for code generation and reasoning |
| **API** | *Application Programming Interface* — HTTP endpoints the board UI calls to manage projects |
| **Git** | Distributed version control system for tracking code and file changes |
| **PXE** | *Preboot Execution Environment* — network boot protocol that loads an OS without a local disk |
| **OpenRC** | Lightweight init system used by Alpine Linux to manage services |
| **DNS** | *Domain Name System* — translates hostnames (like `kanban.home`) to IP addresses |
| **TLS** | *Transport Layer Security* — encryption protocol enabling HTTPS connections |
| **SSH** | *Secure Shell* — encrypted protocol for remote command execution and file transfer |
| **IaC** | *Infrastructure as Code* — managing server configs through version-controlled code (Ansible) |
| **APK OVL** | *Alpine Package Overlay* — tarball containing packages and configs for diskless Alpine boots |
| **SSD** | *Solid-State Drive* — fast flash-based storage used here for persistence |
| **Caddy** | Web server that handles TLS termination and reverse proxying automatically |
| **srcdoc

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:12 AM EST.*
