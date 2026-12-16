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

The **📁 Projects & Archives** UI provides a timestamped snapshot system. Archiving captures tasks, artifacts, and the full Git repo into `archive/<ID>_<TS>/`. Restoring reverses this, bringing the snapshot back into the active workspace. Deletion is permanent—no trash or soft-delete layer exists.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with:

- Live local browser `srcdoc` rendering for immediate visual feedback.
- A `</> Code` toggle to switch between rendered output and source view.
- Auto-refresh triggered on `AI-Dev` file writes and patches, eliminating manual reload cycles.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` via SSH and restarts the detached preview HTTP server on `:8095`. This gives stakeholders and test engineers a live URL to interact with prototypes without touching the control plane.

### Persistent Storage Layout

All stateful data resides on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Current Kanban board state |
| `config.json` | Runner configuration & LLM endpoint |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repositories |

---

## Deployment & Wiring

### Service Management

The runner operates as an **OpenRC** service named `ee-kanban` on the diskless Alpine Linux host `infra-pi-01`. Because the host PXE-boots, the service definition and all runtime dependencies are baked into the overlay archive `infra-pi-01.apkovl.tar.gz`, which is served by `pihole.home` at boot time. This ensures the service survives every reboot without manual intervention.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| DNS & TLS ingress | `53`, `443` | DNS / HTTPS |

External access flows through `pihole.home` → Caddy (TLS termination via Cloudflare DNS-01 wildcard cert) → `infra-pi-01.home:8088` for the board, or directly to `sandbox.home:8095` for prototype previews.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles file synchronization, service restarts, and any configuration changes required for the new release.

### Sandbox Artifact Transfer

Project artifacts are transferred to the staging plane using SSH with a tar pipe:

```bash
tar --exclude=.git -czf - <project_files> | ssh sandbox.home "tar -xzf - -C /mnt/ssd/ee-sandbox/<PROJECT_ID>"
```

The `--exclude=.git` flag keeps the sandbox lightweight by omitting version control history. After extraction, the detached HTTP server on `:8095` is restarted to serve the updated prototype.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility and core functionality. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets all specifications under real-world conditions. |
| **PVT** | *Production Validation Test* — Final phase validating that the manufacturing process can produce consistent, quality units at scale. |
| **Kanban** | A visual workflow management method using boards and cards to track work items through stages (e.g., to-do, in-progress, done). |
| **TDD** | *Test-Driven Development* — A practice where unit tests are written before (or alongside) implementation code to ensure correctness. |
| **LLM** | *Large Language Model* — An AI model (e.g., GPT, Llama) capable of generating and reasoning about text and code. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other distributions as an alternative to systemd. |
| **PXE** | *Preboot Execution Environment* — A protocol allowing a machine to boot from the network rather than a local disk. |
| **APKOVl** | *Alpine Package Keep Out Overlay* — A compressed archive that Alpine Linux uses to persist configuration and packages across diskless boots. |
| **DNS** | *Domain Name System* — The internet's directory service, translating human-readable domain names to IP addresses. |
| **TLS** | *Transport Layer Security* — A cryptographic protocol providing encrypted communication over a network (successor to SSL). |
| **SSH** | *Secure Shell* —

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:41 PM EST.*
