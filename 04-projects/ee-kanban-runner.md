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
│  Artifacts at /mnt/ssd/ee-sandbox/<PROJECT_ID>   │
└───────────────────────────────────────────────────┘
```

**Ingress** is handled by `pihole.home` via split-DNS: `http://kanban.home` issues a `302` redirect to `https://maynard-homelab.dev`, where Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate.

---

## Configuration & Components

### Control Plane (`infra-pi-01.home`)

| Component | Detail |
|-----------|--------|
| Service | OpenRC `ee-kanban` from `/opt/ee-kanban-runner` |
| Persistence | USB mSATA SSD at `/mnt/telemetry-data/kanban` |
| Boot survival | `infra-pi-01.apkovl.tar.gz` on `pihole.home` (diskless Alpine PXE) |
| Board state | `.board_state.json` |
| Config | `config.json` |
| Archives | `archive/` directory |
| Git repos | `projects/<PROJECT_ID>` per project |

The diskless Alpine PXE boot model means the OS is ephemeral. All persistent state lives on the USB mSATA SSD. The `apkovl` overlay tarball stored on `pihole.home` ensures the OpenRC service and its dependencies survive reboots.

### Staging Plane (`sandbox.home`)

| Component | Detail |
|-----------|--------|
| Artifact path | `/mnt/ssd/ee-sandbox/<PROJECT_ID>` |
| Sync method | SSH `tar --exclude=.git` |
| Serve port | `8095` (detached HTTP server) |
| Purpose | Live prototype preview, sandbox QA |

### Key API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/projects` | GET | List active projects & archives |
| `/api/project/archive` | POST | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | POST | Restore from archive snapshot |
| `/api/project/archive/delete` | POST | Permanently remove archive |
| `/api/project/deploy-sandbox` | POST | Sync to `sandbox.home`, restart `:8095` |

### UI Features

- **Multi-Project & Archive Manager** (`📁 Projects & Archives`): Full lifecycle management of project snapshots with timestamped archive directories.
- **Real-Time Live Preview** (`🖥️ Live Preview`): Docked split-pane drawer with live local browser `srcdoc` rendering, `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches.
- **Sandbox Deployment** (`🚀 Sandbox`): One-click sync and restart of the remote preview server.

---

## Deployment & Wiring

### Ports & Network

| Host | Port | Role |
|------|------|------|
| `infra-pi-01.home` | `8088` | Kanban board & API |
| `sandbox.home` | `8095` | Live prototype server |
| `pihole.home` | `80/443` | DNS, redirect, TLS |

### Service Management

The Kanban runner runs as an **OpenRC** service (not systemd) because `infra-pi-01` boots diskless Alpine Linux via PXE. The service binary lives at `/opt/ee-kanban-runner` and is registered through the `apkovl` overlay mechanism.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Sandbox Sync Flow

When triggered via `POST /api/project/deploy-sandbox`:

1. Control plane tars project files (excluding `.git`) over SSH.
2. Artifacts land in `/mnt/ssd/ee-sandbox/<PROJECT_ID>` on `sandbox.home`.
3. The detached HTTP server on port `8095` is restarted, serving the latest build.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase confirming the design meets specs under real conditions |
| **PVT** | Production Validation Test — final phase validating the design at manufacturing scale |
| **Kanban** | Visual workflow board with columns representing task states (e.g., To Do, In Progress, Done) |
| **TDD** | Test-Driven Development — writing tests before code to enforce correctness |
| **LLM** | Large Language Model — AI model used for code generation and architectural reasoning |
| **OpenRC** | Init system used by Alpine Linux; manages services without systemd |
| **PXE** | Preboot Execution Environment — booting a machine over the network without a local disk |
| **apkovl** | Alpine Package Overlay — a tarball preserving packages/config across ephemeral boots |
| **IaC** | Infrastructure as Code — managing servers via declarative config files (e.g., Ansible) |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **Caddy** | Web server that auto-manages TLS certificates |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **API** | Application Programming Interface — HTTP endpoints for programmatic interaction |
| **QA** | Quality Assurance — automated checks ensuring code behaves correctly |
| **srcdoc** | HTML attribute embedding inline HTML content inside an iframe |
| **Split-DNS** | DNS configuration routing internal and external queries differently |

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:58 PM EST.*
