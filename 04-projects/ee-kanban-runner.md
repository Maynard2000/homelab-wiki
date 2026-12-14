# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE Kanban + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning EVT, DVT, and PVT phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the LLM reasons about system structure.
2. **Gate** — A validation checkpoint that must pass before implementation begins.
3. **Atomic Dev Decomposition** — Breaks approved work into isolated, individually testable units.

Each decomposed task undergoes **per-function unit tests** and a **behavioral sandbox QA** layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is LLM-agnostic, accepting any OpenAI-compatible endpoint for portability across cloud and local inference backends.

### Homelab Architecture (Split Control vs. Execution)

The platform separates responsibilities across two planes with DNS-level ingress:

```
┌───────────────────────────────────────────────────┐
│  Browser (Kanban UI via kanban.home)             │
│  Board view, task cards, sandbox QA, preview     │
└────────────────────┬──────────────────────────────┘
                     │ HTTPS (Cloudflare TLS)
                     ▼
┌───────────────────────────────────────────────────┐
│  Control Plane & Repo Host                       │
│  `infra-pi-01.home` (`:8088`)                   │
│  Kanban board, API, per-project Git repos       │
│  OpenRC service from /opt/ee-kanban-runner      │
│  State on USB mSATA SSD                         │
└────────────────────┬──────────────────────────────┘
                     │ SSH (tar sync)
                     ▼
┌───────────────────────────────────────────────────┐
│  Staging & Runtime Plane                        │
│  `sandbox.home` (`:8095`)                      │
│  Live prototype HTTP server                    │
│  Artifacts at /mnt/ssd/ee-sandbox/<PROJECT_ID> │
└───────────────────────────────────────────────────┘
```

**Ingress** is handled by `pihole.home` via split-DNS: `http://kanban.home` issues a `302` redirect to `https://maynard-homelab.dev`, which terminates TLS via a Cloudflare DNS-01 wildcard certificate managed by Caddy.

---

## Configuration & Components

### Control Plane — `infra-pi-01.home`

| Item | Detail |
|------|--------|
| Service | OpenRC `ee-kanban` |
| Install path | `/opt/ee-kanban-runner` |
| Persistence | `infra-pi-01.apkovl.tar.gz` on `pihole.home` |
| Data root | `/mnt/telemetry-data/kanban` (USB mSATA SSD) |

The data root holds all mutable state:

- **`.board_state.json`** — Kanban board state (columns, cards, metadata).
- **`config.json`** — Runner configuration (LLM endpoint, project settings).
- **`archive/`** — Timestamped project snapshots.
- **`projects/<PROJECT_ID>`** — Per-project Git repositories.

Because `infra-pi-01` boots diskless via Alpine PXE, the `apkovl` overlay on `pihole.home` ensures the `/opt/ee-kanban-runner` install and its OpenRC service definition survive every reboot. All actual project data lives on the USB mSATA SSD, decoupled from the boot medium.

### Staging Plane — `sandbox.home`

| Item | Detail |
|------|--------|
| Port | `8095` |
| Artifact root | `/mnt/ssd/ee-sandbox/<PROJECT_ID>` |
| Sync method | SSH `tar --exclude=.git` |
| Server | Detached HTTP server (per-project) |

The sandbox receives project artifacts pushed from the control plane. It serves live prototypes so engineers can interact with running code in a browser without touching the control plane directly.

### Key API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to `sandbox.home:8095` |

The **Multi-Project & Archive Manager** (`📁 Projects & Archives` in the UI) lets you snapshot an entire project — tasks, artifacts, and Git history — into `archive/<ID>_<TS>/`, then restore or delete snapshots as needed.

The **Real-Time Live Preview** (`🖥️ Live Preview`) is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches.

The **Sandbox Deployment** (`🚀 Sandbox`) button calls `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on port `8095`.

---

## Deployment & Wiring

### Ports & Network Map

| Hostname | Port | Role |
|----------|------|------|
| `infra-pi-01.home` | `8088` | Kanban API & UI |
| `sandbox.home` | `8095` | Live prototype server |
| `pihole.home` | `80/443` | DNS + redirect ingress |

### Service Management

The Kanban runner runs as an **OpenRC** service (not systemd — `infra-pi-01` is Alpine Linux):

```bash
rc-service ee-kanban start
rc-service ee-kanban stop
rc-service ee-kanban restart
```

The service definition is baked into the `apkovl` overlay, so it auto-starts on every PXE boot without manual intervention.

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarting the OpenRC service.

### Sandbox Sync Flow

When you trigger a sandbox deploy from the UI:

1. The control plane packages project files via `tar --exclude=.git`.
2. The archive is transferred over SSH to `sandbox.home`.
3. Files are extracted to `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. A detached HTTP server is started (or restarted) on port `8095`.
5. The prototype is accessible at `http://sandbox.home:8095`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets specs under real conditions. |
| **PVT** | *Production Validation Test* — Final phase validating the manufacturing process at scale. |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) used for code generation and reasoning. |
| **API** | *Application Programming Interface* — HTTP endpoints the UI calls to manage projects. |
| **UI** | *User Interface* — The browser-based Kanban board and preview panels. |
| **SSH** | *Secure Shell* — Encrypted protocol used to transfer files to the sandbox. |
| **PXE** | *Preboot Execution Environment* — Network

---
*Curated by Raphael from Git + RAG on 2026-12-13 11:50 PM EST.*
