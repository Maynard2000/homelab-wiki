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
│  Staging & Runtime Plane                         │
│  `sandbox.home` (`:8095`)                       │
│  Live prototype preview, detached HTTP server   │
│  Artifacts in /mnt/ssd/ee-sandbox/<PROJECT_ID>  │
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
| State root | `/mnt/telemetry-data/kanban` (USB mSATA SSD) |

The control plane runs as a diskless Alpine PXE boot node. All mutable state is persisted on the USB mSATA SSD so that the board survives reboots and PXE re-imaging. Key state files:

| Path | Purpose |
|------|---------|
| `.board_state.json` | Kanban board task state |
| `config.json` | Runtime & LLM endpoint config |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

### Staging Plane — `sandbox.home`

| Item | Detail |
|------|--------|
| Port | `8095` |
| Artifact root | `/mnt/ssd/ee-sandbox/<PROJECT_ID>` |
| Sync method | SSH `tar --exclude=.git` |
| Server | Detached preview HTTP server |

Project files are synced from the control plane via SSH tar, excluding `.git` history. The sandbox serves live prototypes on port `8095` for real-time QA review.

### Key API Endpoints

| Endpoint | Method | Function |
|----------|--------|----------|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove an archive |
| `/api/project/deploy-sandbox` | `POST` | Sync to sandbox & restart `:8095` |

### UI Features

- **Multi-Project & Archive Manager** (`📁 Projects & Archives`) — Browse, snapshot, restore, and delete project archives.
- **Real-Time Live Preview** (`🖥️ Live Preview`) — Docked split-pane drawer with live local browser `srcdoc` rendering, `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches.
- **Sandbox Deployment** (`🚀 Sandbox`) — One-click sync of project files to `sandbox.home` and restart of the detached preview HTTP server.

---

## Deployment & Wiring

### Ansible Playbook

Updates are deployed via the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook pushes the latest application code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarts the OpenRC service.

### Port Summary

| Host | Port | Role |
|------|------|------|
| `infra-pi-01.home` | `8088` | Kanban API & board UI |
| `sandbox.home` | `8095` | Live prototype preview |
| `pihole.home` | `80/443` | DNS ingress & redirect |

### Persistence & Boot

Because `infra-pi-01` is a diskless PXE node, the OpenRC service definition and any boot-time configuration are baked into the Alpine overlay archive (`infra-pi-01.apkovl.tar.gz`) hosted on `pihole.home`. On each boot, the overlay is fetched, the service starts automatically, and the application reads its state from the USB mSATA SSD mount at `/mnt/telemetry-data/kanban`.

### Sandbox Sync Flow

1. User clicks **🚀 Sandbox** in the Kanban UI.
2. Control plane calls `POST /api/project/deploy-sandbox`.
3. Files are tarred (excluding `.git`) and piped over SSH to `sandbox.home:/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. The detached HTTP server on `:8095` is restarted, serving the updated prototype.
5. The Kanban UI embeds the sandbox URL in an `<iframe>` for inline QA review.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | *Engineering Validation Test* — First hardware build phase to validate design feasibility. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets specifications under real conditions. |
| **PVT** | *Production Validation Test* — Final phase verifying the design works in a production-quality manufacturing process. |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, Llama) used for code generation and task decomposition. |
| **PXE** | *Preboot Execution Environment* — Network boot protocol allowing diskless machines to load an OS image. |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to systemd). |
| **APK/OVL** | *Alpine Package Keeper overlay* — A tarball preserving Alpine Linux packages, config, and services across boots. |
| **DNS** | *Domain Name System* — Translates hostnames (e.g., `kanban.home`) to IP addresses. |
| **TLS** | *Transport Layer Security* — Encrypts HTTP traffic (HTTPS); here via Cloudflare DNS-0

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:19 AM EST.*
