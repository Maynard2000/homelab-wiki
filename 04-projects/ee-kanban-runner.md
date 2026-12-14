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
│  Live prototype HTTP server                     │
│  Artifacts in /mnt/ssd/ee-sandbox/<PROJECT_ID>  │
└───────────────────────────────────────────────────┘
```

**Ingress** is handled by `pihole.home` via split-DNS: `http://kanban.home` issues a `302` redirect to `https://maynard-homelab.dev`, where Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate.

## Configuration & Components

### Control Plane (`infra-pi-01.home`)

| Component | Detail |
|-----------|--------|
| Service | OpenRC `ee-kanban` from `/opt/ee-kanban-runner` |
| Persistence | `infra-pi-01.apkovl.tar.gz` on `pihole.home` (diskless Alpine PXE) |
| State path | `/mnt/telemetry-data/kanban` on USB mSATA SSD |
| Board state | `.board_state.json` |
| Config | `config.json` |
| Archives | `archive/` (timestamped snapshots) |
| Git repos | `projects/<PROJECT_ID>` (per-project, bare or working) |

The diskless Alpine PXE boot model means the OS itself is ephemeral. All persistent state—board data, project repos, archives—lives on the USB mSATA SSD. The `apkovl` overlay tarball on `pihole.home` restores package selections and service configuration on every boot.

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

### Real-Time Live Preview

The UI includes a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the atomic dev decomposition phase without requiring a full sandbox deploy.

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|------|------|---------|
| `infra-pi-01.home` | `8088` | Kanban board + API |
| `sandbox.home` | `8095` | Live prototype HTTP |
| `pihole.home` | `80/443` | DNS + redirect ingress |

### Service Management

The Kanban runner runs as an **OpenRC** service (not systemd) because `infra-pi-01` boots diskless Alpine Linux via PXE. The service binary lives at `/opt/ee-kanban-runner` and is configured to start automatically from the `apkovl` overlay restored at boot.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` on `infra-pi-01` and restarting the OpenRC service.

### Sandbox Deploy Flow

When triggered via the UI (`🚀 Sandbox` button) or `POST /api/project/deploy-sandbox`:

1. Project files are tarred (excluding `.git`) from `infra-pi-01`.
2. Archive is transferred over SSH to `sandbox.home`.
3. Extracted into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
4. Detached HTTP server restarted on port `8095`.
5. Live preview accessible at `sandbox.home:8095`.

### Archive Lifecycle

Archives provide point-in-time snapshots of a project's tasks, artifacts, and Git repo into `archive/<ID>_<TS>/`. They can be restored to the active workspace or permanently deleted. This supports clean iteration across EVT→DVT→PVT phases without losing historical state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — first hardware build phase to verify design intent |
| **DVT** | Design Validation Test — second phase verifying the design meets specs under real conditions |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **TDD** | Test-Driven Development — writing tests before (or alongside) implementation code |
| **LLM** | Large Language Model — AI model used for architectural reasoning and code generation |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **APKOVl** | Alpine Package Keep Overlay — tarball preserving Alpine Linux config across reboots |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **DNS-01** | DNS-based ACME challenge for TLS cert issuance (used by Caddy with Cloudflare) |
| **Split-DNS** | Internal DNS resolution separate from public DNS, enabling `.home` domains |
| **IaC** | Infrastructure as Code — managing servers via declarative configs (Ansible playbooks) |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **API** | Application Programming Interface — HTTP endpoints for programmatic interaction |
| **QA** | Quality Assurance — automated validation layer before code promotion |
| **Git** | Distributed version control system for tracking source code

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:15 PM EST.*
