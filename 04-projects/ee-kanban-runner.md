# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE [Kanban](/glossary#kanban) + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **EVT**, **DVT**, and **PVT** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the [LLM](/glossary#llm) reasons about system structure.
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
│  Live prototype HTTP server                     │
│  Artifacts in /mnt/ssd/ee-sandbox/<PROJECT_ID>  │
└───────────────────────────────────────────────────┘
```

**Ingress** is handled by `pihole.home` via split-DNS: `http://kanban.home` issues a `302` redirect to `https://maynard-homelab.dev`, where Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate.

## Configuration & Components

### Control Plane (`infra-pi-01.home`)

| Component | Detail |
|-----------|--------|
| Service | OpenRC (`ee-kanban`) from `/opt/ee-kanban-runner` |
| Persistence | Survives diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` on `pihole.home` |
| Storage | USB mSATA SSD at `/mnt/telemetry-data/kanban` |
| Board state | `.board_state.json` |
| Config | `config.json` |
| Archives | `archive/` directory |
| Git repos | `projects/<PROJECT_ID>` per-project repositories |

### Staging Plane (`sandbox.home`)

| Component | Detail |
|-----------|--------|
| Artifact path | `/mnt/ssd/ee-sandbox/<PROJECT_ID>` |
| Sync method | SSH `tar --exclude=.git` |
| Serve port | `8095` (detached HTTP server) |

### Key Features & API Endpoints

- **Multi-Project & Archive Manager** (`📁 Projects & Archives`):
  - `GET /api/projects` — Lists active projects and timestamped archive snapshots.
  - `POST /api/project/archive` — Snapshots tasks, artifacts, and Git repo into `archive/<ID>_<TS>/`.
  - `POST /api/project/restore` — Restores tasks, artifacts, and Git repo back into the active workspace.
  - `POST /api/project/archive/delete` — Permanently removes an archive snapshot.
- **Real-Time Live Preview** (`🖥️ Live Preview`): Docked split-pane drawer with live local browser `srcdoc` rendering, `</> Code` toggle, and auto-refresh on `AI-Dev` file writes/patches.
- **Sandbox Deployment** (`🚀 Sandbox`): `POST /api/project/deploy-sandbox` — Syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`.

## Deployment & Wiring

### Ports & Services

| Hostname + IP | Port | Role |
|---------------|------|------|
| `infra-pi-01.home` | `8088` | Kanban board + API |
| `sandbox.home` | `8095` | Live prototype server |
| `pihole.home` | `80/443` | DNS + redirect ingress |

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Because the Pi boots diskless via PXE, the service definition and application code are persisted through the Alpine `apkovl` overlay tarball (`infra-pi-01.apkovl.tar.gz`) hosted on `pihole.home`. All mutable state (board JSON, Git repos, archives) lives on the USB mSATA SSD, ensuring data survives re-provisioning.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest application code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Sandbox Sync Flow

When a developer triggers sandbox deployment from the Kanban UI, the control plane executes an SSH-based `tar` sync (excluding `.git` directories) to `/mnt/ssd/ee-sandbox/<PROJECT_ID>` on `sandbox.home`, then restarts the detached HTTP server on port `8095`. This provides instant live preview of hardware prototypes without manual intervention.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — second phase confirming the design meets specs under real conditions |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual task management board with columns representing workflow stages |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **LLM** | Large Language Model — AI model used for code generation and reasoning |
| **OpenRC** | Lightweight init system used by Alpine Linux for service management |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **apkovl** | Alpine Package Overlay — tarball preserving packages/config across PXE boots |
| **DNS-01** | DNS-based certificate validation challenge used by Let's Encrypt/Cloudflare |
| **Caddy** | Web server providing automatic HTTPS with built-in ACME/TLS support |
| **Split-DNS** | DNS configuration where internal and external resolutions differ by client |
| **IaC** | Infrastructure as Code — managing servers via declarative configuration files |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **srcdoc** | HTML iframe attribute for embedding inline HTML content directly |

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:17 PM EST.*
