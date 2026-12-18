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

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home`, issuing a `302` redirect to `https://maynard-homelab.dev` using Cloudflare DNS-01 wildcard TLS managed by Caddy.

---

## Configuration & Components

### Key Features & API Endpoints

The runner exposes a REST API for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to sandbox, restart |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides timestamped archive snapshots. Archiving captures tasks, artifacts, and the full Git repo into `archive/<ID>_<TS>/`. Restoration reverses this, pulling everything back into the active workspace. Deleted archives are permanently removed with no recovery path.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with:

- Live local browser `srcdoc` rendering for immediate visual feedback.
- A `</> Code` toggle for inspecting generated source.
- Auto-refresh triggered on `AI-Dev` file writes and patches.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This gives stakeholders a live, externally accessible prototype without touching the control plane.

### Persistent Storage Layout

All stateful data resides on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner configuration |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

---

## Deployment & Wiring

### Service Management

The runner operates as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Because the host boots diskless via Alpine PXE, the service definition and all runtime dependencies are baked into the overlay archive `infra-pi-01.apkovl.tar.gz`, which is served by `pihole.home` at boot time. This ensures the Kanban runner survives every reboot without manual intervention.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| DNS & TLS ingress | `53`, `443` | DNS/TLS |

External access flows through `pihole.home`, which redirects `kanban.home` to the Cloudflare-proxied wildcard domain `maynard-homelab.dev`. TLS termination is handled by Caddy using DNS-01 challenge via Cloudflare.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook syncs the latest runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarts the `ee-kanban` OpenRC service. No manual SSH or file copying is required.

### Sandbox Artifact Transfer

Sandbox deployment uses SSH-based `tar` piping. The control plane packages project files (excluding `.git` history) and transfers them to `/mnt/ssd/ee-sandbox/<PROJECT_ID>` on `sandbox.home`, then restarts the detached HTTP server bound to port `8095`. This keeps the staging plane stateless from a Git perspective while always serving the latest artifacts.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility and core functionality. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets all specifications in realistic conditions. |
| **PVT** | *Production Validation Test* — Final phase validating that the manufacturing process can produce consistent units at scale. |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, LLaMA) used for code generation, design reasoning, and task decomposition. |
| **API** | *Application Programming Interface* — REST endpoints allowing programmatic control of projects, archives, and deployments. |
| **REST** | *Representational State Transfer* — Architectural style for the HTTP-based API used by the Kanban runner. |
| **DNS** | *Domain Name System* — Resolves human-readable hostnames (e.g., `kanban.home`) to IP addresses. |
| **TLS** | *Transport Layer Security* — Encryption protocol providing HTTPS; managed here via Cloudflare DNS-01 wildcard certs. |
| **PXE** | *Preboot Execution Environment* — Network boot protocol used by `infra-pi-01` to load Alpine Linux without a local disk. |
| **OpenRC** | Dependency-based init system used by Alpine Linux to manage the `ee-kanban` service lifecycle. |
| **IaC** | *Infrastructure as Code* — Practice of managing homelab configuration via declarative files (Ansible playbooks, YAML). |
| **SSH** | *Secure Shell* — Encrypted remote-access protocol used to transfer sandbox artifacts between planes. |
| **Git** | Distributed version control system; each project gets its

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:52 AM EST.*
