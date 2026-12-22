# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE [Kanban](/glossary#kanban) + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **[EVT](/glossary#evt)**, **[DVT](/glossary#dvt)**, and **[PVT](/glossary#pvt)** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the [LLM](/06-learning/how-rag-works) reasons about system structure.
2. **Gate** — A validation checkpoint that must pass before implementation begins.
3. **[Atomic Dev](/glossary#atomic-dev) Decomposition** — Breaks approved work into isolated, individually testable units.

Each decomposed task undergoes **per-function unit tests** and a **behavioral sandbox QA** layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is LLM-agnostic, accepting any OpenAI-compatible endpoint for portability across cloud and local inference backends.

### Homelab Architecture (Split Control vs. Execution)

The platform separates responsibilities across two planes with DNS-level ingress:

| Plane | Host | Role |
|---|---|---|
| Control & Repo | `infra-pi-01` (`:8088`) | Kanban board, API, Git repos |
| Staging & Runtime | `sandbox.home` (`:8095`) | Live prototype serving |
| Ingress & DNS | `pihole.home` | Split-DNS redirect, TLS |

**Control Plane & Repo Host** (`infra-pi-01.home:8088`) runs as an OpenRC service (`ee-kanban`) from `/opt/ee-kanban-runner`. It persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Board state (`.board_state.json`), config (`config.json`), archives (`archive/`), and per-project Git repos (`projects/<PROJECT_ID>`) live on the persistent USB mSATA SSD at `/mnt/telemetry-data/kanban`.

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS via Caddy.

---

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Purpose |
|---|---|---|
| List Projects | `GET /api/projects` | Active + archived snapshots |
| Archive | `POST /api/project/archive` | Snapshot tasks, artifacts, Git |
| Restore | `POST /api/project/restore` | Restore into active workspace |
| Delete Archive | `POST /api/project/archive/delete` | Permanently remove snapshot |
| Deploy Sandbox | `POST /api/project/deploy-sandbox` | Sync to `sandbox.home` |

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with:

- Live local browser `srcdoc` rendering
- `</> Code` toggle for source inspection
- Auto-refresh on `AI-Dev` file writes and patches

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to keep the sandbox lean.

### Persistence & Diskless Boot

Because `infra-pi-01` boots via Alpine PXE (diskless), all mutable state is persisted through:

- **`infra-pi-01.apkovl.tar.gz`** — stored on `pihole.home`, captures OpenRC service config and overlays on boot.
- **`/mnt/telemetry-data/kanban`** — USB mSATA SSD mount for board state, config, archives, and per-project Git repos.

This ensures the Kanban board and its repositories survive every [PXE](/glossary#pxe) reboot without data loss.

---

## Deployment & Wiring

### Ports & Services

| Service | Host | Port | Protocol |
|---|---|---|---|
| `ee-kanban` (OpenRC) | `infra-pi-01` | `8088` | HTTP |
| Sandbox preview | `sandbox.home` | `8095` | HTTP |
| Caddy (TLS) | `pihole.home` | `443` | HTTPS |

### Service Management

The `ee-kanban` service runs under **OpenRC** (not systemd) on Alpine Linux. It is defined in `/opt/ee-kanban-runner` and registered via the `apkovl` overlay so it auto-starts on every PXE boot.

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code, restarting the [OpenRC](/glossary#openrc) service, and ensuring the persistent data paths remain intact.

### Sandbox SSH Wiring

Project deployment to `sandbox.home` uses SSH-based `tar` piping. The runner excludes `.git` directories to minimize transfer size, then restarts the preview HTTP server on port `8095` in a detached process.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual workflow board with columns representing task states (e.g., To Do, In Progress, Done) |
| **LLM** | Large Language Model — AI model used for architect-phase reasoning and code generation |
| **OpenRC** | Init system used by Alpine Linux; manages services via runscripts |
| **PXE** | Preboot Execution Environment — network boot protocol; no local disk required |
| **apkovl** | Alpine Linux overlay archive (`.tar.gz`) that persists config across diskless boots |
| **IaC** | Infrastructure as Code — managing servers via declarative config (e.g., Ansible) |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **DNS-01** | ACME challenge type proving domain ownership via DNS record for wildcard certs |
| **SSH** | Secure Shell — encrypted remote command/file transfer protocol |
| **mSATA** | Mini-SATA SSD form factor used for compact persistent storage |
| **srcdoc** | HTML iframe attribute for inline document rendering without a separate URL |
| **API** | Application Programming Interface — HTTP endpoints for programmatic control |

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:27 AM EST.*
