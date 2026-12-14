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
│  Staging & Runtime Plane                         │
│  `sandbox.home` (`:8095`)                       │
│  Live prototype preview server                  │
│  Artifacts at /mnt/ssd/ee-sandbox/<PROJECT_ID>  │
└───────────────────────────────────────────────────┘
```

**Ingress** is handled by `pihole.home` via split-DNS: `http://kanban.home` issues a `302` redirect to `https://maynard-homelab.dev`, where Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate.

---

## Configuration & Components

### Control Plane (`infra-pi-01.home`)

The Kanban runner operates as an **OpenRC service** (`ee-kanban`) launched from `/opt/ee-kanban-runner`. Because `infra-pi-01` is diskless (Alpine PXE boot), persistence is achieved through `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`—this overlay archive restores the service definition on every boot.

All mutable state lives on the persistent USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Purpose |
|------|---------|
| `.board_state.json` | Kanban board state (columns, cards) |
| `config.json` | Runner config (LLM endpoint, keys) |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repositories |

### Staging Plane (`sandbox.home`)

Receives project artifacts via SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`. This detached HTTP server restarts automatically on each deploy.

### Key API Endpoints

| Endpoint | Method | Function |
|----------|--------|----------|
| `/api/projects` | GET | List active projects & archives |
| `/api/project/archive` | POST | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | POST | Restore from archive snapshot |
| `/api/project/archive/delete` | POST | Permanently remove archive |
| `/api/project/deploy-sandbox` | POST | Sync files to sandbox & restart |

### Real-Time Live Preview

The UI includes a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches—no manual reload needed during iterative development.

---

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|------|------|---------|
| `infra-pi-01.home` | `8088` | Kanban board + API |
| `sandbox.home` | `8095` | Live prototype preview |
| `pihole.home` | `80/443` | DNS + redirect ingress |

### Service Management

The `ee-kanban` service runs under **OpenRC** (not systemd, as `infra-pi-01` runs Alpine Linux). It starts from `/opt/ee-kanban-runner` and persists across PXE reboots via the `apkovl` overlay mechanism.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Sandbox Deploy Flow

When triggered via the UI (`🚀 Sandbox` button) or API call:

1. Project files are tarred (excluding `.git`) and synced over SSH to `sandbox.home`.
2. Files extract to `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
3. The detached preview HTTP server restarts on `:8095`.
4. The Kanban UI links to the sandbox URL for remote QA.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability |
| **PVT** | Production Validation Test — final phase validating production process |
| **Kanban** | Visual workflow board with columns representing task states |
| **LLM** | Large Language Model — AI model powering the autonomous task runner |
| **OpenRC** | Init system used by Alpine Linux (alternative to systemd) |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **apkovl** | Alpine Package Overlay — tarball preserving state across PXE reboots |
| **mSATA** | Mini-SATA SSD form factor used for persistent USB storage |
| **DNS-01** | Certificate challenge method validating domain ownership via DNS records |
| **Caddy** | Web server handling TLS termination and reverse proxying |
| **IaC** | Infrastructure as Code — managing servers via declarative configs |
| **srcdoc** | HTML attribute embedding inline document content in an iframe |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **QA** | Quality Assurance — behavioral validation layer for generated code |

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:34 AM EST.*
