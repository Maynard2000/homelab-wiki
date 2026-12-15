# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE Kanban + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **EVT**, **DVT**, and **PVT** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the LLM reasons about system structure.
2. **Gate** — A validation checkpoint that must pass before implementation begins.
3. **Atomic Dev Decomposition** — Breaks approved work into isolated, individually testable units.

Each decomposed task undergoes **per-function unit tests** and a **behavioral sandbox QA** layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is LLM-agnostic, accepting any OpenAI-compatible endpoint for portability across cloud and local inference backends.

### Homelab Architecture (Split Control vs. Execution)

The platform separates responsibilities across two planes with DNS-level ingress:

```
┌───────────────────────────────────────────────────┐
│  Browser (Kanban UI via kanban.home)              │
│  Board view, task cards, sandbox QA, preview      │
└────────────────────┬──────────────────────────────┘
                     │ HTTPS (Cloudflare TLS)
                     ▼
┌───────────────────────────────────────────────────┐
│  Control Plane & Repo Host                        │
│  `infra-pi-01.home` (`:8088`)                    │
│  Kanban board, API, per-project Git repos        │
│  OpenRC service from /opt/ee-kanban-runner       │
│  State on USB mSATA SSD                          │
└────────────────────┬──────────────────────────────┘
                     │ SSH (tar sync)
                     ▼
┌───────────────────────────────────────────────────┐
│  Staging & Runtime Plane                          │
│  `sandbox.home` (`:8095`)                        │
│  Live prototype HTTP server                      │
│  Artifacts in /mnt/ssd/ee-sandbox/<PROJECT_ID>   │
└───────────────────────────────────────────────────┘
```

**Ingress** is handled by `pihole.home` via split-DNS: `http://kanban.home` issues a `302` redirect to `https://maynard-homelab.dev`, where Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate.

---

## Configuration & Components

### Control Plane — `infra-pi-01.home`

| Item | Detail |
|------|--------|
| Service | OpenRC (`ee-kanban`) |
| Install path | `/opt/ee-kanban-runner` |
| Persistence | `infra-pi-01.apkovl.tar.gz` on `pihole.home` |
| Data root | `/mnt/telemetry-data/kanban` (USB mSATA SSD) |

The control plane runs as an **OpenRC service** on a diskless Alpine PXE boot node. Because the OS itself is ephemeral, all persistent state lives on the USB mSATA SSD. The `apkovl` overlay archive stored on `pihole.home` ensures the service package and configuration survive every PXE re-image.

Key data files under `/mnt/telemetry-data/kanban`:

- **`.board_state.json`** — Kanban board state (columns, cards, task metadata).
- **`config.json`** — Runner configuration (LLM endpoint, project settings).
- **`archive/`** — Timestamped project snapshots.
- **`projects/<PROJECT_ID>`** — Per-project Git repositories.

### Staging Plane — `sandbox.home`

| Item | Detail |
|------|--------|
| Port | `8095` |
| Artifact root | `/mnt/ssd/ee-sandbox/<PROJECT_ID>` |
| Sync method | SSH `tar --exclude=.git` |

The sandbox receives project artifacts via SSH tar sync (excluding `.git` history) and serves live prototypes on port `8095`. This detached HTTP server is restarted automatically after each deploy.

### Key Features & API Endpoints

**Multi-Project & Archive Manager:**

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove an archive |

**Real-Time Live Preview:**
A docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches.

**Sandbox Deployment:**
`POST /api/project/deploy-sandbox` syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`.

---

## Deployment & Wiring

### Ports & Network Map

| Hostname | Port | Role |
|----------|------|------|
| `infra-pi-01.home` | `8088` | Kanban API & board UI |
| `sandbox.home` | `8095` | Live prototype server |
| `pihole.home` | `53`/`80` | DNS + redirect ingress |

### Service Management

The Kanban runner runs as an **OpenRC** service (not systemd, since the host is Alpine Linux):

```bash
rc-service ee-kanban start
rc-service ee-kanban stop
rc-service ee-kanban restart
rc-service ee-kanban status
```

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Persistence Strategy

Because `infra-pi-01` is a **diskless PXE boot** node, persistence relies on two mechanisms:

1. **`apkovl` overlay** — Stored as `infra-pi-01.apkovl.tar.gz` on `pihole.home`, this Alpine package overlay ensures the `ee-kanban` service and its dependencies are installed on every boot.
2. **USB mSATA SSD** — All mutable state (board data, Git repos, archives, config) is written to `/mnt/telemetry-data/kanban`, which survives re-images.

### Sandbox Sync Flow

When a sandbox deploy is triggered:

1. The control plane packages project files via `tar --exclude=.git`.
2. The archive is transferred over SSH to `sandbox.home`.
3. Files are extracted to `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. The detached HTTP server on `:8095` is restarted to serve the updated prototype.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets specifications. |
| **PVT** | *Production Validation Test* — Final phase validating manufacturing readiness. |
| **Kanban** | A visual workflow management method using boards and cards to track task progress. |
| **TDD** | *Test-Driven Development* — Writing tests before code to enforce correctness. |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) used for code generation and reasoning. |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to systemd). |
| **PXE** | *Preboot eXecution Environment* — Booting a machine over the network without a local disk. |
| **apkovl**

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:29 PM EST.*
