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
│  Live prototype HTTP server                     │
│  Artifacts at /mnt/ssd/ee-sandbox/<PROJECT_ID>  │
└───────────────────────────────────────────────────┘
```

**Ingress** is handled by `pihole.home` via split-DNS: `http://kanban.home` issues a `302` redirect to `https://maynard-homelab.dev`, where Caddy terminates TLS using a Cloudflare DNS-01 wildcard certificate.

---

## Configuration & Components

### Control Plane — `infra-pi-01.home`

| Component | Path / Detail |
|-----------|---------------|
| Service | OpenRC (`ee-kanban`) from `/opt/ee-kanban-runner` |
| Persistence | Survives diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home` |
| Board state | `.board_state.json` on USB mSATA SSD |
| Config | `config.json` (LLM endpoint, project settings) |
| Archives | `archive/` directory (timestamped snapshots) |
| Git repos | `projects/<PROJECT_ID>` per-project repositories |
| Storage root | `/mnt/telemetry-data/kanban` on USB mSATA SSD |

### Staging Plane — `sandbox.home`

| Component | Path / Detail |
|-----------|---------------|
| Artifact root | `/mnt/ssd/ee-sandbox/<PROJECT_ID>` |
| Sync method | SSH `tar --exclude=.git` from control plane |
| HTTP server | Detached preview server on port `8095` |

### Key API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to `sandbox.home`, restart preview |

### Real-Time Live Preview

The UI includes a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This provides immediate visual feedback during the atomic dev decomposition phase without requiring a full sandbox deploy.

---

## Deployment & Wiring

### Ports & Network

| Host | Port | Role |
|------|------|------|
| `infra-pi-01.home` | `8088` | Kanban API & board UI |
| `sandbox.home` | `8095` | Live prototype HTTP server |
| `pihole.home` | `53` / `80` | DNS + redirect ingress |

### Service Management

The Kanban runner runs as an **OpenRC** service (not systemd) on the Alpine Linux control plane:

```bash
rc-service ee-kanban start
rc-service ee-kanban stop
rc-service ee-kanban restart
```

Because `infra-pi-01` boots diskless via PXE, the service definition and configuration are persisted through the `apkovl` overlay tarball (`infra-pi-01.apkovl.tar.gz`) hosted on `pihole.home`. This ensures the runner re-registers and starts automatically on every boot without local storage dependency.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Sandbox Deploy Flow

When triggered from the UI (`🚀 Sandbox` button), the control plane executes:

1. `tar --exclude=.git` of the project directory.
2. SSH transfer to `sandbox.home` into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.
3. Restart of the detached HTTP server on port `8095`.

This provides a clean, isolated staging environment for each project without polluting the control plane's storage or process space.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — first hardware build phase to validate design intent |
| **DVT** | Design Validation Test — second phase confirming manufacturability and reliability |
| **PVT** | Production Validation Test — final phase verifying production-line readiness |
| **TDD** | Test-Driven Development — writing tests before (or alongside) implementation code |
| **LLM** | Large Language Model — AI model used for code generation and architectural reasoning |
| **API** | Application Programming Interface — HTTP endpoints for programmatic interaction |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **DNS** | Domain Name System — resolves hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **PXE** | Preboot Execution Environment — boots a machine over the network without local storage |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **APK OVL** | Alpine Package Overlay — tarball persisting packages/config across diskless boots |
| **IaC** | Infrastructure as Code — managing servers through declarative, version-controlled configs |
| **Kanban** | Visual workflow board with columns representing task states (e.g., To Do, In Progress, Done) |
| **Caddy** | Web server that automates TLS certificate provisioning and reverse proxying |
| **DNS-01** | ACME challenge type proving domain ownership via DNS TXT records (no inbound HTTP needed) |
| **srcdoc** | HTML iframe attribute embedding content directly without a separate URL |
| **tar** | Tape Archive — utility for bundling files into a single transferable archive |

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:31 AM EST.*
